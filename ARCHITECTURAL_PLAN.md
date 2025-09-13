# Backend Architecture Plan: Node.js + Express with Supabase

## Project Overview
This document outlines the architectural design for a Node.js + Express backend application that integrates with Supabase as its database and authentication provider. The system will implement secure JWT-based authentication with role-based access control.

## 1. Technology Stack

### Core Technologies
- **Node.js**: JavaScript runtime environment
- **Express.js**: Web application framework
- **Supabase**: Backend-as-a-Service (PostgreSQL + Auth)
- **JWT**: JSON Web Tokens for stateless authentication

### Key Libraries/Packages
- `express`: Web framework
- `@supabase/supabase-js`: Supabase client library
- `jsonwebtoken`: JWT handling
- `cors`: Cross-Origin Resource Sharing
- `helmet`: Security headers
- `express-rate-limit`: Rate limiting
- `bcryptjs`: Password hashing (for local auth if needed)
- `dotenv`: Environment variable management
- `morgan`: HTTP request logging
- `joi`: Input validation

## 2. Database Schema Design

### Usuarios Table
```sql
CREATE TABLE usuarios (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255), -- Only if using local auth
  rol VARCHAR(50) NOT NULL DEFAULT 'user',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Create enum for roles
CREATE TYPE user_role AS ENUM ('user', 'admin');

-- Add constraints
ALTER TABLE usuarios 
ADD CONSTRAINT valid_role 
CHECK (rol IN ('user', 'admin'));
```

## 3. Authentication Flow

### Using Supabase Native Auth
1. User registers through Supabase Auth
2. Supabase returns access_token and refresh_token
3. Frontend stores tokens securely (HttpOnly cookies recommended)
4. For API requests, frontend sends access_token in Authorization header
5. Backend validates token with Supabase
6. Extract user information and role from Supabase response
7. Attach user info to request object for downstream middleware

### Token Management
- Access tokens: Short-lived (1 hour)
- Refresh tokens: Long-lived (30 days)
- Automatic token refresh mechanism
- Token revocation on logout

## 4. API Routes

### Public Routes
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/refresh` - Token refresh

### Protected Routes (Require JWT)
- `GET /users` - Get all users (Admin only)
- `GET /users/:id` - Get specific user
- `PUT /users/:id` - Update user (Self or Admin)
- `DELETE /users/:id` - Delete user (Admin only with middleware)

### Middleware Protection
- `authenticateJWT`: Validates JWT token
- `isAdmin`: Checks if user has admin role (blocks DELETE operations for non-admins)

## 5. Project Structure

```
src/
├── config/
│   ├── database.js        # Supabase client configuration
│   └── auth.js           # Authentication configuration
├── middleware/
│   ├── authenticate.js   # JWT validation middleware
│   └── isAdmin.js        # Role-based access control
├── routes/
│   ├── auth.routes.js    # Authentication routes
│   └── users.routes.js   # User management routes
├── controllers/
│   ├── auth.controller.js # Auth logic
│   └── users.controller.js # User management logic
├── utils/
│   ├── token.utils.js    # Token handling utilities
│   └── validation.js     # Input validation
├── services/
│   └── user.service.js   # Business logic for user operations
├── models/
│   └── user.model.js     # Database operations for users
├── validators/
│   └── user.validator.js # Request validation schemas
└── app.js               # Express app setup
└── server.js            # Server entry point
```

## 6. Security Recommendations

### Critical Security Measures
1. **JWT Security**:
   - Use strong secret keys
   - Implement token expiration
   - Validate token signatures
   - Store tokens in HttpOnly cookies (not localStorage)

2. **Password Security**:
   - Hash passwords with bcrypt (12+ rounds)
   - Enforce strong password policies
   - Implement rate limiting on auth endpoints

3. **API Security**:
   - Use HTTPS in production
   - Implement CORS policies
   - Add security headers with Helmet
   - Validate all inputs with Joi
   - Implement rate limiting

4. **Database Security**:
   - Use parameterized queries
   - Apply principle of least privilege
   - Regular security audits
   - Enable Supabase RLS (Row Level Security)

5. **Role-Based Access Control**:
   - Validate roles on every protected request
   - Implement server-side role validation
   - Store roles in secure, non-modifiable location

## 7. Development Phases

### Phase 1: Project Setup and Configuration
- Initialize Node.js project
- Install dependencies
- Configure Supabase client
- Set up environment variables
- Create basic Express server

### Phase 2: Authentication Implementation
- Implement Supabase Auth integration
- Create authentication routes
- Develop JWT validation middleware
- Implement token refresh mechanism

### Phase 3: User Management
- Create usuarios table in Supabase
- Implement user CRUD operations
- Add role-based access control
- Create isAdmin middleware

### Phase 4: Security Enhancement
- Implement input validation
- Add rate limiting
- Configure security headers
- Set up logging mechanism
- Perform security testing

### Phase 5: Testing and Deployment
- Write unit and integration tests
- Perform load testing
- Set up production environment
- Create deployment pipeline
- Document API endpoints

## 8. Conceptual Flow Diagram

```mermaid
graph TD
    A[Client Request] --> B{Has Valid JWT?}
    B -- No --> C[Return 401 Unauthorized]
    B -- Yes --> D[Validate with Supabase]
    D -- Invalid --> C
    D -- Valid --> E[Extract User Info]
    E --> F{Admin Route?}
    F -- No --> G[Process Request]
    F -- Yes --> H{User is Admin?}
    H -- No --> I[Return 403 Forbidden]
    H -- Yes --> G
    G --> J[Return Response]
```

## 9. Risks and Mitigations

### Technical Risks
1. **JWT Token Theft**
   - Mitigation: Use HttpOnly cookies, short expiration times, HTTPS

2. **Role Escalation**
   - Mitigation: Server-side role validation, never trust client-side role data

3. **Supabase Integration Issues**
   - Mitigation: Implement proper error handling, fallback mechanisms

4. **Rate Limiting Bypass**
   - Mitigation: Multiple layers of rate limiting (IP, user, endpoint)

### Security Risks
1. **Brute Force Attacks**
   - Mitigation: Rate limiting, account lockout mechanisms

2. **Data Breach**
   - Mitigation: Encryption at rest, parameterized queries, regular audits

3. **Man-in-the-Middle Attacks**
   - Mitigation: Enforce HTTPS, secure cookie flags

### Scalability Risks
1. **Performance Bottlenecks**
   - Mitigation: Caching strategies, database indexing, load testing

2. **Role System Limitations**
   - Mitigation: Design flexible role system from start, plan for RBAC evolution

## 10. Future Considerations

### Scalable Role Management
- Implement role hierarchy system
- Add permission-based access control (PBAC)
- Support for dynamic role assignment
- Integration with external identity providers

### Advanced Features
- Multi-factor authentication
- Audit logging for sensitive operations
- API versioning
- GraphQL integration option
- Microservice architecture preparation

## 11. Documentation Requirements

Each component should include:
- Inline code comments
- Function-level documentation
- API endpoint documentation
- Security considerations documentation
- Deployment guide
- Troubleshooting guide

---
*This architectural plan provides a comprehensive foundation for building a secure, scalable Node.js backend with Supabase integration. All implementation should follow this plan to ensure consistency and security.*