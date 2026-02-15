# Design Document: TeacherOS System

## Overview

TeacherOS is a full-stack web application built with a modern technology stack that prioritizes security, data isolation, and developer experience. The system follows a traditional three-tier architecture with a React frontend, Express.js backend, and PostgreSQL database. Key architectural decisions include:

- **Single Server Architecture**: One Express server handles both API requests and static file serving, simplifying deployment
- **Session-Based Authentication**: PostgreSQL-backed sessions provide persistent authentication across server restarts
- **Storage Abstraction**: The IStorage interface decouples business logic from data persistence
- **Multi-Tenancy**: Strict userId filtering ensures complete data isolation between teachers
- **Type Safety**: TypeScript throughout the stack with Zod for runtime validation
- **Modern React Patterns**: React 19 with TanStack Query for efficient data management

## Architecture

### System Components

```mermaid
graph TB
    Client[React Client Application]
    Router[Wouter Router]
    Query[TanStack Query]
    
    Server[Express API Server]
    Auth[Passport.js + OpenID Connect]
    Middleware[isAuthenticated Middleware]
    Validation[Zod Schema Validation]
    
    Storage[IStorage Interface]
    Drizzle[Drizzle ORM]
    DB[(PostgreSQL Database)]
    
    Client --> Router
    Client --> Query
    Query --> Server
    
    Server --> Auth
    Server --> Middleware
    Server --> Validation
    Server --> Storage
    
    Storage --> Drizzle
    Drizzle --> DB
    
    Auth --> DB
```

### Technology Stack

**Frontend:**
- React 19 with Vite for fast development and optimized builds
- Wouter for lightweight client-side routing
- TanStack Query for server state management and caching
- Radix UI for accessible component primitives
- Tailwind CSS v4 for utility-first styling

**Backend:**
- Express.js with TypeScript for type-safe API development
- Passport.js with OpenID Connect strategy for authentication
- Zod for request validation and type inference
- Express-session with connect-pg-simple for PostgreSQL session storage

**Database:**
- PostgreSQL for relational data storage
- Drizzle ORM for type-safe database queries and migrations

### Request Flow

1. **Authentication Flow:**
   - User initiates login → Redirected to OpenID Connect provider (Replit Auth)
   - Provider authenticates → Callback to Express with auth code
   - Express creates session → Session stored in PostgreSQL
   - Client receives session cookie → Subsequent requests include cookie

2. **API Request Flow:**
   - Client makes request → TanStack Query manages request
   - Request hits Express → isAuthenticated middleware validates session
   - Zod validates request body → Business logic executes
   - Storage layer queries database → Results filtered by userId
   - Response sent to client → TanStack Query caches result

3. **Static File Flow:**
   - Browser requests non-API route → Express serves React app
   - React app loads → Client-side routing takes over
   - Protected routes check auth → Redirect to login if needed

## Components and Interfaces

### IStorage Interface

The storage layer abstraction provides a clean separation between business logic and data persistence:

```typescript
interface IStorage {
  // Profile operations
  createProfile(userId: string, data: ProfileData): Promise<Profile>
  getProfile(userId: string): Promise<Profile | null>
  updateProfile(userId: string, data: Partial<ProfileData>): Promise<Profile>
  
  // Session operations
  createSession(userId: string, data: SessionData): Promise<TimetableSession>
  getSessions(userId: string): Promise<TimetableSession[]>
  getSession(userId: string, sessionId: string): Promise<TimetableSession | null>
  updateSession(userId: string, sessionId: string, data: Partial<SessionData>): Promise<TimetableSession>
  deleteSession(userId: string, sessionId: string): Promise<void>
  
  // Reflection operations
  createReflection(userId: string, data: ReflectionData): Promise<Reflection>
  getReflections(userId: string): Promise<Reflection[]>
  getReflectionsBySession(userId: string, sessionId: string): Promise<Reflection[]>
  getReflection(userId: string, reflectionId: string): Promise<Reflection | null>
  updateReflection(userId: string, reflectionId: string, data: Partial<ReflectionData>): Promise<Reflection>
  deleteReflection(userId: string, reflectionId: string): Promise<void>
}
```

**Key Design Decisions:**
- All methods require userId as first parameter, enforcing multi-tenancy at the interface level
- Methods return Promises for async operations
- Update methods accept partial data for flexible updates
- Get methods return null when resources don't exist (not throwing errors)

### Authentication Middleware

The `isAuthenticated` middleware protects all sensitive routes:

```typescript
function isAuthenticated(req: Request, res: Response, next: NextFunction) {
  if (req.isAuthenticated()) {
    return next()
  }
  res.status(401).json({ error: 'Unauthorized' })
}
```

Applied to all protected routes:
```typescript
app.get('/api/profile', isAuthenticated, profileController.get)
app.post('/api/sessions', isAuthenticated, sessionController.create)
app.get('/api/reflections', isAuthenticated, reflectionController.list)
```

### Validation Layer

Zod schemas define the shape and constraints of all data:

```typescript
// Profile schema
const profileSchema = z.object({
  name: z.string().min(1).max(255),
  email: z.string().email(),
  subject: z.string().optional(),
  // ... other fields
})

// Session schema
const sessionSchema = z.object({
  title: z.string().min(1).max(255),
  startTime: z.string().datetime(),
  endTime: z.string().datetime(),
  dayOfWeek: z.enum(['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']),
  // ... other fields
})

// Reflection schema
const reflectionSchema = z.object({
  sessionId: z.string().uuid(),
  content: z.string().min(1),
  createdAt: z.string().datetime(),
  // ... other fields
})
```

Validation middleware wraps route handlers:

```typescript
function validateBody(schema: z.ZodSchema) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body)
    if (!result.success) {
      return res.status(400).json({ 
        error: 'Validation failed', 
        details: result.error.issues 
      })
    }
    req.body = result.data
    next()
  }
}
```

### Frontend Data Management

TanStack Query manages all server state with automatic caching and refetching:

```typescript
// Profile query
const useProfile = () => {
  return useQuery({
    queryKey: ['profile'],
    queryFn: async () => {
      const response = await fetch('/api/profile')
      if (!response.ok) throw new Error('Failed to fetch profile')
      return response.json()
    }
  })
}

// Sessions query
const useSessions = () => {
  return useQuery({
    queryKey: ['sessions'],
    queryFn: async () => {
      const response = await fetch('/api/sessions')
      if (!response.ok) throw new Error('Failed to fetch sessions')
      return response.json()
    }
  })
}

// Create session mutation
const useCreateSession = () => {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: async (data: SessionData) => {
      const response = await fetch('/api/sessions', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data)
      })
      if (!response.ok) throw new Error('Failed to create session')
      return response.json()
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['sessions'] })
    }
  })
}
```

### Protected Routes

Frontend route protection using Wouter:

```typescript
const ProtectedRoute = ({ component: Component, ...rest }) => {
  const { data: user, isLoading } = useAuth()
  
  if (isLoading) return <LoadingSpinner />
  
  if (!user) {
    return <Redirect to="/login" />
  }
  
  return <Component {...rest} />
}

// Usage
<Route path="/profile" component={ProtectedRoute} component={ProfilePage} />
<Route path="/timetable" component={ProtectedRoute} component={TimetablePage} />
<Route path="/reflections" component={ProtectedRoute} component={ReflectionsPage} />
```

## Data Models

### Database Schema

**teacherProfiles Table:**
```sql
CREATE TABLE teacherProfiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  userId VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  subject VARCHAR(255),
  bio TEXT,
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
)
```

**timetableSessions Table:**
```sql
CREATE TABLE timetableSessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  userId VARCHAR(255) NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  startTime TIMESTAMP NOT NULL,
  endTime TIMESTAMP NOT NULL,
  dayOfWeek VARCHAR(20) NOT NULL,
  location VARCHAR(255),
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (userId) REFERENCES teacherProfiles(userId) ON DELETE CASCADE
)
```

**reflections Table:**
```sql
CREATE TABLE reflections (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  userId VARCHAR(255) NOT NULL,
  sessionId UUID NOT NULL,
  content TEXT NOT NULL,
  mood VARCHAR(50),
  tags TEXT[],
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (userId) REFERENCES teacherProfiles(userId) ON DELETE CASCADE,
  FOREIGN KEY (sessionId) REFERENCES timetableSessions(id) ON DELETE CASCADE
)
```

**Indexes for Performance:**
```sql
CREATE INDEX idx_sessions_userId ON timetableSessions(userId)
CREATE INDEX idx_sessions_dayOfWeek ON timetableSessions(dayOfWeek)
CREATE INDEX idx_reflections_userId ON reflections(userId)
CREATE INDEX idx_reflections_sessionId ON reflections(sessionId)
```

### TypeScript Types

Drizzle ORM generates TypeScript types from the schema:

```typescript
type Profile = {
  id: string
  userId: string
  name: string
  email: string
  subject?: string
  bio?: string
  createdAt: Date
  updatedAt: Date
}

type TimetableSession = {
  id: string
  userId: string
  title: string
  description?: string
  startTime: Date
  endTime: Date
  dayOfWeek: 'Monday' | 'Tuesday' | 'Wednesday' | 'Thursday' | 'Friday' | 'Saturday' | 'Sunday'
  location?: string
  createdAt: Date
  updatedAt: Date
}

type Reflection = {
  id: string
  userId: string
  sessionId: string
  content: string
  mood?: string
  tags?: string[]
  createdAt: Date
  updatedAt: Date
}
```

### Data Relationships

```mermaid
erDiagram
    teacherProfiles ||--o{ timetableSessions : creates
    teacherProfiles ||--o{ reflections : writes
    timetableSessions ||--o{ reflections : "has reflections"
    
    teacherProfiles {
        uuid id PK
        string userId UK
        string name
        string email
        string subject
        text bio
    }
    
    timetableSessions {
        uuid id PK
        string userId FK
        string title
        timestamp startTime
        timestamp endTime
        string dayOfWeek
        string location
    }
    
    reflections {
        uuid id PK
        string userId FK
        uuid sessionId FK
        text content
        string mood
        array tags
    }
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Authentication and Session Properties

**Property 1: Session persistence after successful authentication**
*For any* successful authentication, a session record should exist in the PostgreSQL database and be retrievable for subsequent requests.
**Validates: Requirements 1.3**

**Property 2: Protected resource access requires valid session**
*For any* protected API endpoint, requests without a valid session should be rejected with a 401 status code.
**Validates: Requirements 1.4, 7.1, 7.2**

**Property 3: Authentication failure prevents access**
*For any* invalid authentication attempt, the system should return an error and prevent access to protected resources.
**Validates: Requirements 1.6**

**Property 4: Session cleanup on logout**
*For any* authenticated session, after logout the session should no longer exist in the database or be valid for subsequent requests.
**Validates: Requirements 1.5**

**Property 5: Expired sessions are automatically cleaned**
*For any* session that exceeds the expiration time, the system should automatically remove it from the database.
**Validates: Requirements 11.5**

### Profile Management Properties

**Property 6: Profile CRUD round-trip consistency**
*For any* valid profile data, creating a profile then retrieving it should return equivalent data with the correct userId.
**Validates: Requirements 2.1, 2.3**

**Property 7: Profile data validation**
*For any* profile data submitted to the API, invalid data should be rejected with a 400 status and validation error details, while valid data should be accepted.
**Validates: Requirements 2.2, 2.6, 5.1, 5.2**

**Property 8: Profile isolation by userId**
*For any* two different authenticated users, each user should only be able to retrieve, update, or delete their own profile, not the other user's profile.
**Validates: Requirements 2.4, 2.5, 6.1, 6.7**

### Session Management Properties

**Property 9: Session CRUD round-trip consistency**
*For any* valid session data, creating a session then retrieving it should return equivalent data with the correct userId, and updates should persist correctly.
**Validates: Requirements 3.1, 3.3, 3.4**

**Property 10: Session deletion removes data**
*For any* session created by a user, deleting that session should result in it no longer being retrievable.
**Validates: Requirements 3.5**

**Property 11: Session data validation**
*For any* session data submitted to the API, invalid data should be rejected with a 400 status and validation error details, while valid data should be accepted.
**Validates: Requirements 3.2, 3.8, 5.1, 5.2**

**Property 12: Session isolation by userId**
*For any* two different authenticated users, each user should only be able to retrieve, update, or delete their own sessions, not the other user's sessions.
**Validates: Requirements 3.6, 3.7, 6.1, 6.7**

### Reflection Management Properties

**Property 13: Reflection CRUD round-trip consistency**
*For any* valid reflection data linked to a valid session, creating a reflection then retrieving it should return equivalent data with the correct userId and sessionId, and updates should persist correctly.
**Validates: Requirements 4.1, 4.2, 4.4, 4.6**

**Property 14: Reflection deletion removes data**
*For any* reflection created by a user, deleting that reflection should result in it no longer being retrievable.
**Validates: Requirements 4.7**

**Property 15: Reflection filtering by session**
*For any* session with multiple reflections, retrieving reflections by sessionId should return only reflections linked to that specific session.
**Validates: Requirements 4.5**

**Property 16: Reflection data validation**
*For any* reflection data submitted to the API, invalid data should be rejected with a 400 status and validation error details, while valid data should be accepted.
**Validates: Requirements 4.3, 4.10, 5.1, 5.2**

**Property 17: Reflection isolation by userId**
*For any* two different authenticated users, each user should only be able to retrieve, update, or delete their own reflections, not the other user's reflections.
**Validates: Requirements 4.8, 4.9, 6.1, 6.7**

### Data Integrity Properties

**Property 18: Invalid data never persists**
*For any* invalid data submitted to any API endpoint, the data should be rejected before database persistence, ensuring the database contains only valid data.
**Validates: Requirements 5.6**

**Property 19: userId uniqueness in profiles**
*For any* two profile records in the database, they should have different userId values, enforcing the unique constraint.
**Validates: Requirements 14.3**

**Property 20: Foreign key referential integrity for sessions**
*For any* timetable session, the userId should reference a valid teacherProfile, and deleting a profile should cascade delete all associated sessions.
**Validates: Requirements 14.4**

**Property 21: Foreign key referential integrity for reflections**
*For any* reflection, both the userId and sessionId should reference valid records, and deleting a profile or session should cascade delete all associated reflections.
**Validates: Requirements 14.5**

### Frontend Data Management Properties

**Property 22: Query caching reduces redundant requests**
*For any* data fetched via TanStack Query, repeated requests for the same data within the cache window should not trigger additional network requests.
**Validates: Requirements 9.2**

**Property 23: Cache invalidation after mutations**
*For any* data mutation (create, update, delete), subsequent queries for the affected data should fetch fresh data from the server, not stale cached data.
**Validates: Requirements 9.3**

**Property 24: Automatic refetch on stale data**
*For any* cached data that becomes stale according to the configured staleness time, the system should automatically refetch the data when it's accessed.
**Validates: Requirements 9.6**

### Error Handling Properties

**Property 25: Appropriate HTTP status codes for errors**
*For any* error condition, the system should return the semantically correct HTTP status code: 400 for validation errors, 401 for authentication errors, 403 for authorization errors, 404 for not found, and 500 for server errors.
**Validates: Requirements 13.1, 13.5**

## Error Handling

### Error Categories

**Validation Errors (400 Bad Request):**
- Invalid schema data (missing required fields, wrong types, constraint violations)
- Malformed request bodies
- Invalid date formats or ranges

Response format:
```json
{
  "error": "Validation failed",
  "details": [
    {
      "path": ["fieldName"],
      "message": "Expected string, received number"
    }
  ]
}
```

**Authentication Errors (401 Unauthorized):**
- Missing or invalid session
- Expired session
- Missing authentication credentials

Response format:
```json
{
  "error": "Unauthorized",
  "message": "Authentication required"
}
```

**Authorization Errors (403 Forbidden):**
- Attempting to access another user's resources
- Insufficient permissions

Response format:
```json
{
  "error": "Forbidden",
  "message": "You do not have permission to access this resource"
}
```

**Not Found Errors (404 Not Found):**
- Requested resource doesn't exist
- Invalid resource ID

Response format:
```json
{
  "error": "Not Found",
  "message": "Resource not found"
}
```

**Server Errors (500 Internal Server Error):**
- Database connection failures
- Unexpected exceptions
- Third-party service failures

Response format:
```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred"
}
```

### Error Handling Strategy

1. **Validation Layer**: Zod schemas catch invalid data before it reaches business logic
2. **Authentication Layer**: Passport.js and isAuthenticated middleware catch auth issues
3. **Authorization Layer**: userId filtering in storage layer prevents cross-tenant access
4. **Database Layer**: Drizzle ORM handles connection errors and constraint violations
5. **Global Error Handler**: Express error middleware catches unhandled exceptions

### Logging

All errors should be logged with appropriate context:
- Request ID for tracing
- User ID (if authenticated)
- Error stack trace
- Request details (method, path, body)

Production logs should sanitize sensitive information (passwords, tokens, PII).

## Testing Strategy

### Dual Testing Approach

The TeacherOS system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples demonstrating correct behavior
- Edge cases (empty strings, boundary values, special characters)
- Error conditions (invalid auth, missing data, constraint violations)
- Integration points (authentication flow, database connections)

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- CRUD round-trip consistency
- Data isolation and multi-tenancy guarantees
- Validation across random valid and invalid inputs
- Cache behavior and invalidation

### Property-Based Testing Configuration

**Library Selection:**
- TypeScript/JavaScript: fast-check
- Minimum 100 iterations per property test
- Each test tagged with: `Feature: teacher-os-system, Property {number}: {property_text}`

**Example Property Test Structure:**
```typescript
import fc from 'fast-check'

describe('Feature: teacher-os-system, Property 6: Profile CRUD round-trip consistency', () => {
  it('should maintain data consistency through create and retrieve operations', async () => {
    await fc.assert(
      fc.asyncProperty(
        profileDataArbitrary(),
        async (profileData) => {
          const userId = generateTestUserId()
          const created = await storage.createProfile(userId, profileData)
          const retrieved = await storage.getProfile(userId)
          
          expect(retrieved).toBeDefined()
          expect(retrieved.userId).toBe(userId)
          expect(retrieved.name).toBe(profileData.name)
          expect(retrieved.email).toBe(profileData.email)
        }
      ),
      { numRuns: 100 }
    )
  })
})
```

### Test Organization

**Backend Tests:**
```
tests/
  unit/
    auth/
      - authentication.test.ts
      - session-management.test.ts
    storage/
      - profile-storage.test.ts
      - session-storage.test.ts
      - reflection-storage.test.ts
    validation/
      - schema-validation.test.ts
  property/
    - profile-properties.test.ts
    - session-properties.test.ts
    - reflection-properties.test.ts
    - multi-tenancy-properties.test.ts
    - validation-properties.test.ts
  integration/
    - api-endpoints.test.ts
    - auth-flow.test.ts
```

**Frontend Tests:**
```
tests/
  unit/
    components/
      - ProfileForm.test.tsx
      - TimetableView.test.tsx
      - ReflectionEditor.test.tsx
    hooks/
      - useProfile.test.ts
      - useSessions.test.ts
      - useReflections.test.ts
  property/
    - cache-properties.test.ts
  integration/
    - protected-routes.test.tsx
    - data-flow.test.tsx
```

### Key Testing Priorities

1. **Multi-tenancy isolation** - Critical security requirement
2. **CRUD round-trip consistency** - Data integrity guarantee
3. **Validation enforcement** - Prevents invalid data
4. **Authentication and authorization** - Security foundation
5. **Cache behavior** - Performance and data freshness
6. **Error handling** - User experience and debugging

### Test Data Generation

Use fast-check arbitraries for generating test data:

```typescript
// Profile data arbitrary
const profileDataArbitrary = () => fc.record({
  name: fc.string({ minLength: 1, maxLength: 255 }),
  email: fc.emailAddress(),
  subject: fc.option(fc.string({ maxLength: 255 })),
  bio: fc.option(fc.string({ maxLength: 5000 }))
})

// Session data arbitrary
const sessionDataArbitrary = () => fc.record({
  title: fc.string({ minLength: 1, maxLength: 255 }),
  description: fc.option(fc.string({ maxLength: 1000 })),
  startTime: fc.date(),
  endTime: fc.date(),
  dayOfWeek: fc.constantFrom('Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'),
  location: fc.option(fc.string({ maxLength: 255 }))
})

// Reflection data arbitrary
const reflectionDataArbitrary = (sessionId: string) => fc.record({
  sessionId: fc.constant(sessionId),
  content: fc.string({ minLength: 1, maxLength: 10000 }),
  mood: fc.option(fc.string({ maxLength: 50 })),
  tags: fc.option(fc.array(fc.string({ maxLength: 50 })))
})
```

### Mocking Strategy

**External Services:**
- Mock OpenID Connect provider for authentication tests
- Use in-memory database or test database for storage tests
- Mock TanStack Query for isolated component tests

**Test Isolation:**
- Each test should create and clean up its own data
- Use transactions that rollback after each test
- Generate unique userIds for each test to prevent conflicts

### Continuous Integration

All tests should run on:
- Every pull request
- Every commit to main branch
- Nightly for extended property test runs (1000+ iterations)

Property tests should be configured to save failing examples for regression testing.
