
# SkillLink 🌐

### Full-Stack Mobile Skill-Exchange Platform

SkillLink is a mobile-first skill-exchange platform that enables users to showcase their talents, discover learning opportunities, and connect with others through skill exchanges, paid services, and free knowledge sharing.

Built with React Native, Spring Boot, and AWS, the application supports secure authentication, customizable skill listings, cloud-based data persistence, and real-time messaging.

---

## Why SkillLink?

Why this app? What are the features that make it different from other apps that do the same job of linking two people to learn from each other?
Not everyone can afford paid classes — and that’s okay. That’s exactly why my app exists. It gives people the chance to exchange skills instead. You teach something you know, and in return, you get to learn something new. But let’s be real — things aren’t always that simple. What if I want to learn piano, and the only person teaching piano wants to learn Spanish… but I don’t know Spanish? That’s where my app offers flexibility. If I can’t offer the skill they’re looking for, I can offer money instead. And if that’s still not the right fit, I can share a list of other skills I’m good at and willing to teach. This gives the other person more options — and maybe they’ll even discover something they didn’t know they wanted to learn. In the end, it’s all about making learning more accessible, flexible, and personal — whether through skill swaps, payments, or unexpected new interests.

SkillLink addresses this problem by providing flexible learning arrangements:

- **Skill Exchange:** Users can exchange skills without monetary payment.
- **Paid Learning:** Users can offer or request monetary compensation when a direct skill exchange is unavailable.
- **Alternative Skills:** Users can offer multiple skills, allowing others to discover alternative learning opportunities.
- **Free Learning:** Users can share their knowledge without expecting compensation.

The goal is to make learning more accessible, flexible, affordable, and personalized.

---

## Core Features

### 1. User Authentication and Security

- Secure user registration and login.
- BCrypt password hashing.
- JWT-based authentication.
- Protected backend REST API endpoints.
- Secure token handling on mobile devices.
- Authenticated access to user-specific functionality.

### 2. Profile Management

- Create and update personal profiles.
- Add a personal biography.
- List skills available to teach.
- Specify skills users are interested in learning.
- Upload and update profile pictures.
- Explore other users' profiles and skill preferences.

### 3. Skill Marketplace

- Create, edit, and delete skill listings.
- Publish skills users are offering or seeking.
- Specify preferred compensation methods:
  - Paid
  - Skill exchange
  - Free
- Configure pricing for paid learning opportunities.
- Specify acceptable exchangeable skills.
- Browse and dynamically filter available listings.
- Connect directly with users through their skill listings.

### 4. Real-Time Messaging

- Real-time bidirectional messaging using WebSockets and STOMP.
- Direct communication between users.
- Dedicated conversation and messaging screens.
- Persistent conversation and message history.
- AWS DynamoDB-based message storage.
- Automatic WebSocket reconnection to handle unreliable mobile network connections.
- Restrictions preventing users from initiating conversations with themselves through their own listings.

### 5. Cloud-Based Data Management

- AWS DynamoDB for persistent application data.
- User profile persistence.
- Skill listing storage and retrieval.
- Conversation and message persistence.
- AWS S3 support for profile image storage.
- Backend-controlled access to application resources.

### 6. Mobile User Experience

- Cross-platform mobile application built with React Native.
- Expo-based development environment.
- Responsive and user-friendly interface.
- Screen navigation using React Navigation.
- Local storage and secure authentication token management.
- Dedicated screens for profile management, skill discovery, and messaging.

---

## Technology Stack

| Layer | Technologies |
|-------|-------------|
| Programming Languages | Java, JavaScript |
| Frontend | React Native, Expo |
| Navigation | React Navigation |
| Backend | Spring Boot |
| API Architecture | REST APIs |
| Real-Time Communication | WebSockets, STOMP |
| Database | AWS DynamoDB |
| Previous Database | PostgreSQL |
| Cloud Storage | AWS S3 |
| Authentication | JWT |
| Password Security | BCrypt |
| Mobile Storage | AsyncStorage, SecureStore |
| Development Tools | Git, GitHub, Postman, VS Code, Android Studio |

---

## System Architecture

    +--------------------------------+
    |      React Native Mobile App   |
    |                                |
    |  Authentication                |
    |  User Profiles                 |
    |  Skill Marketplace             |
    |  Real-Time Messaging           |
    +---------------+----------------+
                    |
                    | REST APIs / WebSockets
                    v
    +--------------------------------+
    |      Spring Boot Backend       |
    |                                |
    |  Authentication Services       |
    |  User Management               |
    |  Skill Listing Services        |
    |  Messaging Services            |
    +---------------+----------------+
                    |
          +---------+---------+
          |                   |
          v                   v
    +-------------+    +-------------+
    | AWS DynamoDB|    |   AWS S3    |
    |             |    |             |
    | Users       |    | Profile     |
    | Skill Posts |    | Images      |
    | Messages    |    |             |
    +-------------+    +-------------+

---

## Database Migration: PostgreSQL to DynamoDB

During the earlier stages of development, SkillLink used PostgreSQL for message persistence.

The messaging persistence layer was subsequently migrated to AWS DynamoDB while retaining the existing Spring Boot backend and WebSocket-based communication architecture.

The migration involved transitioning message storage from a relational database to a cloud-managed NoSQL database.

### Architecture Evolution

| Component | Initial Architecture | Updated Architecture |
|-----------|---------------------|----------------------|
| Message Storage | PostgreSQL | AWS DynamoDB |
| Backend | Spring Boot | Spring Boot |
| Real-Time Messaging | WebSockets / STOMP | WebSockets / STOMP |
| Communication Interface | REST APIs / WebSockets | REST APIs / WebSockets |

### Engineering Focus

- Relational-to-NoSQL database migration.
- Adapting message persistence workflows to DynamoDB.
- Maintaining real-time messaging functionality during architectural changes.
- Separating communication logic from persistent data storage.
- Integrating cloud-managed database services.

The current architecture uses AWS DynamoDB for application data, including message history.

---

## Real-Time Messaging Workflow

    User A
       |
       | Sends Message
       v
    React Native Client
       |
       | WebSocket / STOMP
       v
    Spring Boot Messaging Service
       |
       +----> Persist Message in DynamoDB
       |
       +----> Deliver Message to Recipient
                     |
                     v
                   User B

WebSockets enable bidirectional communication between connected users, while DynamoDB provides persistent message history that can be retrieved when users return to their conversations.

---

## Authentication Workflow

    User Registration / Login
               |
               v
    Spring Boot Authentication API
               |
               v
    Credential Validation
               |
               v
    JWT Token Generation
               |
               v
    Mobile Client Token Storage
               |
               v
    Authenticated API Requests

Passwords are hashed using BCrypt, and protected API requests use JWT-based authentication.

---

## Key Engineering Decisions

### Spring Boot Backend

Spring Boot provides a structured backend architecture for managing authentication, user profiles, skill listings, and real-time communication.

### REST APIs

REST APIs separate frontend functionality from backend business logic and persistent data management.

### WebSocket-Based Communication

WebSockets and STOMP enable bidirectional communication without requiring continuous HTTP polling for new messages.

### AWS DynamoDB

DynamoDB provides cloud-managed NoSQL persistence for application data and message history.

### React Native

React Native enables cross-platform mobile development using a shared frontend codebase.

### JWT Authentication

JWT-based authentication enables authenticated communication between mobile clients and protected backend endpoints.

---

## Demo Video

Click the image below to watch the application demonstration.

[![SkillLink Application Demo](https://github.com/hrittijab/SkillLink-frontend/raw/main/DemoPic.png)](https://youtu.be/l-zmKJVeKeo)

[Watch SkillLink Demo on YouTube](https://youtu.be/l-zmKJVeKeo)

---

## GitHub Repositories

- [SkillLink Frontend](https://github.com/hrittijab/SkillLink-frontend)
- [SkillLink Backend](https://github.com/hrittijab/SkillLink-backend)

---

## Local Development

### Prerequisites

- Java JDK
- Maven
- Node.js
- npm
- Expo
- AWS account and configured credentials
- Android Studio or a compatible mobile development environment

### Backend Setup

Clone the backend repository:

    git clone https://github.com/hrittijab/SkillLink-backend.git
    cd SkillLink-backend

Configure the required application settings, AWS credentials, and JWT configuration.

Start the Spring Boot application:

    mvn spring-boot:run

### Frontend Setup

Clone the frontend repository:

    git clone https://github.com/hrittijab/SkillLink-frontend.git
    cd SkillLink-frontend

Install dependencies:

    npm install

Configure the backend API and WebSocket URLs according to your local development environment.

Start the Expo development server:

    npx expo start

Open the application using a compatible Android emulator or mobile development environment.

---

## Security Considerations

SkillLink incorporates several application security practices:

- BCrypt password hashing.
- JWT-based API authentication.
- Protected application endpoints.
- Secure mobile token storage.
- Backend-controlled resource access.

AWS credentials, JWT secrets, and other sensitive configuration values should never be committed to version control.

Additional production deployment would require further security testing, monitoring, and infrastructure hardening.

---

## Future Improvements

- Push notifications for incoming messages.
- Email verification.
- Video uploads for skill demonstrations.
- AI-powered skill recommendations based on user interests.
- Personalized skill discovery.
- User ratings and reviews.
- Learning session scheduling.
- Integrated payment processing.
- Improved marketplace search and filtering.
- Expanded automated testing.
- Production deployment and monitoring.

---

## Skills Demonstrated

- Full-stack software development
- Mobile application development
- REST API design and integration
- Real-time communication
- WebSocket programming
- Cloud database integration
- Relational-to-NoSQL database migration
- Authentication and application security
- Backend service development
- Persistent data management
- AWS cloud services
- Software architecture
- User-centered application design

---

## Project Status

Functional full-stack mobile application with user authentication, profile management, customizable skill listings, real-time messaging, and AWS DynamoDB persistence.

Future work focuses on expanding communication features, personalized recommendations, and marketplace functionality.

---



**Hrittija Bhattacharjee**

-
