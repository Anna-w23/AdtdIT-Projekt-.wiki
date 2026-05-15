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

The application follows a strict layered architecture with unidirectional dependencies (top → bottom). No lower layer references a higher one. The [System Interactions](#system-interactions) section visualises this with a full component diagram.

**Dependency hierarchy:**

- `SpaceMateApp` (composition root) creates and wires all objects
  - `OnboardingOrchestrator` (single UI entry point) receives all service dependencies
    - Services (`SchedulingService`, `MedicalService`, `IndemnityService`, `TrainingService`, `ResourceAssignmentService`, `RegistrationService`, `RefusalHandler`)
    - External service interfaces used by orchestrator directly (`AppointmentCommunicationService`, `AppointmentSimulator`, `AppointmentReportService`)
    - External service interfaces used by services (`DocumentAnalysisService` via `RegistrationService`)
      - Repository interfaces (storage abstraction)
        - `InMemory*` implementations (HashMap-based)

**Key architectural decisions:**

- **Composition Root**: `SpaceMateApp` is the only class that calls `new` for services. All dependencies are wired here and injected via constructors. This makes the dependency graph explicit and testable.
- **Interface-based boundaries**: All external concerns (customer communication, document analysis, appointment simulation, appointment reporting) are behind interfaces. The `mock/` sub-package provides simulated implementations. Swapping to real implementations (e.g., email service, AI analysis API) requires no changes to business logic.
- **Process Manager pattern**: The `OnboardingOrchestrator` acts as a Process Manager — it coordinates the multi-step onboarding workflow without embedding the logic of any single step. Each step is delegated to a dedicated service.

---

## Design Patterns

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Observer** | `OnboardingOrchestrator` → `OnboardingEventListener` | Decouples business logic from UI updates. The orchestrator fires events; `MainController` listens and refreshes the view. |
| **Strategy** | `AppointmentTypeStaffResolver` interface | Maps appointment types to qualified staff. The algorithm can be swapped without modifying the scheduling service. |
| **Repository** | All `*Repository` interfaces | Abstracts storage. `InMemory*` implementations can be replaced with JDBC without touching any service. |
| **Factory** | `*Factory` interfaces + `Default*Factory` classes | Encapsulates object creation. Only the composition root instantiates factories. |
| **Inheritance (Layer Supertype)** | `AbstractStaff`, `AbstractResource` | Shared base state for polymorphic hierarchies (Staff → Doctor/Specialist/Trainer, Resource → Room/Equipment). Subclasses inherit common fields; services program against the interface. |

---

## Package Structure

| Package | Responsibility |
|---------|----------------|
| `app` | Entry point (`Main`, `SpaceMateApp`) and simulation infrastructure (`SimulatedClock`, `SimulationConfig`). All dependency wiring. |
| `model` | Pure domain objects and enums. No business logic — only data holders and enum-driven metadata (e.g., `AppointmentType` carries duration, required role, stage transitions). |
| `repository` | Storage interfaces. Sub-package `inmemory/` contains `HashMap`-based implementations. |
| `factory` | Factory interfaces and their default implementations for creating domain objects. |
| `service` | One service per business concern. Sub-package `mock/` contains simulated external services (customer communication, document analysis, appointment reports). |
| `orchestration` | `OnboardingOrchestrator` coordinates services and fires `OnboardingEvent`s to registered listeners. |
| `ui` | JavaFX controllers and dialogs. `MainController` implements `OnboardingEventListener`. `WeekCalendarView` provides the drag-and-drop scheduling calendar. |

---

## System Interactions

The layers communicate through a well-defined, unidirectional call chain. The UI never bypasses the orchestrator to call a service directly. The following component diagram shows the layer boundaries and their dependencies:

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

**Data flow for a typical user action (e.g., scheduling an appointment by drag-and-drop):**

1. `WeekCalendarView` detects drop → calls `DragScheduleHandler` callback on `MainController`
2. `MainController` calls `OnboardingOrchestrator.scheduleAppointmentByDrag(customerId, staffId, start, end, type)`
3. `OnboardingOrchestrator` delegates to `SchedulingService.scheduleByDrag()` → finds matching time slot, creates appointment
4. `OnboardingOrchestrator` fires `OnboardingEvent(APPOINTMENT_SUGGESTED, customer)`
5. `MainController.onEvent()` receives the event → refreshes calendar and customer list

Resources are auto-assigned later when the customer **confirms** the appointment (not at scheduling time).

**Event types** drive all UI refresh decisions — the UI never polls for changes.

---

## Frontend Structure

The UI is built entirely in code (no FXML). All classes reside in the `ui` package.

| Class | Role |
|-------|------|
| `MainController` | Root layout coordinator. Implements `OnboardingEventListener` — receives all business events and routes them to the appropriate UI update. Builds the left sidebar (customer list, filters, action buttons) and right content area (calendar). |
| `WeekCalendarView` | Custom `BorderPane` rendering a weekly staff calendar with half-hour granularity. Supports drag-and-drop scheduling via a `DragScheduleHandler` callback interface. Shows appointment blocks colour-coded by status. |
| `AppointmentDetailPopover` | Popup overlay shown when clicking an appointment block. Displays appointment metadata, assigned resources (with inline reassignment dropdowns), attached documents, and action buttons (Send, Cancel, Remind). |
| `DocumentListPopover` | Popup showing all documents for a customer, grouped by category. Allows viewing document content. |
| `DocumentContentDialog` | Modal dialog displaying the full text content of a selected document. |
| `MedicalResultDialog` | Modal dialog for entering medical examination results (specialist area pass/fail, flight eligibility, remarks). |
| `ScheduleAppointmentDialog` | Modal dialog for manually scheduling an appointment (type selection, staff assignment, time slot picking). |
| `CustomerSpawner` | Utility that generates randomised test customers with realistic names and language preferences for simulation/demo purposes. |
| `DataSeeder` | Populates the application with initial staff, time slots, resources, and availability windows on startup. |

**Interaction patterns:**

- **Drag-and-drop**: User drags a customer chip from the sidebar onto a calendar time slot → `WeekCalendarView` captures the drop coordinates → resolves to a `(staffId, dateTime)` pair → invokes the `DragScheduleHandler` → `MainController` calls the orchestrator.
- **Popover lifecycle**: Clicking an appointment block opens `AppointmentDetailPopover`. The popover auto-hides on outside click. While a `ComboBox` inside the popover is open, auto-hide is temporarily disabled to prevent premature dismissal.
- **Event-driven refresh**: All UI updates are triggered by `OnboardingEvent`s — `MainController.onEvent()` determines which panels need refreshing based on event type and customer ID.

---

## Program Workflow

The onboarding process follows a defined pipeline with conditional branching:

1. **Registration** — Customer is registered, questionnaire sent and analysed by AI services (legal, medical, trainer reports generated).
2. **Initial Medical** — Scheduled, proposed to customer, simulated. Result determines which specialist areas failed.
3. **Specialist Consultations** (conditional) — One appointment per failed specialist area (eyes, cardiology, neurology, orthopedics, psychology). Up to 5 may be required.
4. **Space Training** — Scheduled after all specialists are cleared. Requires shuttle room + VR headset resources.
5. **Final Medical** — Last check before flight approval.
6. **Approval** — Customer is cleared for spaceflight.

**Deviation paths:**
- If a customer **refuses an appointment type**, an indemnity agreement is offered. If signed, the refused step is skipped (customer advances to that step's completed stage). If refused, the customer is marked as FAILED.
- If a customer **refuses only the timeslot**, the appointment is rescheduled without penalty.
- If an appointment **lacks required resources**, it is cancelled and rolled back to the previous stage for rescheduling.

**Rollback logic**: Each `*_SCHEDULED` stage has a defined `rollbackTo` stage (encoded in the `OnboardingStage` enum), ensuring customers never repeat completed steps unnecessarily.

---

## Entity-Relationship Diagram

This diagram shows the conceptual data model of SpaceMate. Although the current implementation uses in-memory repositories, the entity relationships are modelled as they would appear in a relational database. Each entity corresponds to a domain class in the `model` package; foreign-key relationships are realised either as direct object references or UUID fields.

> **Notation:** This ERD uses Crow's Foot notation (entities as attribute-bearing boxes, cardinality expressed via line endings) rather than Chen notation (rectangles/diamonds/ovals). Crow's Foot is the standard supported by Mermaid and is widely used in industry for its compactness.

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

> High-level view of the layered architecture. Shows the dependency flow from UI through orchestration and services down to repositories and the model.
> Design patterns are annotated: Observer (event-based UI updates), Strategy (staff resolution), Factory (object creation), and Repository (storage abstraction).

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

    namespace service {
        class RegistrationService
        class SchedulingService
        class MedicalService
        class TrainingService
        class IndemnityService
        class ResourceAssignmentService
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

    OnboardingOrchestrator --> OnboardingEventListener : notifies (Observer)
    OnboardingOrchestrator --> RegistrationService
    OnboardingOrchestrator --> SchedulingService
    OnboardingOrchestrator --> MedicalService
    OnboardingOrchestrator --> TrainingService
    OnboardingOrchestrator --> IndemnityService
    OnboardingOrchestrator --> ResourceAssignmentService
    OnboardingOrchestrator --> AppointmentSimulator
    OnboardingOrchestrator --> AppointmentCommunicationService

    SchedulingService --> AppointmentTypeStaffResolver : Strategy pattern
    SchedulingService --> AppointmentRepository
    SchedulingService --> CustomerRepository
    MedicalService --> CustomerRepository
    MedicalService --> AppointmentRepository
    ResourceAssignmentService --> CustomerRepository
```

---

### Class Diagram — Data Model (detailed)

> Complete model package. Shows all entities with their fields and public methods, the Staff and Resource inheritance hierarchies, and all enums used to drive business logic.
> Private fields are shown because they define the domain model structure.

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
    Document --> DocumentType
    Document --> DocumentCategory
    Document --> DocumentDirection
    Staff --> StaffRole
    SpecialistArea --> AppointmentType : maps to
```

---

### Class Diagram — Service & Repository Layer (detailed)

> Shows all service classes with their public methods, all repository interfaces, mock implementations, and factory interfaces.
> Dependencies flow downward: services depend on repositories and factories via constructor injection (DIP).
> InMemory implementations are shown as realizations without repeating method signatures.

```mermaid
classDiagram
    direction TB

    class QuestionnaireCommunicationService {
        <<interface>>
        +CustomerResponse sendQuestionnaire(UUID)
    }

    class AppointmentCommunicationService {
        <<interface>>
        +void sendAppointmentProposal(UUID, UUID)
        +CustomerResponse collectAppointmentResponse(UUID, UUID)
        +boolean hasPendingResponse(UUID)
        +void sendAppointmentReminder(UUID, UUID)
    }

    class IndemnityCommunicationService {
        <<interface>>
        +CustomerResponse sendIndemnityAgreement(UUID)
        +CustomerResponse collectIndemnityResponse(UUID)
    }

    class CustomerCommunicationService {
        <<interface>>
    }
    class MockCustomerCommunicationService

    CustomerCommunicationService --|> QuestionnaireCommunicationService
    CustomerCommunicationService --|> AppointmentCommunicationService
    CustomerCommunicationService --|> IndemnityCommunicationService
    MockCustomerCommunicationService ..|> CustomerCommunicationService

    class DocumentAnalysisService {
        <<interface>>
        +AnalysisResult analyseQuestionnaire(UUID, Document)
    }
    class MockDocumentAnalysisService

    class AppointmentReportService {
        <<interface>>
        +Document createInitialMedicalReport(UUID, MedicalReport)
        +Document createSpecialistReport(UUID, UUID, AppointmentType, boolean)
        +Document createTrainingReport(UUID, UUID, boolean)
        +Document createFinalMedicalReport(UUID, MedicalReport)
    }
    class MockAppointmentReportService

    class AppointmentSimulator {
        <<interface>>
        +SimulationResult simulate(UUID, Appointment)
    }
    class AppointmentSimulationService

    class AppointmentTypeStaffResolver {
        <<interface>>
        +List~Staff~ findQualifiedStaff(AppointmentType)
        +List~Staff~ findAllQualified(AppointmentType)
    }
    class DefaultAppointmentTypeStaffResolver

    class ResourceRequirementResolver {
        <<interface>>
        +List~ResourceRequirement~ getRequirements(AppointmentType)
        +List~ResourceRequirement~ getRequirements(Appointment)
    }
    class DefaultResourceRequirementResolver

    class StaffRoomResolver {
        <<interface>>
        +Optional~UUID~ getDefaultRoom(UUID staffId)
    }
    class DefaultStaffRoomResolver

    class RegistrationService {
        +Customer registerCustomer(String, String, String, String)
        +void sendQuestionnaire(UUID)
        +List~Customer~ getAllCustomers()
    }

    class SchedulingService {
        +List~TimeSlot~ findAvailableSlots(AppointmentType)
        +Appointment scheduleAppointment(UUID, UUID, UUID, AppointmentType)
        +Appointment scheduleByDrag(UUID, UUID, LocalDateTime, LocalDateTime, AppointmentType)
        +void confirmAppointment(UUID)
        +void markSent(UUID)
        +void cancelAppointment(UUID)
        +List~Appointment~ getAppointmentsForCustomer(UUID)
    }

    class MedicalService {
        +MedicalReport recordInitialMedicalResult(UUID, UUID, Map, boolean, String)
        +MedicalReport recordFinalMedicalResult(UUID, UUID, boolean, String)
    }

    class TrainingService {
        +void completeSpaceTraining(UUID, UUID)
        +void completeSpecialistConsultation(UUID, UUID)
    }

    class IndemnityService {
        +UUID sendIndemnityAgreement(UUID)
        +CustomerResponse processIndemnityResponse(UUID, UUID)
    }

    class ResourceAssignmentService {
        +void autoAssignResources(Appointment)
        +void assignResource(UUID, UUID, LocalDateTime, LocalDateTime)
        +void removeAssignment(UUID, UUID)
        +List~ResourceAssignment~ getAssignments(UUID)
        +List~Resource~ getAvailableResources(ResourceCategory, String, LocalDateTime, LocalDateTime)
        +boolean hasRequiredResources(UUID, AppointmentType)
    }

    class RefusalHandler {
        +RefusalResult refuseTimeslot(UUID, UUID)
        +RefusalResult refuseAppointmentType(UUID, UUID)
        +OnboardingStage rollbackStage(OnboardingStage)$
    }

    MockDocumentAnalysisService ..|> DocumentAnalysisService
    MockAppointmentReportService ..|> AppointmentReportService
    AppointmentSimulationService ..|> AppointmentSimulator
    DefaultAppointmentTypeStaffResolver ..|> AppointmentTypeStaffResolver
    DefaultResourceRequirementResolver ..|> ResourceRequirementResolver
    DefaultStaffRoomResolver ..|> StaffRoomResolver

    RegistrationService --> QuestionnaireCommunicationService
    RegistrationService --> DocumentAnalysisService
    SchedulingService --> AppointmentTypeStaffResolver
    ResourceAssignmentService --> ResourceRequirementResolver
    ResourceAssignmentService --> StaffRoomResolver
    IndemnityService --> IndemnityCommunicationService
```

The repository layer is shown separately for readability. Each interface defines the persistence contract; InMemory implementations provide HashMap-based storage.

```mermaid
classDiagram
    direction LR

    class CustomerRepository {
        <<interface>>
        +void save(Customer)
        +Optional~Customer~ findById(UUID)
        +List~Customer~ findAll()
    }
    class InMemoryCustomerRepository

    class AppointmentRepository {
        <<interface>>
        +void save(Appointment)
        +Optional~Appointment~ findById(UUID)
        +List~Appointment~ findByCustomerId(UUID)
        +List~Appointment~ findByStatus(AppointmentStatus)
        +List~Appointment~ findByDateAndStatus(LocalDate, AppointmentStatus)
    }
    class InMemoryAppointmentRepository

    class StaffRepository {
        <<interface>>
        +void save(Staff)
        +Optional~Staff~ findById(UUID)
        +List~Staff~ findAll()
        +List~Staff~ findByRole(StaffRole)
    }
    class InMemoryStaffRepository

    class TimeSlotRepository {
        <<interface>>
        +void save(TimeSlot)
        +Optional~TimeSlot~ findById(UUID)
        +List~TimeSlot~ findAvailableByStaffId(UUID)
        +void markBooked(UUID)
        +void markFree(UUID)
    }
    class InMemoryTimeSlotRepository

    class MedicalReportRepository {
        <<interface>>
        +void save(MedicalReport)
        +List~MedicalReport~ findByCustomerId(UUID)
        +Optional~MedicalReport~ findLatestByCustomerId(UUID)
    }
    class InMemoryMedicalReportRepository

    class DocumentRepository {
        <<interface>>
        +void save(Document)
        +List~Document~ findByCustomerId(UUID)
        +List~Document~ findByCustomerIdAndCategory(UUID, DocumentCategory)
    }
    class InMemoryDocumentRepository

    class ResourceRepository {
        <<interface>>
        +Optional~Resource~ findById(UUID)
        +List~Resource~ findByCategory(ResourceCategory)
        +List~Resource~ findByCategoryAndTag(ResourceCategory, String)
    }
    class InMemoryResourceRepository

    class IndemnityAgreementRepository {
        <<interface>>
        +void save(IndemnityAgreement)
        +Optional~IndemnityAgreement~ findById(UUID)
        +Optional~IndemnityAgreement~ findByCustomerId(UUID)
    }
    class InMemoryIndemnityAgreementRepository

    InMemoryCustomerRepository ..|> CustomerRepository
    InMemoryAppointmentRepository ..|> AppointmentRepository
    InMemoryStaffRepository ..|> StaffRepository
    InMemoryTimeSlotRepository ..|> TimeSlotRepository
    InMemoryMedicalReportRepository ..|> MedicalReportRepository
    InMemoryDocumentRepository ..|> DocumentRepository
    InMemoryResourceRepository ..|> ResourceRepository
    InMemoryIndemnityAgreementRepository ..|> IndemnityAgreementRepository
```

---

### Sequence Diagram — Single Appointment Cycle

> Shows the complete lifecycle of one appointment: scheduling via drag-and-drop, sending the proposal to the customer, collecting the response, and simulating the result.
> Demonstrates the Observer pattern (event firing to the UI), Dependency Inversion (Orchestrator depends on interfaces), and the separation between business logic and mock implementations.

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

> Simplified end-to-end view of the complete onboarding pipeline. Each step represents an orchestrated sub-process.
> Shows branching (specialist consultations are conditional on the initial medical result) and the indemnity agreement path (triggered when an appointment fails).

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

> Models the customer's progression through onboarding stages (the `OnboardingStage` enum).
> Solid arrows show the happy-path transitions. Dashed arrows show rollback paths when an appointment is refused or fails resource validation.
> The specialist branch is conditional: customers whose initial medical shows no specialist needs skip directly to Space Training.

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
