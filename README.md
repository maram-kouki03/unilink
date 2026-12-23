<p align="center">
  <img src="docs/banner.svg" alt="Unilink banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-Expo_SDK_58-3D3FD9?style=for-the-badge&logo=react&logoColor=white" alt="React Native">
  <img src="https://img.shields.io/badge/Node.js-Express_5-141A4F?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/TypeScript-5-7C5CF2?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL-Supabase-5B3FD9?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Socket.io-Realtime-3D3FD9?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.io">
  <img src="https://img.shields.io/badge/Platform-Android-1C7A4A?style=for-the-badge&logo=android&logoColor=white" alt="Android">
</p>

<h3 align="center">Documents, carpooling, rentals, lost &amp; found, events and chat: everything a SUP'COM student needs, in one mobile app.</h3>

---

## 🚀 Try the app

<table>
<tr>
<td align="center" width="260">
<img src="docs/qr-apk.png" alt="QR code to download the Unilink APK" width="220"><br>
<sub><b>Scan with your Android phone</b></sub>
</td>
<td>

### 📲 Android APK

**Download and install:**
https://expo.dev/accounts/maramkouki/projects/unilink/builds/eb81b84d-c36c-4cc9-87cb-5cd851eb4081

### 🖥️ Live API

**Health check:**
https://unilink-l5l4.onrender.com/health

</td>
</tr>
</table>

Scan the QR code (or open the APK link) on an Android phone, download the `.apk` file and install it. If Android asks, allow the installation from this source.

> ⏱️ The API runs on a free server: the very first request after a long idle time can take a few seconds. Opening the health-check link first wakes it up.

---

## 📑 Table of contents

0. [Try the app](#-try-the-app)
1. [About the project](#-about-the-project)
2. [Main features](#-main-features)
3. [Architecture](#-architecture)
4. [Tech stack](#-tech-stack)
5. [Repository structure](#-repository-structure)
6. [Backend: installation and execution](#-backend-installation-and-execution)
7. [Frontend: installation and execution](#-frontend-installation-and-execution)
8. [Building the Android APK](#-building-the-android-apk)
9. [Frontend ↔ backend communication](#-frontend--backend-communication)
10. [Tests](#-tests)
11. [Security](#-security)
12. [Deployment](#-deployment)
13. [Limitations and roadmap](#-limitations-and-roadmap)

---

## 🎯 About the project

University life is scattered: course material lives in random links and chat groups, rides and lost objects are announced in messages, and events are easy to miss.

**Unilink** brings all of this into **one mobile application reserved for SUP'COM students**. Access is limited to school e-mail addresses (`@supcom.tn`), and shared content is **moderated** so that it stays reliable.

The project contains:

- 📱 a **React Native (Expo)** mobile app,
- 🖥️ its own **Node.js / Express / TypeScript** REST + WebSocket API,
- 🗄️ a **PostgreSQL** database (hosted on Supabase, used **only as a database**; all the logic is in our own API).

---

## ✨ Main features

| | Module | What it does |
|---|---|---|
| 📚 | **Documents** | Courses, tutorials and exams organised by level, period and subject. Students contribute a file (up to 10 MB), a Google Drive file link or a Google Drive folder link. |
| 🛡️ | **Moderation** | Contributions are reviewed (approve, edit, reject). Trusted contributors, duplicate detection, community reports and an admin structure editor keep the content clean. |
| 🚗 | **Carpooling** | Offer or book a seat on a ride, with a route map. Bookings are protected against conflicts by a database transaction. |
| 🔑 | **Rent &amp; borrow** | Rent or borrow objects between students. |
| 🔍 | **Lost &amp; found** | Declare a lost or found object and get it back. |
| 🎉 | **Events** | Campus events in one place. |
| 💬 | **Discussions** | Posts and comments. |
| ✉️ | **Messages** | Private conversations delivered in real time. |
| 🔔 | **Notifications** | Instant in-app alerts (and push-token support on the backend). |
| 🔐 | **Accounts** | Sign-up with e-mail verification code, login, 3-step password reset, strength meter. |

### Highlights

- ✅ The account is created **only after** the e-mail code is verified (until then, data stays in a temporary `pending_signups` table).
- ✅ Documents follow a clear flow: **Student → Pending → Moderator → Published**.
- ✅ Real-time chat and notifications through **Socket.io** rooms.
- ✅ No secret key is ever stored in the mobile app.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Mobile["📱 Mobile app (React Native / Expo)"]
        UI["Screens · Expo Router"]
        RQ["TanStack Query"]
        SC["socket.io-client"]
        SS["SecureStore (JWT)"]
    end

    subgraph API["🖥️ API (Node.js · Express 5 · TypeScript)"]
        AUTH["Auth · JWT · zod validation"]
        BIZ["Business logic"]
        WS["Socket.io rooms"]
    end

    DB[("🗄️ PostgreSQL<br/>Supabase · pg")]
    CLD["☁️ Cloudinary<br/>files and images"]
    MAIL["✉️ Google Apps Script<br/>verification e-mails"]
    DRV["📂 Google Drive API<br/>folder sync"]

    RQ -- "REST · HTTPS · JSON" --> AUTH
    SC -- "WebSocket" --> WS
    AUTH --> BIZ
    BIZ --> DB
    BIZ --> CLD
    BIZ --> MAIL
    BIZ --> DRV
    SS -. "Bearer token" .-> RQ
```

The mobile app only talks to **our API**. The API is the single entry point: it checks identity and permissions, validates data, applies the business rules and talks to the other services.

---

## 🧰 Tech stack

| Layer | Technology | Role |
|---|---|---|
| 📱 Mobile app | React Native, Expo SDK 58, Expo Router | UI and navigation |
| 🔄 App data | TanStack Query | Requests, cache, refresh |
| ⚡ Real time | Socket.io (client and server) | Messages and notifications |
| 🖥️ API | Node.js, Express 5, TypeScript | Business logic and security |
| ✅ Validation | zod | Request validation |
| 🔐 Auth | JWT, bcrypt, expo-secure-store | Sessions and password hashing |
| 🗄️ Database | PostgreSQL (Supabase), `pg` with raw SQL | Data storage |
| 📁 Files | Cloudinary, multer | Documents and images |
| ✉️ E-mail | Google Apps Script relay | Verification and reset codes |
| 📂 Drive | Google Drive API v3 | Folder synchronisation |
| 🗺️ Maps | react-native-maps | Carpooling route |

---

## 🗂️ Repository structure

```text
unilink/
├── backend/                 # Node.js + Express + TypeScript API
│   ├── src/                 # routes, business logic, sockets
│   ├── scripts/             # smoke tests (smoke.ts, smoke-docs.ts)
│   ├── .env.example         # environment variables template
│   └── package.json
├── supabase/
│   └── migrations/          # SQL migrations (run in order)
├── src/                     # mobile app source (screens, components, theme)
├── app.json                 # Expo configuration
├── eas.json                 # APK build profile
└── package.json
```

---

## 🖥️ Backend: installation and execution

### Prerequisites

- [Node.js](https://nodejs.org) 20 or newer
- A PostgreSQL database (a free [Supabase](https://supabase.com) project works)
- A free [Cloudinary](https://cloudinary.com) account (file storage)

### Step by step

**1. Install the dependencies**

```bash
cd backend
npm install
```

**2. Create the environment file**

```bash
cp .env.example .env        # on Windows PowerShell: copy .env.example .env
```

Open `.env` and fill in your own values:

| Variable | Meaning |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (Supabase → Project Settings → Database → connection string, *session pooler*) |
| `JWT_SECRET` | A long random string used to sign login tokens |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary credentials |
| `MAIL_RELAY_URL`, `MAIL_RELAY_SECRET` | URL and shared secret of the Google Apps Script that sends e-mails |
| `GOOGLE_API_KEY` | Google API key with the Drive API enabled (folder synchronisation) |

> 🔒 `.env` is git-ignored. Secrets never go into the code or the repository.

**3. Create the database tables**

Open the Supabase **SQL Editor** and run the files of `supabase/migrations/` one by one, in alphabetical order. They are idempotent, so running one twice is safe.

**4. Start the API**

```bash
npm run dev
```

**5. Check that it works**

```bash
curl http://localhost:4000/health
```

A successful response means the API is ready. 🎉

---

## 📱 Frontend: installation and execution

### Prerequisites

- Node.js 20 or newer
- The **Expo Go** app on your Android phone (from the Play Store)
- A running backend (local or deployed)

### Step by step

**1. Install the dependencies** (at the repository root)

```bash
npm install
```

**2. Create the environment file**

Create a `.env` file at the repository root:

```env
EXPO_PUBLIC_API_URL=https://unilink-l5l4.onrender.com
EXPO_PUBLIC_ALLOWED_EMAIL_DOMAIN=supcom.tn
```

`EXPO_PUBLIC_API_URL` is the address of the API. The value above is the deployed server; use your own backend address if you run it yourself.

**3. Start Expo**

```bash
npx expo start -c --tunnel ngrok
```

**4. Open the app on your phone**

Scan the QR code with **Expo Go**. The app opens and connects to the API.

> 💡 If the tunnel drops, you can connect the PC and the phone to the same network (for example the phone's hotspot) and run `npx expo start -c` instead.

---

## 📦 Building the Android APK

The APK is built with **EAS Build** (Expo's free build service).

**1. Sign in to Expo**

```bash
npx eas-cli login
```

**2. Check `eas.json`**

```json
{
  "build": {
    "preview": {
      "distribution": "internal",
      "android": { "buildType": "apk" },
      "env": {
        "EXPO_PUBLIC_API_URL": "https://unilink-l5l4.onrender.com",
        "EXPO_PUBLIC_ALLOWED_EMAIL_DOMAIN": "supcom.tn"
      }
    }
  }
}
```

**3. Build**

```bash
npx eas-cli build -p android --profile preview
```

**4. Install**

When the build finishes, open the link or QR code on an Android phone, download the `.apk` file and install it (allow installation from this source if Android asks).

---

## 🔌 Frontend ↔ backend communication

The app and the API communicate through **two channels**.

### 1. REST over HTTPS (requests and responses)

Used for all classic actions: log in, list documents, book a ride, post a comment…

```http
GET /me/class
Authorization: Bearer <JWT>
```

- JSON in both directions
- The JWT is checked on every protected request
- Inputs are validated with **zod**
- On the app side, **TanStack Query** handles calls, cache and refresh

### 2. Socket.io (real time)

The connection stays open and the **server pushes** updates without being asked. Clients join *rooms*:

| Room | Used for |
|---|---|
| `user:<id>` | Personal notifications |
| `conv:<id>` | Messages of one conversation |
| `post:<id>` | Comments of one post |

### Example: booking a ride

```mermaid
sequenceDiagram
    autonumber
    participant App as 📱 App
    participant API as 🖥️ API
    participant DB as 🗄️ PostgreSQL
    participant Driver as 📱 Driver's app

    App->>API: POST /rides/:id/book (Bearer JWT)
    API->>API: Check token, validate request (zod)
    API->>DB: Transaction: lock ride, create booking, one seat less
    DB-->>API: Committed
    API->>DB: notify(): store the driver's notification
    API-->>Driver: Socket.io → room user:<id>
    API-->>App: 200 OK
    App->>App: TanStack Query refreshes the screen
```

---

## 🧠 Business logic in short

### 🔐 Accounts

1. Sign-up accepts only `@supcom.tn` addresses and a strong password.
2. A **6-digit code** is e-mailed. It is stored hashed, valid for 15 minutes, with 5 attempts.
3. The account is created **only after** the code is verified.
4. Login returns a **JWT** (30 days) stored in SecureStore.
5. Protections: 1 code per minute and 10 per hour, 3-step password reset, same answer whether or not an account exists.

### 📚 Documents and moderation

```mermaid
flowchart LR
    A["👩‍🎓 Student adds<br/>file or link"] --> B["⏳ Pending"]
    B --> C{"🛡️ Moderator"}
    C -- Approve --> D["✅ Published"]
    C -- Reject --> E["❌ Rejected"]
```

- **Trusted contributor** after 5 approved contributions
- **Duplicate detection** with a SHA-256 fingerprint of the file
- **Auto-hide** when a document gets 5 reports
- **Google Drive folders** synchronised every 6 hours

### 🚗 Carpooling

Booking a seat runs in a PostgreSQL transaction with `SELECT … FOR UPDATE`, so two students cannot take the last seat at the same time. Then `notify()` stores the notification and pushes it in real time.

---

## 🌐 API overview

The API exposes dozens of JSON endpoints grouped in nine families:

| Family | Examples of what it covers |
|---|---|
| 🔐 Auth &amp; profile | Sign-up, verification, login, password reset, profile |
| 📚 Documents | Levels, periods, subjects, contributions, votes, reports |
| 🛡️ Moderation | Review queue, structure editor, roles |
| 🚗 Carpooling | Rides and bookings |
| 🔑 Rent &amp; lost and found | Listings and requests |
| 🎉 Events | Creation and listing |
| 💬 Discussions | Posts and comments |
| ✉️ Messages | Conversations and messages |
| 🔔 Notifications | List, read status, push tokens |

Health check: `GET /health`.

---

## 🧪 Tests

Automated smoke tests call the **real API** end to end.

```bash
cd backend
# PowerShell
$env:TEST_EMAIL="your-test-account@supcom.tn"
$env:TEST_PASSWORD="the-account-password"
npm run smoke:docs
```

Checks covered by the documents test:

- ✅ `GET /health`
- ✅ `POST /auth/login`
- ✅ `GET /levels`
- ✅ `GET /levels/:id/periods`
- ✅ `GET /me/class`
- ✅ `GET /folder-tree`

The test credentials are read from environment variables and are never stored in the repository. The next steps of the test (contribution, approval, vote, deletion) need at least one subject in the database. The rest of the application was verified manually on a real phone with Expo Go and with the APK.

---

## 🔒 Security

- 🔑 No secret or service key in the mobile app (only public `EXPO_PUBLIC_*` values)
- 🔐 Passwords hashed with bcrypt, sessions with signed JWT
- 🚦 Rate limits on sensitive routes (verification codes, login)
- ✅ All inputs validated with zod
- 🔗 Signed, short-lived links for file access
- 🗄️ Supabase used only as a PostgreSQL database; authorisation is done by our own API

---

## ☁️ Deployment

| Service | Role |
|---|---|
| **Render** | Hosts the Node.js API (`backend` root directory, `/health` check) |
| **Supabase** | PostgreSQL database |
| **Cloudinary** | File and image storage |
| **UptimeRobot** | Pings `/health` every 5 minutes so the free Render server stays awake |
| **EAS Build** | Builds the Android APK |

Environment variables are configured in the Render dashboard, never in the code.

---

## 🛣️ Limitations and roadmap

**Current limitations**

- Free hosting: the first request after a long idle time can be slow
- Some e-mail providers may classify verification e-mails as junk
- Content depends on student contributions
- Android only for now

**Next steps**

- 🎓 Validate usage with students and extend Unilink to other schools
- 🔔 Push notifications and an official school sender address
- 🤝 Funding through partnerships and school support

---

<p align="center">
  <sub>© 2026 Unilink. All rights reserved.</sub>
</p>