# Product Scope

## Product domain

EldercareCompass focuses on coordinating eldercare-facility activities and information across care plans, medication and vital records, caregiver shifts, handovers, incidents, nutrition, sleep, and family communication.

## Capability areas in scope

These areas describe the intended product boundary, not a claim of implemented functionality:

- **Care-plan coordination:** make current care-plan context available to authorized care-team members.
- **Medication and vital-record visibility:** support review of relevant records while preserving the authority of qualified staff and designated systems of record.
- **Caregiver and shift coordination:** make assignments, responsibilities, and coverage understandable.
- **Shift handovers:** communicate relevant observations, changes, open tasks, and escalation status between teams.
- **Incident recording:** support structured recording and review of incidents under facility policy.
- **Nutrition and sleep context:** coordinate relevant care observations and routines without making clinical conclusions.
- **Family communication:** support communication with appropriately authorized family members and respect resident consent and privacy.

## Boundaries and exclusions

The current concept does not establish ownership of:

- Clinical diagnosis, treatment selection, prescribing, medication changes, or clinical triage.
- Emergency response or replacement of facility escalation procedures.
- Autonomous care decisions or automated changes to a resident's care plan.
- A universal patient database or replacement for a facility's authoritative clinical record system.
- A particular medical device, EHR, pharmacy, scheduling, messaging, or identity-provider integration.
- A specific data model, storage design, architecture, deployment model, or release plan.

The product must not present operational reminders or recorded observations as clinical advice.

## Human and clinical decision boundary

Qualified clinical staff retain responsibility for clinical assessment and care decisions. Facility policies and applicable professional requirements govern medication administration, vital-sign interpretation, incident escalation, and care-plan changes. Family members receive only information for which they are authorized and which may be shared under resident consent and applicable law.

## Privacy and trust boundary

Resident care information may be highly sensitive. Any future implementation requires explicit purpose limitation, role-appropriate access, consent handling, auditability, data minimization, retention/deletion rules, secure handling, and jurisdiction-specific legal review. No compliance certification or legal conclusion is claimed here.

## Evidence and validation boundary

Operational usefulness must be evaluated with real care-team workflows, but sensitive resident data should not be used in discovery or testing without an approved lawful basis and safeguards. Validation should distinguish coordination quality from clinical outcomes; improved task visibility does not by itself establish improved health outcomes.

This document records product scope only. It does not select architecture, implementation, integrations, storage, deployment, or release decisions.
