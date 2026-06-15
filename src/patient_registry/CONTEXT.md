# Patient Registry

Patient Registry maintains records for triaged persons and their history within a Disaster response.

## Language

**Patient**:
A triaged person represented in KatApp during a Disaster response.
_Avoid_: Victim, casualty, affected person

**Patient ID**:
The reference used to identify a stored Patient record in KatApp; this is not civil identity or an identity-card number.
_Avoid_: Civil identity, identity-card ID, national ID

**Patient Health Condition**:
A pre-existing health condition recorded for a Patient.
_Avoid_: Medical condition, illness

**Patient Triage History**:
The ordered set of Triages associated with a Patient; the current Patient state is derived from the latest relevant Triage.
_Avoid_: Triage list, patient events

**Patient Duration**:
The measured time span derived from a Patient's Triage History.
_Avoid_: Patient time

## Legacy Storage Note

The legacy backend hashes Patient ID values before storing and joining Patient and Triage records. That is a storage/protection mechanism, not a separate domain identity.
