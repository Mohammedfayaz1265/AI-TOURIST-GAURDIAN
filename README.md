# 🌍 AI TOURIST GUARDIAN
![Uploading image.png…]()


### Everything You Need. One Trusted Platform.

**An AI-powered, safety-focused tourism platform | Team TECH FUSION**

AI TOURIST GUARDIAN is a smart tourism safety platform designed to make tourist journeys safer, more connected, and easier to manage. It aims to bring tourist identity and consent management, trip assistance, emergency workflows, AI-powered support, and tourism services into one connected ecosystem.

Our goal is to use technology to improve tourist safety while supporting better coordination between tourists and tourism stakeholders.

---

## 🚀 Project Overview

Tourists often depend on multiple applications and disconnected services for travel information, accommodation, navigation, and emergency assistance.

During unfamiliar journeys, accessing reliable information and getting appropriate assistance can become challenging.

**AI TOURIST GUARDIAN aims to address these challenges** through a centralized, intelligent tourism safety ecosystem.

### 🎯 Our Mission

To create a safer and more connected tourism experience through artificial intelligence, secure information management, and coordinated emergency assistance.

---

## ✨ Key Features

### 1. 🔐 Tourist Identity & Authentication

- Firebase Authentication infrastructure.
- Separate national and international tourist roles.
- Tourist profile and safety information foundation.
- Consent-based collection and management of personal information.
- Role-based access permissions.

### 2. 🛡️ Privacy & Consent Management

- Granular consent controls across seven privacy dimensions.
- Consent withdrawal support.
- Audit trail for consent-related actions.
- Controlled access to sensitive tourist information.

### 3. 🤖 AI-Powered Assistance

- Server-side Gemini AI integration.
- AI chat API.
- AI-assisted incident summarization.
- Server-side API architecture to keep AI credentials away from the client.

### 4. 🚨 SOS Emergency Workflow

- Internal emergency incident creation in Firestore.
- Five-second SOS cancellation countdown.
- Incident management foundation.
- Emergency workflow designed for future responder coordination.

**Important:** External police and ambulance dispatch through 112 is not connected in the current development sandbox. The application creates internal incidents; it does not currently dispatch emergency services.

### 5. 👥 Multi-Role System

The platform includes eight system roles:

| Role                  | Purpose                                     |
| --------------------- | ------------------------------------------- |
| National Tourist      | Tourist services for domestic travellers    |
| International Tourist | Tourist services for international visitors |
| Tourism Authority     | Tourism administration                      |
| Event Organizer       | Event-related coordination                  |
| Security / Police     | Security workflow                           |
| Medical Responder     | Medical response workflow                   |
| Hotel                 | Accommodation-related workflow              |
| Administrator         | Platform administration                     |

A persona sandbox allows evaluators to inspect role-specific experiences and permissions.

### 6. 🧾 Tourist Safety Passport Foundation

- Tourist safety readiness information.
- Safety status index.
- Emergency contact linkage.
- Verified credential status foundation.

### 7. 📋 Audit & System Monitoring

- Audit logging for important actions.
- System health endpoint.
- Integration adapter registry.
- Backend monitoring foundation.

### 8. 🗺️ Future Tourism Intelligence

Planned capabilities include:

- Trip management and geolocation.
- Maps, geofencing, and safer-route calculation.
- Real-time safety alerts.
- Crowd-density analysis.
- Machine-learning-based crowd prediction.
- Tourism stakeholder dashboards.

---

## 🏗️ Technology Stack

| Component            | Technology                            |
| -------------------- | ------------------------------------- |
| Frontend             | React 19                              |
| Programming Language | TypeScript                            |
| Build Tool           | Vite                                  |
| Styling              | Tailwind CSS 4                        |
| Backend              | Node.js and Express                   |
| Authentication       | Firebase Authentication               |
| Database             | Google Cloud Firestore                |
| AI Integration       | Google Gemini 2.5 Flash               |
| Maps / GIS           | Vector GIS and Map Engine integration |
| Icons                | Lucide React                          |
| Animations           | Motion                                |
| Version Control      | Git and GitHub                        |

---

## 🧩 System Architecture

The project follows a full-stack architecture:

```text
             TOURIST / EVALUATOR
                     |
                     v
              REACT FRONTEND
                     |
                     v
              EXPRESS SERVER
                     |
          +----------+----------+
          |          |          |
          v          v          v
       FIREBASE    GEMINI AI   API ADAPTERS
       SERVICES    SERVICES   & INTEGRATIONS
          |          |          |
          v          v          v
       FIRESTORE   AI CHAT    EXTERNAL
       DATABASE    & SUMMARY  SERVICES
          |
          v
      AUDIT LOGS
          |
          v
   ROLE-BASED WORKFLOWS
```

---

## 🔒 Security & Privacy

Tourist information can include sensitive identity, travel, and location details. Security and privacy are therefore important design considerations.

The project includes or is designed around:

- Firebase Authentication.
- Role-based and attribute-based access control.
- Firestore security rules.
- Consent-based data management.
- Server-side handling of AI API credentials.
- Audit logging.
- Controlled access to sensitive information.

Government identity verification and emergency-service integrations require official authorization before production use.

---

## 📊 Development Status

AI TOURIST GUARDIAN is being developed in multiple phases.

### Completed — Phase 1

- Firebase Authentication and Cloud Firestore provisioning.
- Firestore security rules deployment.
- Backend server with Express and Vite integration.
- API health-check endpoint.
- Integration adapter registry.
- Audit logging service.
- Server-side Gemini AI integration.
- Eight role-based system personas.
- Persona sandbox for evaluation.
- Privacy and consent management foundation.
- Tourist Safety Passport foundation.
- Internal SOS incident creation with cancellation countdown.

### Upcoming Development

| Phase   | Planned Development                                 |
| ------- | --------------------------------------------------- |
| Phase 2 | National and international tourist onboarding       |
| Phase 3 | Trip management, document vault, hotel verification |
| Phase 4 | Maps, geolocation, geofencing, safer routes         |
| Phase 5 | Live safety alerts and broadcasts                   |
| Phase 6 | Crowd analytics and ML-based prediction             |
| Phase 7 | Dedicated stakeholder dashboards                    |
| Phase 8 | Incident escalation and responder coordination      |

### External Integration Status

| Integration                               | Status                  |
| ----------------------------------------- | ----------------------- |
| Google Cloud Firestore                    | Connected               |
| Firebase Authentication                   | Connected               |
| Google Gemini 2.5 Flash                   | Connected — server-side |
| Vector GIS / Map Engine                   | Connected               |
| Official government document verification | Pending authorization   |
| State emergency 112 dispatch              | Pending authorization   |
| SMS alert gateway                         | Pending authorization   |

*The status above reflects the repository's documented development state. Actual service availability depends on configuration, testing, provider access, and authorization.*

---

## ⚙️ Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js
- Bun package manager
- Firebase project
- Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Mohammedfayaz1265/AI-TOURIST-GAURDIAN.git
```

### 2. Open the Project

```bash
cd [AI-TOURIST-GAURDIAN](https://ai-tourist-gaurdian.vercel.app/)
```

### 3. Install Dependencies

```bash
bun install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root using the example configuration:

```bash
cp .env.example .env
```

Add your own valid credentials to the relevant variables in `.env`, such as:

- `GEMINI_API_KEY`
- Firebase configuration values
- `GOOGLE_MAPS_API_KEY`, if required
- Other provider credentials for integrations you intend to enable

**Never upload your real `.env` file, API keys, passwords, or private credentials to GitHub.**

### 5. Start the Development Server

```bash
bun run dev
```

### 6. Build the Project

```bash
bun run build
```

### 7. Start the Production Build

```bash
bun run start
```

---

## 👥 Team TECH FUSION

**Six members. One vision. One shared learning experience.**

| Team Member    | Responsibility                                 |
| -------------- | ---------------------------------------------- |
| MOHAMMED FAYAZ | Team Leader – Technical Approach & Development |
| HARSHITHA      | Idea & Proposed Solution                       |
| MASTHAN VALI   | User Journey & Emergency Flow                  |
| MAHIMA         | Feasibility, Risk Analysis & Mitigation        |
| SRUTHI         | Impact & Benefits                              |
| SRISANTH       | Research & Core Design Principles              |

---

## 📚 Our Smart India Hackathon Journey

Building AI TOURIST GUARDIAN as Team TECH FUSION gave us an opportunity to work on a real-world problem in a time-bound environment.

Throughout this journey, we learned:

- Technical problem-solving and debugging.
- Team leadership and responsibility.
- Collaboration and communication.
- Time management under tight deadlines.
- Managing pressure and supporting teammates.
- Turning an idea into a structured technical solution.

We learned that building a meaningful project takes more than writing code. It requires research, planning, patience, teamwork, and continuous improvement.

---

## 🔮 Future Scope

Our vision is to expand AI TOURIST GUARDIAN into a comprehensive tourism safety ecosystem through:

- AI-based crowd-density forecasting.
- Intelligent crowd-risk analysis.
- Safer-route recommendations.
- Authorized tourist-police integration.
- Official passport and visa verification services.
- Real-time emergency responder coordination.
- Verified hotel and accommodation partnerships.
- Multilingual AI travel assistance.
- Offline emergency information access.
- Integration with tourism authorities and event organizers.

---

## 🌟 Our Vision

We believe technology can make tourism safer, smarter, and more accessible.

AI TOURIST GUARDIAN aims to connect tourists, technology, and tourism stakeholders through one trusted platform.

**AI TOURIST GUARDIAN — Everything You Need. One Trusted Platform.**

**Built with teamwork, innovation, and continuous learning by Team TECH FUSION.**

---

## 🔗 Project Links

- **GitHub Repository:** [https://github.com/Mohammedfayaz1265/AI-TOURIST-GAURDIAN](https://github.com/Mohammedfayaz1265/AI-TOURIST-GAURDIAN)
- **Live Application:** [https://ai-tourist-gaurdian.vercel.app/](https://ai-tourist-gaurdian.vercel.app/)

---

## ⭐ Support

If you find this project interesting, consider giving the repository a star ⭐ and sharing your feedback.

Your suggestions can help us improve the platform.

---

### Made with ❤️ by Team TECH FUSION

`#AITouristGuardian` `#SmartIndiaHackathon` `#SIH` `#TourismTechnology` `#ArtificialIntelligence` `#StudentInnovation`
