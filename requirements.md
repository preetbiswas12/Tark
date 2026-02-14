# Civic Proof AI (Praman) - Requirements Document

## Executive Summary

**Civic Proof AI** is a decentralized, privacy-first "Reality Oracle" designed to verify rural infrastructure assets in India. It addresses the critical problem of "ghost infrastructure"—assets that exist on government records but are non-functional in reality. By leveraging recycled Android phones as Edge Gateways and AWS Serverless infrastructure, the system enables rural citizens (including non-literate users) to report infrastructure status via simple SMS, while maintaining complete privacy and operating at near-zero cost.

---

## 1. Problem Statement

### The Challenge: Ghost Infrastructure in Rural India

Rural development programs in India allocate billions for infrastructure (water pumps, streetlights, health centers). However:

- **Verification Gap**: No real-time mechanism to verify if assets are functional post-deployment
- **Corruption Risk**: Officials report 100% functionality without ground truth verification
- **Citizen Exclusion**: Rural citizens lack channels to report non-functional assets
- **Data Asymmetry**: District administrations rely on paper-based reports, often 6-12 months delayed
- **Cost Barrier**: Traditional IoT solutions (₹5,000-10,000 per asset) are economically unfeasible for 1M+ rural assets

### Impact Opportunity

Enable **decentralized, real-time verification** of rural infrastructure using existing technology (old Android phones, basic keypad phones) and AWS Serverless, reducing verification costs by 95% while empowering rural citizens.

---

## 2. Target Audience

### Primary Users

1. **Rural Citizens** (Beneficiaries)
   - Literacy Level: Non-literate to semi-literate
   - Device Access: Basic keypad phones (2G/3G) or smartphones
   - Motivation: Report broken assets affecting their daily life
   - Interaction Model: SMS-based (no app required for keypad phone users)

2. **District Administration Officials**
   - Role: Monitor asset health, prioritize maintenance
   - Device Access: Smartphones/Laptops
   - Interaction Model: Web Dashboard with real-time asset status
   - Decision Support: AI-generated "Reality Score" for each asset

3. **NGOs & Development Partners**
   - Role: Audit and validate infrastructure programs
   - Interaction Model: API access for bulk data export
   - Use Case: Impact measurement and program evaluation

---

## 3. Functional Requirements

### 3.1 Hybrid Signal Ingestion

#### 3.1.1 SMS Bridge (Keypad Phone Support)

**Requirement**: Accept infrastructure status reports via SMS shortcodes from basic phones.

- **Input Format**: User sends SMS to shortcode (e.g., `1234`) with single-digit codes:
  - `1` = Asset Broken
  - `2` = Asset Working
  - `3` = Asset Partially Working
  - `4` = Asset Missing

- **Processing**:
  - SMS Gateway (Android app on recycled phone) receives SMS
  - Extracts sender phone number and message code
  - Forwards to AWS Lambda via HTTPS Webhook (with retry logic for offline scenarios)
  - Stores signal in DynamoDB with timestamp

- **Offline Tolerance**: SMS Gateway queues messages locally if internet unavailable; syncs when connectivity restored

#### 3.1.2 Smartphone Sensor Integration

**Requirement**: Capture passive sensor data from smartphones for continuous asset monitoring.

- **Sensors Supported**:
  - Accelerometer: Detects vibration (pump running, streetlight flickering)
  - Microphone: Detects ambient noise (pump motor sound)
  - GPS: Validates asset location
  - Light Sensor: Detects streetlight activation

- **Data Collection**:
  - React Native Expo app runs background service (minimal battery drain)
  - Collects sensor readings every 5 minutes
  - Sends batched data to Lambda endpoint every 30 minutes
  - User consent required; data collection toggleable

- **Privacy**: Raw sensor data never stored; only aggregated features (e.g., "vibration detected in last hour") transmitted

#### 3.1.3 Signal Aggregation

**Requirement**: Combine SMS reports and sensor data into unified signal stream.

- **Signal Schema**:
  ```json
  {
    "assetId": "PUMP_VILLAGE_001",
    "signalType": "sms_report" | "sensor_data",
    "status": "broken" | "working" | "partial" | "missing",
    "confidence": 0.95,
    "timestamp": "2026-02-14T10:30:00Z",
    "sourceType": "keypad_phone" | "smartphone" | "sensor",
    "userId_hash": "sha256_hash_of_phone_number"
  }
  ```

---

### 3.2 Edge Gateway Architecture

#### 3.2.1 Android SMS Gateway

**Requirement**: Deploy open-source SMS Gateway on recycled Android phone to receive offline signals.

- **Hardware**: Old Android phone (Android 6.0+) with SIM card
- **Software**: Open-source SMS Gateway (e.g., SMSGATEWAY.ME or custom Kotlin app)
- **Functionality**:
  - Listens for incoming SMS on shortcode
  - Parses message and extracts asset ID + status code
  - Hashes sender phone number (SHA-256) at edge
  - Queues signal locally in SQLite if offline
  - Forwards to AWS Lambda via HTTPS Webhook when online
  - Logs all transactions for audit trail

- **Deployment**: One gateway per 50-100 villages (covers ~5,000 citizens)
- **Cost**: ₹0 (recycled phone) + ₹200/month (SIM + data)

#### 3.2.2 Local Data Persistence

**Requirement**: Store signals locally on Android gateway during connectivity loss.

- **Storage**: SQLite database on Android phone
- **Retention**: 7 days of signals (typical rural connectivity restored within 48 hours)
- **Sync Strategy**: 
  - Automatic sync when internet restored
  - Manual sync via USB if needed
  - Conflict resolution: Timestamp-based (latest signal wins)

---

### 3.3 Identity Privacy & Anonymization

#### 3.3.1 Zero-PII Architecture

**Requirement**: Ensure no Personally Identifiable Information (PII) is stored in cloud systems.

- **At Edge (Android Gateway)**:
  - Receive SMS with sender phone number
  - Immediately hash phone number: `userId_hash = SHA256(phone_number)`
  - Discard original phone number
  - Forward only `userId_hash` to cloud

- **In Cloud (DynamoDB)**:
  - Store only `userId_hash`, never raw phone numbers
  - No name, address, or demographic data collected
  - Signal records linked by hash only

- **Compliance**: GDPR-compliant (no PII), India's Digital Personal Data Protection Act (DPDPA) compliant

#### 3.3.2 Feedback Loop (SMS Replies)

**Requirement**: Send automated SMS confirmations in local languages without exposing user identity.

- **Process**:
  - Lambda receives signal with `userId_hash`
  - Queries DynamoDB to retrieve original phone number (stored separately in encrypted table with access logs)
  - Generates localized SMS reply (Hindi/Tamil/Kannada)
  - Sends via AWS SNS or third-party SMS provider
  - Logs SMS send event (not content) for audit

- **Message Examples**:
  - Hindi: "आपकी रिपोर्ट प्राप्त हुई। धन्यवाद। (Your report received. Thank you.)"
  - Tamil: "உங்கள் அறிக்கை பெறப்பட்டது. நன்றி. (Your report received. Thank you.)"

---

### 3.4 Reality Score Engine (AI Analysis)

#### 3.4.1 Conflicting Signal Resolution

**Requirement**: Aggregate conflicting reports to calculate trust score for each asset.

- **Scenario**: Asset PUMP_001 receives:
  - 8 SMS reports: "Working" (from 8 different users)
  - 2 SMS reports: "Broken" (from 2 different users)
  - Sensor data: No vibration detected in 24 hours

- **AI Model Input**:
  ```json
  {
    "assetId": "PUMP_001",
    "signals": [
      { "status": "working", "count": 8, "confidence": 0.9 },
      { "status": "broken", "count": 2, "confidence": 0.7 },
      { "sensorVibration": false, "sensorNoise": false }
    ],
    "historicalTrend": "working_for_30_days",
    "reporterReputation": [0.95, 0.92, 0.88, ...]
  }
  ```

- **Output**: Reality Score (0-100%)
  - 0-30%: Asset Broken (High Confidence)
  - 31-60%: Asset Uncertain (Requires Field Verification)
  - 61-100%: Asset Working (High Confidence)

#### 3.4.2 Llama 3 Integration

**Requirement**: Use Llama 3 (quantized) for signal analysis and anomaly detection.

- **Model Deployment**:
  - Option A: Amazon Bedrock (managed, pay-per-token)
  - Option B: EC2 t2.micro with quantized Llama 3 (free tier eligible)

- **Inference Tasks**:
  - Classify signal credibility (spam detection)
  - Detect reporting patterns (coordinated false reports)
  - Generate maintenance recommendations
  - Predict asset failure (time-series analysis)

- **Latency Requirement**: <2 seconds per inference (async processing acceptable)

#### 3.4.3 Reporter Reputation System

**Requirement**: Track reporter credibility to weight their signals.

- **Reputation Score** (0-1.0):
  - Starts at 0.5 for new reporters
  - Increases when reports match ground truth (verified by field teams)
  - Decreases when reports contradict consensus
  - Resets if reporter submits >5 conflicting reports in 24 hours

- **Usage**: Weight signal by reporter reputation in AI model

---

### 3.5 Dashboard & Visualization

#### 3.5.1 Admin Dashboard

**Requirement**: Real-time visualization of asset health for district officials.

- **Features**:
  - Map view: Asset locations with color-coded status (Green=Working, Red=Broken, Yellow=Uncertain)
  - List view: Sortable by Reality Score, last report time, asset type
  - Filters: By village, asset type, status, date range
  - Drill-down: Click asset to see signal history, reporter details, sensor trends
  - Export: CSV/JSON export for analysis

- **Refresh Rate**: Real-time (WebSocket or 30-second polling)

#### 3.5.2 Mobile App (React Native Expo)

**Requirement**: User-friendly app for rural citizens to report and view asset status.

- **Features**:
  - Simple UI: Large buttons, high contrast, offline-first
  - Report Asset: Select asset type → Select status → Submit
  - View Status: See nearby assets and their Reality Score
  - Notifications: Push alerts when asset status changes
  - Offline Mode: Queue reports locally; sync when online

---

## 4. Non-Functional Requirements

### 4.1 Scalability

- **Throughput**: Handle 100K signals/day (peak: 10K/hour)
- **Latency**: Signal ingestion <500ms, Reality Score calculation <2s
- **Concurrency**: Support 1,000 concurrent users
- **Architecture**: AWS Lambda auto-scales; DynamoDB on-demand billing

### 4.2 Availability & Reliability

- **Uptime SLA**: 99.5% (acceptable for rural context; 3.6 hours downtime/month)
- **Data Durability**: 99.999999999% (S3 replication)
- **Disaster Recovery**: Multi-region failover (optional for Phase 2)

### 4.3 Offline Tolerance

- **Edge Gateway**: Queue signals for 7 days without internet
- **Mobile App**: Queue reports for 24 hours
- **Graceful Degradation**: System continues operating with stale data if cloud unavailable

### 4.4 Cost Optimization (Frugal Innovation)

- **Target Monthly Cost**: <$50 USD for 10,000 active users
- **AWS Free Tier Usage**:
  - Lambda: 1M free requests/month
  - DynamoDB: 25 GB free storage
  - S3: 5 GB free storage
  - API Gateway: 1M free requests/month
- **Hardware Cost**: ₹0 (recycled phones)
- **Operational Cost**: ₹200/month per SMS Gateway (SIM + data)

### 4.5 Security

- **Encryption in Transit**: TLS 1.2+ for all API calls
- **Encryption at Rest**: DynamoDB encryption, S3 server-side encryption
- **Authentication**: API keys for Lambda endpoints; OAuth 2.0 for dashboard
- **Audit Logging**: All signal ingestion logged to S3 (immutable audit trail)
- **Rate Limiting**: 100 requests/minute per user (prevent spam)

### 4.6 Localization

- **Languages Supported**: Hindi, Tamil, Kannada, Telugu, Marathi
- **SMS Replies**: Localized messages in user's preferred language
- **Dashboard**: Multi-language UI (English + regional languages)

---

## 5. API Endpoints

### 5.1 Signal Ingestion Endpoint

**POST** `/api/v1/signals/ingest`

**Request**:
```json
{
  "assetId": "PUMP_VILLAGE_001",
  "status": "broken",
  "signalType": "sms_report",
  "userId_hash": "a1b2c3d4e5f6...",
  "timestamp": "2026-02-14T10:30:00Z",
  "sourceType": "keypad_phone",
  "confidence": 0.95
}
```

**Response**:
```json
{
  "signalId": "sig_12345",
  "status": "accepted",
  "realityScore": 0.78,
  "message": "Signal processed successfully"
}
```

**Error Codes**:
- 400: Invalid asset ID
- 401: Unauthorized API key
- 429: Rate limit exceeded
- 503: Service unavailable (queue for retry)

---

### 5.2 Asset Status Endpoint

**GET** `/api/v1/assets/{assetId}/status`

**Response**:
```json
{
  "assetId": "PUMP_VILLAGE_001",
  "realityScore": 0.78,
  "status": "working",
  "lastUpdated": "2026-02-14T10:30:00Z",
  "signalCount": 47,
  "reporterCount": 12,
  "sensorData": {
    "vibrationDetected": true,
    "noiseLevel": 75,
    "lastSensorUpdate": "2026-02-14T10:25:00Z"
  },
  "historicalTrend": [
    { "date": "2026-02-13", "score": 0.75 },
    { "date": "2026-02-12", "score": 0.72 }
  ]
}
```

---

### 5.3 Bulk Signal Export Endpoint

**GET** `/api/v1/signals/export?startDate=2026-02-01&endDate=2026-02-14&format=csv`

**Response**: CSV file with columns:
- assetId, status, timestamp, realityScore, reporterCount, signalType

---

### 5.4 SMS Webhook Endpoint (Android Gateway → Lambda)

**POST** `/api/v1/sms/webhook`

**Request** (from Android Gateway):
```json
{
  "from": "sha256_hash_of_phone",
  "message": "1",
  "assetCode": "PUMP_001",
  "timestamp": "2026-02-14T10:30:00Z",
  "gatewayId": "GATEWAY_VILLAGE_001"
}
```

**Response**:
```json
{
  "status": "queued",
  "smsReplyId": "reply_12345"
}
```

---

### 5.5 Sensor Data Endpoint

**POST** `/api/v1/sensors/data`

**Request** (from React Native App):
```json
{
  "userId_hash": "a1b2c3d4e5f6...",
  "assetId": "PUMP_VILLAGE_001",
  "sensorReadings": [
    { "type": "accelerometer", "value": 0.45, "timestamp": "2026-02-14T10:30:00Z" },
    { "type": "microphone", "value": 72, "timestamp": "2026-02-14T10:30:00Z" }
  ]
}
```

---

## 6. Success Metrics

- **Adoption**: 5,000+ active reporters within 6 months
- **Accuracy**: Reality Score matches ground truth (field verification) 85%+ of the time
- **Cost Efficiency**: <$0.01 per signal processed
- **Response Time**: 95% of signals processed within 5 seconds
- **Data Quality**: <5% spam/false reports (detected by AI model)

---

## 7. Constraints & Assumptions

- **Connectivity**: Rural areas have 2G/3G coverage (SMS always available)
- **Device Availability**: Recycled Android phones available at ₹2,000-5,000 each
- **User Behavior**: Citizens willing to report infrastructure issues via SMS
- **Regulatory**: No restrictions on SMS-based data collection in India (as of Feb 2026)

---

## 8. Future Enhancements (Phase 2)

- Multi-modal reporting (WhatsApp, USSD)
- Predictive maintenance (ML model predicts failures 7 days in advance)
- Gamification (reporter leaderboards, badges)
- Integration with government PMAY/JJMB systems
- Blockchain-based audit trail for transparency
