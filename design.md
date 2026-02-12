# Design Document: HariSetu Platform

## Overview

HariSetu is a serverless, AI-powered platform built on AWS that connects sustainable farms with corporate funding. The system consists of three main subsystems:

1. **Farmer Portal**: Mobile-first web application for farm registration, GreenScore viewing, and AI chatbot interaction
2. **Company Portal**: Dashboard for browsing verified farms and managing funding
3. **Backend Services**: Serverless API, data processing, AI services, and verification logic

The platform uses AWS Lambda for compute, DynamoDB for data persistence, S3 for image storage, Amazon Bedrock for AI chatbot, and Amazon Transcribe for voice input. The frontend is hosted on AWS Amplify.

### Key Design Decisions

- **Serverless Architecture**: Using AWS Lambda and API Gateway for automatic scaling and cost efficiency
- **NoSQL Database**: DynamoDB chosen for flexible schema and seamless AWS integration
- **AI-First Approach**: Amazon Bedrock provides stateful conversations with Land_Profile context
- **Voice Accessibility**: Amazon Transcribe enables local language support for farmers
- **Verification Through Repetition**: Multiple submissions over time build trust without manual review

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer"
        FarmerUI[Farmer Web App]
        CompanyUI[Company Dashboard]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway]
        AuthLambda[Auth Lambda]
        FarmLambda[Farm Lambda]
        ChatLambda[Chat Lambda]
        CompanyLambda[Company Lambda]
    end
    
    subgraph "AI Services"
        Bedrock[Amazon Bedrock]
        Transcribe[Amazon Transcribe]
    end
    
    subgraph "Data Layer"
        DDB[(DynamoDB)]
        S3[S3 Bucket]
    end
    
    subgraph "External Services"
        SatAPI[Satellite Data API]
        OTPSVC[OTP Service]
    end
    
    FarmerUI --> APIGW
    CompanyUI --> APIGW
    APIGW --> AuthLambda
    APIGW --> FarmLambda
    APIGW --> ChatLambda
    APIGW --> CompanyLambda
    
    AuthLambda --> DDB
    AuthLambda --> OTPSVC
    FarmLambda --> DDB
    FarmLambda --> S3
    FarmLambda --> SatAPI
    ChatLambda --> Bedrock
    ChatLambda --> DDB
    CompanyLambda --> DDB
    
    FarmerUI --> Transcribe
```

### Technology Stack

**Frontend:**
- React.js or Vue.js for web application
- Responsive design for mobile-first experience
- Hosted on AWS Amplify

**Backend:**
- AWS Lambda (Node.js or Python runtime)
- AWS API Gateway (REST API)
- AWS DynamoDB (NoSQL database)
- AWS S3 (image and document storage)

**AI Services:**
- Amazon Bedrock (Claude or Llama models for chatbot)
- Amazon Transcribe (speech-to-text)

**External APIs:**
- Sentinel Hub or Google Earth Engine for satellite data
- Twilio or AWS SNS for OTP delivery

## Components and Interfaces

### 1. Authentication Service

**Responsibilities:**
- Generate and send OTP to farmer's phone
- Validate OTP and create session tokens
- Manage session lifecycle

**API Endpoints:**

```
POST /api/auth/request-otp
Request: { "phone": "+919876543210" }
Response: { "success": true, "expiresIn": 300 }

POST /api/auth/verify-otp
Request: { "phone": "+919876543210", "otp": "123456" }
Response: { "success": true, "token": "jwt-token", "farmerId": "farmer-123" }

POST /api/auth/logout
Headers: { "Authorization": "Bearer jwt-token" }
Response: { "success": true }
```

**Implementation Details:**
- OTP valid for 5 minutes
- Maximum 3 OTP requests per phone per hour
- JWT tokens expire after 24 hours
- Store OTP hash (not plaintext) in DynamoDB with TTL

### 2. Farm Registration Service

**Responsibilities:**
- Accept farm registration data
- Validate GPS coordinates
- Store images in S3
- Fetch satellite data
- Calculate Land_Profile
- Calculate GreenScore

**API Endpoints:**

```
POST /api/farms/register
Headers: { "Authorization": "Bearer jwt-token" }
Request: {
  "gpsLatitude": 28.6139,
  "gpsLongitude": 77.2090,
  "irrigationType": "Drip",
  "soilType": "Loamy",
  "cropType": "Wheat",
  "landPhoto": "base64-encoded-image",
  "soilReport": "base64-encoded-pdf" (optional)
}
Response: {
  "success": true,
  "farmId": "farm-456",
  "greenScore": 87,
  "verificationStatus": "Pending"
}

GET /api/farms/{farmId}
Headers: { "Authorization": "Bearer jwt-token" }
Response: {
  "farmId": "farm-456",
  "farmerId": "farmer-123",
  "gpsLocation": { "lat": 28.6139, "lon": 77.2090 },
  "greenScore": 87,
  "verificationStatus": "Pending",
  "landProfile": {
    "vegetationScore": 72,
    "soilScore": 80,
    "irrigationType": "Drip",
    "climateZone": "Semi-arid"
  },
  "createdAt": "2024-01-15T10:30:00Z"
}

GET /api/farms/my-farms
Headers: { "Authorization": "Bearer jwt-token" }
Response: {
  "farms": [
    { "farmId": "farm-456", "greenScore": 87, "verificationStatus": "Verified" }
  ]
}
```

**Satellite Data Integration:**

The system will use Sentinel Hub API or Google Earth Engine to fetch:
- NDVI (Normalized Difference Vegetation Index) for vegetation health
- Climate zone classification
- Historical rainfall data

```python
def fetch_satellite_data(latitude, longitude):
    # Query Sentinel-2 data for the location
    ndvi = get_ndvi_from_sentinel(latitude, longitude)
    
    # Convert NDVI to VegetationScore (0-80 scale)
    vegetation_score = normalize_ndvi_to_score(ndvi)
    
    # Determine climate zone
    climate_zone = classify_climate_zone(latitude, longitude)
    
    # Get rainfall band
    rainfall_band = get_rainfall_data(latitude, longitude)
    
    return {
        "vegetationScore": vegetation_score,
        "climateZone": climate_zone,
        "rainfallBand": rainfall_band
    }
```

**GreenScore Calculation:**

```python
def calculate_green_score(land_profile):
    # BaseScore = VegetationScore (0-80)
    base_score = land_profile["vegetationScore"]
    
    # SoilBonus = SoilScore × 0.15 (max +15)
    soil_bonus = land_profile["soilScore"] * 0.15
    
    # IrrigationBonus based on type
    irrigation_bonuses = {
        "Drip": 5,
        "Sprinkler": 4,
        "Canal": 3,
        "Rainfed": 2,
        "Flood": 1
    }
    irrigation_bonus = irrigation_bonuses.get(land_profile["irrigationType"], 0)
    
    # Calculate total
    green_score = base_score + soil_bonus + irrigation_bonus
    
    # Cap at 100
    return min(green_score, 100)
```

### 3. Farm Verification Service

**Responsibilities:**
- Track farm submissions over time
- Validate GPS consistency
- Update verification status

**API Endpoints:**

```
POST /api/farms/{farmId}/submit
Headers: { "Authorization": "Bearer jwt-token" }
Request: {
  "gpsLatitude": 28.6139,
  "gpsLongitude": 77.2090,
  "photo": "base64-encoded-image"
}
Response: {
  "success": true,
  "submissionId": "sub-789",
  "submissionCount": 2,
  "verificationStatus": "Verified"
}
```

**Verification Logic:**

```python
def check_verification_status(farm_id):
    submissions = get_submissions_for_farm(farm_id)
    
    if len(submissions) < 2:
        return "Pending"
    
    # Check if submissions are on different days
    dates = [sub["timestamp"].date() for sub in submissions]
    unique_dates = set(dates)
    
    if len(unique_dates) < 2:
        return "Pending"
    
    # Check GPS consistency (within 100 meters)
    base_location = submissions[0]["gpsLocation"]
    for sub in submissions[1:]:
        distance = calculate_distance(base_location, sub["gpsLocation"])
        if distance > 0.1:  # 100 meters in km
            return "Pending"
    
    return "Verified"
```

### 4. AI Chatbot Service

**Responsibilities:**
- Maintain conversation context with Land_Profile
- Generate personalized sustainability advice
- Ensure responses promote sustainable practices
- Store conversation history

**API Endpoints:**

```
POST /api/chat/message
Headers: { "Authorization": "Bearer jwt-token" }
Request: {
  "farmId": "farm-456",
  "message": "How can I improve my score?",
  "sessionId": "session-abc" (optional)
}
Response: {
  "success": true,
  "sessionId": "session-abc",
  "response": "Your vegetation score is moderate at 72. Consider planting boundary trees and legume crops to improve soil nitrogen. This could increase your GreenScore by 12 points.",
  "timestamp": "2024-01-15T10:35:00Z"
}

GET /api/chat/history/{sessionId}
Headers: { "Authorization": "Bearer jwt-token" }
Response: {
  "messages": [
    { "role": "user", "content": "How can I improve my score?", "timestamp": "..." },
    { "role": "assistant", "content": "Your vegetation score...", "timestamp": "..." }
  ]
}
```

**Amazon Bedrock Integration:**

```python
import boto3

def generate_chatbot_response(farm_id, user_message, session_id):
    # Load Land_Profile
    land_profile = get_land_profile(farm_id)
    
    # Load conversation history
    history = get_conversation_history(session_id)
    
    # Build system prompt with Land_Profile context
    system_prompt = f"""You are an agricultural sustainability advisor. 
    You are helping a farmer improve their farm's sustainability.
    
    Current Farm Profile:
    - Vegetation Score: {land_profile['vegetationScore']}/80
    - Soil Score: {land_profile['soilScore']}/100
    - Irrigation Type: {land_profile['irrigationType']}
    - Climate Zone: {land_profile['climateZone']}
    - Current GreenScore: {land_profile['greenScore']}/100
    
    Guidelines:
    - Always promote sustainable development practices
    - Provide specific, actionable recommendations
    - Reference the farmer's current scores
    - Suggest improvements that increase GreenScore
    - Be encouraging and supportive
    """
    
    # Call Amazon Bedrock
    bedrock = boto3.client('bedrock-runtime')
    response = bedrock.invoke_model(
        modelId='anthropic.claude-3-sonnet-20240229-v1:0',
        body={
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 500,
            "system": system_prompt,
            "messages": history + [
                {"role": "user", "content": user_message}
            ]
        }
    )
    
    # Extract response
    assistant_message = response['content'][0]['text']
    
    # Store in conversation history
    save_message(session_id, "user", user_message)
    save_message(session_id, "assistant", assistant_message)
    
    return assistant_message
```

### 5. Voice Interface Service

**Responsibilities:**
- Accept audio input from farmer
- Transcribe speech to text using Amazon Transcribe
- Support local languages

**API Endpoints:**

```
POST /api/voice/transcribe
Headers: { "Authorization": "Bearer jwt-token" }
Request: {
  "audio": "base64-encoded-audio",
  "language": "hi-IN" (Hindi)
}
Response: {
  "success": true,
  "transcription": "मेरा स्कोर कैसे सुधारें?",
  "translatedText": "How can I improve my score?",
  "confidence": 0.95
}
```

**Amazon Transcribe Integration:**

```python
import boto3

def transcribe_audio(audio_data, language_code):
    # Upload audio to S3
    s3_key = upload_audio_to_s3(audio_data)
    
    # Start transcription job
    transcribe = boto3.client('transcribe')
    job_name = f"transcribe-{uuid.uuid4()}"
    
    transcribe.start_transcription_job(
        TranscriptionJobName=job_name,
        Media={'MediaFileUri': f's3://bucket/{s3_key}'},
        MediaFormat='mp3',
        LanguageCode=language_code
    )
    
    # Wait for completion
    while True:
        status = transcribe.get_transcription_job(TranscriptionJobName=job_name)
        if status['TranscriptionJob']['TranscriptionJobStatus'] in ['COMPLETED', 'FAILED']:
            break
        time.sleep(2)
    
    # Get transcription
    transcript_uri = status['TranscriptionJob']['Transcript']['TranscriptFileUri']
    transcript = fetch_transcript(transcript_uri)
    
    return transcript['results']['transcripts'][0]['transcript']
```

### 6. Company Dashboard Service

**Responsibilities:**
- List verified farms
- Filter and sort farms
- Manage funding records
- Calculate impact summaries

**API Endpoints:**

```
GET /api/company/farms
Headers: { "Authorization": "Bearer company-jwt-token" }
Query: ?minScore=80&sort=greenScore&order=desc
Response: {
  "farms": [
    {
      "farmId": "farm-456",
      "greenScore": 87,
      "location": { "lat": 28.6139, "lon": 77.2090 },
      "village": "Rampur",
      "fundingStatus": "Available",
      "verificationStatus": "Verified"
    }
  ],
  "total": 150
}

POST /api/company/fund
Headers: { "Authorization": "Bearer company-jwt-token" }
Request: {
  "farmId": "farm-456"
}
Response: {
  "success": true,
  "fundingId": "funding-999"
}

GET /api/company/impact
Headers: { "Authorization": "Bearer company-jwt-token" }
Response: {
  "farmsFunded": 25,
  "averageGreenScore": 84.5,
  "estimatedImpact": {
    "co2Offset": "125 tons/year",
    "waterSaved": "50,000 liters/year",
    "soilImproved": "100 hectares"
  }
}
```

## Data Models

### Farmer Table (DynamoDB)

```json
{
  "PK": "FARMER#farmer-123",
  "SK": "PROFILE",
  "farmerId": "farmer-123",
  "phone": "+919876543210",
  "name": "Ramesh Kumar",
  "village": "Rampur",
  "createdAt": "2024-01-15T10:00:00Z",
  "lastLogin": "2024-01-15T10:30:00Z"
}
```

### Farm Table (DynamoDB)

```json
{
  "PK": "FARM#farm-456",
  "SK": "METADATA",
  "farmId": "farm-456",
  "farmerId": "farmer-123",
  "gpsLocation": {
    "latitude": 28.6139,
    "longitude": 77.2090
  },
  "greenScore": 87,
  "verificationStatus": "Verified",
  "landProfile": {
    "vegetationScore": 72,
    "soilScore": 80,
    "irrigationType": "Drip",
    "soilType": "Loamy",
    "cropType": "Wheat",
    "climateZone": "Semi-arid",
    "rainfallBand": "500-750mm"
  },
  "landPhotoUrl": "s3://bucket/farms/farm-456/land.jpg",
  "soilReportUrl": "s3://bucket/farms/farm-456/soil-report.pdf",
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-20T14:00:00Z"
}
```

### Submission Table (DynamoDB)

```json
{
  "PK": "FARM#farm-456",
  "SK": "SUBMISSION#2024-01-15T10:30:00Z",
  "submissionId": "sub-789",
  "farmId": "farm-456",
  "timestamp": "2024-01-15T10:30:00Z",
  "gpsLocation": {
    "latitude": 28.6139,
    "longitude": 77.2090
  },
  "photoUrl": "s3://bucket/submissions/sub-789.jpg",
  "vegetationScore": 72
}
```

### Company Table (DynamoDB)

```json
{
  "PK": "COMPANY#company-001",
  "SK": "PROFILE",
  "companyId": "company-001",
  "name": "Green Corp Ltd",
  "email": "contact@greencorp.com",
  "createdAt": "2024-01-10T09:00:00Z"
}
```

### Funding Table (DynamoDB)

```json
{
  "PK": "COMPANY#company-001",
  "SK": "FUNDING#farm-456",
  "fundingId": "funding-999",
  "companyId": "company-001",
  "farmId": "farm-456",
  "fundedAt": "2024-01-20T15:00:00Z",
  "status": "Active"
}
```

### Chat Session Table (DynamoDB)

```json
{
  "PK": "SESSION#session-abc",
  "SK": "MESSAGE#2024-01-15T10:35:00Z",
  "sessionId": "session-abc",
  "farmId": "farm-456",
  "farmerId": "farmer-123",
  "role": "user",
  "content": "How can I improve my score?",
  "timestamp": "2024-01-15T10:35:00Z",
  "ttl": 1737820500
}
```

### OTP Table (DynamoDB with TTL)

```json
{
  "PK": "OTP#+919876543210",
  "SK": "2024-01-15T10:00:00Z",
  "phone": "+919876543210",
  "otpHash": "hashed-otp-value",
  "expiresAt": "2024-01-15T10:05:00Z",
  "ttl": 1705315500,
  "attempts": 0
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: OTP Generation and Delivery
*For any* valid phone number, when an OTP is requested, the system should generate a unique OTP and send it to that phone number with a 5-minute expiration time.
**Validates: Requirements 1.1**

### Property 2: Valid OTP Authentication
*For any* correct OTP entered within its validity period, the system should successfully authenticate the farmer and create a valid session token.
**Validates: Requirements 1.2**

### Property 3: Invalid OTP Rejection
*For any* incorrect OTP or expired OTP, the system should reject the authentication attempt and maintain the unauthenticated state.
**Validates: Requirements 1.3, 1.4**

### Property 4: Phone Number Uniqueness
*For any* phone number, attempting to create multiple farmer accounts with the same phone number should result in only one account existing in the system.
**Validates: Requirements 1.5**

### Property 5: GPS Coordinate Validation
*For any* GPS coordinates provided during farm registration, the system should validate that latitude is between -90 and 90, longitude is between -180 and 180, and reject invalid coordinates.
**Validates: Requirements 2.2, 2.7**

### Property 6: Farm Photo Storage and Association
*For any* uploaded land photo, the system should store it in S3 and associate the S3 URL with the correct farm record in the database.
**Validates: Requirements 2.3**

### Property 7: Farm Registration with Complete Data
*For any* complete farm registration data (GPS, photo, questionnaire), the system should create a farm record with status "Pending" and all provided data correctly stored.
**Validates: Requirements 2.6**

### Property 8: VegetationScore Range
*For any* vegetation index value retrieved from satellite data, the calculated VegetationScore should be within the range 0-80.
**Validates: Requirements 3.2**

### Property 9: Environmental Data Completeness
*For any* farm with GPS coordinates, the system should determine and store climate zone, rainfall band, and vegetation score in the Land_Profile.
**Validates: Requirements 3.3, 3.4, 3.7**

### Property 10: Soil Score Estimation
*For any* farmer-provided soil type (when no soil report is available), the system should estimate a SoilScore between 0 and 100.
**Validates: Requirements 3.6**

### Property 11: GreenScore Calculation Formula
*For any* Land_Profile with VegetationScore, SoilScore, and IrrigationType, the GreenScore should equal VegetationScore + (SoilScore × 0.15) + IrrigationBonus, where IrrigationBonus is correctly mapped (Drip=5, Sprinkler=4, Canal=3, Rainfed=2, Flood=1), and the final value is capped at 100.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9**

### Property 12: GreenScore Persistence
*For any* calculated GreenScore, the system should store it with the farm record and it should be retrievable when querying the farm.
**Validates: Requirements 4.10**

### Property 13: Land Profile Context Loading
*For any* farmer accessing the chatbot, the system should load their farm's Land_Profile into the conversation context before generating responses.
**Validates: Requirements 5.1**

### Property 14: Conversation History Maintenance
*For any* message sent by a farmer, the system should append it to the conversation history, and the history should grow by one message.
**Validates: Requirements 5.2**

### Property 15: Personalized Chatbot Responses
*For any* chatbot response generated, the response should reference at least one field from the farmer's Land_Profile (VegetationScore, SoilScore, IrrigationType, or GreenScore).
**Validates: Requirements 5.3**

### Property 16: Transcribed Text to Chatbot Flow
*For any* successfully transcribed speech text, the system should send that text to the AI_Chatbot for processing.
**Validates: Requirements 6.3**

### Property 17: Initial Farm Verification Status
*For any* newly registered farm, the Verification_Status should be set to "Pending".
**Validates: Requirements 7.1**

### Property 18: Submission Data Storage
*For any* farm submission, the system should store the GPS location, timestamp, and photo URL, and all three fields should be retrievable.
**Validates: Requirements 7.2**

### Property 19: Farm Verification Logic
*For any* farm with at least two submissions on different days with GPS locations within 100 meters of each other, the Verification_Status should be "Verified".
**Validates: Requirements 7.3, 7.4**

### Property 20: Verified Farm Visibility
*For any* farm with Verification_Status "Verified", it should appear in the company funding dashboard query results.
**Validates: Requirements 7.5, 8.1**

### Property 21: Farm Display Data Completeness
*For any* farm displayed in the company dashboard, the response should include GreenScore, location (latitude and longitude), and funding status.
**Validates: Requirements 8.2**

### Property 22: Farm Filtering
*For any* filter criteria applied to the farm list (e.g., minScore=80), all returned farms should satisfy the filter condition.
**Validates: Requirements 8.3**

### Property 23: Farm Sorting by GreenScore
*For any* list of farms sorted by GreenScore in descending order, each farm's GreenScore should be greater than or equal to the next farm's GreenScore.
**Validates: Requirements 8.4**

### Property 24: Farm Detail Retrieval
*For any* farm selected by a company, the system should return detailed information including all Land_Profile fields (vegetationScore, soilScore, irrigationType, climateZone).
**Validates: Requirements 8.5**

### Property 25: Funding Record Creation
*For any* verified farm that a company chooses to fund, the system should create a Funding record linking the company_id to the farm_id.
**Validates: Requirements 9.1**

### Property 26: Funding Status Update
*For any* Funding record created, the associated farm's funding status should be updated to "Funded".
**Validates: Requirements 9.2**

### Property 27: Duplicate Funding Prevention
*For any* company-farm pair, attempting to create multiple funding records should result in only one funding record existing.
**Validates: Requirements 9.3**

### Property 28: Funded Farms Retrieval
*For any* company, querying their funded farms should return all and only the farms they have funded.
**Validates: Requirements 9.4**

### Property 29: Farms Funded Count
*For any* company, the impact summary should show a count equal to the number of distinct farms they have funded.
**Validates: Requirements 10.1**

### Property 30: Average GreenScore Calculation
*For any* company with funded farms, the average GreenScore should equal the sum of all funded farms' GreenScores divided by the number of funded farms.
**Validates: Requirements 10.2**

### Property 31: Impact Calculation Based on Farms
*For any* company's funded farms, the estimated environmental impact should be calculated based on the total GreenScore and number of farms.
**Validates: Requirements 10.3**

### Property 32: Entity Persistence with Unique IDs
*For any* entity (Farmer, Farm, Submission, Company, Funding) created, the system should persist it to the database with a unique ID that can be used to retrieve the entity.
**Validates: Requirements 11.1, 11.2, 11.3, 11.4, 11.5, 11.6**

### Property 33: API Authentication Validation
*For any* API request to a protected endpoint, the system should validate the authentication token before processing, and reject requests with invalid or missing tokens.
**Validates: Requirements 12.6**

### Property 34: API Error Response Format
*For any* API request that fails validation, the system should return an appropriate HTTP error code (400, 401, 403, 404, 500) and a JSON error message.
**Validates: Requirements 12.7**

## Error Handling

### Authentication Errors

1. **Invalid Phone Number**: Return 400 Bad Request with message "Invalid phone number format"
2. **OTP Send Failure**: Return 500 Internal Server Error with message "Failed to send OTP, please try again"
3. **Incorrect OTP**: Return 401 Unauthorized with message "Invalid OTP"
4. **Expired OTP**: Return 401 Unauthorized with message "OTP has expired, please request a new one"
5. **Too Many OTP Requests**: Return 429 Too Many Requests with message "Too many OTP requests, please try again later"

### Farm Registration Errors

1. **Invalid GPS Coordinates**: Return 400 Bad Request with message "GPS coordinates must be valid (lat: -90 to 90, lon: -180 to 180)"
2. **Missing Required Fields**: Return 400 Bad Request with message "Missing required field: [field_name]"
3. **Image Upload Failure**: Return 500 Internal Server Error with message "Failed to upload image, please try again"
4. **Satellite Data Unavailable**: Return 503 Service Unavailable with message "Satellite data temporarily unavailable, please try again later"

### Chatbot Errors

1. **Farm Not Found**: Return 404 Not Found with message "Farm not found"
2. **Bedrock API Failure**: Return 503 Service Unavailable with message "AI service temporarily unavailable, please try again"
3. **Empty Message**: Return 400 Bad Request with message "Message cannot be empty"

### Voice Interface Errors

1. **Audio Format Not Supported**: Return 400 Bad Request with message "Audio format not supported, please use MP3 or WAV"
2. **Transcription Failed**: Return 500 Internal Server Error with message "Failed to transcribe audio, please try again"
3. **Language Not Supported**: Return 400 Bad Request with message "Language not supported: [language_code]"

### Company Dashboard Errors

1. **Unauthorized Access**: Return 403 Forbidden with message "Company authentication required"
2. **Farm Already Funded**: Return 409 Conflict with message "This farm has already been funded by your company"
3. **Farm Not Verified**: Return 400 Bad Request with message "Only verified farms can be funded"

### General Error Handling Strategy

- All errors should return JSON format: `{ "error": "message", "code": "ERROR_CODE" }`
- Log all errors to CloudWatch for monitoring and debugging
- Implement retry logic with exponential backoff for external API calls
- Use circuit breaker pattern for satellite data and AI services
- Validate all inputs at API Gateway level before reaching Lambda
- Sanitize error messages to avoid exposing sensitive information

## Testing Strategy

### Dual Testing Approach

The HariSetu platform will use both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific OTP validation scenarios
- Specific GreenScore calculations with known inputs
- API endpoint response formats
- Error handling for specific failure cases
- Integration with AWS services (mocked)

**Property-Based Tests**: Verify universal properties across all inputs
- All 34 correctness properties defined above
- Each property test will run minimum 100 iterations
- Use random input generation to test across wide range of values
- Catch edge cases that unit tests might miss

### Property-Based Testing Configuration

**Library Selection**:
- **Python**: Use `hypothesis` library for property-based testing
- **JavaScript/TypeScript**: Use `fast-check` library for property-based testing

**Test Configuration**:
```python
# Python example with hypothesis
from hypothesis import given, settings
import hypothesis.strategies as st

@settings(max_examples=100)
@given(
    vegetation_score=st.integers(min_value=0, max_value=80),
    soil_score=st.integers(min_value=0, max_value=100),
    irrigation_type=st.sampled_from(["Drip", "Sprinkler", "Canal", "Rainfed", "Flood"])
)
def test_green_score_calculation(vegetation_score, soil_score, irrigation_type):
    """
    Feature: greenlink, Property 11: GreenScore Calculation Formula
    For any Land_Profile with VegetationScore, SoilScore, and IrrigationType,
    the GreenScore should equal VegetationScore + (SoilScore × 0.15) + IrrigationBonus,
    capped at 100.
    """
    land_profile = {
        "vegetationScore": vegetation_score,
        "soilScore": soil_score,
        "irrigationType": irrigation_type
    }
    
    green_score = calculate_green_score(land_profile)
    
    # Verify score is capped at 100
    assert green_score <= 100
    assert green_score >= 0
    
    # Verify formula if not capped
    irrigation_bonuses = {"Drip": 5, "Sprinkler": 4, "Canal": 3, "Rainfed": 2, "Flood": 1}
    expected = vegetation_score + (soil_score * 0.15) + irrigation_bonuses[irrigation_type]
    if expected <= 100:
        assert green_score == expected
    else:
        assert green_score == 100
```

**Test Tagging**:
Each property-based test must include a comment tag referencing the design property:
```
Feature: greenlink, Property {number}: {property_text}
```

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 34 correctness properties implemented
- **Integration Test Coverage**: All API endpoints tested
- **End-to-End Tests**: Critical user flows (farmer registration, farm funding)

### Testing Tools

- **Unit Testing**: pytest (Python), Jest (JavaScript)
- **Property Testing**: hypothesis (Python), fast-check (JavaScript)
- **API Testing**: Postman/Newman for API contract testing
- **Mocking**: moto for AWS service mocking, unittest.mock for Python
- **CI/CD**: GitHub Actions for automated test execution

### Test Environments

- **Local Development**: LocalStack for AWS service emulation
- **Staging**: Separate AWS account with test data
- **Production**: Monitoring and alerting, no direct testing

## Implementation Notes

### Satellite Data API Selection

For MVP, recommend using **Sentinel Hub API** for satellite data:
- Free tier available for development
- Good documentation and Python/JavaScript SDKs
- Provides NDVI and other vegetation indices
- Historical data available

Alternative: Google Earth Engine (requires approval, more complex setup)

### Amazon Bedrock Model Selection

Recommend using **Claude 3 Sonnet** for the chatbot:
- Good balance of performance and cost
- Strong instruction following for sustainability advice
- Supports conversation context up to 200k tokens
- Available in AWS regions with Bedrock

Alternative: Llama 3 (open source, lower cost, but may need more prompt engineering)

### DynamoDB Table Design

Use single-table design with composite keys:
- **PK (Partition Key)**: Entity type + ID (e.g., "FARMER#123", "FARM#456")
- **SK (Sort Key)**: Metadata type or timestamp (e.g., "PROFILE", "SUBMISSION#2024-01-15")
- **GSI1**: For querying farms by verification status
- **GSI2**: For querying funding by company

### Security Considerations

1. **Authentication**: Use JWT tokens with 24-hour expiration
2. **Authorization**: Implement role-based access (Farmer, Company, Admin)
3. **Data Encryption**: Enable encryption at rest for DynamoDB and S3
4. **API Rate Limiting**: Implement rate limiting at API Gateway level
5. **Input Validation**: Validate all inputs at API Gateway using request validators
6. **CORS**: Configure CORS properly for frontend domain only

### Scalability Considerations

1. **Lambda Concurrency**: Set reserved concurrency for critical functions
2. **DynamoDB Capacity**: Use on-demand pricing for unpredictable traffic
3. **S3 Optimization**: Use CloudFront CDN for image delivery
4. **Caching**: Implement caching for satellite data (24-hour TTL)
5. **Async Processing**: Use SQS for satellite data fetching to avoid timeouts

### Cost Optimization

1. **Lambda**: Use ARM architecture (Graviton2) for 20% cost savings
2. **DynamoDB**: Use on-demand pricing initially, switch to provisioned if traffic is predictable
3. **S3**: Use S3 Intelligent-Tiering for automatic cost optimization
4. **Bedrock**: Cache common responses to reduce API calls
5. **Transcribe**: Batch audio processing when possible

### Monitoring and Observability

1. **CloudWatch Logs**: Enable for all Lambda functions
2. **CloudWatch Metrics**: Track API latency, error rates, Lambda duration
3. **CloudWatch Alarms**: Alert on high error rates, API Gateway 5xx errors
4. **X-Ray**: Enable for distributed tracing across services
5. **Custom Metrics**: Track business metrics (farms registered, funding created)

## Future Enhancements

1. **Automatic GPS Capture**: Use browser geolocation API for automatic GPS capture
2. **Aadhaar Integration**: Integrate with Aadhaar for farmer identity verification
3. **Land Records Integration**: Fetch land ownership data from government databases
4. **GreenScore from Chatbot**: Allow chatbot interactions to influence GreenScore
5. **Payment Integration**: Add real payment processing for company funding
6. **Mobile Apps**: Native iOS and Android apps for better mobile experience
7. **Offline Support**: Progressive Web App with offline capabilities
8. **Multi-language UI**: Support for Hindi, Tamil, Telugu, and other regional languages
9. **Advanced Analytics**: ML models for predicting farm sustainability improvements
10. **Blockchain Verification**: Use blockchain for immutable farm verification records
