# Civic Proof AI (Praman) - System Design Document

## 1. System Architecture Overview

### 1.1 Hub-and-Spoke Model

Civic Proof AI employs a **Hub-and-Spoke architecture** connecting decentralized Village Edge Nodes to a centralized AWS Cloud Hub:

```
┌─────────────────────────────────────────────────────────────┐
│                    AWS CLOUD HUB                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   API GW     │  │   Lambda     │  │  DynamoDB    │       │
│  │  (Webhook)   │  │  (Processor) │  │  (Signals)   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Bedrock     │  │  S3 Logs     │  │  SNS (SMS)   │       │
│  │  (Llama 3)   │  │  (Audit)     │  │  (Replies)   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
         ▲                                        │
         │ HTTPS Webhook                         │ SMS Reply
         │ (Signals)                             │
         │                                        ▼
    ┌────────────────────────────────────────────────────┐
    │         VILLAGE EDGE NODES (Spokes)                │
    │  ┌──────────────────────────────────────────────┐  │
    │  │  Android SMS Gateway (Recycled Phone)        │  │
    │  │  - Receives SMS from keypad phones           │  │
    │  │  - Hashes phone numbers (SHA-256)            │  │
    │  │  - Queues signals locally (SQLite)           │  │
    │  │  - Forwards to Lambda via HTTPS              │  │
    │  └──────────────────────────────────────────────┘  │
    │  ┌──────────────────────────────────────────────┐  │
    │  │  React Native Expo App (Smartphones)         │  │
    │  │  - Collects sensor data (accelerometer, etc) │  │
    │  │  - Sends batched data to Lambda              │  │
    │  │  - Offline-first queue                       │  │
    │  └──────────────────────────────────────────────┘  │
    └────────────────────────────────────────────────────┘
         ▲                                        │
         │ SMS (2G/3G)                           │ SMS Reply
         │                                        ▼
    ┌────────────────────────────────────────────────────┐
    │         RURAL CITIZENS (End Users)                 │
    │  - Keypad Phone Users (SMS-only)                   │
    │  - Smartphone Users (App + Sensors)                │
    └────────────────────────────────────────────────────┘
```

### 1.2 Key Design Principles

1. **Frugal Innovation**: Zero hardware cost (recycled phones), minimal cloud spend
2. **Privacy-First**: No PII stored; SHA-256 hashing at edge
3. **Offline-Resilient**: Store-and-forward architecture; works without internet
4. **Scalable**: Serverless (Lambda) auto-scales to 100K+ signals/day
5. **Accessible**: SMS-based interface for non-literate users

---

## 2. Component Design

### 2.1 Android SMS Gateway

**Purpose**: Receive SMS from keypad phones, anonymize, and forward to cloud.

**Technology Stack**:
- Language: Kotlin/Java
- Framework: Android SDK 6.0+
- Local Storage: SQLite
- HTTP Client: OkHttp3

**Key Components**:

```kotlin
// SMS Receiver Service
class SMSReceiverService : BroadcastReceiver {
    override fun onReceive(context: Context, intent: Intent) {
        val messages = Telephony.SmsMessage.getMessagesFromIntent(intent)
        for (message in messages) {
            val phoneNumber = message.originatingAddress
            val messageBody = message.messageBody
            
            // Hash phone number at edge (no PII stored)
            val userIdHash = SHA256(phoneNumber)
            
            // Parse asset code and status
            val (assetId, status) = parseMessage(messageBody)
            
            // Create signal object
            val signal = Signal(
                assetId = assetId,
                status = status,
                userId_hash = userIdHash,
                timestamp = System.currentTimeMillis(),
                sourceType = "keypad_phone"
            )
            
            // Try to send to cloud; queue locally if offline
            sendToCloud(signal) ?: queueLocally(signal)
        }
    }
}

// Local Queue Manager
class LocalQueueManager(context: Context) {
    private val db = SQLiteDatabase.openOrCreateDatabase("signals.db", null)
    
    fun queueSignal(signal: Signal) {
        db.insert("signals_queue", null, signal.toContentValues())
    }
    
    fun syncWhenOnline() {
        val signals = db.query("signals_queue", null, null, null, null, null, "timestamp ASC")
        for (signal in signals) {
            if (sendToCloud(signal)) {
                db.delete("signals_queue", "id = ?", arrayOf(signal.id))
            }
        }
    }
}
```

**Deployment**:
- Install APK on recycled Android phone
- Configure shortcode (e.g., 1234) and Lambda webhook URL
- Insert SIM card with data plan (₹200/month)
- One gateway per 50-100 villages

---

### 2.2 Lambda Controller (Signal Processor)

**Purpose**: Ingest signals, validate, and trigger AI analysis.

**Technology Stack**:
- Language: Node.js/TypeScript
- Runtime: AWS Lambda
- Trigger: API Gateway (HTTPS Webhook)

**Key Functions**:

```typescript
// Signal Ingestion Handler
export const ingestSignal = async (event: APIGatewayEvent) => {
  const signal = JSON.parse(event.body);
  
  // Validate signal
  if (!validateSignal(signal)) {
    return { statusCode: 400, body: "Invalid signal" };
  }
  
  // Store in DynamoDB
  await dynamodb.put({
    TableName: "Signals",
    Item: {
      signalId: generateId(),
      assetId: signal.assetId,
      status: signal.status,
      userId_hash: signal.userId_hash,
      timestamp: new Date().toISOString(),
      sourceType: signal.sourceType,
      confidence: signal.confidence
    }
  }).promise();
  
  // Trigger Reality Score calculation
  await calculateRealityScore(signal.assetId);
  
  return { statusCode: 200, body: "Signal accepted" };
};

// Reality Score Calculator
async function calculateRealityScore(assetId: string) {
  // Fetch all signals for asset (last 30 days)
  const signals = await querySignals(assetId);
  
  // Prepare input for Llama 3
  const input = {
    assetId,
    signals: aggregateSignals(signals),
    historicalTrend: await getHistoricalTrend(assetId),
    reporterReputation: await getReporterScores(signals)
  };
  
  // Call Bedrock (Llama 3)
  const response = await bedrock.invokeModel({
    modelId: "meta.llama3-8b-instruct-v1:0",
    body: JSON.stringify(input)
  }).promise();
  
  const realityScore = parseResponse(response);
  
  // Update asset status
  await updateAssetStatus(assetId, realityScore);
  
  // Send SMS reply if score changed significantly
  if (scoreChanged(assetId, realityScore)) {
    await sendSMSReply(assetId, realityScore);
  }
}
```

**Deployment**:
- Deploy via AWS SAM or Terraform
- Memory: 512 MB
- Timeout: 30 seconds
- Concurrency: 100 (auto-scales)

---

### 2.3 React Native Expo App

**Purpose**: Enable smartphone users to report and view asset status.

**Technology Stack**:
- Framework: React Native Expo
- State Management: Redux
- Local Storage: AsyncStorage + SQLite
- HTTP: Axios

**Key Screens**:

```typescript
// Report Asset Screen
export const ReportAssetScreen = () => {
  const [assetId, setAssetId] = useState("");
  const [status, setStatus] = useState("");
  
  const handleSubmit = async () => {
    const userId_hash = await getHashedUserId();
    
    const signal = {
      assetId,
      status,
      userId_hash,
      timestamp: new Date().toISOString(),
      sourceType: "smartphone",
      confidence: 0.9
    };
    
    // Try to send; queue if offline
    try {
      await api.post("/signals/ingest", signal);
      showSuccess("Report submitted");
    } catch (error) {
      await queueSignalLocally(signal);
      showInfo("Report queued. Will sync when online.");
    }
  };
  
  return (
    <View>
      <TextInput placeholder="Asset ID" onChangeText={setAssetId} />
      <Picker selectedValue={status} onValueChange={setStatus}>
        <Picker.Item label="Working" value="working" />
        <Picker.Item label="Broken" value="broken" />
        <Picker.Item label="Partial" value="partial" />
      </Picker>
      <Button title="Submit Report" onPress={handleSubmit} />
    </View>
  );
};

// Asset Status Screen
export const AssetStatusScreen = ({ assetId }) => {
  const [asset, setAsset] = useState(null);
  
  useEffect(() => {
    fetchAssetStatus(assetId);
  }, [assetId]);
  
  const getStatusColor = (score: number) => {
    if (score > 60) return "green";
    if (score > 30) return "yellow";
    return "red";
  };
  
  return (
    <View>
      <Text style={{ fontSize: 24, fontWeight: "bold" }}>
        Reality Score: {asset?.realityScore}%
      </Text>
      <View style={{ 
        backgroundColor: getStatusColor(asset?.realityScore),
        padding: 20
      }}>
        <Text>{asset?.status.toUpperCase()}</Text>
      </View>
      <Text>Last Updated: {asset?.lastUpdated}</Text>
      <Text>Reports: {asset?.signalCount}</Text>
    </View>
  );
};
```

---

### 2.4 DynamoDB Tables

**Purpose**: Store signals and asset metadata with high throughput.

#### Table 1: Signals

```json
{
  "TableName": "Signals",
  "KeySchema": [
    { "AttributeName": "assetId", "KeyType": "HASH" },
    { "AttributeName": "timestamp", "KeyType": "RANGE" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "assetId", "AttributeType": "S" },
    { "AttributeName": "timestamp", "AttributeType": "S" },
    { "AttributeName": "userId_hash", "AttributeType": "S" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "userId_hash-timestamp-index",
      "KeySchema": [
        { "AttributeName": "userId_hash", "KeyType": "HASH" },
        { "AttributeName": "timestamp", "KeyType": "RANGE" }
      ],
      "Projection": { "ProjectionType": "ALL" }
    }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Sample Item**:
```json
{
  "assetId": "PUMP_VILLAGE_001",
  "timestamp": "2026-02-14T10:30:00Z",
  "signalId": "sig_12345",
  "status": "broken",
  "userId_hash": "a1b2c3d4e5f6...",
  "sourceType": "sms_report",
  "confidence": 0.95,
  "reporterReputation": 0.88,
  "gatewayId": "GATEWAY_VILLAGE_001"
}
```

#### Table 2: Assets

```json
{
  "TableName": "Assets",
  "KeySchema": [
    { "AttributeName": "assetId", "KeyType": "HASH" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "assetId", "AttributeType": "S" },
    { "AttributeName": "villageId", "AttributeType": "S" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "villageId-index",
      "KeySchema": [
        { "AttributeName": "villageId", "KeyType": "HASH" }
      ],
      "Projection": { "ProjectionType": "ALL" }
    }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Sample Item**:
```json
{
  "assetId": "PUMP_VILLAGE_001",
  "assetType": "water_pump",
  "villageId": "VILLAGE_001",
  "latitude": 28.7041,
  "longitude": 77.1025,
  "realityScore": 0.78,
  "status": "working",
  "lastUpdated": "2026-02-14T10:30:00Z",
  "signalCount": 47,
  "reporterCount": 12,
  "historicalScores": [
    { "date": "2026-02-13", "score": 0.75 },
    { "date": "2026-02-12", "score": 0.72 }
  ]
}
```

#### Table 3: UserIdentities (Encrypted)

```json
{
  "TableName": "UserIdentities",
  "KeySchema": [
    { "AttributeName": "userId_hash", "KeyType": "HASH" }
  ],
  "SSESpecification": {
    "Enabled": true,
    "SSEType": "KMS"
  },
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Sample Item** (encrypted):
```json
{
  "userId_hash": "a1b2c3d4e5f6...",
  "phoneNumber": "+91XXXXXXXXXX",
  "reputation": 0.88,
  "reportCount": 12,
  "lastReportTime": "2026-02-14T10:30:00Z",
  "language": "hi"
}
```

---

## 3. Data Flow

### 3.1 End-to-End Signal Processing

**Scenario**: Rural citizen reports broken water pump via SMS.

```
Step 1: User sends SMS
├─ User: "1" (broken)
├─ To: Shortcode 1234
└─ From: +91XXXXXXXXXX

Step 2: Android Gateway receives SMS
├─ SMSReceiverService intercepts SMS
├─ Extracts: phoneNumber = "+91XXXXXXXXXX", message = "1"
├─ Hashes: userId_hash = SHA256("+91XXXXXXXXXX")
├─ Parses: assetId = "PUMP_VILLAGE_001", status = "broken"
└─ Creates Signal object (no PII)

Step 3: Gateway attempts cloud sync
├─ Checks internet connectivity
├─ If online: POST to Lambda webhook
│  └─ Sends: { assetId, status, userId_hash, timestamp, sourceType }
└─ If offline: Queue in SQLite (retry every 5 min)

Step 4: Lambda receives signal
├─ Validates signal schema
├─ Stores in DynamoDB (Signals table)
├─ Increments signal count for asset
└─ Triggers Reality Score calculation

Step 5: Reality Score Engine (Llama 3)
├─ Queries all signals for PUMP_VILLAGE_001 (last 30 days)
├─ Aggregates: 8 "working" + 2 "broken" + sensor data
├─ Calls Bedrock (Llama 3 inference)
│  └─ Input: { signals, historicalTrend, reporterReputation }
│  └─ Output: realityScore = 0.78 (78% confidence: Working)
└─ Updates Assets table

Step 6: Dashboard updates
├─ WebSocket pushes new score to admin dashboard
├─ Asset color changes: Yellow → Green
└─ Admin sees: "PUMP_VILLAGE_001: 78% Working (47 reports)"

Step 7: SMS Reply sent to user
├─ Lambda queries UserIdentities table (encrypted)
├─ Retrieves original phone number
├─ Generates localized SMS: "आपकी रिपोर्ट प्राप्त हुई। धन्यवाद।"
├─ Sends via SNS
└─ User receives confirmation SMS
```

---

## 4. Database Schema (Detailed)

### 4.1 Signals Table (DynamoDB)

```json
{
  "signalId": "sig_12345",
  "assetId": "PUMP_VILLAGE_001",
  "timestamp": "2026-02-14T10:30:00Z",
  "status": "broken|working|partial|missing",
  "userId_hash": "a1b2c3d4e5f6...",
  "sourceType": "sms_report|sensor_data|smartphone",
  "confidence": 0.95,
  "reporterReputation": 0.88,
  "gatewayId": "GATEWAY_VILLAGE_001",
  "sensorData": {
    "accelerometer": 0.45,
    "microphone": 72,
    "gps": { "lat": 28.7041, "lon": 77.1025 }
  },
  "ttl": 7776000
}
```

### 4.2 Assets Table (DynamoDB)

```json
{
  "assetId": "PUMP_VILLAGE_001",
  "assetType": "water_pump|streetlight|health_center",
  "villageId": "VILLAGE_001",
  "districtId": "DISTRICT_001",
  "location": {
    "latitude": 28.7041,
    "longitude": 77.1025,
    "address": "Main Road, Village 001"
  },
  "realityScore": 0.78,
  "status": "working|broken|uncertain",
  "lastUpdated": "2026-02-14T10:30:00Z",
  "signalCount": 47,
  "reporterCount": 12,
  "historicalScores": [
    { "date": "2026-02-14", "score": 0.78 },
    { "date": "2026-02-13", "score": 0.75 },
    { "date": "2026-02-12", "score": 0.72 }
  ],
  "deploymentDate": "2025-06-01",
  "maintenanceHistory": [
    { "date": "2026-01-15", "type": "repair", "notes": "Pump motor replaced" }
  ]
}
```

### 4.3 UserIdentities Table (DynamoDB, Encrypted)

```json
{
  "userId_hash": "a1b2c3d4e5f6...",
  "phoneNumber": "+91XXXXXXXXXX",
  "reputation": 0.88,
  "reportCount": 12,
  "correctReports": 10,
  "falseReports": 2,
  "lastReportTime": "2026-02-14T10:30:00Z",
  "language": "hi|ta|kn|te|mr",
  "createdAt": "2025-12-01T00:00:00Z",
  "accessLog": [
    { "timestamp": "2026-02-14T10:30:00Z", "action": "report_submitted" }
  ]
}
```

---

## 5. Security Architecture

### 5.1 Privacy-First Design

**Zero-PII Principle**:
- Phone numbers hashed at edge (Android Gateway)
- Cloud systems never see raw phone numbers
- Only `userId_hash` stored in Signals table
- Original phone number encrypted in separate UserIdentities table (KMS encryption)

**Data Minimization**:
- No name, address, or demographic data collected
- Only asset ID, status, timestamp, and hashed user ID stored
- Sensor data aggregated (features only, not raw readings)

### 5.2 Encryption

**In Transit**:
- All API calls use TLS 1.2+
- API Gateway enforces HTTPS
- Lambda-to-DynamoDB: AWS internal (encrypted by default)

**At Rest**:
- DynamoDB: Server-side encryption (AWS-managed keys)
- S3 (audit logs): Server-side encryption (AES-256)
- UserIdentities table: KMS encryption (customer-managed keys)

### 5.3 Authentication & Authorization

**API Gateway**:
- API Key authentication for Android Gateway
- OAuth 2.0 for dashboard (Cognito)
- Rate limiting: 100 requests/minute per API key

**Lambda**:
- IAM roles with least-privilege permissions
- DynamoDB: Separate read/write roles
- Bedrock: Invoke-only permissions

**Dashboard**:
- Cognito user pools for admin authentication
- Role-based access control (RBAC):
  - District Admin: View all assets in district
  - Village Lead: View assets in village only
  - NGO Partner: Read-only access to export data

### 5.4 Audit Logging

**Immutable Audit Trail**:
- All signal ingestion logged to S3 (append-only)
- Log format: `{ timestamp, assetId, userId_hash, action, result }`
- S3 Object Lock enabled (prevent deletion)
- Retention: 7 years (compliance)

**Access Logging**:
- UserIdentities table access logged (who accessed which user)
- Dashboard login/logout events logged
- API key usage tracked

---

## 6. Scalability & Performance

### 6.1 Horizontal Scaling

**Lambda**:
- Auto-scales from 0 to 1,000 concurrent executions
- Handles 100K signals/day (peak: 10K/hour)
- Cost: ~$0.20/day (free tier covers 1M requests/month)

**DynamoDB**:
- On-demand billing (pay per request)
- Auto-scales read/write capacity
- Handles 10K writes/second (peak)
- Cost: ~$0.50/day (free tier covers 25 GB)

**API Gateway**:
- Handles 10K requests/second
- Caching enabled (5-minute TTL for asset status)
- Cost: ~$0.10/day (free tier covers 1M requests/month)

### 6.2 Latency Optimization

**Signal Ingestion**:
- Target: <500ms (P99)
- Achieved via: Direct DynamoDB writes, no complex processing

**Reality Score Calculation**:
- Target: <2 seconds (async)
- Achieved via: Bedrock inference, parallel signal aggregation

**Dashboard Updates**:
- Target: <5 seconds (real-time)
- Achieved via: WebSocket (API Gateway) + CloudFront caching

### 6.3 Cost Optimization

**Monthly Cost Estimate** (10,000 active users):

| Component | Usage | Cost |
|-----------|-------|------|
| Lambda | 1M requests | $0 (free tier) |
| DynamoDB | 100K writes | $0 (free tier) |
| API Gateway | 1M requests | $0 (free tier) |
| S3 (logs) | 10 GB | $0.23 |
| SNS (SMS) | 10K SMS | $1.00 |
| Bedrock (Llama 3) | 100K tokens | $0.50 |
| **Total** | | **~$2/month** |

**Hardware Cost**:
- Android Gateway: ₹0 (recycled phone)
- SIM + Data: ₹200/month per gateway
- **Total per village**: ₹200/month

---

## 7. Deployment Architecture

### 7.1 Infrastructure as Code (Terraform)

```hcl
# Lambda Function
resource "aws_lambda_function" "signal_processor" {
  filename      = "lambda.zip"
  function_name = "civic-proof-signal-processor"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
  memory_size   = 512
  timeout       = 30
  
  environment {
    variables = {
      DYNAMODB_TABLE = aws_dynamodb_table.signals.name
      BEDROCK_MODEL  = "meta.llama3-8b-instruct-v1:0"
    }
  }
}

# DynamoDB Table
resource "aws_dynamodb_table" "signals" {
  name           = "civic-proof-signals"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "assetId"
  range_key      = "timestamp"
  
  attribute {
    name = "assetId"
    type = "S"
  }
  
  attribute {
    name = "timestamp"
    type = "S"
  }
  
  ttl {
    attribute_name = "ttl"
    enabled        = true
  }
}

# API Gateway
resource "aws_apigatewayv2_api" "civic_proof" {
  name          = "civic-proof-api"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id           = aws_apigatewayv2_api.civic_proof.id
  integration_type = "AWS_PROXY"
  integration_uri  = aws_lambda_function.signal_processor.invoke_arn
}
```

### 7.2 CI/CD Pipeline (GitHub Actions)

```yaml
name: Deploy Civic Proof AI

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Build Lambda
        run: |
          npm install
          zip -r lambda.zip .
      
      - name: Deploy with Terraform
        run: |
          terraform init
          terraform apply -auto-approve
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

---

## 8. Monitoring & Observability

### 8.1 CloudWatch Metrics

**Key Metrics**:
- Signal ingestion rate (signals/minute)
- Lambda execution duration (ms)
- DynamoDB throttling events
- API Gateway latency (P50, P99)
- Reality Score calculation time

**Alarms**:
- Lambda error rate > 1%
- DynamoDB throttling detected
- API Gateway 5XX errors > 10/minute
- Signal queue backlog > 1,000

### 8.2 Logging

**Lambda Logs**:
```
[INFO] Signal received: assetId=PUMP_001, status=broken
[INFO] Stored in DynamoDB: signalId=sig_12345
[INFO] Triggered Reality Score calculation
[INFO] Bedrock inference: score=0.78
[INFO] Updated asset status
```

**Audit Logs** (S3):
```json
{
  "timestamp": "2026-02-14T10:30:00Z",
  "action": "signal_ingested",
  "assetId": "PUMP_VILLAGE_001",
  "userId_hash": "a1b2c3d4e5f6...",
  "status": "success",
  "realityScore": 0.78
}
```

---

## 9. Disaster Recovery

### 9.1 Backup Strategy

- **DynamoDB**: Point-in-time recovery enabled (35-day retention)
- **S3 Logs**: Cross-region replication (S3 Standard-IA)
- **Configuration**: Stored in Git (version controlled)

### 9.2 Failover Plan

- **RTO** (Recovery Time Objective): 1 hour
- **RPO** (Recovery Point Objective): 15 minutes
- **Procedure**:
  1. Detect outage (CloudWatch alarm)
  2. Restore DynamoDB from backup
  3. Redeploy Lambda from Git
  4. Validate API endpoints
  5. Notify users via SMS

---

## 10. Future Enhancements

### Phase 2 (Q3 2026)

- **Multi-Modal Reporting**: WhatsApp, USSD, voice calls
- **Predictive Maintenance**: ML model predicts failures 7 days in advance
- **Blockchain Audit Trail**: Immutable record of all signals
- **Government Integration**: API for PMAY/JJMB systems
- **Gamification**: Reporter leaderboards, badges, incentives

### Phase 3 (Q4 2026)

- **Computer Vision**: Analyze photos of assets (damage detection)
- **Federated Learning**: Train models on-device (privacy-preserving)
- **Multi-Language Support**: 15+ Indian languages
- **Offline-First Dashboard**: Works without internet (Progressive Web App)

---

## 11. Compliance & Standards

- **GDPR**: No PII stored; SHA-256 hashing ensures anonymity
- **India's DPDPA**: Compliant (no personal data collection)
- **AWS Well-Architected Framework**: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization
- **Open Standards**: REST APIs, JSON, OAuth 2.0

---

## 12. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Signal Accuracy | 85%+ | Ground truth verification |
| System Uptime | 99.5% | CloudWatch monitoring |
| Cost per Signal | <$0.01 | AWS billing analysis |
| Signal Latency (P99) | <5s | CloudWatch metrics |
| Spam Detection Rate | >95% | AI model evaluation |
| User Adoption | 5,000+ active reporters | App analytics |

---

**Document Version**: 1.0  
**Last Updated**: February 14, 2026  
**Author**: Senior Cloud Architect, AI for Social Impact  
**Status**: Ready for Hackathon Implementation
