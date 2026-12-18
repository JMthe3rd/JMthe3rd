# Hi, I'm Julius Marecek 👋

[English](#english) · [Deutsch](#deutsch)

## English

### About me

**Backend development from Vienna, Austria · Python · Django · REST APIs**

I build backends for web applications, with a focus on data models,
authentication, access control and clear API behavior.

Through my training at **Developer Akademie**, I have worked on projects
ranging from collaborative task management to video processing and
AI-assisted quiz generation. My work includes implementing the backend,
connecting it to the supplied frontend, writing automated tests and
preparing applications for deployment.

### Technologies

| Area | Technologies |
| --- | --- |
| Backend & APIs | Python, Django, Django REST Framework |
| Databases | PostgreSQL, SQLite |
| Deployment | Docker, Docker Compose, Gunicorn, Nginx |
| AI & media | Gemini, Whisper, FFmpeg |
| Background jobs & tooling | Redis, RQ, Git, GitHub |

### Selected projects

#### 🛍️ [Coderr — Service marketplace backend](https://github.com/JMthe3rd/Coderr-Backend)

A REST API for a marketplace where service providers publish offers and
customers place orders and write reviews.

- Token authentication, user profiles and image uploads
- Service offers with multiple package tiers
- Role-based permissions for orders and reviews
- Automated API tests and deployment to a Linux host

**Built with:** Python · Django · Django REST Framework · SQLite

[Try a public API endpoint](https://jmthe3rd-002-site1.ktempurl.com/api/base-info/)

#### 📋 [KanMind — Collaborative task management](https://github.com/JMthe3rd/kanmind-backend)

A backend for shared boards, tasks and comments, with access rules based
on ownership, membership and individual responsibilities.

- Boards with owners and members
- Tasks with assignees and reviewers
- Comments and personal task overviews
- Permission checks for reading, updating and deleting resources

**Built with:** Python · Django · Django REST Framework · SQLite

#### 🧠 [Quizly — Quiz generation from YouTube videos](https://github.com/JMthe3rd/quizly-backend)

A backend that turns YouTube video content into quizzes using audio
transcription and AI-assisted question generation.

- Ten multiple-choice questions with four answer options per quiz
- Whisper and Gemini integration
- Account authentication with access and refresh cookies
- API endpoints for managing a user's own quizzes

**Built with:** Python · Django REST Framework · Whisper · Gemini · FFmpeg

#### 🎬 [Videoflix — Video platform backend](https://github.com/JMthe3rd/Videoflix-Backend)

A backend for a video platform, combining account management, video
processing and streaming with background jobs.

- Email activation and password reset workflows
- JWT authentication using HttpOnly cookies
- FFmpeg video processing and HLS streaming
- Background jobs with Redis and RQ
- A Docker Compose stack with PostgreSQL, Gunicorn and Nginx

**Built with:** Python · Django REST Framework · PostgreSQL · Redis · Docker · FFmpeg

### How I approach development

- Design understandable APIs and data models
- Enforce permissions on the backend
- Test both successful workflows and error cases
- Document how to run and explore each project

### Current focus

I am preparing to complete my backend training and deepening my knowledge
of deployment, frontend/backend integration and running web applications.

*These learning projects are based on assignments from Developer Akademie.
My contribution focuses on backend implementation; the accompanying course
frontends and designs were provided by the academy.*

[Read in German](#deutsch)

---

## Deutsch

### Über mich

**Backend-Entwicklung aus Wien · Python · Django · REST APIs**

Ich entwickle Backends für Webanwendungen und beschäftige mich besonders
mit Datenmodellen, Authentifizierung, Zugriffsrechten und klar definierten
Schnittstellen.

Im Rahmen meiner Ausbildung bei der **Developer Akademie** habe ich Projekte
von gemeinsamer Aufgabenverwaltung über Videoverarbeitung bis zur
KI-gestützten Quizgenerierung umgesetzt. Dazu gehören die Implementierung
der Backends, die Verbindung mit den bereitgestellten Frontends,
automatisierte Tests und die Vorbereitung für das Deployment.

### Technologien

| Bereich | Technologien |
| --- | --- |
| Backend & APIs | Python, Django, Django REST Framework |
| Datenbanken | PostgreSQL, SQLite |
| Bereitstellung | Docker, Docker Compose, Gunicorn, Nginx |
| KI & Medien | Gemini, Whisper, FFmpeg |
| Hintergrundaufgaben & Werkzeuge | Redis, RQ, Git, GitHub |

### Ausgewählte Projekte

#### 🛍️ [Coderr — Backend für einen Dienstleistungsmarktplatz](https://github.com/JMthe3rd/Coderr-Backend)

Eine REST API für eine Plattform, auf der Anbieter Dienstleistungen
veröffentlichen und Kunden Bestellungen aufgeben sowie Bewertungen
verfassen können.

- Token-Authentifizierung, Benutzerprofile und Bild-Uploads
- Angebote mit verschiedenen Leistungspaketen
- Rollenabhängige Berechtigungen für Bestellungen und Bewertungen
- Automatisierte API-Tests und Bereitstellung auf einem Linux-Host

**Technik:** Python · Django · Django REST Framework · SQLite

[Öffentlichen API-Endpunkt ausprobieren](https://jmthe3rd-002-site1.ktempurl.com/api/base-info/)

#### 📋 [KanMind — Gemeinsame Aufgabenverwaltung](https://github.com/JMthe3rd/kanmind-backend)

Ein Backend für gemeinsame Boards, Aufgaben und Kommentare. Die
Zugriffsregeln berücksichtigen Eigentümer, Mitglieder und persönliche
Zuständigkeiten.

- Boards mit Eigentümern und Mitgliedern
- Aufgaben mit zugewiesenen Personen und Reviewern
- Kommentare und persönliche Aufgabenübersichten
- Berechtigungsprüfungen für Lesen, Bearbeiten und Löschen

**Technik:** Python · Django · Django REST Framework · SQLite

#### 🧠 [Quizly — Quizgenerierung aus YouTube-Videos](https://github.com/JMthe3rd/quizly-backend)

Ein Backend, das Videoinhalte mithilfe von Audiotranskription und
KI-gestützter Fragenerstellung in Quizze umwandelt.

- Zehn Multiple-Choice-Fragen mit jeweils vier Antwortmöglichkeiten
- Anbindung von Whisper und Gemini
- Benutzeranmeldung mit Access- und Refresh-Cookies
- API-Endpunkte zur Verwaltung der eigenen Quizze

**Technik:** Python · Django REST Framework · Whisper · Gemini · FFmpeg

#### 🎬 [Videoflix — Backend für eine Videoplattform](https://github.com/JMthe3rd/Videoflix-Backend)

Ein Backend für eine Videoplattform mit Benutzerverwaltung,
Videoverarbeitung, Streaming und Hintergrundaufgaben.

- E-Mail-Aktivierung und Passwort-Zurücksetzung
- JWT-Authentifizierung über HttpOnly-Cookies
- Videoverarbeitung mit FFmpeg und HLS-Streaming
- Hintergrundaufgaben mit Redis und RQ
- Docker-Compose-Umgebung mit PostgreSQL, Gunicorn und Nginx

**Technik:** Python · Django REST Framework · PostgreSQL · Redis · Docker · FFmpeg

### Was mir bei der Entwicklung wichtig ist

- Verständliche Schnittstellen und nachvollziehbare Datenmodelle
- Berechtigungen, die im Backend durchgesetzt werden
- Tests für typische Abläufe und Fehlerfälle
- Dokumentation zum Starten und Erkunden der Projekte

### Aktueller Schwerpunkt

Ich bereite den Abschluss meiner Backend-Ausbildung vor und vertiefe dabei
Deployment, die Verbindung von Frontend und Backend sowie den Betrieb von
Webanwendungen.

*Die Lernprojekte basieren auf Aufgabenstellungen der Developer Akademie.
Mein Beitrag liegt in der Umsetzung der Backends. Die zugehörigen
Kurs-Frontends und Designs wurden von der Akademie bereitgestellt.*

[Zur englischen Version](#english)
