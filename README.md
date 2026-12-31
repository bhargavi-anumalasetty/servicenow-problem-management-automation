# Problem Management Automation using ServiceNow

## Project Overview

This project automates the identification of recurring incidents in ServiceNow and creates Problem records when a defined incident threshold is reached.

The automation helps IT support teams identify recurring issues associated with the same Configuration Item (CI) and manage them through Problem Management.

## Key Features

- Detects recurring incidents associated with the same Configuration Item.
- Automatically creates a Problem when 3 matching incidents are reported.
- Links related incidents to the corresponding Problem record.
- Checks for an existing active Problem before creating another one.
- Links future incidents to the existing active Problem for the same CI.
- Supports separate Problem records for different Configuration Items.
- Includes a custom Root Cause field for documenting investigation findings.

## Technologies and ServiceNow Concepts

- ServiceNow ITSM
- Business Rules
- JavaScript
- GlideRecord
- GlideAggregate
- System Properties
- Incident Management
- Problem Management

## Implementation

An **After Insert Business Rule** on the Incident table checks the Configuration Item and counts matching unlinked incidents.

When the configured threshold of 3 incidents is reached, the automation creates a Problem record and associates the matching incidents with it.

Before creating a new Problem, it checks whether an active Problem already exists for the same Configuration Item. If one exists, the new incident is linked to that Problem.

The incident threshold is maintained using a ServiceNow System Property.

## Testing and Results

The following scenarios were tested successfully:

| Test Scenario | Result |
|---|---|
| Three incidents with the same CI | Problem created |
| Four incidents with the same CI | All four linked to one Problem |
| Three incidents with a different CI | Separate Problem created |
| New incident for an existing active Problem | Linked to existing Problem |
| Two incidents with the same CI | No Problem created |

### Verified Test Records

- **PRB0040001:** Four incidents linked to CI JEMPLOYEE-IBM.
- **PRB0040002:** Three incidents linked to CI ANNIE-IBM.

## Screenshots

Screenshots of the Problem records and their related incidents are included in the `screenshots` folder.

## Development Environment

Developed and tested in a personal ServiceNow Developer Instance (PDI) as part of hands-on learning.

---

## Author

Bhargavi Anumalasetty

B.Tech – Computer Science and Engineering (2024)
