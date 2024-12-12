# E-Commerce Microservices Plattform

## Team: Alex, Andri

---

### Projektübersicht
Dieses Projekt entwickelt eine moderne E-Commerce-Plattform basierend auf einer Microservices-Architektur. Das Ziel ist es, essentielle Shopping-Funktionen bereitzustellen und dabei gängige Microservices-Patterns sowie Best Practices zu demonstrieren.

---

### Systemarchitektur

![image](https://github.com/user-attachments/assets/c7d0aca1-79c5-4623-bced-1d3524c91ed5)

#### Frontend
- Single Page Application mit React.
- Optimiertes, responsives Design für verschiedene Geräte.
- Kommunikation mit dem Backend erfolgt ausschließlich über das API Gateway.

#### Backend Services

##### API Gateway
- Zentraler Einstiegspunkt für Client-Anfragen.
- Routing zu den jeweiligen Microservices.
- Implementierung von Circuit-Breaker-Patterns.
- Load Balancing und Transformation von Anfragen/Antworten.

##### Service Discovery (Eureka)
- Automatische Registrierung der Services.
- Überwachung der Service-Gesundheit.
- Unterstützung für dynamisches Load Balancing und Service Discovery.

##### Auth Service
- Benutzerauthentifizierung.
- Erstellung und Validierung von JWT-Tokens.
- Rollenbasierte Zugriffskontrolle.
- Integration mit dem API Gateway zur Autorisierung.

#### Core Services

- **User Service**
  - Verwaltung von Benutzern.
  - Profil- und Adressmanagement.

- **Product Service**
  - Verwaltung des Produktkatalogs.
  - Produktsuche und Kategorisierung.
  - Preismanagement.

- **Cart Service**
  - Management des Warenkorbs.
  - Temporäre Speicherung von Daten.
  - Berechnung der Gesamtkosten.

- **Order Service**
  - Bearbeitung von Bestellungen.
  - Statusverfolgung und Historie.

---

### Infrastruktur

#### Datenbank
- Zentrale MySQL-Datenbank für alle Services.
- Eigene Schemas pro Service für logische Trennung.
- Gewährleistung einer konsistenten Datenhaltung.

#### Message Bus
- Apache Kafka für Event-Driven Architecture.
- Ermöglicht asynchrone Kommunikation zwischen Services.
- Event Sourcing für wichtige Geschäftsprozesse.

---

### Technologie-Stack

#### Frontend
- React.js
- TypeScript
- Tailwind CSS

#### Backend
- Spring Boot
- Spring Cloud
- Spring Data JPA
- Spring Security

#### Infrastruktur
- Docker & Docker Compose
- MySQL
- Apache Kafka
- Eureka Server
- Spring Cloud Gateway

---

### Entwicklungsprozess
- Git für die Versionskontrolle.
- GitLab für CI/CD-Pipelines.
- Wöchentliche Iterationen mit regelmäßigen Updates.
- Durchführung von Code Reviews.
- Dokumentation und Wissenssammlung im Projekt-Wiki.

---

### Timeline
- **Sprint 1 (05.12.2024):** Definition des Projekts & Einrichtung des Repositories.
- **Sprint 2 (12.12.2024):** Architekturskizze & Dokumentation im Wiki.
- **Finale Abgabe (16.01.2024):** Fertigstellung des Projekts.

