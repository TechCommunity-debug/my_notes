# Healthcare Domain (FHIR)

**Keywords:** Epic, FHIR, Cerner, smart-launcher, SMART on FHIR, HIPAA.

## What is FHIR?

- FHIR (Fast Healthcare Interoperability Resources) is a healthcare interoperability standard developed by HL7 (Health Level Seven International) for exchanging electronic healthcare information between different systems.
- It defines:
  - A standard data model (called Resources)
  - Standard RESTful APIs
  - Standard data formats like JSON and XML
  - Standard terminology integration (ICD, SNOMED CT, LOINC, etc.)
- The goal is to allow different healthcare applications such as Electronic Health Record (EHR) systems, laboratory systems, pharmacy systems, insurance systems, and mobile healthcare applications to communicate consistently.

---

## Why does FHIR exist?

- Before FHIR, healthcare systems often used proprietary formats or older HL7 standards that were difficult to implement and integrate.
- It combines the strengths of previous HL7 standards with modern web technologies like REST APIs, JSON, OAuth, and HTTP.

---

## Why is FHIR better than older HL7 standards?

- Uses REST APIs instead of message-based communication.
- Supports JSON and XML.
- Easier for web and mobile developers.
- Modular resource-based design.
- Faster implementation.
- Better interoperability.
- Supports modern authentication mechanisms like OAuth 2.0 and OpenID Connect.

---

## What are Resources?

- Resources are the fundamental building blocks of FHIR.
- Each resource represents a real-world healthcare concept.
- Example:
  - Observation resource: Blood pressure, temperature, lab result.
  - Encounter: Hospital visit.
  - MedicationRequest: Prescription.
  - Appointment: Scheduled visit.
- Each resource has:
  - Unique ID.
  - Standard fields.
  - Metadata.
  - References to other resources.

---

## What are FHIR REST APIs?

- FHIR exposes healthcare resources using RESTful APIs over HTTP.
- Every resource has its own endpoint. `GET /Patient/123`.
- POST: Create new resource, PUT: Update an entire resource, PATCH: Update only selected fields.

---

## Search in FHIR?

- FHIR provides standardized search operations using `query parameters`.
- Instead of retrieving everything, clients can filter resources.

| Search Parameter | Description                | Example                                  |
| ---------------- | -------------------------- | ---------------------------------------- |
| `_id`            | Search by resource ID      | `GET /Patient?_id=123`                   |
| `_lastUpdated`   | Filter by last update time | `GET /Patient?_lastUpdated=gt2025-01-01` |
| `_tag`           | Search by metadata tag     | `GET /Observation?_tag=lab`              |
| `_profile`       | Search by profile          | `GET /Patient?_profile=http://...`       |
| `_security`      | Security labels            | `GET /Patient?_security=confidential`    |
| `_source`        | Source system              | `GET /Patient?_source=systemA`           |

### Search parameters by resource

#### Patient

| Parameter    | Example                             |
| ------------ | ----------------------------------- |
| `identifier` | `/Patient?identifier=MRN12345`      |
| `name`       | `/Patient?name=John`                |
| `family`     | `/Patient?family=Smith`             |
| `given`      | `/Patient?given=John`               |
| `birthdate`  | `/Patient?birthdate=1990-01-01`     |
| `gender`     | `/Patient?gender=male`              |
| `telecom`    | `/Patient?telecom=5551234567`       |
| `email`      | `/Patient?email=john@example.com`   |

#### Observation

| Parameter  | Example                              |
| ---------- | ------------------------------------ |
| `patient`  | `/Observation?patient=123`           |
| `subject`  | `/Observation?subject=Patient/123`   |
| `code`     | `/Observation?code=29463-7`          |
| `date`     | `/Observation?date=ge2025-01-01`     |
| `category` | `/Observation?category=vital-signs`  |
| `status`   | `/Observation?status=final`          |

#### Encounter

| Parameter | Example                           |
| --------- | --------------------------------- |
| `patient` | `/Encounter?patient=123`          |
| `date`    | `/Encounter?date=ge2025-01-01`    |
| `status`  | `/Encounter?status=in-progress`   |
| `class`   | `/Encounter?class=AMB`            |

#### Condition

| Parameter             | Example                                     |
| --------------------- | ------------------------------------------- |
| `patient`             | `/Condition?patient=123`                    |
| `code`                | `/Condition?code=44054006`                  |
| `clinical-status`     | `/Condition?clinical-status=active`         |
| `verification-status` | `/Condition?verification-status=confirmed`  |

#### MedicationRequest

| Parameter    | Example                                 |
| ------------ | --------------------------------------- |
| `patient`    | `/MedicationRequest?patient=123`        |
| `status`     | `/MedicationRequest?status=active`      |
| `intent`     | `/MedicationRequest?intent=order`       |
| `medication` | `/MedicationRequest?medication=123`     |

#### Practitioner

| Parameter    | Example                                |
| ------------ | -------------------------------------- |
| `identifier` | `/Practitioner?identifier=NPI12345`    |
| `name`       | `/Practitioner?name=Jones`             |
| `family`     | `/Practitioner?family=Jones`           |

#### Organization

| Parameter    | Example                                  |
| ------------ | ---------------------------------------- |
| `identifier` | `/Organization?identifier=ORG001`        |
| `name`       | `/Organization?name=City Hospital`       |

### Search prefixes (very common interview question)

For date and number searches:

- `eq` – Equal (default)
- `ne` – Not equal
- `gt` – Greater than
- `lt` – Less than
- `ge` – Greater than or equal
- `le` – Less than or equal
- `sa` – Starts after
- `eb` – Ends before
- `ap` – Approximately

Example:

`GET /Observation?date=ge2025-01-01`

### Search modifiers

| Modifier      | Example                     |
| ------------- | --------------------------- |
| `:exact`      | `name:exact=John`           |
| `:contains`   | `name:contains=oh`          |
| `:missing`    | `gender:missing=true`       |
| `:text`       | `code:text=Diabetes`        |
| `:identifier` | `patient:identifier=MRN123` |

### Chained search

- Find observations for patients with name Smith:
- `GET /Observation?patient.name=Smith`

### Reverse chained search

- Reverse chaining finds resources based on other resources that reference them.
- `GET /Patient?_has:Observation:patient:code=29463-7`

### Include

- Includes referenced resources in the response.
- `GET /Observation?patient=123&_include=Observation:patient`

### RevInclude

- `GET /Patient?_revinclude=Observation:patient`

### Sorting and pagination

```http
GET /Patient?_sort=name
GET /Patient?_count=20
GET /Patient?_page=2
```

Pagination is typically handled using links in the returned Bundle rather than a standard `_page` parameter, like next and previous.

### Difference between patient and subject search parameters?

- `patient` is a specific search parameter used when the resource belongs to a Patient.
  - `GET /Observation?patient=123`
- `subject` is more general and can reference Patient, Practitioner, Group, Device, etc.
  - `GET /Observation?subject=Patient/123`

### How do you search using an identifier?

Use the `identifier` parameter.

- `GET /Patient?identifier=http://hospital.org/mrn|12345`

---

## What are Extensions?

- FHIR provides standard fields for common healthcare data.
- However, every country, hospital, or organisation may have additional information that isn't part of the core specification.
- Instead of modifying the standard resource, FHIR allows Extensions.
- Extensions add custom information while remaining compliant with the FHIR standard.

Extension is stored as a URL + value:

- URL + value pair because FHIR extensions are designed to be self-describing and globally identifiable.
- URL is just an identifier for that organization for that value.

---

## What is HAPI FHIR?

- FHIR provides specification for type and API.
- HapiFhir provides implementations of FHIR:
  - a Java-based open-source FHIR server framework.
  - Server code
  - Libraries
  - Docker containers
  - Database integrations.
- HAPI FHIR is an implementation of FHIR.
- HAPI FHIR gives you the backend interoperability layer.
- HAPI FHIR can provide:
  - FHIR resource storage
  - FHIR REST APIs
  - Patient/Observation/Medication resources
  - Search capabilities
  - Validation of FHIR data.

---

## What is Epic?

- Epic is an electronic health record (EHR) software used by healthcare organizations to manage patient information and clinical workflows.
- Epic is a ready-made software for hospitals to manage hospital data with FHIR standards.

---

## Cerner (Oracle Health)

- Cerner and Epic are competitors in the same category.
- Both are Electronic Health Record (EHR) systems used by hospitals and healthcare organizations.
- Cerner was acquired by Oracle.

---

## What is SMART on FHIR?

- Anyone without access should not call FHIR API.
- Hospital needs:
  - authentication
  - authorisation
  - patient consent
  - auditing.
- FHIR intentionally does not define a complete authentication framework. That is where SMART on FHIR comes in.
- SMART on FHIR is a SPECIFICATION that tells applications: "How should an external application securely connect to a FHIR server?"
- FHIR says: Here are the APIs.
- SMART says: Here's how you securely access those APIs.
- SMART uses standard web technologies:
  - OAuth 2.0
  - OpenID Connect
  - JWT access tokens
  - Refresh tokens
  - Scopes
- So instead of inventing a healthcare-specific login mechanism, it builds on widely used standards.

### SMART on FHIR is an authentication and app-launch standard.

- SMART on FHIR is optional.
- Following FHIR standard is compulsory, but following SMART on FHIR standard is not compulsory.
- SMART on FHIR is usually required because Epic and Oracle Health (Cerner) expect third-party applications to authenticate and receive authorisation using SMART on FHIR.
