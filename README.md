# trustcore-api
Real-time threat detection and compliance scoring API. Processes aerospace security events, calculates risk scores via proprietary algorithms, and interfaces with Greyvault's blockchain verification layer. RESTful + WebSocket for mission-critical monitoring
# TrustCore API

Real-time threat detection and compliance scoring engine powering Greyvault Intelligence. RESTful API + WebSocket feeds for continuous aerospace security monitoring.

## Overview

TrustCore processes millions of threat events daily, calculates risk scores through proprietary algorithms, and interfaces with Greyvault's blockchain verification layer on Optimism. Built for mission-critical aerospace systems requiring sub-second response times.

## Quick Start

```bash
# Install SDK
npm install @greyvault/trustcore-sdk

# Initialize client
const TrustCore = require('@greyvault/trustcore-sdk');
const client = new TrustCore({
  apiKey: 'gv_live_k3y_your_key',
  environment: 'production'
});

# Get compliance score
const score = await client.compliance.getScore('aerospace_corp_001');
console.log(`Current compliance: ${score.value}/100`);

### Base Configuration
Production API: https://api.greyvaultintel.xyz
WebSocket Feed: wss://stream.greyvaultintel.xyz
Rate Limits: 100 req/min (Standard), 1000 req/min (Enterprise)
Auth: Bearer JWT tokens with 1-hour expiry

### Core Endpoints
Authentication
POST /auth/token
Content-Type: application/json

{
  "api_key": "gv_live_k3y_aerospace_corp_001",
  "api_secret": "your_secret_hash"
}

### Submit Threat Intelligence
POST /threats/ingest
Authorization: Bearer {token}
Content-Type: application/json

{
  "client_id": "aerospace_corp_001",
  "threat_data": {
    "type": "zero_day",
    "severity": "CRITICAL",
    "source_ip": "192.168.1.100",
    "target_system": "satellite_control",
    "timestamp": "2024-12-17T14:30:00Z",
    "indicators": {
      "cve_id": "CVE-2024-12345",
      "attack_pattern": "buffer_overflow",
      "affected_component": "telemetry_api"
    }
  }
}

Response:
{
  "threat_id": "thr_a8f3k2m9",
  "threat_score": 92.5,
  "compliance_impact": -18.3,
  "blockchain_proof": {
    "tx_hash": "0x742d35Cc6634C0532925a3b844Bc9e7595f7e8e",
    "block_number": 127458921,
    "optimism_url": "https://optimistic.etherscan.io/tx/0x742d35..."
  },
  "recommended_actions": [
    "Isolate affected system",
    "Apply emergency patch CVE-2024-12345",
    "Review access logs for past 72 hours"
  ]
}

### Real-Time Compliance Score
GET /compliance/score/{client_id}
Authorization: Bearer {token}

Response:
{
  "client_id": "aerospace_corp_001",
  "compliance_score": 73.4,
  "trend": "improving",
  "score_components": {
    "base_security": 85.0,
    "active_threats": -11.6,
    "response_time": 92.0,
    "patch_compliance": 78.5
  },
  "active_threats": {
    "critical": 1,
    "high": 2,
    "medium": 5,
    "low": 12
  },
  "blockchain_verification": {
    "contract": "0xDF81FE0fcd15a7FbAa2F5a1c81fEE6b474C5a061",
    "last_update": "2024-12-17T21:30:00Z",
    "verification_hash": "0x3f4k2m9a8b7c..."
  },
  "insurance_metrics": {
    "premium_modifier": 0.82,
    "risk_category": "moderate",
    "estimated_annual_savings": "$247,000"
  }
}

### WebSocket Real-Time Feed
// Connect to threat stream
const ws = new WebSocket('wss://stream.greyvault.io');

ws.on('open', () => {
  ws.send(JSON.stringify({
    action: 'subscribe',
    auth_token: 'your_jwt_token',
    filters: {
      client_ids: ['aerospace_corp_001'],
      min_severity: 'HIGH',
      threat_types: ['zero_day', 'supply_chain', 'api_abuse']
    }
  }));
});

ws.on('message', (data) => {
  const threat = JSON.parse(data);
  console.log(`[${threat.severity}] ${threat.threat_type}: ${threat.summary}`);
  // Trigger automated response protocols
});

### Generate Compliance Reports
POST /compliance/report
Authorization: Bearer {token}
Content-Type: application/json

{
  "client_id": "aerospace_corp_001",
  "report_type": "insurance_audit",
  "date_range": {
    "start": "2024-11-01",
    "end": "2024-11-30"
  },
  "include_sections": [
    "executive_summary",
    "threat_timeline",
    "compliance_trends",
    "blockchain_proofs",
    "cost_savings"
  ]
}

Response:
{
  "report_id": "rpt_c0h5m4p1",
  "download_url": "https://reports.greyvault.io/secure/c0h5m4p1",
  "summary": {
    "period_average_score": 81.2,
    "threats_detected": 47,
    "threats_mitigated": 44,
    "mitigation_rate": "93.6%",
    "downtime_prevented_hours": 18.5,
    "estimated_loss_prevented": "$2,450,000"
  },
  "blockchain_attestation": "0x852e73..."
}

#Threat Scoring Algorithm
def calculate_threat_score(threat_event):
    # Base severity weights
    severity_scores = {
        'CRITICAL': 100,
        'HIGH': 70,
        'MEDIUM': 40,
        'LOW': 20
    }
    
    # Industry multipliers
    if threat_event.target_industry == 'aerospace':
        multiplier = 1.5  # Aerospace gets priority
    
    # Time decay (recent = higher score)
    hours_old = (now() - threat_event.timestamp).hours
    decay_factor = 0.95 ** hours_old
    
    # Calculate final score
    score = severity_scores[threat_event.severity] * multiplier * decay_factor
    
    return min(score, 100)

### Integration Examples
import greyvault

client = greyvault.TrustCore(api_key='your_key')

# Monitor compliance
score = client.get_compliance_score('aerospace_corp_001')
if score.value < 70:
    alerts.trigger_critical('Compliance below threshold')

# Stream threats
for threat in client.threat_stream(min_severity='HIGH'):
    print(f"New threat: {threat.type} - Score: {threat.score}")

### Nodejs.
const TrustCore = require('@greyvault/trustcore-sdk');

const client = new TrustCore({ apiKey: process.env.GREYVAULT_KEY });

// Submit threat
const threat = await client.threats.submit({
  type: 'api_abuse',
  severity: 'HIGH',
  source: '10.0.0.
