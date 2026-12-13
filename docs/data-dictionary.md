FieldProof Ghana

Water-Quality Data Dictionary

Project: FieldProof Ghana
Document: Water-Quality Data Dictionary
Version: 1.0
Status: Initial technical design
Pilot focus: Community water monitoring in mining-affected areas of Ghana

1. Purpose

This document defines the information FieldProof Ghana is designed to collect, organise and preserve when documenting community water-monitoring activities.

A data dictionary establishes consistent names, meanings, formats and requirements for information stored in a digital system.

It will guide the development of the FieldProof database, data-entry forms, quality checks and reporting functions.

2. General Data Principles

FieldProof will follow these principles:

- Every sample and measurement must have a unique identifier.
- Measurement values must include their units.
- Dates and times must be recorded consistently.
- Equipment must be identifiable.
- Calibration information must be documented where applicable.
- Original records must be preserved when corrections are made.
- Field measurements must be distinguishable from laboratory results.
- Sensitive personal information must be protected.
- Missing information must not be invented or silently filled.

3. Sample Identification Fields

Field name| Description| Example| Required
sample_id| Unique sample identifier| FP-GH-001| Yes, for a sample
project_id| Project identifier| FIELDPROOF-GH| Yes
location_id| Monitoring location identifier| LOC-001| Yes
sample_type| Type of water sample| Surface water| Yes
collection_date| Date collected| 2026-12-13| Yes, for a collected sample
collection_time| Time collected| 09:30 UTC| Yes, where available
collector_id| Identifier of collector| MON-001| Yes
sample_description| Description of the sample| River water| Recommended

The examples above are illustrative identifiers and values.

4. Monitoring Location Fields

Field name| Description| Example| Required
location_id| Unique location identifier| LOC-001| Yes
location_name| Name or description| Community river point A| Yes
community| Community name| Demonstration community| Recommended
district| District or municipality| Demonstration district| Recommended
region| Administrative region| Ashanti Region| Recommended
latitude| Geographic latitude| 6.000000| Where safe and available
longitude| Geographic longitude| -1.000000| Where safe and available
location_description| Description of sampling point| Upstream river point| Recommended
location_sensitivity| Whether location requires protection| Restricted| Recommended

Sensitive coordinates should not automatically be published.

5. Measurement Fields

Field name| Description| Example| Required
measurement_id| Unique measurement identifier| MEAS-001| Yes
sample_id| Associated sample identifier| FP-GH-001| Where applicable
location_id| Monitoring location| LOC-001| Yes
parameter| Parameter measured| pH| Yes
result_value| Recorded numerical result| 6.8| Yes
result_unit| Measurement unit| pH units| Yes
measurement_date| Date of measurement| 2026-12-13| Yes
measurement_time| Time of measurement| 09:35 UTC| Where available
equipment_id| Equipment identifier| EQ-001| Yes, for instrument readings
operator_id| Person or team identifier| MON-001| Yes
measurement_method| Method used| Field instrument| Yes
field_conditions| Relevant environmental conditions| Cloudy| Recommended
uncertainty| Measurement uncertainty, if reported| Not recorded| Where available

The numerical values are examples only and do not represent actual water-quality findings.

6. Initial Water-Quality Parameters

Parameter| Meaning| Common unit or reporting format
pH| Acidity or alkalinity| pH units
Electrical conductivity| Ability of water to conduct electricity| µS/cm or mS/cm
Turbidity| Cloudiness caused by suspended particles| NTU
Dissolved oxygen| Oxygen dissolved in water| mg/L
Water temperature| Temperature of water| °C

The measurement unit must match the equipment and method used.

7. Equipment and Calibration Fields

Field name| Description| Example
equipment_id| Unique equipment identifier| EQ-001
manufacturer| Equipment manufacturer| Demonstration manufacturer
model| Equipment model| Demo Model
serial_number| Manufacturer serial number| DEMO-001
parameter_supported| Parameter measured| pH
calibration_date| Date of calibration| 2026-12-10
calibration_method| Calibration procedure| Manufacturer procedure
calibration_reference| Reference or standard used| Documented reference
calibration_operator| Person responsible| TECH-001
equipment_condition| Condition of equipment| Operational
next_check_date| Next scheduled check| 2027-01-10

These are illustrative entries. Actual equipment and calibration information must be documented from the instrument and its records.

8. Laboratory Result Fields

Laboratory findings must be recorded separately from field instrument readings.

Field name| Description| Example
laboratory_record_id| Unique laboratory record| LAB-001
sample_id| Sample identifier| FP-GH-001
laboratory_name| Testing laboratory| To be supplied
analytical_parameter| Substance analysed| Mercury
analytical_result| Reported laboratory result| Not supplied
analytical_unit| Reporting unit| To be supplied
analytical_method| Laboratory method| To be supplied
analysis_date| Date of analysis| To be supplied
detection_limit| Relevant method detection limit| To be supplied
laboratory_report| Supporting report reference| To be supplied
quality_control| Available quality-control information| To be supplied

Mercury testing requires appropriate laboratory analytical methods. Basic field pH, conductivity and turbidity measurements cannot establish mercury concentration.

9. Evidence and Provenance Fields

Field name| Description
evidence_id| Unique evidence identifier
related_record_id| Sample or measurement associated with the evidence
evidence_type| Photograph, laboratory report, field note or other document
uploaded_by| Identifier of the person uploading the evidence
upload_date| Date the evidence was uploaded
document_reference| File or document reference
description| Explanation of the evidence
record_version| Version of the associated record
review_notes| Documented review comments

The system should preserve a history of record changes and supporting evidence.

10. Data Quality and Review Fields

Field name| Description| Possible values
record_status| Current record status| Draft, Submitted, Under review, Reviewed, Disputed
calibration_status| Equipment calibration information| Current, Expired, Missing, Unknown
completeness_status| Whether required information is present| Complete, Incomplete
quality_flag| Identified data-quality concern| None, Warning, Requires review
reviewer_id| Identifier of reviewer| REV-001
review_date| Date of review| 2026-12-13
review_notes| Explanation of review| Awaiting verification

A quality flag identifies a concern requiring examination. It does not automatically invalidate a measurement.

11. Data Formats and Standards

The proposed system should use consistent data formats:

- Dates: ISO 8601 date format, such as "2026-12-13".
- Date and time: ISO 8601 timestamp with an explicit timezone.
- Geographic coordinates: Decimal degrees, where publication is appropriate.
- Numerical results: Numeric values stored separately from units.
- Identifiers: Unique text-based codes.
- Export formats: CSV and JSON.

Missing values should be explicitly identified rather than replaced with invented numbers.

12. Data Protection and Access

FieldProof should distinguish between public information and restricted information.

Personal identifiers, sensitive coordinates and confidential supporting records should have appropriate access controls.

Data collection and publication should follow applicable consent, privacy and data-protection requirements.

13. Development Status

This data dictionary is an initial technical specification for FieldProof Ghana.

It has not yet been implemented as a completed database schema or tested through a live environmental monitoring deployment.

Further development should incorporate feedback from software engineers, environmental scientists, laboratories and participating communities.

14. Guiding Principle

Every environmental record should be understandable, traceable and transparent about its origin, measurement method, limitations and review status.

FieldProof Ghana — Building trust in community environmental evidence.
