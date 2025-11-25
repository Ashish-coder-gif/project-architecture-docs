# Architecture Overview

This document provides a high-level overview of the project's structure and how the main components interact.
It includes navigation links so contributors can quickly jump between sections.

## Table of Contents
- [Purpose](#purpose)
- [Directory layout](#directory-layout)
- [Data flow](#data-flow)
- [Key components](#key-components)
- [Conventions](#conventions)
- [Troubleshooting](#troubleshooting)
- [Contacts](#contacts)

---

## Purpose
This section explains why the architecture exists and what readers should get from this document.

**Why read this:** quick orientation for maintainers and new contributors so they know where to make changes and where to add features.  
[⬆ Back to top](#architecture-overview)

---

## Directory layout
A high-level overview of the most important folders in this project:

- `src/` — Main application source code  
- `config/` — Environment and runtime config files  
- `routes/` — HTTP / API routing  
- `services/` — Business logic layer  
- `models/` — Database access layer  
- `tests/` — Unit and integration tests  
- `public/` — Static assets  
- `docs/` — Project documentation  

[See Data flow →](#data-flow) • [⬆ Back to top](#architecture-overview)

---

## Data flow
A simplified view of how data and requests travel through the system:

1. Client sends a request  
2. Router maps request to controller  
3. Controller calls services  
4. Services communicate with models  
5. Models read/write database  
6. Response returns to client  

See responsibilities in [Key components](#key-components).  
[⬆ Back to top](#architecture-overview)

---

## Key components
Core components in the architecture:

- **Router** — Entry point  
- **Controllers** — Orchestrate workflows  
- **Services** — Business logic  
- **Models** — Database layer  
- **Utils** — Shared helpers  
- **Tests** — Unit & integration testing  

[⬆ Back to top](#architecture-overview)

---

## Conventions
- Use consistent naming  
- Keep services small  
- Prefer environment-based config  
- Write tests for new logic  

[⬆ Back to top](#architecture-overview)

---

## Troubleshooting
- **Import errors:** update paths if folders were renamed  
- **Circular imports:** extract shared logic  
- **Config not loading:** check `.env`  
- **DB mismatch:** run migrations  

[⬆ Back to top](#architecture-overview)

---

## Contacts
Refer to maintainers in README or project documentation.

