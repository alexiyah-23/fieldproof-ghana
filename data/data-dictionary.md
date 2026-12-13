FieldProof Ghana: Water-Monitoring Data Dictionary

Project: FieldProof Ghana
Dataset: Community Water-Monitoring and Environmental Evidence Records
Initial application: Surface-water monitoring in mining-affected communities in Ghana
Dataset version: 1.0
Record format: CSV
Status: Initial technical specification with synthetic demonstration records

---

1. Purpose of this data dictionary

This data dictionary defines the structure, meaning, acceptable inputs and validation requirements for every field in the FieldProof Ghana water-monitoring dataset.

It provides a common data standard for recording, organising, reviewing and tracing environmental water-quality measurements.

The data structure is designed to connect five important elements:

1. The identity and location of a water sample.
2. The measurement and environmental parameter recorded.
3. The equipment and method used to obtain the measurement.
4. The calibration, quality-control and supporting evidence associated with the measurement.
5. The record's review history, origin and verification status.

Each measurement must be traceable to its corresponding sample, location, collector, equipment and supporting evidence.

Important distinction: FieldProof is being developed as an evidence-traceability system. The presence of a completed data field does not automatically establish that a measurement is scientifically valid, independently verified or legally admissible.

The example values in this document are synthetic demonstrations. They do not represent actual measurements collected from rivers or communities in Ghana.

---

2. General data-entry conventions

2.1 Date format

All dates must use:

"YYYY-MM-DD"

Example:

"2026-12-13"

2.2 Time format

All times must use the 24-hour clock.

The dataset uses UTC.

Example:

"09:30"

A local Ghana time of 09:30 is equivalent to 09:30 UTC because Ghana uses UTC+0.

2.3 Measurement values

Measurement values must be numeric wherever the parameter requires a numerical result.

Examples:

- pH: "6.8"
- Electrical conductivity: "420"
- Turbidity: "12.5"
- Dissolved oxygen: "5.6"
- Water temperature: "28.4"

Do not include measurement units inside the numerical value. Record units separately in "result_unit".

2.4 Missing information

Do not invent missing information.

Use:

"Not recorded"

when the information has not been supplied.

Use:

"Not documented"

when a required activity or supporting record has not been documented.

Use:

"Not applicable"

only when the field genuinely does not apply.

An unknown value must never be presented as a verified value.

2.5 Identification codes

Each sample, measurement, location, equipment item and evidence document must have a unique identifier within its relevant project.

Example:

- Sample: "FP-GH-DEMO-001"
- Measurement: "MEAS-DEMO-001"
- Location: "LOC-DEMO-001"
- Equipment: "EQ-HI98194-001"
- Evidence: "EVID-DEMO-001"

These are example identifiers, not actual registered field records.

---

3. Complete field definitions

The dataset contains 44 columns organised into six logical groups.

GROUP A: PROJECT, SAMPLE AND LOCATION IDENTIFICATION

1. project_id

Purpose: Identifies the project responsible for the measurement record.

Required input: A registered FieldProof project identifier.

Example: "FIELDPROOF-GH"

Validation: Must match an existing project identifier in the project register.

Why it matters: Allows records from different monitoring projects to be distinguished and managed independently.

2. sample_id

Purpose: Provides a unique identification code for the collected water sample.

Required input: A unique sample identifier.

Example: "FP-GH-DEMO-001"

Validation: Must not be duplicated within the project.

Why it matters: Allows the physical sample, laboratory report, field observations and related measurements to be linked.

3. measurement_id

Purpose: Identifies an individual measurement taken from a sample.

Required input: A unique measurement identifier.

Example: "MEAS-DEMO-001"

Validation: Every measurement must have a unique identifier.

Why it matters: A single sample may have several measurements, including pH, turbidity, dissolved oxygen and laboratory analysis results.

4. location_id

Purpose: Identifies the sampling location.

Required input: A registered location identifier.

Example: "LOC-DEMO-001"

Validation: Must correspond to a location in the project location register.

Why it matters: Allows repeated monitoring at the same location over different dates.

5. location_name

Purpose: Provides the descriptive name of the sampling location.

Required input: An identifiable site name.

Example: "Demonstration River Point A"

For an actual field record: A documented name such as a named river section, community water intake or designated monitoring station.

Validation: The location name must correspond to the location register.

Why it matters: Helps users understand where a sample was collected without relying solely on identification codes.

6. community

Purpose: Identifies the community associated with the sampling location.

Required input: The verified community name.

Example: "Demo Community A"

For an actual field record: Enter the officially or locally recognised community name after confirming its spelling and location.

Validation: Do not invent community names or identify an actual community from a synthetic record.

Why it matters: Helps identify the communities represented in monitoring activities.

7. district

Purpose: Identifies the administrative district containing the sampling location.

Required input: The verified district name.

Example: "Demonstration District"

For an actual field record: Enter the correct Metropolitan, Municipal or District Assembly jurisdiction.

Validation: Must agree with the location's administrative jurisdiction.

Why it matters: Supports geographical reporting and identification of responsible local authorities.

8. region

Purpose: Identifies the administrative region.

Required input: The official regional name.

Example: "Ashanti Region"

Validation: Must use the recognised administrative region name.

Why it matters: Enables regional comparisons and organisation of monitoring records.

---

GROUP B: SAMPLE COLLECTION AND MEASUREMENT INFORMATION

9. sample_type

Purpose: Identifies the type of water sampled.

Required input: A defined sample category.

Examples:

- "Surface water"
- "Groundwater"
- "Drinking water"
- "River water"
- "Stream water"
- "Pond water"

Validation: Select from the approved sample-type vocabulary. Do not use vague descriptions such as "water sample".

Why it matters: Different water sources may require different sampling and analytical procedures.

10. collection_date

Purpose: Records the date the water sample was physically collected.

Required input: Actual sample collection date.

Example: "2026-12-13"

Validation: Must use YYYY-MM-DD format.

Why it matters: Establishes when the sample was collected and supports the reconstruction of its handling history.

11. collection_time_utc

Purpose: Records the time the sample was collected in Coordinated Universal Time.

Required input: Actual collection time.

Example: "09:00"

Validation: Use the 24-hour clock and identify the time zone consistently.

Why it matters: Enables accurate comparison of collection and measurement events.

12. measurement_date

Purpose: Records the date a particular water-quality measurement was performed.

Required input: Actual measurement date.

Example: "2026-12-13"

Validation: Must use YYYY-MM-DD format.

Why it matters: The measurement may occur at a different time from sample collection, particularly when laboratory analysis is involved.

13. measurement_time_utc

Purpose: Records the time the measurement was performed.

Required input: Actual measurement time in UTC.

Example: "09:05"

Validation: Use the 24-hour clock.

Why it matters: Allows reviewers to establish the time between sample collection and measurement.

14. collector_id

Purpose: Identifies the individual responsible for collecting the sample.

Required input: A unique collector identifier.

Example: "MON-DEMO-001"

For an actual field record: An assigned monitoring-team identifier linked to an authorised project personnel register.

Validation: Must correspond to an existing project participant. Do not publish private identity information unnecessarily.

Why it matters: Establishes responsibility for sample collection and supports accountability.

15. parameter

Purpose: Identifies the water-quality characteristic being measured.

Required input: An approved parameter name.

Examples:

- "pH"
- "Electrical conductivity"
- "Turbidity"
- "Dissolved oxygen"
- "Water temperature"
- "Mercury"
- "Lead"
- "Arsenic"

Validation: Parameter names must follow an approved vocabulary.

Scientific restriction: Mercury, lead and arsenic results must be supported by suitable laboratory analytical methods. A basic multiparameter field meter cannot establish the concentration of these metals.

Why it matters: Identifies exactly what the measurement represents.

16. result_value

Purpose: Records the numerical result of the measurement.

Required input: A numerical measurement value.

Examples:

- pH: "6.8"
- Electrical conductivity: "420"
- Turbidity: "12.5"
- Dissolved oxygen: "5.6"
- Water temperature: "28.4"

Validation: Must be numeric and consistent with the parameter and unit.

Why it matters: Provides the actual result that will be analysed, compared or reviewed.

17. result_unit

Purpose: Specifies the unit associated with the measurement result.

Required input: The recognised measurement unit.

Examples:

- pH: "pH units"
- Electrical conductivity: "uS/cm"
- Turbidity: "NTU"
- Dissolved oxygen: "mg/L"
- Water temperature: "degC"
- Mercury: "µg/L" or another explicitly documented laboratory reporting unit.

Validation: The unit must match the parameter and analytical method.

Why it matters: Prevents incorrect comparisons between results reported using different measurement units.

---

GROUP C: EQUIPMENT AND CALIBRATION INFORMATION

18. equipment_id

Purpose: Identifies the instrument used to obtain the measurement.

Required input: A unique equipment register identifier.

Examples:

- "EQ-HI98194-001"
- "EQ-HACH-2100Q-001"

Validation: Must correspond to an equipment entry in the equipment register.

Why it matters: Links a result to the actual instrument used.

19. manufacturer

Purpose: Records the verified manufacturer of the instrument.

Required input: Manufacturer's official name.

Examples:

- "Hanna Instruments"
- "Hach"

Validation: Must match the manufacturer's product documentation.

Why it matters: Allows the instrument to be independently identified.

20. model

Purpose: Records the manufacturer's instrument model.

Required input: Exact product model.

Examples:

- "HI98194"
- "2100Q Portable Turbidimeter"

Validation: Must match the manufacturer documentation and the equipment register.

Why it matters: Different instrument models may have different measurement ranges, operating conditions and performance specifications.

21. serial_number

Purpose: Records the unique serial number assigned to the actual physical instrument.

Required input: Serial number from the instrument identification label.

Example: "Not recorded"

Validation: Must be copied from the actual instrument. Never invent a serial number based on the model.

Why it matters: Distinguishes one physical instrument from another instrument of the same model.

22. measurement_method

Purpose: Describes the procedure used to obtain the measurement.

Required input: A documented method appropriate to the parameter.

Examples:

- "Manufacturer specified pH measurement procedure"
- "Manufacturer specified conductivity measurement procedure"
- "Manufacturer specified turbidity measurement procedure"
- "Manufacturer specified dissolved oxygen measurement procedure"
- "Laboratory validated mercury analysis method"

Validation: The method must be appropriate for the parameter and instrument.

Why it matters: Allows reviewers to understand how the result was produced.

23. calibration_date

Purpose: Records the actual date the instrument was calibrated.

Required input: A documented calibration date.

Example: "Not documented"

Validation: Do not enter an assumed date or manufacturer's recommended calibration interval as an actual calibration date.

Why it matters: Helps determine whether the instrument's calibration status is documented.

24. calibration_method

Purpose: Describes the procedure used to calibrate the instrument.

Required input: The actual calibration procedure.

Examples:

- "pH calibration using certified buffer solutions"
- "Conductivity calibration using a certified conductivity standard"
- "Turbidity calibration using appropriate certified turbidity standards"

Validation: Record the procedure actually followed, not merely a general manufacturer's recommendation.

Why it matters: Makes calibration activities transparent and reviewable.

25. calibration_reference

Purpose: Identifies the reference standard used during calibration.

Required input: The reference solution, material or standard used.

Examples:

- "pH 4.01 certified buffer"
- "pH 7.01 certified buffer"
- "Conductivity reference standard with documented value and expiry"
- "Certified turbidity reference standard"

Validation: Record the actual reference value, manufacturer, batch or certificate details where available.

Why it matters: Establishes what the instrument was checked against.

26. calibration_operator

Purpose: Identifies the individual who performed calibration.

Required input: A unique technician or operator identifier.

Example: "TECH-DEMO-001"

Validation: Must correspond to an authorised project personnel record. Synthetic examples must be identified as such.

Why it matters: Establishes responsibility for calibration activities.

27. next_check_date

Purpose: Records the next scheduled calibration or instrument performance check.

Required input: A date established by the instrument's documented quality-control schedule.

Example: "Not scheduled"

Validation: Must be based on the approved calibration and maintenance procedure, not an invented date.

Why it matters: Supports equipment maintenance and prevents undocumented instrument checks.

28. calibration_status

Purpose: Describes the documented calibration state of the instrument at the time of measurement.

Approved example values:

- "Documented"
- "Not documented"
- "Expired"
- "Under review"
- "Not applicable"

Example: "Not documented"

Validation: A status of "Documented" requires supporting calibration evidence. A missing calibration record must not be classified as current.

Why it matters: Enables users and reviewers to identify measurements requiring additional scrutiny.

29. equipment_condition

Purpose: Records the physical and operational condition of the instrument when used.

Approved example values:

- "Operational; inspection documented"
- "Damaged"
- "Requires maintenance"
- "Not assessed"

Example: "Not assessed"

Validation: Must be based on an actual inspection or equipment condition record.

Why it matters: A damaged, poorly maintained or malfunctioning instrument may produce unreliable results.

---

GROUP D: FIELD CONDITIONS AND SAMPLE DESCRIPTION

30. field_conditions

Purpose: Records environmental conditions observed during sample collection or field measurement.

Required input: Specific observed conditions.

Examples:

- "Cloudy; light rainfall observed"
- "Clear sky; no rainfall observed during sampling"
- "Visible sediment disturbance near sampling point"
- "Water surface visibly affected by nearby discharge"

Validation: Record observations, not unsupported conclusions. Do not describe water as mercury-contaminated based on appearance.

Why it matters: Environmental conditions can affect sampling, measurement and interpretation.

31. uncertainty

Purpose: Records the measurement uncertainty associated with the result.

Required input: A documented uncertainty estimate and its basis, where available.

Examples:

- "±0.1 pH units; illustrative only"
- "±2% of reading; based on documented instrument specification"
- "Not quantified"

Validation: Uncertainty must be supported by a method, instrument specification or measurement uncertainty assessment. Do not invent uncertainty values.

Why it matters: Helps users understand the limitations and precision of a measurement.

32. sample_description

Purpose: Provides a descriptive account of the sample.

Required input: A concise description of the water sample and its collection context.

Example: "Illustrative surface-water sample from a demonstration river monitoring point."

For an actual field record: A factual description such as "Surface-water sample collected from the downstream sampling point; visible suspended sediment observed."

Validation: Descriptions must be factual and distinguish observations from interpretations.

Why it matters: Provides context that numerical measurements alone cannot supply.

---

GROUP E: EVIDENCE, DOCUMENTATION AND RECORD CONTROL

33. evidence_id

Purpose: Provides a unique identifier for the supporting evidence associated with the measurement.

Required input: A unique evidence identifier.

Example: "EVID-DEMO-001"

Validation: Must link to an actual evidence record or an explicitly labelled synthetic demonstration record.

Why it matters: Connects the measurement to its supporting documentation.

34. evidence_type

Purpose: Identifies the type of evidence associated with the measurement.

Approved examples:

- "Field photograph"
- "Laboratory report"
- "Calibration certificate"
- "Sample collection form"
- "Chain-of-custody form"
- "Instrument record"
- "Synthetic demonstration record"

Example: "Synthetic demonstration record"

Validation: Must accurately describe the supporting evidence.

Why it matters: Helps reviewers determine what documentation is available.

35. document_reference

Purpose: Identifies the document, report or evidence file associated with the record.

Required input: A document identifier or repository reference.

Examples:

- "DEMO-FIELD-001"
- "LAB-REPORT-2026-001"
- "CAL-CERT-2026-001"

Validation: A reference must resolve to an existing document or be clearly identified as a demonstration reference. Do not invent laboratory or calibration certificates.

Why it matters: Enables reviewers to locate the supporting documentation.

36. record_version

Purpose: Identifies the version of the measurement record.

Required input: A version number.

Example: "1.0"

Validation: Changes to a record must create a traceable version history rather than silently overwriting important information.

Why it matters: Allows users to determine whether a measurement record has been amended.

37. record_status

Purpose: Describes the current workflow status of the record.

Approved example values:

- "Draft"
- "Submitted"
- "Under review"
- "Reviewed"
- "Disputed"
- "Rejected"
- "Withdrawn"

Example: "Submitted"

Validation: A submitted record must not automatically be treated as reviewed or verified.

Why it matters: Separates data submission from independent assessment.

38. completeness_status

Purpose: Indicates whether the required information has been supplied.

Approved example values:

- "Complete"
- "Incomplete"
- "Complete for demonstration"
- "Pending information"

Example: "Complete for demonstration"

Validation: A demonstration record can be complete as an example while still lacking actual field evidence or calibration documentation.

Why it matters: Helps identify missing information without confusing completeness with scientific reliability.

39. quality_flag

Purpose: Identifies quality concerns or special conditions requiring attention.

Approved examples:

- "NONE"
- "CALIBRATION_NOT_DOCUMENTED"
- "REVIEW_CALIBRATION"
- "MISSING_LOCATION"
- "MISSING_UNIT"
- "POSSIBLE_DUPLICATE"
- "OUTSIDE_METHOD_RANGE"
- "LAB_RESULT_PENDING"
- "DEMONSTRATION_ONLY"

Example: "DEMONSTRATION_ONLY;CALIBRATION_NOT_DOCUMENTED"

Validation: Quality flags must be generated from defined rules or documented human review. A record must not be marked "NONE" if an identified quality issue remains unresolved.

Why it matters: Helps identify records that require additional checks before interpretation or publication.

---

GROUP F: REVIEW, ACCOUNTABILITY AND DATA ORIGIN

40. reviewer_id

Purpose: Identifies the person responsible for reviewing the measurement record.

Required input: A registered reviewer identifier.

Example: "Not assigned"

Validation: Must correspond to a reviewer who actually assessed the record. Do not assign a reviewer to a synthetic record as if a real review occurred.

Why it matters: Establishes accountability for independent review.

41. review_date

Purpose: Records the date the review was completed.

Required input: Actual review date.

Example: "Not reviewed"

Validation: Must not be populated with a planned review date or an invented date.

Why it matters: Establishes when the quality assessment took place.

42. review_notes

Purpose: Records the reviewer's findings, concerns, corrections or recommendations.

Required input: A concise and evidence-based review note.

Examples:

- "No review performed; synthetic demonstration record."
- "Calibration certificate not supplied; instrument status remains undocumented."
- "Laboratory report received; result and sample identification cross-check pending."

Validation: Review notes must reflect an actual assessment or clearly state that no review has occurred.

Why it matters: Creates an auditable explanation of review decisions.

43. data_origin

Purpose: Identifies where the data originated.

Approved example values:

- "Synthetic demonstration data"
- "Community field monitoring"
- "Research monitoring"
- "Laboratory analysis"
- "Public environmental dataset"

Example: "Synthetic demonstration data"

Validation: Must accurately identify the source of the information.

Why it matters: Prevents demonstration data from being mistaken for actual field observations or laboratory results.

44. data_status

Purpose: Describes the real-world status of the data.

Approved example values:

- "Not actual field measurement"
- "Field-collected; pending review"
- "Laboratory result; report attached"
- "Independently reviewed"
- "Disputed"
- "Withdrawn"

Example: "Not actual field measurement"

Validation: A record can only be described as independently reviewed when a documented review has actually occurred.

Why it matters: Gives users a clear understanding of the evidential status of the information.

---

4. Worked example: How one FieldProof record should be interpreted

The following example uses the first synthetic demonstration record.

Sample identifier: FP-GH-DEMO-001
Measurement identifier: MEAS-DEMO-001
Parameter: pH
Recorded result: 6.8 pH units
Proposed equipment: Hanna Instruments HI98194
Serial number: Not recorded
Calibration date: Not documented
Collector: MON-DEMO-001
Location: Demonstration River Point A
Data origin: Synthetic demonstration data
Data status: Not actual field measurement

What can be established?

The record demonstrates how FieldProof can connect a sample identifier, measurement result, proposed instrument model, location identifier and supporting evidence reference.

What cannot be established?

The record does not demonstrate that:

- A real water sample was collected.
- The Hanna HI98194 was physically used.
- The instrument was calibrated.
- The recorded pH value was independently measured.
- The sampling location exists.
- The result has been scientifically validated.

These distinctions are essential to maintaining the integrity of the system.

---

5. Proposed data-validation rules

FieldProof should implement the following checks when records are entered or imported.

Validation rule| Specific example| Expected system response
Unique sample ID| FP-GH-DEMO-001 entered twice| Flag possible duplicate
Valid date format| 13/12/2026| Reject or request YYYY-MM-DD
Numeric measurement| pH = six point eight| Request numeric value
Parameter-unit consistency| Turbidity recorded in mg/L| Flag for review
Equipment-register match| EQ-UNKNOWN-009| Reject or flag missing equipment
Calibration documentation| Calibration marked Documented without evidence| Flag for review
Missing serial number| Not recorded| Keep instrument identity incomplete
Unreviewed record| Reviewer ID not assigned| Do not label independently reviewed
Synthetic data| Data origin = Synthetic demonstration data| Display demonstration warning
Missing laboratory evidence| Mercury result without laboratory report| Flag for evidence review

The validation process must not automatically declare a result scientifically accurate simply because it passes a software check.

---

6. Relationship between the CSV dataset and other FieldProof records

The measurement dataset should eventually connect to separate registers and documents.

File or register| Information it contains
"sample-measurements.csv"| Individual sample and measurement records
"sensor-register.csv"| Equipment identity, manufacturer, model and calibration history
"data-dictionary.md"| Definitions, examples and validation rules for all dataset fields
"water-monitoring-protocol.md"| Procedures for sample collection, field measurement and quality control
"evidence-register.csv"| Supporting documents, photographs and laboratory reports
"location-register.csv"| Registered sampling locations and location metadata
"personnel-register.csv"| Monitoring personnel and authorised reviewer identifiers

These registers should be linked through unique identifiers rather than repeatedly entering inconsistent information.

---

7. Data protection and community accountability

FieldProof must protect the privacy and safety of communities and monitoring participants.

The system should:

1. Avoid publishing personal contact details and private identities.
2. Obtain appropriate consent before collecting or publishing identifiable information.
3. Restrict access to sensitive locations where disclosure could expose communities or vulnerable water sources to harm.
4. Preserve a record of changes to submitted measurements.
5. Provide a mechanism for correcting or disputing records.
6. Distinguish public information from restricted supporting evidence.
7. Avoid publishing children's personal information or identifiable health records.

Community participation must extend to decisions about data ownership, access, reuse and publication.

---

8. Scientific and evidential limitations

FieldProof is intended to improve the traceability, transparency and reviewability of environmental information.

It does not independently certify that a water source is safe or contaminated.

It does not replace accredited laboratory analysis, recognised sampling procedures, appropriate reference standards or regulatory monitoring requirements.

For example, a Hanna HI98194 can support field measurements of pH, electrical conductivity, dissolved oxygen and temperature. A Hach 2100Q can support turbidity measurements.

Neither instrument should be represented as directly measuring mercury concentration.

Where mercury contamination is investigated, appropriate sample collection, preservation, validated laboratory analysis and documented quality assurance are required.

A digital record, photograph, timestamp or GPS coordinate alone does not establish legal admissibility.

---

9. Future technical implementation

The data dictionary is intended to guide development of:

- Structured CSV imports and exports.
- JSON measurement records.
- Equipment registration and calibration histories.
- Unique sample and measurement identifiers.
- Automated data validation.
- Evidence attachment and document references.
- Record versioning and audit trails.
- Quality-control flags and review workflows.
- Public dashboards with privacy controls.

The software should preserve the distinction between submitted, reviewed, disputed and independently verified records.

Development principle

Every environmental measurement should be traceable to its source, its method, its equipment, its supporting evidence and its review history.

This principle is central to the development of FieldProof Ghana.
