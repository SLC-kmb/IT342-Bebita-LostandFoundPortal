# IT342-Bebita-LostandFoundPortal

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=flat&logo=vercel)](https://lost-and-found-portal-pearl.vercel.app/login)
[![Backend](https://img.shields.io/badge/Backend-Spring%20Boot%203.5%20%7C%20Java%2017-6DB33F?style=flat&logo=springboot&logoColor=white)](#tech-stack)
[![Web](https://img.shields.io/badge/Web-React%2019%20%7C%20Vite%20%7C%20Tailwind%20CSS-61DAFB?style=flat&logo=react&logoColor=black)](#tech-stack)
[![Mobile](https://img.shields.io/badge/Mobile-Android%20%7C%20Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)](#tech-stack)
[![Database](https://img.shields.io/badge/Database-PostgreSQL%20(Supabase)-3ECF8E?style=flat&logo=supabase&logoColor=white)](#tech-stack)

A cross-platform **Web and Android** campus Lost & Found management system built for **IT342** at **Cebu Institute of Technology – University (CIT-U)**. The portal helps students, faculty, and campus staff report lost belongings, log found items, submit ownership claims, receive real-time alerts, and process claim approvals through a role-based Admin Dashboard.

**Live Web Portal:** https://lost-and-found-portal-pearl.vercel.app/login

---

## Key Features

### Authentication & Account Security
- **JWT Authentication & Google OAuth 2.0:** Secure sign-in supporting both standard email/password accounts and Google Sign-In (`@react-oauth/google`).
- **Email Verification & Password Recovery:** Automated SMTP email verification on signup, resend verification, and token-based forgot/reset password flows.
- **Role-Based Access Control (RBAC):** Dedicated route guards (`PrivateRoute`, `AdminRoute`) and Spring Security authorization separating regular campus users from administrators.

### Lost & Found Item Management
- **Report Lost & Found Items:** Structured forms for logging item details, descriptions, and campus locations across both Web and Android.
- **Browse & Inspect Listings:** Dedicated Lost Items and Found Items views with detailed item pages and claim submission (`PUT /api/v1/items/claim/{id}`).

### Admin Governance & Claim Approval Workflow
- **Operational Dashboard:** Live summary metrics (`dashboard-stats`) tracking portal activity and pending claims.
- **Claim Review Queue:** Administrators can review pending ownership claims and **Approve** or **Reject** requests.
- **User & Listing Moderation:** Full administrative visibility to audit and manage registered users and reported items.

### Real-Time Notifications & Cross-Platform Mobile App
- **Live WebSocket Alerts:** Instant updates powered by **Spring WebSocket + STOMP** (`/ws`, `/topic`) with SockJS fallback.
- **Native Android App (Kotlin):** Mobile client using **Retrofit** and **Kotlin Coroutines** supporting Login, Registration, Dashboard, Item Reporting, and Notifications.

---

## System Architecture

```mermaid
flowchart TD
    W["Web Client (Vercel)<br/>React 19 + Vite + Tailwind CSS"] -->|"HTTPS REST + STOMP WebSocket"| B
    M["Android App (Kotlin)<br/>Retrofit + Coroutines"] -->|"HTTPS REST"| B
    B["Backend API (Spring Boot 3.5 / Docker)<br/>JWT + Google OAuth | STOMP /ws | SMTP Email"] --> D[("PostgreSQL Database<br/>(Supabase)")]
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Web Frontend** | React 19, Vite 7, Tailwind CSS 4, React Router 7, Axios, `@react-oauth/google`, `@stomp/stompjs`, Vitest, React Testing Library |
| **Mobile App** | Android (Kotlin, Min SDK 26 / Target SDK 33), Retrofit 2, Gson, Kotlin Coroutines, ViewModel, Material Components |
| **Backend API** | Java 17, Spring Boot 3.5, Spring Security, Spring Data JPA, Spring WebSocket (STOMP), JJWT, Bean Validation, Spring Mail |
| **Database** | PostgreSQL hosted on Supabase |
| **DevOps & Deployment** | Docker (multi-stage Maven + Temurin 17 build), Vercel (Web hosting) |

---

## Repository Structure

```text
IT342-Bebita-LostandFoundPortal/
├── backend/                  # Spring Boot 3.5 REST API, Security, WebSocket & Dockerfile
│   ├── src/main/java/edu/cit/bebita/lostandfoundportal/
│   │   ├── config/           # SecurityConfig, WebSocketConfig, DataInitializer
│   │   ├── features/
│   │   │   ├── admin/        # Admin dashboard stats, claim approvals, user/item moderation
│   │   │   ├── auth/         # JWT, Google OAuth, email verification & password reset
│   │   │   ├── items/        # Lost & found item reporting, listing & claiming
│   │   │   └── notifications/# User notification endpoints & persistence
│   │   └── shared/           # Standard ApiResponse wrapper & GlobalExceptionHandler
│   └── Dockerfile
├── web/                      # React 19 + Vite + Tailwind CSS web application (Vercel)
│   └── src/features/         # admin, auth, dashboard, items, notifications
└── mobile/                   # Native Kotlin Android application (Retrofit + Coroutines)
    └── app/src/main/java/edu/cit/bebita/lostandfoundmobile/
```

---

## API Overview

### Authentication (`/api/v1/auth`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Register a new user account and send verification email |
| `POST` | `/api/v1/auth/login` | Authenticate with email/password and issue JWT |
| `POST` | `/api/v1/auth/google` | Authenticate via Google OAuth 2.0 token |
| `GET` | `/api/v1/auth/verify-email` | Verify user email address |
| `POST` | `/api/v1/auth/resend-verification` | Resend account verification email |
| `POST` | `/api/v1/auth/forgot-password` | Initiate password reset email |
| `POST` | `/api/v1/auth/reset-password` | Complete password reset |

### Items (`/api/v1/items`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/items/lost` | Report a lost item |
| `POST` | `/api/v1/items/found` | Report a found item |
| `GET` | `/api/v1/items` | List all reported items |
| `GET` | `/api/v1/items/lost` | List lost items |
| `GET` | `/api/v1/items/found` | List found items |
| `GET` | `/api/v1/items/{id}` | Retrieve item details by ID |
| `PUT` | `/api/v1/items/claim/{id}` | Submit a claim for an item |

### Admin Management (`/api/v1/admin`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/admin/dashboard-stats` | Retrieve summary analytics for the Admin Dashboard |
| `GET` | `/api/v1/admin/pending-claims` | List all pending item claims awaiting review |
| `PUT` | `/api/v1/admin/claims/{id}/approve` | Approve a pending item claim |
| `PUT` | `/api/v1/admin/claims/{id}/reject` | Reject a pending item claim |
| `GET` | `/api/v1/admin/users` | List all registered users |
| `DELETE` | `/api/v1/admin/users/{id}` | Remove a user account |
| `GET` | `/api/v1/admin/items` | List all items for moderation |
| `DELETE` | `/api/v1/admin/items/{id}` | Remove an item record |

### Notifications & Real-Time (`/api/v1/notifications`, `/ws`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/notifications` | Retrieve notifications for the signed-in user |
| `PATCH` | `/api/v1/notifications/{id}/read` | Mark a notification as read |
| `DELETE` | `/api/v1/notifications/{id}` | Delete a single notification |
| `DELETE` | `/api/v1/notifications` | Clear all notifications |
| `WS` | `/ws` | STOMP WebSocket endpoint (with SockJS fallback) broadcasting to `/topic` |

---

## Local Setup

### Prerequisites
- **Java 17+** & Maven (or bundled `./mvnw`)
- **Node.js 18+** & npm
- **Android Studio** (for running the Kotlin Android app)
- **PostgreSQL / Supabase** database & SMTP app password

### 1. Run the Backend (`backend/`)
Set the required environment variables for database and email access:
```bash
export SPRING_DATASOURCE_PASSWORD="your_database_password"
export SPRING_MAIL_PASSWORD="your_smtp_app_password"
```
Start the Spring Boot server (default port `8081`):
```bash
cd backend
./mvnw spring-boot:run
```
Or build and run with Docker:
```bash
cd backend
docker build -t lostandfound-backend .
docker run -p 8080:8080 -e SPRING_DATASOURCE_PASSWORD="..." -e SPRING_MAIL_PASSWORD="..." lostandfound-backend
```

### 2. Run the Web App (`web/`)
```bash
cd web
npm install
npm run dev
```
Run frontend unit tests:
```bash
npm test
```

### 3. Run the Android App (`mobile/`)
1. Open the `mobile/` directory in **Android Studio**.
2. Configure the backend base URL in `shared/network/RetrofitClient.kt`.
3. Sync Gradle and run on an Android emulator or physical device (Android 8.0 / API 26+).

---

## Author

**Kent Michael E. Bebita**
BS Information Technology — Cebu Institute of Technology – University (CIT-U)
- Email: kentmichaelbebit@gmail.com
- GitHub: [@SLC-kmb](https://github.com/SLC-kmb)
