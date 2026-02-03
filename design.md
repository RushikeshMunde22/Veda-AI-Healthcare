# Design Document: Veda AI

## Overview

Veda AI is a web-based multimodal health companion that transforms complex medical documents into simple, understandable explanations delivered through audio in vernacular languages. The system leverages AI vision processing, natural language processing, and text-to-speech technologies to bridge the healthcare literacy gap for rural and elderly populations in India.

The core user journey is streamlined: users upload medical document images, the AI processes and extracts information, converts medical terminology to simple explanations, and delivers these explanations through audio in the user's preferred language (Hindi, Marathi, or English).

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[React Web Interface]
        Audio[Web Audio API]
        Upload[File Upload Component]
    end
    
    subgraph "API Gateway"
        Gateway[Express.js API Gateway]
        Auth[Session Management]
        Rate[Rate Limiting]
    end
    
    subgraph "Processing Services"
        Vision[Gemini Vision Service]
        NLP[Language Processing Service]
        TTS[Text-to-Speech Service]
        Medical[Medical Knowledge Service]
    end
    
    subgraph "External APIs"
        Gemini[Gemini 1.5 Pro API]
        Speech[Web Speech API]
    end
    
    UI --> Gateway
    Upload --> Gateway
    Gateway --> Vision
    Gateway --> NLP
    Gateway --> TTS
    Vision --> Gemini
    NLP --> Medical
    TTS --> Speech
    Audio --> Speech
```

### Technology Stack

**Frontend:**
- React.js 18+ with TypeScript
- Material-UI for accessible components
- Web Speech API for audio playback
- Axios for HTTP requests

**Backend:**
- Node.js with Express.js
- TypeScript for type safety
- Multer for file upload handling
- Express-rate-limit for API protection

**AI Services:**
- Gemini 1.5 Pro for vision and language processing
- Custom medical terminology dictionary
- Web Speech API for text-to-speech

**Infrastructure:**
- HTTPS encryption for all communications
- Session-based temporary storage
- No persistent data storage (privacy-first)

## Components and Interfaces

### Frontend Components

#### 1. Document Upload Component
```typescript
interface DocumentUploadProps {
  onUploadComplete: (documentId: string) => void;
  onUploadError: (error: string) => void;
  acceptedFormats: string[];
  maxFileSize: number;
}

interface UploadResponse {
  documentId: string;
  status: 'processing' | 'completed' | 'error';
  extractedText?: string;
  processingTime?: number;
}
```

#### 2. Language Selection Component
```typescript
interface LanguageSelectionProps {
  selectedLanguage: SupportedLanguage;
  onLanguageChange: (language: SupportedLanguage) => void;
  availableLanguages: LanguageOption[];
}

type SupportedLanguage = 'hindi' | 'marathi' | 'english';

interface LanguageOption {
  code: SupportedLanguage;
  name: string;
  nativeName: string;
}
```

#### 3. Medical Explanation Component
```typescript
interface MedicalExplanationProps {
  documentData: ProcessedDocument;
  language: SupportedLanguage;
  onPlayAudio: (text: string, language: SupportedLanguage) => void;
}

interface ProcessedDocument {
  documentId: string;
  extractedText: string;
  medicalTerms: MedicalTerm[];
  simplifiedExplanations: Explanation[];
  recommendations: HealthRecommendation[];
}
```

#### 4. Audio Player Component
```typescript
interface AudioPlayerProps {
  text: string;
  language: SupportedLanguage;
  voice: VoiceSettings;
  onPlayStart: () => void;
  onPlayEnd: () => void;
  onError: (error: string) => void;
}

interface VoiceSettings {
  rate: number;
  pitch: number;
  volume: number;
  voiceURI?: string;
}
```

#### 5. Chat Interface Component
```typescript
interface ChatInterfaceProps {
  documentContext: ProcessedDocument;
  language: SupportedLanguage;
  onSendMessage: (message: string) => void;
  messages: ChatMessage[];
}

interface ChatMessage {
  id: string;
  text: string;
  sender: 'user' | 'assistant';
  timestamp: Date;
  audioAvailable: boolean;
}
```

### Backend Services

#### 1. Document Processing Service
```typescript
interface DocumentProcessingService {
  processDocument(file: Buffer, mimeType: string): Promise<ProcessedDocument>;
  extractText(imageBuffer: Buffer): Promise<string>;
  identifyMedicalTerms(text: string): Promise<MedicalTerm[]>;
  validateDocumentType(buffer: Buffer): Promise<DocumentType>;
}

type DocumentType = 'blood_report' | 'prescription' | 'medicine_strip' | 'unknown';
```

#### 2. Language Processing Service
```typescript
interface LanguageProcessingService {
  simplifyMedicalTerms(terms: MedicalTerm[], language: SupportedLanguage): Promise<Explanation[]>;
  generateHealthRecommendations(documentData: ProcessedDocument, language: SupportedLanguage): Promise<HealthRecommendation[]>;
  translateText(text: string, targetLanguage: SupportedLanguage): Promise<string>;
}
```

#### 3. Session Management Service
```typescript
interface SessionManagementService {
  createSession(): Promise<SessionData>;
  getSession(sessionId: string): Promise<SessionData | null>;
  updateSession(sessionId: string, data: Partial<SessionData>): Promise<void>;
  clearSession(sessionId: string): Promise<void>;
  cleanupExpiredSessions(): Promise<void>;
}

interface SessionData {
  sessionId: string;
  createdAt: Date;
  lastActivity: Date;
  documents: ProcessedDocument[];
  userPreferences: UserPreferences;
}
```

### API Endpoints

#### Document Processing Endpoints
```typescript
POST /api/documents/upload
Content-Type: multipart/form-data
Response: { documentId: string, status: string }

GET /api/documents/:documentId/status
Response: { status: string, progress?: number }

GET /api/documents/:documentId/explanation
Query: ?language=hindi|marathi|english
Response: { explanations: Explanation[], recommendations: HealthRecommendation[] }
```

#### Chat Endpoints
```typescript
POST /api/chat/message
Body: { message: string, documentId: string, language: SupportedLanguage }
Response: { response: string, audioUrl?: string }

GET /api/chat/history/:sessionId
Response: { messages: ChatMessage[] }
```

#### Audio Endpoints
```typescript
POST /api/audio/synthesize
Body: { text: string, language: SupportedLanguage, voice: VoiceSettings }
Response: { audioUrl: string, duration: number }
```

## Data Models

### Core Data Structures

#### Medical Term Model
```typescript
interface MedicalTerm {
  term: string;
  category: MedicalCategory;
  normalRange?: ValueRange;
  severity?: SeverityLevel;
  description: string;
  commonName?: string;
}

type MedicalCategory = 'lab_value' | 'medication' | 'condition' | 'procedure' | 'anatomy';
type SeverityLevel = 'normal' | 'mild' | 'moderate' | 'severe' | 'critical';

interface ValueRange {
  min: number;
  max: number;
  unit: string;
}
```

#### Explanation Model
```typescript
interface Explanation {
  originalTerm: string;
  simplifiedText: string;
  language: SupportedLanguage;
  audioText: string;
  context: ExplanationContext;
  confidence: number;
}

interface ExplanationContext {
  documentType: DocumentType;
  relatedTerms: string[];
  urgencyLevel: UrgencyLevel;
}

type UrgencyLevel = 'routine' | 'monitor' | 'consult_doctor' | 'urgent';
```

#### Health Recommendation Model
```typescript
interface HealthRecommendation {
  id: string;
  type: RecommendationType;
  title: string;
  description: string;
  language: SupportedLanguage;
  priority: Priority;
  actionRequired: boolean;
  culturalContext: CulturalContext;
}

type RecommendationType = 'dietary' | 'lifestyle' | 'medication' | 'follow_up' | 'emergency';
type Priority = 'low' | 'medium' | 'high' | 'critical';

interface CulturalContext {
  region: 'north_india' | 'west_india' | 'general';
  dietaryConsiderations: string[];
  culturalPractices: string[];
}
```

#### User Preferences Model
```typescript
interface UserPreferences {
  preferredLanguage: SupportedLanguage;
  voiceSettings: VoiceSettings;
  accessibilityOptions: AccessibilityOptions;
  privacySettings: PrivacySettings;
}

interface AccessibilityOptions {
  highContrast: boolean;
  largeText: boolean;
  keyboardNavigation: boolean;
  screenReaderSupport: boolean;
}

interface PrivacySettings {
  dataRetention: 'session_only' | 'temporary';
  analyticsOptOut: boolean;
  shareAnonymizedData: boolean;
}
```

### Document Processing Models

#### Processed Document Model
```typescript
interface ProcessedDocument {
  documentId: string;
  originalFileName: string;
  documentType: DocumentType;
  extractedText: string;
  structuredData: StructuredMedicalData;
  processingMetadata: ProcessingMetadata;
  createdAt: Date;
}

interface StructuredMedicalData {
  patientInfo?: PatientInfo;
  labResults?: LabResult[];
  medications?: Medication[];
  diagnoses?: Diagnosis[];
  recommendations?: string[];
}

interface ProcessingMetadata {
  processingTime: number;
  confidence: number;
  geminiModel: string;
  extractionMethod: 'ocr' | 'vision_api';
  errors?: ProcessingError[];
}
```

#### Lab Result Model
```typescript
interface LabResult {
  testName: string;
  value: string | number;
  unit?: string;
  referenceRange?: ValueRange;
  status: 'normal' | 'high' | 'low' | 'critical';
  interpretation: string;
}
```

#### Medication Model
```typescript
interface Medication {
  name: string;
  genericName?: string;
  dosage: string;
  frequency: string;
  duration?: string;
  instructions: string;
  sideEffects?: string[];
  interactions?: string[];
}
```

### Session and Security Models

#### Session Model
```typescript
interface Session {
  sessionId: string;
  createdAt: Date;
  lastActivity: Date;
  expiresAt: Date;
  ipAddress: string;
  userAgent: string;
  documents: string[]; // Document IDs
  preferences: UserPreferences;
  chatHistory: ChatMessage[];
}
```

#### Security Context Model
```typescript
interface SecurityContext {
  sessionId: string;
  rateLimitInfo: RateLimitInfo;
  encryptionKey: string;
  dataClassification: 'sensitive_medical';
  auditTrail: AuditEvent[];
}

interface RateLimitInfo {
  requestCount: number;
  windowStart: Date;
  limitExceeded: boolean;
}

interface AuditEvent {
  timestamp: Date;
  action: string;
  resource: string;
  outcome: 'success' | 'failure';
  details?: string;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Document Text Extraction Consistency
*For any* valid medical document image (blood report or prescription), uploading and processing should successfully extract readable text content with processing confirmation
**Validates: Requirements 1.1, 1.2, 1.4**

### Property 2: Language Selection Consistency  
*For any* medical content and user language selection (Hindi, Marathi, or English), all explanations and audio output should be provided in the selected language
**Validates: Requirements 2.3, 2.4, 2.5, 5.1**

### Property 3: Medical Term Simplification
*For any* detected medical terminology in uploaded documents, the system should convert terms to simple explanations in the user's preferred language
**Validates: Requirements 2.1**

### Property 4: Medication Identification and Guidance
*For any* identifiable medicine strip image, the system should provide medication name, composition, and clear dosage instructions with timing references
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 5: Multiple Medication Organization
*For any* session with multiple identified medications, the system should organize them by timing and provide a consolidated schedule
**Validates: Requirements 3.4**

### Property 6: Error Handling for Unprocessable Content
*For any* unclear, unreadable, or unidentifiable medical document/medication, the system should provide appropriate error messages and guidance
**Validates: Requirements 1.5, 3.5**

### Property 7: Contextual Chat Responses
*For any* user question about their uploaded medical documents, the Health Guardian should provide relevant answers that reference the specific document content
**Validates: Requirements 4.1, 4.2**

### Property 8: Language Consistency in Chat
*For any* user question asked in a supported language, the Health Guardian should respond in the same language while maintaining conversation context
**Validates: Requirements 4.5, 4.6**

### Property 9: Health Recommendations Based on Data
*For any* medical document with abnormal values or concerning findings, the system should provide appropriate lifestyle recommendations and medical consultation advice
**Validates: Requirements 4.4, 9.1**

### Property 10: Critical Value Warnings
*For any* medical data indicating potential medication interactions or urgent medical conditions, the system should provide clear warnings and advice to seek medical care
**Validates: Requirements 9.2, 9.3**

### Property 11: Medical Disclaimer Inclusion
*For any* health advice or recommendation provided by the system, appropriate disclaimers should emphasize that the system supplements but does not replace professional medical consultation
**Validates: Requirements 9.4**

### Property 12: Audio Explanation Functionality
*For any* medical explanation provided by the system, users should be able to generate audio output and replay it multiple times
**Validates: Requirements 5.5**

### Property 13: Session Language Persistence
*For any* user language preference selection, the choice should persist throughout the entire session for all subsequent interactions
**Validates: Requirements 5.2**

### Property 14: Technical Term Explanation Structure
*For any* explanation containing technical medical terms, the system should provide the simple explanation first, followed by the technical term
**Validates: Requirements 5.4**

### Property 15: Secure Data Transmission
*For any* medical document upload or data transmission, the system should use encrypted HTTPS connections
**Validates: Requirements 6.1**

### Property 16: No Server-Side Data Persistence
*For any* uploaded medical document, the system should not store the document on the server after processing is complete
**Validates: Requirements 6.2**

### Property 17: Session Data Cleanup
*For any* session termination (explicit or timeout-based), the system should immediately clear all associated medical data from temporary storage
**Validates: Requirements 6.3, 10.4**

### Property 18: Secure Error Logging
*For any* system error during processing, error logs should not contain sensitive medical information from user documents
**Validates: Requirements 6.5**

### Property 19: Accessibility Compliance
*For any* user interface element, the system should support keyboard navigation and provide clear guidance text
**Validates: Requirements 7.2, 7.5**

### Property 20: Error Message Clarity
*For any* system error encountered by users, error messages should be in simple language and include suggested solutions
**Validates: Requirements 7.4**

### Property 21: Document Format Support
*For any* uploaded file in JPEG, PNG, or PDF format, the system should accept and process the document
**Validates: Requirements 8.5**

### Property 22: Blood Report Data Extraction
*For any* blood report document, the system should accurately extract numerical values, reference ranges, and test names
**Validates: Requirements 8.1**

### Property 23: Prescription Text Recognition
*For any* prescription document (printed or handwritten), the system should recognize and convert text to digital format with high accuracy
**Validates: Requirements 8.2**

### Property 24: Image Enhancement for Poor Quality
*For any* uploaded document with poor image quality, the system should apply enhancement techniques before processing
**Validates: Requirements 8.3**

### Property 25: Medical Knowledge Validation
*For any* extracted medical information, the system should validate data against medical knowledge bases
**Validates: Requirements 8.4**

### Property 26: Session Initialization
*For any* new user session, the system should initialize a secure temporary workspace with clear session status indicators
**Validates: Requirements 10.1, 10.5**

### Property 27: Multi-Document Context Maintenance
*For any* session with multiple uploaded documents, the system should maintain contextual relationships between documents
**Validates: Requirements 10.2**

### Property 28: Automatic Session Timeout
*For any* session inactive for 30 minutes, the system should automatically clear all temporary data
**Validates: Requirements 10.3**

## Error Handling

### Error Categories and Responses

#### 1. Document Processing Errors
- **Invalid file format**: Clear message with supported format list
- **File too large**: Size limit notification with compression suggestions  
- **Corrupted file**: Request for file re-upload
- **OCR failure**: Image quality improvement suggestions
- **No medical content detected**: Guidance for appropriate document types

#### 2. AI Processing Errors
- **Gemini API unavailable**: Graceful degradation with retry mechanism
- **Rate limit exceeded**: Queue system with estimated wait time
- **Processing timeout**: Partial results with retry option
- **Confidence too low**: Request for clearer document or manual review

#### 3. Language Processing Errors
- **Unsupported language detected**: Fallback to English with notification
- **Translation service failure**: Display original text with error notice
- **TTS service unavailable**: Text-only mode with audio retry option

#### 4. Session and Security Errors
- **Session expired**: Clear notification with option to restart
- **Rate limiting**: Informative message about usage limits
- **Security validation failure**: Generic error without exposing details
- **Data cleanup failure**: Silent retry with audit logging

### Error Recovery Strategies

#### Graceful Degradation
- Audio unavailable → Text-only explanations
- AI processing failed → Basic OCR with manual review suggestion
- Translation failed → English fallback with notification
- Session expired → Automatic cleanup with restart option

#### Retry Mechanisms
- Exponential backoff for API failures
- User-initiated retry for processing errors
- Automatic retry for transient network issues
- Queue system for rate-limited requests

#### User Communication
- Simple, non-technical error messages
- Clear next steps for error resolution
- Progress indicators for retry attempts
- Alternative options when primary features fail

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Integration points between components
- Specific document format handling
- Error scenarios and edge cases
- UI component behavior

**Property Tests**: Verify universal properties across all inputs
- Document processing accuracy across various formats
- Language consistency across all supported languages
- Session management behavior
- Security and privacy compliance

### Property-Based Testing Configuration

**Testing Framework**: fast-check for JavaScript/TypeScript property-based testing
**Test Configuration**: Minimum 100 iterations per property test
**Test Tagging**: Each property test references its design document property

Example property test structure:
```typescript
// Feature: veda-ai, Property 1: Document Text Extraction Consistency
fc.assert(fc.property(
  fc.record({
    imageBuffer: fc.uint8Array(),
    mimeType: fc.constantFrom('image/jpeg', 'image/png', 'application/pdf')
  }),
  async (document) => {
    const result = await processDocument(document.imageBuffer, document.mimeType);
    expect(result.extractedText).toBeDefined();
    expect(result.status).toBe('completed');
  }
), { numRuns: 100 });
```

### Unit Testing Focus Areas

**Document Processing**:
- Specific blood report formats (CBC, lipid panel, etc.)
- Common prescription layouts
- Medicine strip recognition accuracy
- Image quality enhancement effectiveness

**Language Processing**:
- Medical term dictionary coverage
- Translation accuracy for common terms
- Audio synthesis quality
- Cultural context appropriateness

**User Interface**:
- Accessibility compliance (WCAG 2.1)
- Keyboard navigation completeness
- Error message clarity
- Mobile responsiveness

**Security and Privacy**:
- HTTPS enforcement
- Data encryption in transit
- Session cleanup verification
- Audit trail completeness

### Integration Testing

**End-to-End Workflows**:
- Complete document upload and explanation flow
- Multi-document session management
- Language switching during active sessions
- Error recovery and retry mechanisms

**API Integration**:
- Gemini Vision API integration
- Web Speech API functionality
- Rate limiting and quota management
- External service failure handling

### Performance Testing

**Load Testing**:
- Concurrent document processing
- Session management under load
- Memory usage during large file processing
- API response time monitoring

**Stress Testing**:
- Large file upload handling
- Extended session duration
- High-frequency API calls
- Resource cleanup under stress

### Security Testing

**Privacy Compliance**:
- Data retention policy enforcement
- Secure data transmission verification
- Session isolation testing
- Audit trail accuracy

**Vulnerability Assessment**:
- File upload security
- Input validation effectiveness
- Rate limiting bypass attempts
- Session hijacking prevention

## Correctness Properties

### Safety & Privacy Properties
1. **P1 (Data Cleanup):** `FORALL` sessions `s`, IF `s.state` becomes `expired` OR `closed`, THEN `ALL` associated medical images and extracted text MUST be permanently deleted from server memory within 0 seconds.
2. **P2 (No Diagnosis):** The AI output MUST NEVER contain first-person diagnostic statements (e.g., "You have diabetes"). It MUST always use observational language (e.g., "The report indicates a glucose level of...").
3. **P3 (Encryption):** `ALL` data in transit between Client, Server, and AI API MUST use TLS 1.2+ (HTTPS).

### Functional Correctness
4. **P4 (Language Consistency):** IF user selects Language `L` (e.g., Marathi), THEN `Voice_Simplifier` output AND `Audio_Player` speech MUST be in Language `L`.
5. **P5 (Confidence Gate):** IF `Veda_Vision` extraction confidence is < 70%, THEN the system MUST reject the analysis and prompt user to "Retake clearer photo" rather than guessing.

## Error Handling Strategy

### 1. Vision/OCR Failures
- **Scenario:** Image is blurry, too dark, or not a medical document.
- **System Action:** Return `400 Bad Request` with specific code `ERR_IMAGE_QUALITY`.
- **User Feedback:** "We could not read the text. Please turn on your light and take a steady photo." (Spoken in vernacular).

### 2. AI Hallucination Safeguards
- **Scenario:** AI generates text that doesn't match the image context.
- **Safeguard:** The prompt includes a strict instruction: *"If the image contains no text or is not medical, return JSON { 'error': 'NON_MEDICAL_CONTENT' }."*
- **User Feedback:** "This does not look like a medical report. Please try again."

### 3. Network Interruptions
- **Scenario:** User upload is interrupted due to poor rural internet.
- **System Action:** Client implements exponential backoff retry (3 attempts).
- **User Feedback:** "Network weak. Retrying..." (Yellow Spinner).

## Testing Strategy

### 1. Unit Testing (Jest/React Testing Library)
- **Component Tests:** Verify `Upload Component` accepts only images/PDFs.
- **Logic Tests:** Verify `Language Selector` correctly updates the app context.

### 2. Integration Testing (Postman/Supertest)
- **API Tests:** Mock the Gemini API to test backend logic without spending API credits.
- **Flow:** `POST /upload` -> `200 OK` -> `GET /explanation` -> `JSON Response`.

### 3. User Acceptance Testing (Manual)
- **The "Grandma Test":** Can a non-tech-savvy user complete the flow (Upload -> Listen) in under 3 clicks?