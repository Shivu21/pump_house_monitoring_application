# Pump House Monitoring Application (Web to Flutter Migration)

This project is a full migration of an existing web-based pump-house operations platform into a Flutter mobile application.  
The objective was not just UI replication, but rebuilding the workflow for mobile-first performance, real-time telemetry, offline continuity, and field usability.

---

## Migration Context

### What was migrated

- Operational monitoring workflows from web application to Android/iOS Flutter app
- Location-level infrastructure visibility for multiple pump houses
- Hardware control and command auditing capabilities
- Report filtering and export workflows for operational analysis

### Why Flutter migration

- Single cross-platform codebase for field teams
- Better mobile UX and responsive layouts than web wrapper approaches
- Native device integration for storage, sharing, and performance
- Improved reliability in low-connectivity industrial environments

---

## My Role

Acted as Architect Flutter Software Engineer and led:

- End-to-end app architecture design
- Feature-by-feature migration from web workflows
- State management and navigation wiring
- API, WebSocket, and offline synchronization integration
- Report generation/export implementation
- Stability, reliability, and offline-focused testing strategy

---

## Step-by-Step App Wiring (Starting from `lib/main.dart`)

### Step 1: App bootstrap (`main.dart`)

- Application starts with `runApp(MyApp())`
- `MultiProvider` is configured as global dependency injection/state container
- Core providers are registered at root:
  - `AuthProvider`
  - `LocationProvider`
  - `CommandProvider`
  - `LogProvider`
  - `WebSocketProvider`
  - `FlowMeterProvider`
  - `PiezoMeterProvider`
- `MaterialApp` is wired with:
  - centralized `AppRoutes.navigatorKey`
  - `initialRoute` as splash
  - `onGenerateRoute` for typed route handling

### Step 2: Startup gate (`SplashScreen`)

- Splash screen calls `AuthProvider.checkLoginStatus()`
- Auth state is restored from persisted secure/local storage
- After splash delay, route decision is made:
  - authenticated user -> `home-overview`
  - unauthenticated user -> `login`

### Step 3: Route orchestration (`AppRoutes`)

- All major routes are centralized in one router
- Argument-sensitive routes validate payload types (for example location and command detail screens)
- Invalid route arguments fail safely through explicit error route

### Step 4: Home orchestration (`HomeOverviewScreen`)

- Dashboard-level shell for logged-in user
- Loads app metadata (version/build), initializes refresh behavior, and starts real-time wiring
- Calls `LocationProvider` refresh methods for live location snapshots
- Triggers `WebSocketProvider` connection initialization
- Exposes location cards and status summaries used to navigate into operational modules

### Step 5: State to data flow (Providers -> Services -> Models)

- Providers own UI-state, loading flags, filters, and user actions
- Services handle API/WebSocket/storage logic
- DTO/domain models normalize backend payloads into app-specific structures
- Repositories are used in selected modules to keep data access centralized

### Step 6: Data access layer (`ApiService`, storage, sync)

- `ApiService` handles authenticated requests via Dio
- Token is injected through interceptors for protected endpoints
- Error mapping standardizes timeout/network/API failure behavior
- Local persistence is handled with SQLite (`DatabaseHelper`)
- Offline queue + sync engine processes pending commands and cache reconciliation

### Step 7: Real-time layer (`WebSocketService` + `WebSocketProvider`)

- Location-based WebSocket connection lifecycle
- Heartbeat, reconnect strategy, and stream fan-out into provider state
- Hardware events mapped into pump/valve/tank/alert updates
- UI remains responsive to incoming telemetry and status transitions

### Step 8: Feature modules wired from the shell

- Location monitoring and hardware detail screens
- Command listing/history and trigger workflows
- Reports hub with separate report pipelines:
  - hardware logs
  - flow meter reports
  - piezo meter reports

### Step 9: Report processing and export

- Filter panels drive query criteria (date, hardware/device, command, status)
- Provider-driven fetch and search pipelines update result lists
- Export/share implemented for:
  - PDF
  - Excel

### Step 10: Reliability and test foundation

- Offline mode data persistence tests
- Command queue lifecycle tests
- Domain model serialization tests
- Conflict resolution model support in enhanced sync path

---

## Core Engineering Deliverables

### 1) Authentication and Session Control

- Secure login integration and credential lifecycle
- Startup-time session restoration
- Password update and logout routing cleanup

### 2) Location and Hardware Monitoring

- Live location list with online/offline classification
- Hardware summary and detail retrieval by location/hardware type
- Status-aware visualization for field operations

### 3) Command and Control Workflows

- Command retrieval and detail view support
- Trigger-command API integration
- Offline command queue buffering and replay support

### 4) Reporting and Operational Analytics

- Hardware activity reports with advanced filtering/search
- Flow meter report workflows and device-specific filtering
- Piezo meter report workflows and level/status interpretation
- Export + sharing flows (PDF/Excel) suitable for operations handoff

### 5) Offline-First and Sync Intelligence

- SQLite cache for critical entities
- Pending command queue with retries
- Periodic and connectivity-triggered synchronization
- Conflict detection structures and resolution options

---

## Architecture Summary

The system is built with layered, maintainable Flutter architecture:

- **Presentation Layer**: screens and reusable widgets
- **State Layer**: provider-based feature state orchestration
- **Service Layer**: API/WebSocket/storage/connectivity implementations
- **Repository Layer**: abstraction of selected data domains
- **Domain Layer**: strong models for hardware, reports, and sync entities

This design makes future migration phases easier (new hardware classes, additional report types, and deeper command automation).

---

## Technology Stack

- Flutter, Dart
- Provider (`ChangeNotifier`) for app state
- Dio + HTTP for REST integration
- WebSocket channel for real-time events
- SQLite (`sqflite`) and local preferences/secure storage
- PDF/Printing/Excel/Share for report distribution
- Connectivity handling for offline/online transition logic
- Flutter test + `sqflite_common_ffi` for offline-related tests

---

## Business/Resume Impact

This project demonstrates successful conversion of a web operations product into a production-style Flutter mobile platform with:

- real-time infrastructure monitoring
- resilient offline command handling
- report-ready operational exports
- scalable modular architecture for industrial use cases

---

## Resume Summary (Short Form)

Converted a web-based pump-house monitoring system into a Flutter mobile application, architecting provider-based state management, route-driven module composition, secure API integration, WebSocket telemetry, offline command queueing, intelligent synchronization, and exportable analytics reports (PDF/Excel) for field operations.

---

## Repository Note

This repository is intentionally documentation-focused for portfolio and resume linking, and avoids exposing proprietary implementation details from the production codebase.
