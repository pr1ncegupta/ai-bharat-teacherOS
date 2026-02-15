# Implementation Plan: TeacherOS System

## Overview

This implementation plan breaks down the TeacherOS system into incremental, testable steps. The approach follows a bottom-up strategy: starting with the database schema and storage layer, building up through the API layer with authentication, and finally implementing the frontend. Each major component includes property-based tests to validate correctness properties from the design document.

The implementation uses TypeScript throughout, with Express.js for the backend and React 19 for the frontend. Testing uses fast-check for property-based testing and standard unit testing frameworks.

## Tasks

- [ ] 1. Set up project structure and dependencies
  - Create monorepo structure with backend and frontend directories
  - Initialize TypeScript configuration for both backend and frontend
  - Install core dependencies: Express, React, Drizzle ORM, Passport.js, TanStack Query, Zod, fast-check
  - Set up testing frameworks (Jest/Vitest) and configure for TypeScript
  - Create basic build and dev scripts
  - _Requirements: All (foundational)_

- [ ] 2. Implement database schema and migrations
  - [ ] 2.1 Define Drizzle schema for teacherProfiles, timetableSessions, and reflections tables
    - Create schema file with table definitions including all columns and types
    - Define foreign key relationships between tables
    - Add unique constraint on teacherProfiles.userId
    - Create indexes for userId and sessionId columns
    - _Requirements: 14.2, 14.3, 14.4, 14.5_
  
  - [ ]* 2.2 Write property test for schema constraints
    - **Property 19: userId uniqueness in profiles**
    - **Property 20: Foreign key referential integrity for sessions**
    - **Property 21: Foreign key referential integrity for reflections**
    - **Validates: Requirements 14.3, 14.4, 14.5**
  
  - [ ] 2.3 Create database migration scripts
    - Generate initial migration from schema
    - Add migration runner script
    - _Requirements: 14.6_

- [ ] 3. Implement storage layer with IStorage interface
  - [ ] 3.1 Define IStorage interface with all CRUD methods
    - Create interface with profile, session, and reflection operations
    - Ensure all methods require userId as first parameter
    - Define TypeScript types for all data models
    - _Requirements: 10.1, 10.2_
  
  - [ ] 3.2 Implement profile storage methods using Drizzle ORM
    - Implement createProfile, getProfile, updateProfile
    - Ensure all queries filter by userId
    - _Requirements: 2.1, 2.3, 2.4, 6.1_
  
  - [ ]* 3.3 Write property tests for profile storage
    - **Property 6: Profile CRUD round-trip consistency**
    - **Property 8: Profile isolation by userId**
    - **Validates: Requirements 2.1, 2.3, 2.4, 2.5, 6.1**
  
  - [ ] 3.4 Implement session storage methods using Drizzle ORM
    - Implement createSession, getSessions, getSession, updateSession, deleteSession
    - Ensure all queries filter by userId
    - _Requirements: 3.1, 3.3, 3.4, 3.5, 3.6, 6.1_
  
  - [ ]* 3.5 Write property tests for session storage
    - **Property 9: Session CRUD round-trip consistency**
    - **Property 10: Session deletion removes data**
    - **Property 12: Session isolation by userId**
    - **Validates: Requirements 3.1, 3.3, 3.4, 3.5, 3.6, 3.7, 6.1**
  
  - [ ] 3.6 Implement reflection storage methods using Drizzle ORM
    - Implement createReflection, getReflections, getReflectionsBySession, getReflection, updateReflection, deleteReflection
    - Ensure all queries filter by userId
    - _Requirements: 4.1, 4.2, 4.4, 4.5, 4.6, 4.7, 4.8, 6.1_
  
  - [ ]* 3.7 Write property tests for reflection storage
    - **Property 13: Reflection CRUD round-trip consistency**
    - **Property 14: Reflection deletion removes data**
    - **Property 15: Reflection filtering by session**
    - **Property 17: Reflection isolation by userId**
    - **Validates: Requirements 4.1, 4.2, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 6.1**

- [ ] 4. Checkpoint - Ensure storage layer tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement authentication and session management
  - [ ] 5.1 Set up Passport.js with OpenID Connect strategy
    - Configure Passport with Replit Auth provider
    - Set up express-session with connect-pg-simple for PostgreSQL storage
    - Create session table in database
    - _Requirements: 1.2, 1.3, 11.1, 11.2_
  
  - [ ] 5.2 Implement authentication routes
    - Create /auth/login route that redirects to OpenID Connect provider
    - Create /auth/callback route that handles OAuth callback
    - Create /auth/logout route that destroys session
    - Create /auth/user route that returns current user info
    - _Requirements: 1.2, 1.5_
  
  - [ ] 5.3 Create isAuthenticated middleware
    - Implement middleware that checks req.isAuthenticated()
    - Return 401 if not authenticated
    - _Requirements: 7.1, 7.2_
  
  - [ ]* 5.4 Write unit tests for authentication flow
    - Test successful login creates session
    - Test logout destroys session
    - Test isAuthenticated middleware blocks unauthenticated requests
    - _Requirements: 1.2, 1.3, 1.5, 7.1, 7.2_
  
  - [ ]* 5.5 Write property tests for authentication
    - **Property 1: Session persistence after successful authentication**
    - **Property 2: Protected resource access requires valid session**
    - **Property 4: Session cleanup on logout**
    - **Validates: Requirements 1.3, 1.4, 1.5, 7.1, 7.2**

- [ ] 6. Implement validation layer with Zod schemas
  - [ ] 6.1 Define Zod schemas for all data models
    - Create profileSchema with validation rules
    - Create sessionSchema with validation rules
    - Create reflectionSchema with validation rules
    - _Requirements: 5.1, 5.3, 5.4, 5.5_
  
  - [ ] 6.2 Create validateBody middleware
    - Implement middleware that validates request body against schema
    - Return 400 with validation details on failure
    - _Requirements: 5.1, 5.2_
  
  - [ ]* 6.3 Write property tests for validation
    - **Property 7: Profile data validation**
    - **Property 11: Session data validation**
    - **Property 16: Reflection data validation**
    - **Property 18: Invalid data never persists**
    - **Validates: Requirements 2.2, 2.6, 3.2, 3.8, 4.3, 4.10, 5.1, 5.2, 5.6**

- [ ] 7. Implement API endpoints for profile management
  - [ ] 7.1 Create profile controller with CRUD operations
    - Implement GET /api/profile - get current user's profile
    - Implement POST /api/profile - create profile
    - Implement PUT /api/profile - update profile
    - Apply isAuthenticated middleware to all routes
    - Apply validateBody middleware to POST and PUT routes
    - Extract userId from req.user
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 7.1_
  
  - [ ]* 7.2 Write integration tests for profile endpoints
    - Test authenticated user can create and retrieve profile
    - Test unauthenticated requests return 401
    - Test invalid data returns 400 with validation errors
    - Test user cannot access another user's profile
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 7.1, 7.2_

- [ ] 8. Implement API endpoints for session management
  - [ ] 8.1 Create session controller with CRUD operations
    - Implement GET /api/sessions - list all user's sessions
    - Implement GET /api/sessions/:id - get specific session
    - Implement POST /api/sessions - create session
    - Implement PUT /api/sessions/:id - update session
    - Implement DELETE /api/sessions/:id - delete session
    - Apply isAuthenticated middleware to all routes
    - Apply validateBody middleware to POST and PUT routes
    - Extract userId from req.user
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 7.1_
  
  - [ ]* 8.2 Write integration tests for session endpoints
    - Test authenticated user can perform all CRUD operations
    - Test unauthenticated requests return 401
    - Test invalid data returns 400 with validation errors
    - Test user cannot access another user's sessions
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 7.1, 7.2_

- [ ] 9. Implement API endpoints for reflection management
  - [ ] 9.1 Create reflection controller with CRUD operations
    - Implement GET /api/reflections - list all user's reflections
    - Implement GET /api/reflections/session/:sessionId - get reflections for session
    - Implement GET /api/reflections/:id - get specific reflection
    - Implement POST /api/reflections - create reflection
    - Implement PUT /api/reflections/:id - update reflection
    - Implement DELETE /api/reflections/:id - delete reflection
    - Apply isAuthenticated middleware to all routes
    - Apply validateBody middleware to POST and PUT routes
    - Extract userId from req.user
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 7.1_
  
  - [ ]* 9.2 Write integration tests for reflection endpoints
    - Test authenticated user can perform all CRUD operations
    - Test reflections are correctly linked to sessions
    - Test filtering by sessionId returns correct reflections
    - Test unauthenticated requests return 401
    - Test invalid data returns 400 with validation errors
    - Test user cannot access another user's reflections
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 7.1, 7.2_

- [ ] 10. Implement error handling and static file serving
  - [ ] 10.1 Create global error handler middleware
    - Handle validation errors (400)
    - Handle authentication errors (401)
    - Handle authorization errors (403)
    - Handle not found errors (404)
    - Handle server errors (500)
    - Log errors with appropriate context
    - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5, 13.6, 13.7_
  
  - [ ] 10.2 Configure static file serving
    - Serve API routes under /api prefix
    - Serve static frontend files for non-API routes
    - Configure SPA fallback to serve index.html for client-side routes
    - _Requirements: 12.1, 12.2, 12.4_
  
  - [ ]* 10.3 Write unit tests for error handling
    - Test appropriate status codes for different error types
    - Test error response format
    - _Requirements: 13.1, 13.5_

- [ ] 11. Checkpoint - Ensure backend tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 12. Set up frontend project structure
  - [ ] 12.1 Initialize React app with Vite
    - Configure Vite for React 19 and TypeScript
    - Set up Tailwind CSS v4
    - Install Wouter for routing
    - Install TanStack Query for data management
    - Install Radix UI components
    - _Requirements: 9.1_
  
  - [ ] 12.2 Create base layout and routing structure
    - Create App component with Wouter router
    - Create basic page components (Login, Profile, Timetable, Reflections)
    - Set up route definitions
    - _Requirements: 8.1_

- [ ] 13. Implement authentication on frontend
  - [ ] 13.1 Create useAuth hook with TanStack Query
    - Implement query to fetch current user from /auth/user
    - Handle loading and error states
    - _Requirements: 9.1, 9.4, 9.5_
  
  - [ ] 13.2 Create ProtectedRoute component
    - Check authentication status using useAuth
    - Redirect to login if not authenticated
    - Show loading spinner while checking auth
    - _Requirements: 1.1, 8.1_
  
  - [ ] 13.3 Implement login and logout functionality
    - Create login page that redirects to /auth/login
    - Create logout button that calls /auth/logout
    - Handle post-login redirect to originally requested page
    - _Requirements: 1.2, 1.5, 8.2_
  
  - [ ]* 13.4 Write unit tests for authentication components
    - Test ProtectedRoute redirects when not authenticated
    - Test ProtectedRoute renders component when authenticated
    - Test login redirect flow
    - _Requirements: 1.1, 8.1, 8.2_

- [ ] 14. Implement profile management UI
  - [ ] 14.1 Create useProfile hook with TanStack Query
    - Implement query to fetch profile from /api/profile
    - Implement mutation to create/update profile
    - Configure cache invalidation on mutation
    - _Requirements: 9.1, 9.2, 9.3_
  
  - [ ] 14.2 Create ProfileForm component
    - Build form with Radix UI components
    - Implement form validation
    - Handle loading and error states
    - Display success/error messages
    - _Requirements: 2.1, 2.2, 2.3, 9.4, 9.5_
  
  - [ ] 14.3 Create ProfilePage component
    - Display current profile or show create form
    - Allow editing existing profile
    - Apply ProtectedRoute wrapper
    - _Requirements: 2.1, 2.3, 8.1_
  
  - [ ]* 14.4 Write unit tests for profile components
    - Test form validation
    - Test successful profile creation
    - Test error handling
    - _Requirements: 2.1, 2.2, 2.3_

- [ ] 15. Implement timetable management UI
  - [ ] 15.1 Create useSessions hook with TanStack Query
    - Implement query to fetch sessions from /api/sessions
    - Implement mutations for create, update, delete
    - Configure cache invalidation on mutations
    - _Requirements: 9.1, 9.2, 9.3_
  
  - [ ] 15.2 Create SessionForm component
    - Build form with Radix UI components for session details
    - Implement date/time pickers
    - Implement day of week selector
    - Handle validation and error states
    - _Requirements: 3.1, 3.2, 3.4, 9.4, 9.5_
  
  - [ ] 15.3 Create TimetableView component
    - Display sessions organized by day of week
    - Show session cards with title, time, location
    - Add buttons for edit and delete
    - Handle loading and error states
    - _Requirements: 3.3, 9.4, 9.5_
  
  - [ ] 15.4 Create TimetablePage component
    - Combine TimetableView and SessionForm
    - Allow creating new sessions
    - Allow editing existing sessions
    - Apply ProtectedRoute wrapper
    - _Requirements: 3.1, 3.3, 3.4, 3.5, 8.1_
  
  - [ ]* 15.5 Write unit tests for timetable components
    - Test session creation flow
    - Test session update flow
    - Test session deletion flow
    - Test error handling
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 16. Implement reflection management UI
  - [ ] 16.1 Create useReflections hook with TanStack Query
    - Implement query to fetch reflections from /api/reflections
    - Implement query to fetch reflections by session
    - Implement mutations for create, update, delete
    - Configure cache invalidation on mutations
    - _Requirements: 9.1, 9.2, 9.3_
  
  - [ ] 16.2 Create ReflectionEditor component
    - Build rich text editor for reflection content
    - Add mood selector
    - Add tag input
    - Link to session selector
    - Handle validation and error states
    - _Requirements: 4.1, 4.2, 4.3, 4.6, 9.4, 9.5_
  
  - [ ] 16.3 Create ReflectionsList component
    - Display reflections with session information
    - Show reflection preview with expand option
    - Add buttons for edit and delete
    - Support filtering by session
    - Handle loading and error states
    - _Requirements: 4.4, 4.5, 9.4, 9.5_
  
  - [ ] 16.4 Create ReflectionsPage component
    - Combine ReflectionsList and ReflectionEditor
    - Allow creating new reflections
    - Allow editing existing reflections
    - Apply ProtectedRoute wrapper
    - _Requirements: 4.1, 4.4, 4.5, 4.6, 4.7, 8.1_
  
  - [ ]* 16.5 Write unit tests for reflection components
    - Test reflection creation flow
    - Test reflection update flow
    - Test reflection deletion flow
    - Test filtering by session
    - Test error handling
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7_

- [ ] 17. Implement frontend caching and data management properties
  - [ ]* 17.1 Write property tests for TanStack Query caching
    - **Property 22: Query caching reduces redundant requests**
    - **Property 23: Cache invalidation after mutations**
    - **Property 24: Automatic refetch on stale data**
    - **Validates: Requirements 9.2, 9.3, 9.6**

- [ ] 18. Final integration and polish
  - [ ] 18.1 Add loading states and error boundaries
    - Implement global loading indicator
    - Add error boundary component
    - Improve error messages throughout UI
    - _Requirements: 9.4, 9.5, 13.1_
  
  - [ ] 18.2 Implement responsive design
    - Ensure all pages work on mobile and desktop
    - Test with different screen sizes
    - Adjust layouts as needed
    - _Requirements: General UX_
  
  - [ ] 18.3 Add navigation and user menu
    - Create navigation bar with links to all pages
    - Add user menu with profile info and logout
    - Show current page indicator
    - _Requirements: 1.5, 8.1_
  
  - [ ]* 18.4 Write end-to-end integration tests
    - Test complete user flow: login → create profile → add session → write reflection
    - Test data isolation between users
    - Test error recovery
    - _Requirements: All_

- [ ] 19. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- The implementation follows a bottom-up approach: database → storage → API → frontend
- Checkpoints ensure incremental validation at major milestones
- All property tests should run with minimum 100 iterations using fast-check
- Test data should be generated using fast-check arbitraries for comprehensive coverage
