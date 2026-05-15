# Technical Documentation ⚙️

Welcome to the SpaceMate Technical Documentation.  
This section provides an overview of the system’s technical foundations, including architecture, program structure and supporting diagrams.

---
# SpaceMate — Technical Documentation

> Single-operator JavaFX desktop application for managing the onboarding workflow of space tourists.
> A Process Manager guides each customer through registration, medical examinations, specialist consultations, space training, and final clearance for flight.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Design Patterns](#design-patterns)
3. [Package Structure](#package-structure)
4. [System Interactions](#system-interactions)
5. [Frontend Structure](#frontend-structure)
6. [Program Workflow](#program-workflow)
7. [Entity-Relationship Diagram](#entity-relationship-diagram)
8. [UML Diagrams](#uml-diagrams)
   - [Class Diagram — Architecture Overview](#class-diagram--architecture-overview)
   - [Class Diagram — Data Model](#class-diagram--data-model-detailed)
   - [Class Diagram — Service & Repository Layer](#class-diagram--service--repository-layer-detailed)
   - [Sequence Diagram — Single Appointment Cycle](#sequence-diagram--single-appointment-cycle)
   - [Sequence Diagram — Full Onboarding Overview](#sequence-diagram--full-onboarding-overview)
   - [State Diagram — Customer Onboarding Lifecycle](#state-diagram--customer-onboarding-lifecycle)

---

## Architecture Overview

We structured the application as a strict layered architecture where dependencies only point downward. No lower layer ever references a higher one, which keeps the layers independently testable and replaceable.

**Dependency hierarchy:**

- `SpaceMateApp` (composition root) creates and wires all objects
  - `OnboardingOrchestrator` (single UI entry point) receives all service dependencies
    - Services (`SchedulingService`, `MedicalService`, `IndemnityService`, `TrainingService`, `ResourceAssignmentService`, `RegistrationService`, `RefusalHandler`)
    - External service interfaces used by orchestrator directly (`AppointmentCommunicationService`, `AppointmentSimulator`, `AppointmentReportService`)
    - External service interfaces used by services (`DocumentAnalysisService` via `RegistrationService`)
      - Repository interfaces (storage abstraction)
        - `InMemory*` implementations (HashMap-based)

**Key architectural decisions:**

- **Composition Root**: All `new` calls for services live exclusively in `SpaceMateApp`. Everything else receives its dependencies through constructors. We chose this approach because it makes the entire dependency graph visible in one place and simplifies testing.
- **Interface-based boundaries**: Customer communication, document analysis, appointment simulation, and reporting are all behind interfaces. The `mock/` sub-package provides simulated implementations for the prototype. If we ever needed real integrations (email, AI API), only the mock classes would change — no business logic touched.
- **Process Manager pattern**: The `OnboardingOrchestrator` coordinates the multi-step onboarding workflow without containing the logic of any single step. It delegates each concern to a dedicated service, keeping responsibilities clearly separated.

---

## Design Patterns

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Observer** | `OnboardingOrchestrator` → `OnboardingEventListener` | Decouples business logic from UI. The orchestrator fires events; `MainController` listens and refreshes the view — neither knows about the other's internals. |
| **Strategy** | `AppointmentTypeStaffResolver` interface | Encapsulates how appointment types map to qualified staff. The resolution algorithm can be swapped without touching `SchedulingService`. |
| **Repository** | All `*Repository` interfaces | Abstracts storage behind interfaces. The current `InMemory*` implementations could be replaced with JDBC without modifying any service class. |
| **Factory** | `*Factory` interfaces + `Default*Factory` classes | Centralises object creation so that domain objects are constructed consistently. Only the composition root instantiates factories. |
| **Inheritance (Layer Supertype)** | `AbstractStaff`, `AbstractResource` | Provides shared base state for the Staff and Resource hierarchies. Subclasses (`Doctor`, `Specialist`, `Trainer` / `Room`, `Equipment`) inherit common fields while services program against the interface. |

---

## Package Structure

| Package | Responsibility |
|---------|----------------|
| `app` | Entry point (`Main`, `SpaceMateApp`) and simulation infrastructure (`SimulatedClock`, `SimulationConfig`). All dependency wiring happens here. |
| `model` | Pure domain objects and enums. No business logic — only data holders and enum-driven metadata (e.g., `AppointmentType` carries the required role, stage transitions, and resource profile). |
| `repository` | Storage interfaces. Sub-package `inmemory/` contains the `HashMap`-based implementations. |
| `factory` | Factory interfaces and their default implementations for creating domain objects. |
| `service` | One service per business concern. Sub-package `mock/` contains simulated external services (customer communication, document analysis, appointment reports). |
| `orchestration` | `OnboardingOrchestrator` coordinates services and fires `OnboardingEvent`s to registered listeners. |
| `ui` | JavaFX controllers and dialogs. `MainController` implements `OnboardingEventListener`. `WeekCalendarView` provides the drag-and-drop scheduling calendar. |

---

## System Interactions

All communication between layers follows a unidirectional call chain. The UI always goes through the orchestrator — it never calls a service directly. The following component diagram visualises this:

```mermaid
graph TD
    subgraph UI["UI Layer"]
        MC[MainController]
        WCV[WeekCalendarView]
        Dialogs[Dialogs & Popovers]
    end

    subgraph Orchestration["Orchestration Layer"]
        OO[OnboardingOrchestrator]
    end

    subgraph Services["Service Layer"]
        SS[SchedulingService]
        MS[MedicalService]
        IS[IndemnityService]
        TS[TrainingService]
        RAS[ResourceAssignmentService]
        RS[RegistrationService]
    end

    subgraph MockServices["External Service Interfaces"]
        ACS[AppointmentCommunicationService]
        AS[AppointmentSimulator]
        DAS[DocumentAnalysisService]
        ARS[AppointmentReportService]
    end

    subgraph Repositories["Repository Layer"]
        RI[Repository Interfaces]
        IM[InMemory Implementations]
    end

    MC -->|"method calls"| OO
    WCV -->|"drag events"| MC
    Dialogs -->|"user input"| MC
    OO -.->|"OnboardingEvent"| MC

    OO -->|"delegates"| SS
    OO -->|"delegates"| MS
    OO -->|"delegates"| IS
    OO -->|"delegates"| TS
    OO -->|"delegates"| RAS
    OO -->|"delegates"| RS
    OO -->|"delegates"| ACS
    OO -->|"delegates"| AS
    OO -->|"delegates"| ARS

    RS -->|"uses"| DAS
    SS --> RI
    MS --> RI
    IS --> RI
    TS --> RI
    RAS --> RI
    RS --> RI
    ACS --> RI
    DAS --> RI
    ARS --> RI

    RI --> IM
```

**Data flow example — scheduling an appointment via drag-and-drop:**

1. `WeekCalendarView` detects the drop → calls the `DragScheduleHandler` callback on `MainController`
2. `MainController` calls `OnboardingOrchestrator.scheduleAppointmentByDrag(customerId, staffId, start, end, type)`
3. The orchestrator delegates to `SchedulingService.scheduleByDrag()` which finds the matching time slot and creates the appointment
4. The orchestrator fires `OnboardingEvent(APPOINTMENT_SUGGESTED, customer)`
5. `MainController.onEvent()` picks up the event and refreshes the calendar and customer list

Resources are auto-assigned later, only when the customer **confirms** the appointment — not at scheduling time.

The UI never polls for changes. All updates are driven by event types.

---

## Frontend Structure

We built the entire UI in code (no FXML) to keep layout logic close to the event handling. All classes live in the `ui` package.

| Class | Role |
|-------|------|
| `MainController` | Root layout coordinator. Implements `OnboardingEventListener` to receive all business events and route them to UI updates. Builds the left sidebar (customer list, filters, action buttons) and right content area (calendar). |
| `WeekCalendarView` | Custom `BorderPane` that renders a weekly staff calendar with half-hour granularity. Supports drag-and-drop scheduling through a `DragScheduleHandler` callback. Appointment blocks are colour-coded by status. |
| `AppointmentDetailPopover` | Popup shown when clicking an appointment block. Shows metadata, assigned resources (with inline reassignment), attached documents, and action buttons (Send, Cancel, Remind). |
| `DocumentListPopover` | Popup listing all documents for a customer, grouped by category. |
| `DocumentContentDialog` | Modal dialog for viewing the full text content of a document. |
| `MedicalResultDialog` | Modal for entering medical examination results (specialist area pass/fail, flight eligibility, remarks). |
| `ScheduleAppointmentDialog` | Modal for manually scheduling an appointment (type selection, staff assignment, time slot picking). |
| `CustomerSpawner` | Generates randomised test customers with realistic names and language preferences for demo purposes. |
| `DataSeeder` | Populates the application with initial staff, time slots, resources, and availability windows on startup. |

**Interaction patterns:**

- **Drag-and-drop**: The user drags a customer chip from the sidebar onto a calendar slot. `WeekCalendarView` resolves the drop coordinates to a `(staffId, dateTime)` pair, invokes the `DragScheduleHandler`, and `MainController` forwards the call to the orchestrator.
- **Popover lifecycle**: Clicking an appointment block opens `AppointmentDetailPopover`. It auto-hides on outside click, but temporarily disables auto-hide while a `ComboBox` inside the popover is open (otherwise selecting a dropdown option would dismiss the whole popover).
- **Event-driven refresh**: Every UI update is triggered by an `OnboardingEvent`. `MainController.onEvent()` decides which panels to refresh based on event type and customer ID.

---

## Program Workflow

The onboarding process follows a fixed pipeline with conditional branching depending on medical results and customer decisions:

1. **Registration** — Customer is registered, a questionnaire is sent and analysed by the AI services (generating legal, medical, and trainer reports).
2. **Initial Medical** — Scheduled, proposed to the customer, then simulated. The result determines which specialist areas (if any) the customer failed.
3. **Specialist Consultations** (conditional) — One appointment per failed specialist area (eyes, cardiology, neurology, orthopedics, psychology). Up to 5 can be required.
4. **Space Training** — Scheduled after all specialists are cleared. Requires a shuttle room and VR headset.
5. **Final Medical** — Last check before flight approval.
6. **Approval** — Customer is cleared for spaceflight.

**Deviation paths:**
- If a customer **refuses an appointment type entirely**, an indemnity agreement is offered. If they sign it, the refused step is skipped and they advance to the next stage. If they refuse to sign, the customer is marked as FAILED.
- If a customer **only refuses the timeslot**, the appointment is rescheduled without penalty.
- If an appointment **lacks required resources** at simulation time, it gets cancelled and rolled back to the previous stage for rescheduling.

**Rollback logic**: Each `*_SCHEDULED` stage defines a `rollbackTo` stage (in the `OnboardingStage` enum), so customers never have to repeat steps they already completed.

---

## Entity-Relationship Diagram

Even though the current implementation uses in-memory repositories, we modelled the entity relationships as they would look in a relational database. Each entity maps to a domain class in the `model` package — foreign-key relationships are either direct object references or UUID fields in the code.

> **Notation:** Crow's Foot notation (the standard supported by Mermaid). Cardinality is expressed through line endings rather than Chen-style diamonds.

```mermaid
erDiagram

    Customer {
        uuid id PK
        varchar first_name
        varchar last_name
        varchar email
        varchar preferred_language
        boolean indemnity_agreement_signed
        varchar current_stage
        boolean needs_attention
        varchar attention_reason
        date takeoff_date
    }

    Staff {
        uuid id PK
        varchar name
        varchar role
    }

    TimeSlot {
        uuid id PK
        uuid staff_id FK
        timestamp start_time
        timestamp end_time
        boolean booked
    }

    Appointment {
        uuid id PK
        uuid customer_id FK
        uuid staff_id FK
        uuid time_slot_id FK
        varchar type
        varchar status
        timestamp scheduled_at
    }

    MedicalReport {
        uuid id PK
        uuid customer_id FK
        uuid appointment_id FK
        date issued_on
        boolean needs_extended_training
        boolean flight_eligible
        text remarks
    }

    MedicalReportResult {
        uuid id PK
        uuid report_id FK
        varchar specialist_area
        boolean passed
    }

    IndemnityAgreement {
        uuid id PK
        uuid customer_id FK
        date sent_on
        boolean signed
        date signed_on
    }

    Document {
        uuid id PK
        uuid customer_id FK
        varchar type
        varchar category
        varchar direction
        timestamp created_at
        text content
    }

    DocumentMetadata {
        uuid id PK
        uuid document_id FK
        varchar key
        varchar value
    }

    DocumentAttachment {
        uuid id PK
        uuid appointment_id FK
        uuid document_id FK
    }

    Resource {
        uuid id PK
        varchar name
        varchar category
        varchar tag
    }

    ResourceAssignment {
        uuid id PK
        uuid appointment_id FK
        uuid resource_id FK
        date assignment_date
    }

    ResourceAvailability {
        uuid id PK
        uuid resource_id FK
        timestamp start_time
        timestamp end_time
    }

    StaffAvailability {
        uuid id PK
        uuid staff_id FK
        timestamp start_time
        timestamp end_time
    }

    Customer ||--o{ Appointment : "has"
    Customer ||--o{ MedicalReport : "has"
    Customer ||--o{ Document : "owns"
    Customer ||--o| IndemnityAgreement : "signs"
    Staff ||--o{ TimeSlot : "available at"
    Staff ||--o{ Appointment : "conducts"
    Staff ||--o{ StaffAvailability : "has"
    Appointment ||--|| TimeSlot : "reserves"
    Appointment ||--o| MedicalReport : "produces"
    Appointment ||--o{ ResourceAssignment : "uses"
    Appointment ||--o{ DocumentAttachment : "has"
    MedicalReport ||--o{ MedicalReportResult : "contains"
    Document ||--o{ DocumentMetadata : "has"
    Document ||--o{ DocumentAttachment : "attached to"
    Resource ||--o{ ResourceAssignment : "assigned via"
    Resource ||--o{ ResourceAvailability : "has"
```

### Cardinality Key

| Notation | Meaning |
|----------|---------|
| `\|\|--o{` | One (mandatory) to zero-or-many |
| `\|\|--o\|` | One (mandatory) to zero-or-one |
| `\|\|--\|\|` | One (mandatory) to exactly one |

### Appointment Types

| Type | Specialist? | Required Staff Role |
|------|-------------|---------------------|
| Initial Medical | No | Any Physician |
| Eye Specialist | Yes | Eye Specialist |
| Cardiologist | Yes | Cardiologist |
| Neurologist | Yes | Neurologist |
| Orthopedist | Yes | Orthopedist |
| Psychologist Consultation | Yes | Psychologist |
| Space Training | No | Space Trainer |
| Final Medical | No | Any Physician |

### Resource Requirements by Appointment Type

| Resource Profile | Required Resources | Auto-Assigned? |
|------------------|--------------------|----------------|
| MEDICAL | Examination Room | Yes (staff's default room) |
| TRAINING | Shuttle Room, VR Headset | No (manual assignment) |

Non-English-speaking customers additionally require a Translation Headphone for any appointment.

---

## UML Diagrams

---

### Class Diagram — Architecture Overview

> High-level view of how the layers connect. Dependencies flow top-to-bottom: UI → Orchestration → Services → Repositories → Model. We annotated the Observer pattern (event-based UI refresh) and Strategy pattern (staff resolution) where they appear.

```mermaid
classDiagram
    direction TB

    namespace ui {
        class MainController {
            +BorderPane getRoot()
            +void onEvent(OnboardingEvent)
        }
        class WeekCalendarView {
            +void setSelectedCustomer(Customer)
            +void refresh()
        }
    }

    namespace orchestration {
        class OnboardingOrchestrator {
            +void addEventListener(OnboardingEventListener)
            +Customer registerCustomer(...)
            +Appointment scheduleAppointmentByDrag(...)
            +void processAppointmentOutcome(UUID, UUID)
            +void collectPendingResponses()
        }
        class OnboardingEventListener {
            <<interface>>
            +void onEvent(OnboardingEvent)
        }
    }

    namespace services {
        class RegistrationService
        class SchedulingService
        class MedicalService
        class IndemnityService
        class TrainingService
        class ResourceAssignmentService
    }

    namespace interfaces {
        class AppointmentSimulator {
            <<interface>>
        }
        class AppointmentCommunicationService {
            <<interface>>
        }
        class AppointmentTypeStaffResolver {
            <<interface>>
        }
    }

    namespace repository {
        class CustomerRepository {
            <<interface>>
        }
        class AppointmentRepository {
            <<interface>>
        }
        class StaffRepository {
            <<interface>>
        }
    }

    namespace model {
        class Customer
        class Appointment
        class Staff {
            <<interface>>
        }
        class MedicalReport
    }

    MainController ..|> OnboardingEventListener : implements
    MainController --> OnboardingOrchestrator : delegates to
    MainController o-- WeekCalendarView
    OnboardingOrchestrator ..> OnboardingEventListener : notifies (Observer)

    OnboardingOrchestrator --> RegistrationService
    OnboardingOrchestrator --> SchedulingService
    OnboardingOrchestrator --> MedicalService
    OnboardingOrchestrator --> IndemnityService
    OnboardingOrchestrator --> TrainingService
    OnboardingOrchestrator --> ResourceAssignmentService
    OnboardingOrchestrator --> AppointmentSimulator
    OnboardingOrchestrator --> AppointmentCommunicationService

    SchedulingService --> AppointmentTypeStaffResolver : Strategy
    SchedulingService --> AppointmentRepository
    SchedulingService --> CustomerRepository
    SchedulingService --> StaffRepository
    MedicalService --> CustomerRepository
    MedicalService --> AppointmentRepository

    CustomerRepository --> Customer
    AppointmentRepository --> Appointment
    StaffRepository --> Staff
    MedicalService --> MedicalReport : creates
```

---

### Class Diagram — Data Model (detailed)

> Full model package with all fields, public methods, and enum values. We included the Staff and Resource inheritance hierarchies and all the enums that drive business logic (stage transitions, appointment types, specialist areas, etc.).

```mermaid
classDiagram
    direction TB

    class Staff {
        <<interface>>
        +UUID getId()
        +String getName()
        +StaffRole getRole()
    }

    class AbstractStaff {
        <<abstract>>
        -UUID id
        -String name
        -StaffRole role
    }

    class Doctor
    class Specialist
    class Trainer

    class Resource {
        <<interface>>
        +UUID getId()
        +String getName()
        +ResourceCategory getCategory()
        +String getTag()
    }

    class AbstractResource {
        <<abstract>>
        -UUID id
        -String name
        -ResourceCategory category
        -String tag
    }

    class Room
    class Equipment

    class Customer {
        -UUID id
        -String firstName
        -String lastName
        -String email
        -String preferredLanguage
        -boolean indemnityAgreementSigned
        -OnboardingStage currentStage
        -boolean needsAttention
        -String attentionReason
        -LocalDate takeoffDate
        +String getFullName()
        +void setCurrentStage(OnboardingStage)
        +void setNeedsAttention(boolean, String)
        +void setIndemnityAgreementSigned(boolean)
    }

    class Appointment {
        -UUID id
        -Customer customer
        -Staff conductor
        -TimeSlot timeSlot
        -AppointmentType type
        -AppointmentStatus status
        -LocalDateTime scheduledAt
        +UUID getCustomerId()
        +UUID getStaffId()
        +void setStatus(AppointmentStatus)
    }

    class TimeSlot {
        -UUID id
        -Staff staff
        -LocalDateTime start
        -LocalDateTime end
        -boolean booked
        +void setBooked(boolean)
    }

    class MedicalReport {
        -UUID id
        -Customer customer
        -Appointment appointment
        -LocalDate issuedOn
        -Map~SpecialistArea‚ Boolean~ specialistResults
        -boolean needsExtendedTraining
        -boolean flightEligible
        -String remarks
        +List~SpecialistArea~ getFailedAreas()
        +List~AppointmentType~ getRequiredSpecialists()
        +boolean requiresSpecialists()
    }

    class IndemnityAgreement {
        -UUID id
        -Customer customer
        -LocalDate sentOn
        -boolean signed
        -LocalDate signedOn
        +void markSigned(LocalDate)
    }

    class Document {
        -UUID id
        -UUID customerId
        -DocumentType type
        -DocumentCategory category
        -DocumentDirection direction
        -LocalDateTime createdAt
        -String content
        -Map~String‚ String~ metadata
        +void putMetadata(String, String)
        +String getMetadataValue(String)
    }

    class ResourceAssignment {
        -UUID id
        -UUID appointmentId
        -Resource resource
        -LocalDate date
        +UUID getResourceId()
    }

    class DocumentAttachment {
        -UUID id
        -UUID appointmentId
        -UUID documentId
    }

    class OnboardingStage {
        <<enumeration>>
        REGISTERED
        QUESTIONNAIRE_SENT
        QUESTIONNAIRE_COMPLETED
        FIRST_MEDICAL_SCHEDULED
        FIRST_MEDICAL_COMPLETED
        SPECIALIST_SCHEDULED
        SPECIALIST_COMPLETED
        SPACE_TRAINING_SCHEDULED
        SPACE_TRAINING_COMPLETED
        FINAL_MEDICAL_SCHEDULED
        FINAL_MEDICAL_COMPLETED
        INDEMNITY_PENDING
        INDEMNITY_SIGNED
        APPROVED
        REJECTED
        FAILED
        APPOINTMENT_REFUSED
        +String displayName()
        +OnboardingStage rollbackStage()
    }

    class AppointmentType {
        <<enumeration>>
        INITIAL_MEDICAL
        EYE_SPECIALIST
        CARDIOLOGIST
        NEUROLOGIST
        ORTHOPEDIST
        PSYCHOLOGIST_CONSULTATION
        SPACE_TRAINING
        FINAL_MEDICAL
        +String displayName()
        +boolean isSpecialist()
        +OnboardingStage scheduledStage()
        +OnboardingStage completedStage()
        +StaffRole getRequiredRole()
        +SimulationCategory getSimulationCategory()
        +ResourceProfile getResourceProfile()
    }

    class AppointmentStatus {
        <<enumeration>>
        SUGGESTED
        SENT
        CONFIRMED
        COMPLETED
        CANCELLED
    }

    class StaffRole {
        <<enumeration>>
        CHIEF_PHYSICIAN
        RESIDENT_PHYSICIAN
        NIGHT_PHYSICIAN
        EYE_SPECIALIST
        CARDIOLOGIST
        NEUROLOGIST
        ORTHOPEDIST
        PSYCHOLOGIST
        SPACE_TRAINER
        PROCESS_MANAGER
        +String displayName()
        +boolean isPhysician()
    }

    class SpecialistArea {
        <<enumeration>>
        EYES
        CARDIOLOGY
        NEUROLOGY
        ORTHOPEDICS
        PSYCHOLOGY
        +String displayName()
        +AppointmentType appointmentType()
    }

    class ResourceCategory {
        <<enumeration>>
        ROOM
        EQUIPMENT
    }

    class DocumentCategory {
        <<enumeration>>
        QUESTIONNAIRE
        AI_LEGAL_REPORT
        AI_MEDICAL_REPORT
        AI_TRAINER_REPORT
        MEDICAL_REPORT
        SPECIALIST_REPORT
        TRAINING_REPORT
        APPOINTMENT_PROPOSAL
        APPOINTMENT_RESPONSE
        INDEMNITY_AGREEMENT
        INDEMNITY_RESPONSE
        +String displayName()
    }

    class DocumentDirection {
        <<enumeration>>
        INBOUND
        OUTBOUND
    }

    class DocumentType {
        <<enumeration>>
        CORRESPONDENCE
        REPORT
    }

    class ResponseOutcome {
        <<enumeration>>
        ACCEPTED
        REFUSED_TIMESLOT
        REFUSED_STEP
        REFUSED
    }

    class CustomerResponse {
        <<record>>
        +ResponseOutcome outcome
        +String message
    }

    class ResourceAvailability {
        -UUID id
        -Resource resource
        -LocalDateTime start
        -LocalDateTime end
        +boolean contains(start, end)
    }

    class StaffAvailability {
        -UUID id
        -Staff staff
        -LocalDateTime start
        -LocalDateTime end
        +boolean contains(start, end)
    }

    AbstractStaff ..|> Staff
    Doctor --|> AbstractStaff
    Specialist --|> AbstractStaff
    Trainer --|> AbstractStaff

    AbstractResource ..|> Resource
    Room --|> AbstractResource
    Equipment --|> AbstractResource

    Customer --> OnboardingStage
    Appointment --> Customer
    Appointment --> Staff
    Appointment --> TimeSlot
    Appointment --> AppointmentType
    Appointment --> AppointmentStatus
    TimeSlot --> Staff
    MedicalReport --> Customer
    MedicalReport --> Appointment
    MedicalReport --> SpecialistArea
    IndemnityAgreement --> Customer
    ResourceAssignment --> Resource
    DocumentAttachment --> Appointment
    DocumentAttachment --> Document
    Document --> DocumentType
    Document --> DocumentCategory
    Document --> DocumentDirection
    AbstractResource --> ResourceCategory
    CustomerResponse --> ResponseOutcome
    ResourceAvailability --> Resource
    StaffAvailability --> Staff
    Staff --> StaffRole
    SpecialistArea --> AppointmentType : maps to
```

---

### Class Diagram — Service & Repository Layer (detailed)

> This diagram shows how the services are wired together. The key thing to notice is the ISP (Interface Segregation Principle) hierarchy for customer communication: three narrow interfaces (`QuestionnaireCommunicationService`, `AppointmentCommunicationService`, `IndemnityCommunicationService`) that are combined into one composite (`CustomerCommunicationService`). Each service only depends on the narrow interface it actually needs.
> We also included the Strategy interfaces (staff resolution, resource requirements, room mapping) and the mock/simulation implementations.

```mermaid
classDiagram
    direction LR

    %% --- Tier 1: Narrow communication interfaces (ISP) ---

    namespace CommunicationInterfaces {
        class QuestionnaireCommunicationService {
            <<interface>>
            +sendQuestionnaire(customerId)
        }

        class AppointmentCommunicationService {
            <<interface>>
            +sendAppointmentProposal(customerId, appointmentId)
            +collectAppointmentResponse(customerId, appointmentId)
            +hasPendingResponse(appointmentId)
            +sendAppointmentReminder(customerId, appointmentId)
        }

        class IndemnityCommunicationService {
            <<interface>>
            +sendIndemnityAgreement(customerId)
            +collectIndemnityResponse(customerId)
        }

        class CustomerCommunicationService {
            <<interface>>
        }

        class MockCustomerCommunicationService
    }

    CustomerCommunicationService --|> QuestionnaireCommunicationService
    CustomerCommunicationService --|> AppointmentCommunicationService
    CustomerCommunicationService --|> IndemnityCommunicationService
    MockCustomerCommunicationService ..|> CustomerCommunicationService

    %% --- Tier 2: Other external service interfaces ---

    namespace ExternalServices {
        class DocumentAnalysisService {
            <<interface>>
            +analyseQuestionnaire(customerId, document)
        }
        class MockDocumentAnalysisService

        class AppointmentReportService {
            <<interface>>
            +createInitialMedicalReport(...)
            +createSpecialistReport(...)
            +createTrainingReport(...)
            +createFinalMedicalReport(...)
        }
        class MockAppointmentReportService

        class AppointmentSimulator {
            <<interface>>
            +simulate(customerId, appointment)
        }
        class AppointmentSimulationService
    }

    MockDocumentAnalysisService ..|> DocumentAnalysisService
    MockAppointmentReportService ..|> AppointmentReportService
    AppointmentSimulationService ..|> AppointmentSimulator

    %% --- Tier 3: Strategy interfaces ---

    namespace StrategyInterfaces {
        class AppointmentTypeStaffResolver {
            <<interface>>
            +findQualifiedStaff(type)
        }
        class DefaultAppointmentTypeStaffResolver

        class ResourceRequirementResolver {
            <<interface>>
            +getRequirements(type)
        }
        class DefaultResourceRequirementResolver

        class StaffRoomResolver {
            <<interface>>
            +getDefaultRoom(staffId)
        }
        class DefaultStaffRoomResolver
    }

    DefaultAppointmentTypeStaffResolver ..|> AppointmentTypeStaffResolver
    DefaultResourceRequirementResolver ..|> ResourceRequirementResolver
    DefaultStaffRoomResolver ..|> StaffRoomResolver

    %% --- Tier 4: Business services ---

    namespace BusinessServices {
        class RegistrationService {
            +registerCustomer(...)
            +sendQuestionnaire(customerId)
        }

        class SchedulingService {
            +scheduleByDrag(...)
            +confirmAppointment(appointmentId)
            +markSent(appointmentId)
            +cancelAppointment(appointmentId)
        }

        class MedicalService {
            +recordInitialMedicalResult(...)
            +recordFinalMedicalResult(...)
        }

        class TrainingService {
            +completeSpaceTraining(...)
            +completeSpecialistConsultation(...)
        }

        class IndemnityService {
            +sendIndemnityAgreement(customerId)
            +processIndemnityResponse(customerId, agreementId)
        }

        class ResourceAssignmentService {
            +autoAssignResources(appointment)
            +assignResource(...)
            +hasRequiredResources(appointmentId, type)
        }

        class RefusalHandler {
            +refuseTimeslot(customerId, appointmentId)
            +refuseAppointmentType(customerId, appointmentId)
        }
    }

    %% --- Dependencies (who uses what) ---

    RegistrationService --> QuestionnaireCommunicationService : sends questionnaire via
    RegistrationService --> DocumentAnalysisService : analyses questionnaire via
    SchedulingService --> AppointmentTypeStaffResolver : finds qualified staff via
    ResourceAssignmentService --> ResourceRequirementResolver : determines requirements via
    ResourceAssignmentService --> StaffRoomResolver : looks up default room via
    IndemnityService --> IndemnityCommunicationService : sends agreement via
    AppointmentSimulationService --> MedicalService : records results via
    AppointmentSimulationService --> TrainingService : records results via
```

---

### Sequence Diagram — Single Appointment Cycle

> This traces the full lifecycle of one appointment from scheduling through completion. It shows how a drag-and-drop action flows through the orchestrator into the services, how the Observer pattern notifies the UI at each stage, and how the `AppointmentSimulator` interface hides the simulation logic from the orchestrator (Dependency Inversion).

```mermaid
sequenceDiagram
    participant UI as MainController
    participant Orc as OnboardingOrchestrator
    participant Sched as SchedulingService
    participant Res as ResourceAssignmentService
    participant Comm as AppointmentCommunicationService
    participant Sim as AppointmentSimulator

    Note over UI,Sim: 1. Schedule appointment (drag & drop)
    UI->>Orc: scheduleAppointmentByDrag(customerId, staffId, start, end, type)
    Orc->>Sched: scheduleByDrag(customerId, staffId, start, end, type)
    Sched-->>Orc: Appointment
    Orc-->>UI: fire(APPOINTMENT_SUGGESTED, customer)

    Note over UI,Sim: 2. Send proposal to customer
    UI->>Orc: sendProposalToCustomer(customerId, appointmentId)
    Orc->>Sched: markSent(appointmentId)
    Orc->>Comm: sendAppointmentProposal(customerId, appointmentId)
    Orc-->>UI: fire(APPOINTMENT_SENT, customer)

    Note over UI,Sim: 3. Collect customer response (async)
    UI->>Orc: collectPendingResponses()
    Orc->>Orc: findByStatus(SENT)
    Orc->>Comm: hasPendingResponse(appointmentId)
    Comm-->>Orc: true
    Orc->>Comm: collectAppointmentResponse(customerId, appointmentId)
    Comm-->>Orc: CustomerResponse(ACCEPTED)
    Orc->>Sched: confirmAppointment(appointmentId)
    Orc->>Res: autoAssignResources(appointment)
    Orc-->>UI: fire(APPOINTMENT_CONFIRMED, customer)

    Note over UI,Sim: 4. Process appointment outcome (triggered by SimulationAdvancer on clock tick)
    UI->>Orc: processAppointmentOutcome(customerId, appointmentId)
    Orc->>Res: hasRequiredResources(appointmentId, appointment)
    Res-->>Orc: true
    Orc->>Sim: simulate(customerId, appointment)
    Sim-->>Orc: SimulationResult(passed=true)
    Orc-->>UI: fire(MEDICAL_RESULT_RECORDED, customer)
```

---

### Sequence Diagram — Full Onboarding Overview

> End-to-end view of a complete customer journey from registration through flight approval. We kept the individual steps compact here (the detail is in the single appointment diagram above) and focused on showing the branching logic: specialists are conditional on the initial medical, and the indemnity path can interrupt at any scheduled stage.

```mermaid
sequenceDiagram
    participant PM as Process Manager
    participant Orc as OnboardingOrchestrator
    participant Reg as RegistrationService
    participant Comm as CommunicationServices
    participant Sched as SchedulingService
    participant Sim as AppointmentSimulator
    participant Indem as IndemnityService

    Note over PM,Indem: Registration Phase
    PM->>Orc: registerCustomer(firstName, lastName, email, language)
    Orc->>Reg: registerCustomer(...)
    Reg-->>Orc: Customer
    Orc->>Reg: sendQuestionnaire(customerId)
    Reg->>Comm: sendQuestionnaire(customerId)
    Comm-->>Reg: CustomerResponse

    Note over PM,Indem: Initial Medical
    PM->>Orc: scheduleAppointmentByDrag(..., INITIAL_MEDICAL)
    Orc->>Sched: scheduleByDrag(...)
    Sched-->>Orc: Appointment
    PM->>Orc: sendProposalToCustomer(...)
    Orc->>Sched: markSent(appointmentId)
    Orc->>Comm: sendAppointmentProposal(...)
    Note right of Orc: Time passes — SimulationAdvancer triggers
    Orc->>Comm: collectAppointmentResponse(...)
    Comm-->>Orc: CustomerResponse(ACCEPTED)
    Orc->>Sched: confirmAppointment(appointmentId)
    PM->>Orc: processAppointmentOutcome(...)
    Orc->>Sim: simulate(customerId, appointment)
    Sim-->>Orc: SimulationResult

    alt Specialists required
        Note over PM,Indem: Specialist Consultations (1..5)
        loop For each failed SpecialistArea
            PM->>Orc: scheduleAppointmentByDrag(..., specialistType)
            Orc->>Sched: scheduleByDrag(...)
            Sched-->>Orc: Appointment
            PM->>Orc: sendProposalToCustomer(...)
            Orc->>Comm: sendAppointmentProposal(...)
            Orc->>Comm: collectAppointmentResponse(...)
            Comm-->>Orc: CustomerResponse(ACCEPTED)
            PM->>Orc: processAppointmentOutcome(...)
            Orc->>Sim: simulate(customerId, appointment)
            Sim-->>Orc: SimulationResult
        end
    end

    Note over PM,Indem: Space Training
    PM->>Orc: scheduleAppointmentByDrag(..., SPACE_TRAINING)
    Orc->>Sched: scheduleByDrag(...)
    Sched-->>Orc: Appointment
    PM->>Orc: sendProposalToCustomer(...)
    Orc->>Comm: sendAppointmentProposal(...)
    Orc->>Comm: collectAppointmentResponse(...)
    Comm-->>Orc: CustomerResponse(ACCEPTED)
    PM->>Orc: processAppointmentOutcome(...)
    Orc->>Sim: simulate(customerId, appointment)
    Sim-->>Orc: SimulationResult

    Note over PM,Indem: Final Medical
    PM->>Orc: scheduleAppointmentByDrag(..., FINAL_MEDICAL)
    Orc->>Sched: scheduleByDrag(...)
    Sched-->>Orc: Appointment
    PM->>Orc: sendProposalToCustomer(...)
    Orc->>Comm: sendAppointmentProposal(...)
    Orc->>Comm: collectAppointmentResponse(...)
    Comm-->>Orc: CustomerResponse(ACCEPTED)
    PM->>Orc: processAppointmentOutcome(...)
    Orc->>Sim: simulate(customerId, appointment)
    Sim-->>Orc: SimulationResult(flightEligible=true)

    alt Appointment failed at any point
        Note over PM,Indem: Indemnity Path
        PM->>Orc: offerIndemnityAgreement(customerId)
        Orc->>Indem: sendIndemnityAgreement(customerId)
        Indem->>Comm: sendIndemnityAgreement(customerId)
        Indem-->>Orc: agreementId
        Orc->>Indem: processIndemnityResponse(customerId, agreementId)
        Indem->>Comm: collectIndemnityResponse(customerId)
        Comm-->>Indem: CustomerResponse
        Indem-->>Orc: CustomerResponse
    end
```

---

### State Diagram — Customer Onboarding Lifecycle

> This models the customer's progression through the `OnboardingStage` enum. The happy path goes straight down; the branching point after `FIRST_MEDICAL_COMPLETED` splits into specialists (if needed) or directly to training. Rollback arrows show where a rescheduled or cancelled appointment sends the customer back to. The indemnity path can rejoin at different points depending on which step was refused — the note explains that the target is always the refused step's `completedStage()`.

```mermaid
stateDiagram-v2
    [*] --> REGISTERED

    REGISTERED --> QUESTIONNAIRE_SENT : sendQuestionnaire()
    QUESTIONNAIRE_SENT --> QUESTIONNAIRE_COMPLETED : questionnaire returned

    QUESTIONNAIRE_COMPLETED --> FIRST_MEDICAL_SCHEDULED : customer confirms appointment

    FIRST_MEDICAL_SCHEDULED --> FIRST_MEDICAL_COMPLETED : simulation passed

    FIRST_MEDICAL_COMPLETED --> SPECIALIST_SCHEDULED : customer confirms specialist
    FIRST_MEDICAL_COMPLETED --> SPACE_TRAINING_SCHEDULED : customer confirms training (no specialists needed)

    SPECIALIST_SCHEDULED --> SPECIALIST_COMPLETED : all specialists done
    SPECIALIST_COMPLETED --> SPACE_TRAINING_SCHEDULED : customer confirms training

    SPACE_TRAINING_SCHEDULED --> SPACE_TRAINING_COMPLETED : training passed
    SPACE_TRAINING_COMPLETED --> FINAL_MEDICAL_SCHEDULED : customer confirms final

    FINAL_MEDICAL_SCHEDULED --> FINAL_MEDICAL_COMPLETED : final passed
    FINAL_MEDICAL_COMPLETED --> APPROVED : flight eligible

    %% Failure and refusal paths
    FIRST_MEDICAL_SCHEDULED --> APPOINTMENT_REFUSED : customer refuses
    SPECIALIST_SCHEDULED --> APPOINTMENT_REFUSED : customer refuses
    SPACE_TRAINING_SCHEDULED --> APPOINTMENT_REFUSED : customer refuses
    FINAL_MEDICAL_SCHEDULED --> APPOINTMENT_REFUSED : customer refuses

    APPOINTMENT_REFUSED --> INDEMNITY_PENDING : offer indemnity
    INDEMNITY_PENDING --> INDEMNITY_SIGNED : customer signs
    INDEMNITY_SIGNED --> FIRST_MEDICAL_COMPLETED : skipped initial medical
    INDEMNITY_SIGNED --> SPECIALIST_COMPLETED : skipped specialist
    INDEMNITY_SIGNED --> SPACE_TRAINING_COMPLETED : skipped training
    INDEMNITY_SIGNED --> APPROVED : skipped final medical

    INDEMNITY_PENDING --> FAILED : customer refuses indemnity

    %% Rollback paths (when appointment is rescheduled)
    FIRST_MEDICAL_SCHEDULED --> QUESTIONNAIRE_COMPLETED : rollback
    SPECIALIST_SCHEDULED --> FIRST_MEDICAL_COMPLETED : rollback
    SPACE_TRAINING_SCHEDULED --> SPECIALIST_COMPLETED : rollback
    FINAL_MEDICAL_SCHEDULED --> SPACE_TRAINING_COMPLETED : rollback

    %% Terminal states
    APPROVED --> [*]
    FAILED --> [*]

    note right of SPECIALIST_SCHEDULED
        Up to 5 specialists may be
        scheduled based on initial
        medical results (eyes, cardio,
        neuro, ortho, psych)
    end note

    note right of INDEMNITY_SIGNED
        Target state depends on which
        step was refused. Customer
        advances to that step's
        completedStage().
    end note
```


---

Thank you for exploring the **SpaceMate Technical Documentation** section.
