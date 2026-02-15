# Design Document: BodhAI Learning Platform

## Overview

BodhAI is an AI-powered learning platform that provides personalized, project-based technology education through intelligent mentoring. The platform uses a microservices architecture to deliver scalable, modular AI capabilities including personalized learning path generation, real-time code analysis, and adaptive project guidance.

The system replaces fragmented learning approaches by providing a unified experience where users learn through doing real projects with continuous AI guidance and feedback.

## Architecture

### High-Level Architecture

The platform follows a microservices architecture pattern optimized for AI workloads, with clear separation between user-facing services, AI processing services, and data management layers.

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
    end
    
    subgraph "API Gateway"
        GATEWAY[API Gateway]
    end
    
    subgraph "Core Services"
        AUTH[Authentication Service]
        USER[User Management Service]
        DASHBOARD[Dashboard Service]
        PROGRESS[Progress Tracking Service]
    end
    
    subgraph "AI Services"
        MENTOR[AI Mentor Service]
        CODE_ANALYZER[Code Analysis Service]
        LEARNING_ENGINE[Learning Path Engine]
        PROJECT_GUIDE[Project Guidance Service]
    end
    
    subgraph "Data Layer"
        USER_DB[(User Database)]
        PROGRESS_DB[(Progress Database)]
        CONTENT_DB[(Content Database)]
        VECTOR_DB[(Vector Database)]
    end
    
    subgraph "External Services"
        LLM_API[LLM API Provider]
        CODE_EXEC[Code Execution Environment]
    end
    
    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GATEWAY --> AUTH
    GATEWAY --> USER
    GATEWAY --> DASHBOARD
    GATEWAY --> PROGRESS
    
    DASHBOARD --> LEARNING_ENGINE
    DASHBOARD --> MENTOR
    
    MENTOR --> LLM_API
    CODE_ANALYZER --> LLM_API
    CODE_ANALYZER --> CODE_EXEC
    LEARNING_ENGINE --> LLM_API
    PROJECT_GUIDE --> LLM_API
    
    AUTH --> USER_DB
    USER --> USER_DB
    PROGRESS --> PROGRESS_DB
    LEARNING_ENGINE --> CONTENT_DB
    MENTOR --> VECTOR_DB
```

### Service Architecture Patterns

**AI Service Pattern**: Each AI capability (mentoring, code analysis, learning path generation) is implemented as an independent microservice with dedicated resources and scaling policies. This follows the [Pipeline Pattern for AI microservices](https://dzone.com/articles/microservice-design-patterns-for-ai), enabling sequential processing and modular reusability.

**Event-Driven Communication**: Services communicate through an event bus for loose coupling, particularly important for progress tracking and learning path updates.

**API Gateway Pattern**: Centralized entry point handles authentication, rate limiting, and request routing to appropriate services.

## Components and Interfaces

### Core Services

#### Authentication Service
- **Purpose**: Manages user authentication, authorization, and session management
- **Key Interfaces**:
  - `POST /auth/register` - User registration
  - `POST /auth/login` - User authentication
  - `GET /auth/verify` - Token verification
  - `POST /auth/refresh` - Token refresh

#### User Management Service
- **Purpose**: Handles user profiles, preferences, and onboarding data
- **Key Interfaces**:
  - `GET /users/{id}/profile` - Retrieve user profile
  - `PUT /users/{id}/preferences` - Update learning preferences
  - `POST /users/{id}/onboarding` - Complete onboarding process

#### Dashboard Service
- **Purpose**: Aggregates data from multiple services to create personalized dashboards
- **Key Interfaces**:
  - `GET /dashboard/{userId}` - Get personalized dashboard
  - `GET /dashboard/{userId}/daily-plan` - Get daily learning plan
  - `POST /dashboard/{userId}/activity` - Log learning activity

#### Progress Tracking Service
- **Purpose**: Monitors and analyzes user learning progress across all activities
- **Key Interfaces**:
  - `POST /progress/{userId}/complete` - Mark activity as complete
  - `GET /progress/{userId}/summary` - Get progress summary
  - `GET /progress/{userId}/analytics` - Get detailed analytics

### AI Services

#### AI Mentor Service
- **Purpose**: Provides conversational AI assistance and explanations
- **Key Interfaces**:
  - `POST /mentor/chat` - Send message to AI mentor
  - `GET /mentor/history/{userId}` - Get conversation history
  - `POST /mentor/explain` - Request topic explanation
- **AI Integration**: Uses RAG (Retrieval-Augmented Generation) pattern with vector database for contextual responses

#### Code Analysis Service
- **Purpose**: Analyzes user code, identifies issues, and provides explanations
- **Key Interfaces**:
  - `POST /code/analyze` - Analyze code snippet
  - `POST /code/explain` - Explain code functionality
  - `POST /code/improve` - Suggest code improvements
- **Processing Pipeline**: Code parsing → Static analysis → LLM analysis → Response formatting

#### Learning Path Engine
- **Purpose**: Generates personalized learning paths based on user preferences and progress
- **Key Interfaces**:
  - `POST /learning/generate-path` - Generate learning path
  - `GET /learning/path/{userId}` - Get current learning path
  - `PUT /learning/path/{userId}/adapt` - Adapt path based on progress
- **Algorithm**: Combines collaborative filtering with content-based recommendations

#### Project Guidance Service
- **Purpose**: Provides step-by-step project guidance and validation
- **Key Interfaces**:
  - `GET /projects/{id}/steps` - Get project steps
  - `POST /projects/validate-step` - Validate completed step
  - `POST /projects/hint` - Get step hint or guidance

## Data Models

### User Domain

```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  profile: UserProfile;
  preferences: LearningPreferences;
  createdAt: Date;
  updatedAt: Date;
}

interface UserProfile {
  firstName: string;
  lastName: string;
  skillLevel: 'beginner' | 'intermediate' | 'advanced';
  technologyDomains: string[];
  dailyTimeAvailability: number; // minutes
}

interface LearningPreferences {
  preferredExplanationStyle: 'simple' | 'detailed' | 'technical';
  projectComplexity: 'basic' | 'intermediate' | 'advanced';
  learningPace: 'slow' | 'moderate' | 'fast';
}
```

### Learning Domain

```typescript
interface LearningPath {
  id: string;
  userId: string;
  technologyDomain: string;
  skillLevel: string;
  topics: Topic[];
  projects: Project[];
  estimatedDuration: number; // days
  createdAt: Date;
  updatedAt: Date;
}

interface Topic {
  id: string;
  title: string;
  description: string;
  content: string;
  difficulty: number;
  prerequisites: string[];
  estimatedTime: number; // minutes
}

interface Project {
  id: string;
  title: string;
  description: string;
  steps: ProjectStep[];
  difficulty: string;
  technologies: string[];
  estimatedTime: number; // hours
}

interface ProjectStep {
  id: string;
  title: string;
  description: string;
  instructions: string;
  validationCriteria: string[];
  hints: string[];
  order: number;
}
```

### Progress Domain

```typescript
interface UserProgress {
  id: string;
  userId: string;
  learningPathId: string;
  completedTopics: TopicProgress[];
  completedProjects: ProjectProgress[];
  currentStreak: number;
  totalTimeSpent: number; // minutes
  lastActivityAt: Date;
}

interface TopicProgress {
  topicId: string;
  status: 'not_started' | 'in_progress' | 'completed';
  timeSpent: number; // minutes
  completedAt?: Date;
  comprehensionScore: number; // 0-100
}

interface ProjectProgress {
  projectId: string;
  status: 'not_started' | 'in_progress' | 'completed';
  completedSteps: string[];
  currentStep: string;
  timeSpent: number; // minutes
  codeSubmissions: CodeSubmission[];
}

interface CodeSubmission {
  id: string;
  stepId: string;
  code: string;
  language: string;
  analysisResult: CodeAnalysisResult;
  submittedAt: Date;
}

interface CodeAnalysisResult {
  isCorrect: boolean;
  issues: CodeIssue[];
  suggestions: string[];
  explanation: string;
  score: number; // 0-100
}

interface CodeIssue {
  type: 'syntax' | 'logic' | 'style' | 'performance';
  line: number;
  message: string;
  severity: 'error' | 'warning' | 'info';
}
```

### Chat Domain

```typescript
interface ChatSession {
  id: string;
  userId: string;
  messages: ChatMessage[];
  context: ChatContext;
  createdAt: Date;
  updatedAt: Date;
}

interface ChatMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  metadata?: {
    codeSnippet?: string;
    topicReference?: string;
    projectReference?: string;
  };
}

interface ChatContext {
  currentTopic?: string;
  currentProject?: string;
  currentStep?: string;
  userSkillLevel: string;
  recentActivities: string[];
}
```
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, several properties can be consolidated to eliminate redundancy:

- Properties related to AI response adaptation (3.4, 4.4, 7.5) can be combined into a single comprehensive property about skill-level adaptation
- Properties about data persistence (1.3, 6.1, 8.1) share common persistence validation patterns
- Properties about UI component presence (2.2, 2.5, 3.5) can be consolidated into interface consistency properties
- Properties about contextual AI responses (7.1, 7.3, 7.4) overlap in their validation of context-aware behavior

### Core Properties

**Property 1: Onboarding Flow Completion**
*For any* valid user onboarding data (technology domain, skill level, time availability), completing the onboarding process should generate a personalized dashboard with appropriate learning plan
**Validates: Requirements 1.2, 1.3, 1.4**

**Property 2: Incomplete Onboarding Redirection**
*For any* user session without completed onboarding data, accessing the platform should redirect to the onboarding flow
**Validates: Requirements 1.5**

**Property 3: Dashboard Personalization**
*For any* user with valid preferences, the dashboard should display learning plans that match their skill level and available time constraints
**Validates: Requirements 2.1, 2.3**

**Property 4: Progress Tracking Consistency**
*For any* learning activity completion, the progress tracker should update all related dashboard elements and maintain accurate completion timestamps
**Validates: Requirements 2.4, 6.1**

**Property 5: AI Response Skill Adaptation**
*For any* user interaction with AI components (mentor, code analyzer), responses should adapt language complexity and terminology to match the user's indicated skill level
**Validates: Requirements 3.4, 4.4, 7.5**

**Property 6: Content Generation Relevance**
*For any* user request for explanations, practice tasks, or project suggestions, the AI should generate content that is relevant to the user's current learning context and topic
**Validates: Requirements 3.2, 3.3, 5.1**

**Property 7: Code Analysis Completeness**
*For any* submitted code snippet, the code analyzer should provide explanations for all code sections and identify any existing bugs or logical errors
**Validates: Requirements 4.1, 4.2, 4.3**

**Property 8: Project Step Validation**
*For any* completed project step, the AI mentor should review the work, provide feedback, and only allow progression when the step meets correctness criteria
**Validates: Requirements 5.2, 5.3, 5.4**

**Property 9: Progress Analytics Generation**
*For any* user with learning history, the system should generate weekly summaries, identify knowledge gaps, and provide next-week recommendations
**Validates: Requirements 6.2, 6.3, 6.4**

**Property 10: Conversation Context Continuity**
*For any* chat session with the AI mentor, responses should maintain conversation history and reference the user's current learning context appropriately
**Validates: Requirements 7.2, 7.3**

**Property 11: Authentication Data Security**
*For any* user account creation or data storage operation, sensitive information should be encrypted and authentication credentials should be securely stored
**Validates: Requirements 8.1, 8.3**

**Property 12: Cross-Device Synchronization**
*For any* user accessing the platform from multiple devices, their learning state, progress, and preferences should remain synchronized across all sessions
**Validates: Requirements 8.2, 8.4**

**Property 13: Session Management Security**
*For any* user session, the platform should implement secure session management with appropriate timeouts and handle session expiration gracefully
**Validates: Requirements 8.5**

## Error Handling

### Error Categories and Strategies

**AI Service Failures**:
- **Timeout Handling**: Implement circuit breaker pattern for LLM API calls with fallback to cached responses
- **Rate Limiting**: Graceful degradation when API limits are reached, with user notification and retry mechanisms
- **Content Generation Failures**: Fallback to pre-generated content templates when AI generation fails

**Data Consistency Errors**:
- **Progress Sync Failures**: Implement eventual consistency with conflict resolution for progress data
- **User State Corruption**: Automatic state recovery from last known good checkpoint
- **Database Connection Issues**: Connection pooling with automatic retry and failover

**User Input Validation**:
- **Code Submission Errors**: Syntax validation before AI analysis, with clear error messages
- **Invalid Learning Preferences**: Default value assignment with user notification for correction
- **Malformed Chat Messages**: Input sanitization with graceful error responses

**Authentication and Security**:
- **Session Expiration**: Automatic token refresh with seamless user experience
- **Invalid Credentials**: Secure error messages that don't reveal account existence
- **Cross-Device Conflicts**: Last-write-wins with user notification of conflicts

### Error Recovery Patterns

**Graceful Degradation**: When AI services are unavailable, provide basic functionality with static content and manual navigation options.

**Retry with Backoff**: Implement exponential backoff for transient failures, particularly for external API calls.

**User Notification**: Clear, actionable error messages that guide users toward resolution without exposing technical details.

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit testing for specific scenarios with property-based testing for comprehensive validation across all possible inputs.

**Unit Testing Focus**:
- Specific user onboarding flows and edge cases
- Authentication and authorization scenarios
- Error handling and recovery mechanisms
- Integration points between services
- Database operations and data consistency

**Property-Based Testing Focus**:
- Universal properties that must hold for all valid inputs
- AI response quality and consistency across different user profiles
- Data synchronization across multiple devices and sessions
- Progress tracking accuracy across various learning patterns
- Security properties for authentication and data protection

### Property-Based Testing Configuration

**Testing Framework**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing implementation.

**Test Configuration**:
- Minimum 100 iterations per property test to ensure comprehensive coverage
- Each property test must reference its corresponding design document property
- Tag format: **Feature: bodhai-learning-platform, Property {number}: {property_text}**

**Test Data Generation**:
- Generate realistic user profiles with varying skill levels and preferences
- Create diverse code snippets across multiple programming languages
- Generate learning paths with different complexity levels and topic combinations
- Simulate various progress patterns and completion scenarios

**Property Test Examples**:

```typescript
// Example property test structure
test('Property 1: Onboarding Flow Completion', async () => {
  // Feature: bodhai-learning-platform, Property 1: Onboarding Flow Completion
  await fc.assert(fc.asyncProperty(
    userOnboardingDataGenerator(),
    async (onboardingData) => {
      const dashboard = await completeOnboarding(onboardingData);
      expect(dashboard).toBeDefined();
      expect(dashboard.learningPlan).toMatchUserPreferences(onboardingData);
    }
  ), { numRuns: 100 });
});
```

**Integration Testing**:
- End-to-end user journeys from onboarding to project completion
- Cross-service communication and data flow validation
- Performance testing under various load conditions
- Security testing for authentication and data protection

**AI Quality Testing**:
- Response relevance and accuracy validation
- Consistency testing across similar queries
- Bias detection in learning recommendations
- Content appropriateness for different skill levels

### Continuous Testing

**Automated Testing Pipeline**:
- Unit tests run on every code commit
- Property tests run on pull requests and nightly builds
- Integration tests run on staging environment deployments
- Performance tests run weekly with trend analysis

**Monitoring and Alerting**:
- Real-time monitoring of AI service response quality
- User experience metrics tracking (completion rates, satisfaction scores)
- System performance monitoring with automated alerting
- Security monitoring for authentication and data access patterns