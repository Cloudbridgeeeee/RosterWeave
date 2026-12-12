# RosterWeave — proposed AWS architecture

RosterWeave is designed on AWS to import structured roster files, interpret free-text supervisor notes, and validate schedules quickly enough for coordinators to fix gaps the same day — with every customer's data isolated.

## Request flow

1. Roster files
2. API Gateway
3. Amazon S3
4. Bedrock rules
5. Coordinator confirms
6. Lambda checks
7. DynamoDB
8. Approved roster

## Services

### Amazon Bedrock

**Role:** Interpret supervisor notes

Converts free-text supervisor notes and site instructions into proposed staffing requirements, and explains flagged coverage gaps in plain language for coordinators.

### AWS Lambda

**Role:** Constraint checks and swap ranking

Validates each draft roster against confirmed rules, availability and working-time limits, then ranks candidate swaps by how many constraints they satisfy.

### Amazon DynamoDB

**Role:** Store schedules and decisions

Keeps roster versions, confirmed requirements, flagged gaps and every coordinator decision with fast reads for the coverage workspace.

### Amazon S3

**Role:** Hold uploaded files

Stores uploaded rosters, availability exports and requirement files encrypted at rest, with versioning so every import can be traced.

### Amazon API Gateway

**Role:** Roster endpoints

Exposes secure endpoints for roster, availability and requirement uploads and for exporting approved rosters to HR and payroll tools.

## Principles

- **Confirmed inputs only** — Swaps use availability workers have confirmed and rules a coordinator has approved.
- **Explainable checks** — Each flagged gap lists the rule, the shift and the source note behind it.
- **Isolated customer data** — Every customer's rosters and decisions are kept separate and encrypted.

## Safeguards

- **Coordinators decide** — RosterWeave suggests. A coordinator approves every rule and every change before a roster is published.
- **Consent-based availability** — Workers are only suggested for shifts they have confirmed they can work.
- **No personal-trait ranking** — Swaps are ranked on roles, availability and working-time rules — never on age, gender, health or other personal traits.
- **Protected worker data** — Role-based access, encryption at rest and a full log of who viewed and changed each roster.

## MVP scope

We start with one region or client group. Your coordinators upload the draft roster, availability and site requirements; RosterWeave proposes rules from supervisor notes, flags gaps and suggests swaps; coordinators approve every change before publishing.

- Roster, availability and requirement file import
- Supervisor note interpretation with confirmation
- Coverage, overlap and absence checks
- Ranked swap suggestions
- Change log and CSV export
