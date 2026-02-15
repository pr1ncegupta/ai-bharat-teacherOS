# Requirements Document: TeacherOS System

## Introduction

TeacherOS is a full-stack web application designed to help teachers manage their classroom activities efficiently. The system provides comprehensive tools for profile management, timetable scheduling, and reflection journaling, all secured through modern authentication mechanisms. Built with a focus on data isolation and multi-tenancy, TeacherOS ensures each teacher's data remains private and secure.

## Glossary

- **System**: The TeacherOS web application
- **Teacher**: A registered user of the system who manages classroom activities
- **Profile**: A teacher's personal and professional information stored in the system
- **Session**: A scheduled class or teaching period in the timetable
- **Reflection**: A journal entry written by a teacher about a specific session
- **Authentication_Service**: The OpenID Connect authentication provider (Replit Auth)
- **Storage_Layer**: The data persistence interface abstracting database operations
- **API_Server**: The Express.js backend server handling HTTP requests
- **Client_Application**: The React-based frontend application

## Requirements

### Requirement 1: Teacher Authentication

**User Story:** As a teacher, I want to securely log in to the system, so that I can access my personal classroom management tools.

#### Acceptance Criteria

1. WHEN a teacher accesses the system without authentication, THE System SHALL redirect them to the login page
2. WHEN a teacher initiates login, THE System SHALL authenticate via the Authentication_Service using OpenID Connect
3. WHEN authentication succeeds, THE System SHALL create a session stored in PostgreSQL
4. WHEN a teacher accesses protected resources, THE System SHALL validate their session before granting access
5. WHEN a teacher logs out, THE System SHALL destroy their session and clear authentication state
6. IF authentication fails, THEN THE System SHALL display an error message and prevent access to protected resources

### Requirement 2: Teacher Profile Management

**User Story:** As a teacher, I want to create and manage my profile, so that I can maintain my professional information in the system.

#### Acceptance Criteria

1. WHEN a teacher creates a profile, THE System SHALL store their userId as a unique identifier
2. WHEN a teacher submits profile data, THE System SHALL validate the data against the defined schema
3. THE System SHALL allow teachers to update their existing profile information
4. WHEN retrieving profile data, THE System SHALL filter results by the authenticated teacher's userId
5. THE System SHALL prevent teachers from accessing or modifying other teachers' profiles
6. IF profile data validation fails, THEN THE System SHALL return descriptive error messages

### Requirement 3: Timetable Session Management

**User Story:** As a teacher, I want to schedule and manage class sessions, so that I can organize my teaching schedule effectively.

#### Acceptance Criteria

1. WHEN a teacher creates a session, THE System SHALL associate it with their userId
2. WHEN a teacher submits session data, THE System SHALL validate the data against the session schema
3. THE System SHALL allow teachers to retrieve all their scheduled sessions
4. THE System SHALL allow teachers to update existing session details
5. THE System SHALL allow teachers to delete sessions from their timetable
6. WHEN retrieving sessions, THE System SHALL filter results by the authenticated teacher's userId
7. THE System SHALL prevent teachers from accessing or modifying other teachers' sessions
8. IF session data validation fails, THEN THE System SHALL return descriptive error messages

### Requirement 4: Reflection Journaling

**User Story:** As a teacher, I want to write and manage reflection entries linked to my sessions, so that I can document my teaching experiences and insights.

#### Acceptance Criteria

1. WHEN a teacher creates a reflection, THE System SHALL link it to a specific session
2. WHEN a teacher creates a reflection, THE System SHALL associate it with their userId
3. WHEN a teacher submits reflection data, THE System SHALL validate the data against the reflection schema
4. THE System SHALL allow teachers to retrieve all their reflections
5. THE System SHALL allow teachers to retrieve reflections for a specific session
6. THE System SHALL allow teachers to update existing reflection content
7. THE System SHALL allow teachers to delete reflections
8. WHEN retrieving reflections, THE System SHALL filter results by the authenticated teacher's userId
9. THE System SHALL prevent teachers from accessing or modifying other teachers' reflections
10. IF reflection data validation fails, THEN THE System SHALL return descriptive error messages

### Requirement 5: Data Validation and Schema Enforcement

**User Story:** As a system administrator, I want all data to be validated against defined schemas, so that data integrity is maintained throughout the system.

#### Acceptance Criteria

1. WHEN the API_Server receives a request, THE System SHALL validate request data using Zod schemas
2. IF validation fails, THEN THE System SHALL return a 400 status code with validation error details
3. THE System SHALL enforce schema validation for profile data
4. THE System SHALL enforce schema validation for session data
5. THE System SHALL enforce schema validation for reflection data
6. THE System SHALL prevent invalid data from being persisted to the database

### Requirement 6: Multi-Tenancy and Data Isolation

**User Story:** As a teacher, I want my data to be completely isolated from other teachers, so that my classroom information remains private.

#### Acceptance Criteria

1. WHEN the System performs any data operation, THE System SHALL filter by the authenticated teacher's userId
2. THE System SHALL prevent cross-tenant data access through API endpoints
3. THE System SHALL ensure all database queries include userId filtering
4. THE System SHALL prevent teachers from viewing other teachers' profiles
5. THE System SHALL prevent teachers from viewing other teachers' sessions
6. THE System SHALL prevent teachers from viewing other teachers' reflections
7. IF a teacher attempts to access another teacher's data, THEN THE System SHALL return a 403 Forbidden or 404 Not Found response

### Requirement 7: API Route Protection

**User Story:** As a system administrator, I want all sensitive API routes to be protected, so that unauthorized access is prevented.

#### Acceptance Criteria

1. WHEN a request is made to a protected API route, THE System SHALL verify authentication using the isAuthenticated middleware
2. IF a request is unauthenticated, THEN THE System SHALL return a 401 Unauthorized response
3. THE System SHALL protect all profile management endpoints
4. THE System SHALL protect all session management endpoints
5. THE System SHALL protect all reflection management endpoints
6. THE System SHALL allow unauthenticated access only to login and public routes

### Requirement 8: Frontend Route Protection

**User Story:** As a teacher, I want the application to automatically redirect me to login when I'm not authenticated, so that I have a seamless user experience.

#### Acceptance Criteria

1. WHEN a teacher accesses a protected route without authentication, THE Client_Application SHALL redirect to the login page
2. WHEN a teacher successfully authenticates, THE Client_Application SHALL redirect to the originally requested page
3. THE Client_Application SHALL protect all profile management pages
4. THE Client_Application SHALL protect all timetable management pages
5. THE Client_Application SHALL protect all reflection management pages

### Requirement 9: Data Fetching and State Management

**User Story:** As a teacher, I want the application to efficiently fetch and cache my data, so that I have a responsive user experience.

#### Acceptance Criteria

1. WHEN the Client_Application fetches data, THE System SHALL use TanStack Query for data management
2. THE Client_Application SHALL cache fetched data to minimize redundant requests
3. WHEN data is mutated, THE Client_Application SHALL invalidate relevant cache entries
4. THE Client_Application SHALL handle loading states during data fetching
5. THE Client_Application SHALL handle error states when data fetching fails
6. THE Client_Application SHALL automatically refetch data when it becomes stale

### Requirement 10: Storage Layer Abstraction

**User Story:** As a system architect, I want the storage layer to be abstracted through an interface, so that the system is maintainable and testable.

#### Acceptance Criteria

1. THE System SHALL define an IStorage interface for all data operations
2. THE System SHALL implement the IStorage interface using Drizzle ORM
3. WHEN the API_Server performs data operations, THE System SHALL use the Storage_Layer interface
4. THE Storage_Layer SHALL handle all database connections and queries
5. THE Storage_Layer SHALL support profile CRUD operations
6. THE Storage_Layer SHALL support session CRUD operations
7. THE Storage_Layer SHALL support reflection CRUD operations
8. THE Storage_Layer SHALL enforce userId filtering for all queries

### Requirement 11: Session-Based Authentication Storage

**User Story:** As a system administrator, I want authentication sessions to be stored in PostgreSQL, so that sessions persist across server restarts.

#### Acceptance Criteria

1. WHEN a teacher authenticates, THE System SHALL store the session in PostgreSQL
2. THE System SHALL use the connect-pg-simple library for session storage
3. WHEN a teacher makes authenticated requests, THE System SHALL retrieve session data from PostgreSQL
4. WHEN a teacher logs out, THE System SHALL remove the session from PostgreSQL
5. THE System SHALL automatically clean up expired sessions

### Requirement 12: Static File Serving

**User Story:** As a system architect, I want the API_Server to serve both API endpoints and static frontend files, so that deployment is simplified.

#### Acceptance Criteria

1. THE API_Server SHALL serve API endpoints under the /api path prefix
2. THE API_Server SHALL serve static frontend files for all non-API routes
3. WHEN a request is made to a non-API route, THE System SHALL serve the React application
4. THE System SHALL support client-side routing by serving index.html for frontend routes
5. THE System SHALL serve static assets (JavaScript, CSS, images) efficiently

### Requirement 13: Error Handling and Response Formatting

**User Story:** As a teacher, I want to receive clear error messages when something goes wrong, so that I understand what happened and how to fix it.

#### Acceptance Criteria

1. WHEN an error occurs, THE System SHALL return appropriate HTTP status codes
2. WHEN validation fails, THE System SHALL return a 400 status with validation details
3. WHEN authentication fails, THE System SHALL return a 401 status with an error message
4. WHEN authorization fails, THE System SHALL return a 403 status with an error message
5. WHEN a resource is not found, THE System SHALL return a 404 status with an error message
6. WHEN a server error occurs, THE System SHALL return a 500 status with a generic error message
7. THE System SHALL log detailed error information for debugging purposes

### Requirement 14: Database Schema Management

**User Story:** As a system administrator, I want the database schema to be managed through migrations, so that schema changes are tracked and reproducible.

#### Acceptance Criteria

1. THE System SHALL define the database schema using Drizzle ORM
2. THE System SHALL maintain three core tables: teacherProfiles, timetableSessions, and reflections
3. THE teacherProfiles table SHALL use userId as a unique key
4. THE timetableSessions table SHALL include a foreign key reference to teacherProfiles
5. THE reflections table SHALL include foreign key references to both teacherProfiles and timetableSessions
6. THE System SHALL support schema migrations for version control
