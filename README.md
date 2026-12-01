# 🛡️ YouTube Blocker

**An AI-powered, parent-supervised YouTube access management system.**

YouTube Access Guardian is a digital-discipline platform designed to manage YouTube access through scheduled restrictions, school holiday detection, and AI-evaluated temporary access requests.

The goal is simple: make responsible screen-time management automatic, secure, and difficult to bypass.

> 🚧 **Project Status: In Development**
>
> Currently in the feasibility and architecture planning phase. Device enforcement and AI integrations have not yet been verified.

---

## 🎯 Project Goals

- Automatically restrict YouTube access according to a weekly schedule.
- Detect school holidays using the Gale Ranch Middle School calendar.
- Use AI to evaluate requests for temporary YouTube access.
- Provide a secure, parent-controlled administration system.
- Support multiple device platforms.
- Display a live weekly access schedule through GitHub Pages.

## 📅 Weekly Access Schedule

| Day       | YouTube Access   |
| :-------- | :--------------- |
| Monday    | 🔴 Blocked       |
| Tuesday   | 🔴 Blocked       |
| Wednesday | 🔴 Blocked       |
| Thursday  | 🔴 Blocked       |
| Friday    | 🟢 After 2:45 PM |
| Saturday  | 🟢 Unrestricted  |
| Sunday    | 🟡 Until 7:00 PM |

**Timezone:** America/Los_Angeles

School holidays can have customized access rules. AI recommends the appropriate rule, but a parent must approve it.

## 🤖 AI Access Requests

Users can submit natural-language requests through a local website.

For example:

> "I've finished my homework and would like 30 minutes to watch educational videos."

The AI evaluates requests using:

- Reason for the request.
- Homework completion (as reported by the user).
- School holiday status.
- Requested duration.
- Previous access requests.
- Recent temporary access history.
- Parent-defined policies.

Possible outcomes:

- **APPROVED:** Temporary access is granted.
- **DENIED:** Access remains restricted.

Approved exceptions automatically expire. The regular weekly schedule takes priority unless a parent has explicitly configured otherwise.

## 🏫 School Calendar Integration

Primary calendar source:

[Gale Ranch Middle School Calendar](https://grms.srvusd.net/Calendar/index.html)

The system is designed to identify:

- School holidays.
- School breaks.
- Non-student days.
- Other relevant calendar events.

AI-generated holiday recommendations require parent approval.

## 💻 Supported Platforms

Target platforms:

| Platform          | Target Support |
| ----------------- | -------------- |
| Windows           | Planned        |
| macOS             | Planned        |
| Chromebooks       | Planned        |
| Android phones    | Planned        |
| iPhones and iPads | Planned        |
| Android tablets   | Planned        |
| Smart TVs         | Planned        |

Actual enforcement depends on platform capabilities and supported integrations. Compatibility will be tested and documented individually.

## 🔐 Security Architecture

YouTube Access Guardian uses two permission levels:

**Parent Administrator**

- Modify permanent schedules.
- Approve holiday rules.
- Configure AI policies.
- Manage supported devices.
- Review request history.
- Revoke temporary access.

**Regular User**

- View access status.
- Submit access requests.
- View request decisions.
- Check temporary access expiration.

Security priorities include:

- Server-side authorization.
- Secure authentication.
- Protected administrator credentials.
- Audit logging.
- Automatic expiration of temporary exceptions.
- Conservative behavior when authorization or enforcement cannot be verified.

## 🏗️ Planned Architecture

The application is designed around separate components:

1. **Frontend:** Local web dashboard.
2. **Backend:** Secure application server.
3. **AI Engine:** Evaluates temporary access requests.
4. **Scheduling Engine:** Manages weekly restrictions.
5. **Holiday Integration:** Synchronizes school calendar events.
6. **Enforcement Engine:** Coordinates supported device restrictions.
7. **Administrator System:** Controls permissions and policies.
8. **GitHub Pages:** Publishes the read-only weekly schedule.

The AI decision engine and enforcement engine remain separate. AI recommendations alone cannot authorize changes to permanent restrictions.

## 🛠️ Development Roadmap

- [ ] Phase 1: Technical feasibility research.
- [ ] Phase 2: System architecture and database design.
- [ ] Phase 3: Parent-approved security architecture.
- [ ] Phase 4: Backend development.
- [ ] Phase 5: AI request evaluation.
- [ ] Phase 6: Weekly scheduling engine.
- [ ] Phase 7: School calendar integration.
- [ ] Phase 8: Local website development.
- [ ] Phase 9: GitHub Pages schedule.
- [ ] Phase 10: Device enforcement integrations.
- [ ] Phase 11: Security and reliability testing.
- [ ] Phase 12: Deployment.

## ⚠️ Important Limitations

This project is under development.

- Not all device platforms support centralized Google-account-based restrictions.
- Family Link has platform-specific limitations.
- GitHub Pages is informational and does not enforce restrictions.
- AI decisions must follow parent-defined policies.
- Device restrictions must be independently verified.

**The project will never claim that YouTube is blocked on a device unless the restriction has actually been verified.**

## 📜 Project Philosophy

YouTube Access Guardian is built around five principles:

1. Security over convenience.
2. Actual enforcement over appearance.
3. Parent authority over AI authority.
4. Transparency over false claims.
5. Reliability over unnecessary complexity.

---

**Built with the goal of making digital discipline smarter, safer, and more reliable.** 🛡️
