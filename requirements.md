# Requirements Document: HariSetu Platform

## Introduction

HariSetu is an AI-powered, voice-first platform that calculates sustainability scores for farms using satellite and soil data, then connects companies with verified high-impact farms. The platform addresses two core problems: small farmers lacking access to sustainability funding, and companies struggling to find transparent, local, and verifiable green initiatives.

The system enables farmers to register their land, receive automated environmental assessments, get personalized AI-driven sustainability advice through voice and text interfaces, and connect with companies seeking to fund verified sustainable farming operations.

## Glossary

- **System**: The HariSetu platform including all frontend, backend, AI, and data services
- **Farmer**: A user who owns or manages agricultural land and registers it on the platform
- **Company**: A corporate user seeking to fund verified sustainable farms for ESG goals
- **Farm**: A registered piece of agricultural land with associated environmental data
- **GreenScore**: A calculated sustainability metric (0-100) based on vegetation, soil, and irrigation data
- **Land_Profile**: A data structure containing environmental features extracted for a farm
- **Verification_Status**: The state of a farm (Pending or Verified) based on submission requirements
- **Submission**: A timestamped record of farm data including photos and measurements
- **AI_Chatbot**: The conversational AI system providing personalized sustainability advice
- **Voice_Interface**: The speech-to-text system enabling voice input in local languages
- **Funding**: A record linking a company to a farm they have chosen to support

## Requirements

### Requirement 1: Farmer Authentication

**User Story:** As a farmer, I want to authenticate using my phone number, so that I can securely access the platform without complex passwords.

#### Acceptance Criteria

1. WHEN a farmer enters a valid phone number and requests OTP, THE System SHALL send a one-time password to that phone number
2. WHEN a farmer enters the correct OTP within the validity period, THE System SHALL authenticate the farmer and create a session
3. WHEN a farmer enters an incorrect OTP, THE System SHALL reject the authentication attempt and maintain the current unauthenticated state
4. WHEN an OTP expires, THE System SHALL invalidate that OTP and require a new one to be generated
5. THE System SHALL store farmer phone numbers uniquely to prevent duplicate accounts

### Requirement 2: Farm Registration

**User Story:** As a farmer, I want to register my farm with location and basic information, so that the system can assess its sustainability.

#### Acceptance Criteria

1. WHEN a farmer initiates farm registration, THE System SHALL prompt the farmer to enter GPS coordinates manually
2. WHEN a farmer provides GPS coordinates, THE System SHALL validate the format and range of the coordinates
3. WHEN a farmer uploads a land photo, THE System SHALL store the photo and associate it with the farm record
4. WHEN a farmer uploads an optional soil report, THE System SHALL store the document and extract soil quality data
5. WHEN a farmer completes the questionnaire (irrigation type, soil type, crop type), THE System SHALL validate and store all responses
6. WHEN all required registration data is provided, THE System SHALL create a farm record with status "Pending"
7. IF GPS coordinates are invalid or missing, THEN THE System SHALL prevent farm registration and display an error message

### Requirement 3: Environmental Data Extraction

**User Story:** As a farmer, I want the system to automatically fetch environmental data for my farm, so that I don't have to manually research this information.

#### Acceptance Criteria

1. WHEN a farm is registered with GPS coordinates, THE System SHALL query satellite data services to retrieve vegetation index values
2. WHEN satellite data is retrieved, THE System SHALL calculate a VegetationScore (0-80) based on the vegetation index
3. WHEN a farm location is provided, THE System SHALL determine the climate zone classification
4. WHEN a farm location is provided, THE System SHALL determine the rainfall band for that region
5. WHEN soil report data is available, THE System SHALL extract and calculate a SoilScore (0-100)
6. WHEN no soil report is provided, THE System SHALL use farmer-provided soil type to estimate a SoilScore
7. WHEN all environmental data is collected, THE System SHALL create a Land_Profile record

### Requirement 4: GreenScore Calculation

**User Story:** As a farmer, I want to receive a GreenScore for my farm, so that I can understand my farm's sustainability level and attract company funding.

#### Acceptance Criteria

1. WHEN a Land_Profile is complete, THE System SHALL calculate BaseScore equal to VegetationScore
2. WHEN SoilScore is available, THE System SHALL calculate SoilBonus as SoilScore × 0.15
3. WHEN irrigation type is "Drip", THE System SHALL add 5 points as IrrigationBonus
4. WHEN irrigation type is "Sprinkler", THE System SHALL add 4 points as IrrigationBonus
5. WHEN irrigation type is "Canal", THE System SHALL add 3 points as IrrigationBonus
6. WHEN irrigation type is "Rainfed", THE System SHALL add 2 points as IrrigationBonus
7. WHEN irrigation type is "Flood", THE System SHALL add 1 point as IrrigationBonus
8. THE System SHALL calculate GreenScore as BaseScore + SoilBonus + IrrigationBonus
9. WHEN calculated GreenScore exceeds 100, THE System SHALL cap the value at 100
10. WHEN GreenScore is calculated, THE System SHALL store it with the farm record

### Requirement 5: AI Chatbot for Personalized Advice

**User Story:** As a farmer, I want to chat with an AI assistant about my farm, so that I can receive personalized sustainability advice based on my specific land profile.

#### Acceptance Criteria

1. WHEN a farmer accesses the chatbot, THE System SHALL load the farmer's Land_Profile into the conversation context
2. WHEN a farmer sends a message, THE System SHALL maintain conversation history for that session
3. WHEN the AI_Chatbot generates a response, THE System SHALL use the Land_Profile data to personalize recommendations
4. WHEN a farmer asks follow-up questions, THE System SHALL reference previous conversation context
5. WHEN the AI_Chatbot provides advice, THE System SHALL include specific, actionable recommendations based on the farm's current scores
6. WHEN the AI_Chatbot generates responses, THE System SHALL ensure all recommendations promote sustainable development practices
7. WHEN the AI_Chatbot provides suggestions, THE System SHALL prioritize actions that improve environmental sustainability
8. THE System SHALL use Amazon Bedrock as the AI service for generating chatbot responses

### Requirement 6: Voice Interface

**User Story:** As a farmer, I want to interact with the chatbot using my voice in my local language, so that I can use the platform without typing.

#### Acceptance Criteria

1. WHEN a farmer activates voice input, THE System SHALL capture audio from the device microphone
2. WHEN audio is captured, THE System SHALL use Amazon Transcribe to convert speech to text
3. WHEN speech is transcribed, THE System SHALL send the text to the AI_Chatbot for processing
4. WHEN transcription is complete, THE System SHALL display the transcribed text to the farmer for confirmation
5. WHERE local language support is configured, THE System SHALL transcribe speech in the specified language

### Requirement 7: Farm Verification

**User Story:** As a platform administrator, I want farms to be verified through multiple submissions, so that companies can trust the authenticity of farm data.

#### Acceptance Criteria

1. WHEN a farm is first registered, THE System SHALL set Verification_Status to "Pending"
2. WHEN a submission is recorded for a farm, THE System SHALL store the GPS location, timestamp, and photo
3. WHEN a farm has at least two submissions with the same GPS location on different days, THE System SHALL change Verification_Status to "Verified"
4. WHEN submissions have different GPS locations beyond a tolerance threshold, THE System SHALL not count them toward verification
5. WHEN a farm is verified, THE System SHALL make it visible in the company funding dashboard

### Requirement 8: Company Dashboard

**User Story:** As a company, I want to view a list of verified farms with their sustainability scores, so that I can choose which farms to fund.

#### Acceptance Criteria

1. WHEN a company accesses the dashboard, THE System SHALL display only farms with Verification_Status "Verified"
2. WHEN displaying farms, THE System SHALL show GreenScore, location, and funding status for each farm
3. WHEN a company filters farms, THE System SHALL apply the filter criteria and update the displayed list
4. WHEN a company sorts farms by GreenScore, THE System SHALL order the list accordingly
5. WHEN a company selects a farm, THE System SHALL display detailed farm information including Land_Profile data

### Requirement 9: Farm Funding

**User Story:** As a company, I want to fund verified farms, so that I can support sustainable agriculture and meet ESG goals.

#### Acceptance Criteria

1. WHEN a company selects a verified farm and clicks "Fund", THE System SHALL create a Funding record linking the company to the farm
2. WHEN a Funding record is created, THE System SHALL update the farm's funding status to "Funded"
3. WHEN a farm is already funded by a company, THE System SHALL prevent duplicate funding records from the same company
4. WHEN a company views their funded farms, THE System SHALL display all farms they have funded

### Requirement 10: Impact Summary

**User Story:** As a company, I want to see an impact summary of my funded farms, so that I can report on my sustainability initiatives.

#### Acceptance Criteria

1. WHEN a company accesses the impact summary, THE System SHALL calculate the total number of farms funded by that company
2. WHEN calculating impact metrics, THE System SHALL compute the average GreenScore across all funded farms
3. WHEN displaying impact, THE System SHALL show estimated environmental impact based on total GreenScore and number of farms
4. WHEN a company has no funded farms, THE System SHALL display zero values for all impact metrics

### Requirement 11: Data Persistence

**User Story:** As a system administrator, I want all platform data to be reliably stored, so that user information and farm records are not lost.

#### Acceptance Criteria

1. WHEN a Farmer record is created, THE System SHALL persist it to the database with a unique farmer_id
2. WHEN a Farm record is created, THE System SHALL persist it to the database with a unique farm_id
3. WHEN a Submission is recorded, THE System SHALL persist it to the database with a unique submission_id and timestamp
4. WHEN a Company record is created, THE System SHALL persist it to the database with a unique company_id
5. WHEN a Funding record is created, THE System SHALL persist it to the database with a unique funding_id
6. WHEN an image is uploaded, THE System SHALL store it in object storage and save the URL reference in the database
7. THE System SHALL use DynamoDB as the primary database service

### Requirement 12: API Gateway

**User Story:** As a developer, I want a RESTful API to access platform functionality, so that frontend applications can interact with the backend services.

#### Acceptance Criteria

1. THE System SHALL expose API endpoints for farmer authentication operations
2. THE System SHALL expose API endpoints for farm registration and retrieval
3. THE System SHALL expose API endpoints for chatbot interactions
4. THE System SHALL expose API endpoints for company dashboard data
5. THE System SHALL expose API endpoints for funding operations
6. WHEN an API request is received, THE System SHALL validate authentication tokens before processing
7. WHEN an API request fails validation, THE System SHALL return appropriate HTTP error codes and messages
8. THE System SHALL use AWS API Gateway and Lambda for API implementation

### Requirement 13: Frontend Hosting

**User Story:** As a user, I want to access the platform through a web interface, so that I can use the platform from any device with a browser.

#### Acceptance Criteria

1. THE System SHALL host the frontend application on AWS Amplify
2. WHEN a user navigates to the platform URL, THE System SHALL serve the frontend application
3. WHEN the frontend makes API calls, THE System SHALL route them to the appropriate backend services
4. THE System SHALL serve the application over HTTPS for secure communication
