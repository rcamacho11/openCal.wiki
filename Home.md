# openCal wiki

**A free, open source wall calendar for families and small teams.** openCal runs on a Raspberry Pi with a touchscreen and puts everyone's calendars on one screen, starting with Proton Calendar.

<p align="center"><img src="https://raw.githubusercontent.com/rcamacho11/openCal/main/docs/assets/readme/household-light.svg" alt="openCal week view for a household" width="100%"></p>

Start with the [README](https://github.com/rcamacho11/openCal/blob/main/README.md) for screenshots, diagrams and setup. These pages go deeper.

| Page | What it covers |
|---|---|
| [Purpose](Purpose) | Purpose |
| [Requirements](Requirements) | Requirements |
| [Plan](Plan) | Plan |
| [Build Plan](Build-Plan) | Build plan (version 1) |
| [Repository](Repository) | Repository |
| [Tech Stack](Tech-Stack) | Tech stack |
| [Devices](Devices) | Devices |
| [Frontend](Frontend) | Frontend |
| [Backend](Backend) | Backend |
| [Database](Database) | Database |
| [API](API) | API |
| [Auth](Auth) | Auth |
| [Integrations](Integrations) | Integrations |
| [Security](Security) | Security |
| [UI and UX](UI-and-UX) | UI and UX |
| [Design](Design) | Design |
| [Deployment](Deployment) | Deployment |
| [Testing](Testing) | Testing |
| [Decisions](Decisions) | Decisions |
| [Diagrams](Diagrams) | ERD, UML, DFDs and flows, exported from draw.io |

## Principles

- **Free and open.** No subscription and no openCal cloud. Calendar data stays between the device and your calendar service.
- **Secrets stay secret.** Share links and tokens are never logged, returned by the API, shown in the UI or put in error messages.
- **Local by default.** The server listens on `127.0.0.1` unless LAN admin is turned on with pairing.
- **Read-only keeps working.** Writing to a calendar service is opt-in and fails safe.
- **Proton passwords live in memory only.** Used during sign-in, never stored, logged or returned.
