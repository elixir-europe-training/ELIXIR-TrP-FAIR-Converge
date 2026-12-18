---
number: '6.1'
title: >-
  Data Reusability and Interoperability in the Health-AI Data Alliance Limburg
  (HAIDAL): An IBD Use Case Study
status: ready_for_review
layout: lesson-plan
permalink: /plan/defining-research-software/
redirect_from:
  - /units/fair-software/topics/1-Defining-research-software/
authors:
  - 0000-0002-0185-5807
reviewers:
  - 0000-0002-7398-0594
fair_elements:
  - F
  - A
  - I
  - R
activities:
  during:
    - title: 'Lecture:  HAIDAL and the FAIR principles'
      description: "Note to the Teacher: The following is a teaching script to follow in a presentation for the introductory lesson&#x20;\n\n* Part I: Secondary use of Health-Data&#x20;\n* Description\n\nHealth data collected in different healthcare institutions are often stored using different data structures, clinical definitions and coding systems. These differences can make it difficult to combine, interpret and reuse data for research, even when the underlying clinical information is similar.\n\nThis lesson explores data interoperability and reusability in the Health-AI Data Alliance Limburg (HAIDAL), using inflammatory bowel disease (IBD) as a practical case study. It introduces the FAIR principles and explains how standards and terminologies can support the representation, exchange and secondary use of clinical information.\n\nParticipants examine the roles of openEHR, HL7 FHIR, the OMOP Common Data Model (CDM), SNOMED CT, LOINC and appropriate medication terminologies. Using examples from a synthetic IBD dataset, they explore patient demographics, IBD diagnoses, laboratory measurements, medication exposure, smoking status and clinical dates.\n\nThe lesson also addresses practical challenges in transforming data between systems. These include missing source codes, incorrect or incomplete terminology mappings, duplicate records, inconsistent dates, fragmented data and differences between source representations and target data models.\n\nThrough a case-based exercise, participants learn to document proposed mappings, identify unresolved questions and define the evidence needed to confirm that data have been transformed correctly. The emphasis is on making data understandable, traceable and suitable for reuse rather than assuming that a successful import automatically guarantees interoperability.\n\n* Part II: HAIDAL and the FAIR principles\n\nHAIDAL is a regional initiative intended to support collaboration around health data, research and AI. The alliance is working on making healthcare data available for reuse within pre-established legal and ethical frameworks. This includes, among other things, establishing a joint data infrastructure and pooling expertise within a regional expert pool. In this context, data reusability requires more than making datasets technically available. Researchers must also be able to discover relevant information, understand its meaning, assess its quality and determine whether it is suitable for a particular research question.\n\nIntroduce the four FAIR principles:\n\n* **Findable:** Data and metadata should be identifiable and discoverable.\n* **Accessible:** Clear procedures should describe how authorised users can obtain access.\n* **Interoperable:** Data should use representations and vocabularies that support consistent interpretation and exchange.\n* **Reusable:** Data should be sufficiently documented to support interpretation and reuse in future contexts.\n\nDiscuss the Health-RI FAIR Metroline as a practical resource for thinking about the steps involved in making data more FAIR. Emphasise that FAIRification is a workflow rather than a single technical conversion.\n\nIn health research, access restrictions, privacy, security, and governance remain essential. Making data FAIR does not necessarily mean making the underlying patient-level data publicly accessible.\n\n**2. Interoperability standards and clinical terminologies**\n\nAccording to the European Interoperability Framework (EIF), interoperability is the ability of organisations to interact toward mutually beneficial goals by sharing information and knowledge through the business processes they support, via the exchange of data between their ICT systems.\n\nThe EIF describes four layers of interoperability:\n\n1.\_ \_ \_ Technical\n\n2.\_ \_ \_ Organisational\n\n3.\_ \_ \_ Semantic (including syntactic)\n\n4.\_ \_ \_ Legal\n\nIn this part of the HAIDAL project, semantic interoperability will be used. Semantic interoperability concerns whether a receiving system can interpret exchanged information with its intended clinical meaning.&#x20;\n\nSyntactic interoperability, a key component of this, concerns whether systems can exchange and process information using compatible structure and formats.\n\nSome tools used to achieve this semantic interoperability, as mentioned in Table-1, are:\n\n* **openEHR:** Supports structured representation of clinical information.\n* **HL7 FHIR:** Supports standardised exchange of healthcare information.\n* **OMOP CDM:** Provides a common data structure and vocabulary framework for observational health research.\n* **SNOMED CT:** Represents clinical concepts, including diagnoses and certain patient characteristics.\n* **LOINC:** Identifies laboratory tests, measurements, and other observations.\n* **Medication terminologies:** Support the identification and standardisation of drug concepts, depending on the terminology and implementation used.\n\nThese resources are not interchangeable. Their roles should be defined explicitly within a data transformation workflow.\n\n**3. Understanding the IBD dataset**\n\nThe synthetic IBD dataset provides examples of clinical variables that may be relevant to research and secondary use (Table-2).\n\n*Table-2: IBD Dataset: Data Groups, Examples, and Mapping Considerations*\n\n| Data group                           | Examples                                    | What participants should examine                               |\n| ------------------------------------ | ------------------------------------------- | -------------------------------------------------------------- |\n| Patient demographics                 | Date of birth and sex                       | Definitions, source representation and target mapping          |\n| IBD diagnosis                        | Crohn’s disease or ulcerative colitis       | Diagnosis type, source code, diagnosis date and target concept |\n| Disease classification               | Montreal location and behaviour             | Clinical meaning and supporting documentation                  |\n| Laboratory and physical measurements | CRP, faecal calprotectin, height and weight | Source code, value, unit, date and proposed mapping            |\n| Medication                           | Adalimumab and other IBD treatments         | Drug identity, dose, unit, frequency and treatment dates       |\n| Smoking status                       | Current, former or never smoker             | Source terminology and the meaning of the recorded status      |\n| Visits and outcomes                  | Follow-up visits, surgery and death         | Event dates, availability and intended representation          |\n\nParticipants should distinguish between information specified in metadata and information actually present in the ETL input dataset.\n\nFor example, a metadata specification may define a laboratory measurement and identify a candidate terminology code. The code must still be present in the source representation and correctly handled by the mapping process before the expected target representation can be considered validated.\n\n**4. From synthetic data to OMOP**\n\nUse the intended data transformation as the central example:\n\n***Synthetic data → Source terminology/code → openEHR → EOS/OMOCL mapping → OMOP standard concept***\n\nExplain the different roles of the source value, source terminology and target concept.\n\nA source code describes the meaning assigned to a value in its originating context. An OMOP standard concept represents the intended target meaning in the OMOP vocabulary framework. The mapping process connects the two where an appropriate and validated mapping exists.\n\nParticipants should consider the following questions:\n\n* Is the data element clearly defined?\n* Is the source value present and interpretable?\n* Is the source terminology and code documented?\n* Are the unit and clinical date specified where relevant?\n* Is the proposed target concept appropriate for the variable?\n* Has the mapping been tested in the relevant environment?\n* Does the resulting OMOP record contain the expected value, date, unit and concept?\n\nA code recorded in an Excel reference does not automatically guarantee that the code reaches an openEHR composition or that EOS/OMOCL transforms it correctly. Validation must follow the data through the relevant stages.\n\n**5. Data reusability and mapping challenges**\n\nUse examples from the IBD case to discuss common interoperability problems.\n\n**Laboratory and physical measurements**\n\nCRP, faecal calprotectin, height and weight illustrate why values need appropriate definitions, units, dates and target concepts.\n\nA measurement may reach OMOP while its concept is missing or incorrect. Duplicate records may also occur even when a source dataset contains only one value for a particular variable. Such problems require investigation of the source records and mapping configuration rather than assuming that the Excel values themselves are duplicated.\n\n**IBD diagnoses and clinical dates**\n\nDiagnosis records should preserve the distinction between the diagnosis itself and the date on which the diagnosis was recorded or the clinical composition was created.\n\nA generic diagnosis entry does not adequately preserve the intended clinical meaning. Similarly, using a record date in place of the original diagnosis date can affect the interpretation of the patient's disease history and the validity of subsequent analyses.\n\nThe appropriate target field must be determined from the source definition and the intended OMOP representation.\n\n**Medication exposure**\n\nMedication information in a source dataset does not guarantee that corresponding records will appear in the OMOP DRUG\\_EXPOSURE table.\n\nDrug identity, terminology mapping, dose, dose units, frequency and treatment dates must be examined. Missing treatment dates or unresolved drug mappings should be documented rather than replaced with invented values.\n\n**Smoking status and death**\n\nSmoking status and death-related information demonstrate that source coding and target representation must be considered separately.\n\nA source code for smoking status requires an appropriate mapping and destination. Likewise, a death indicator and a date of death have different meanings. Survival analysis requires correctly represented outcome events and a defensible definition of the follow-up or censoring date.\n\n**Mapping status and evidence**\n\nParticipants should distinguish between:\n\n* **Documented:** The source definition or proposed mapping is recorded.\n* **Proposed:** A target representation has been suggested but not yet verified.\n* **Tested:** The transformation has been executed in the relevant environment.\n* **Validated:** The output has been checked against defined criteria and shown to meet the intended requirements.\n\nThese distinctions prevent a documented proposal or successful import from being mistaken for proof of complete semantic interoperability."
      duration_min: 15
      type: Lecture
      level: beginner
      learning_outcomes:
        - 1
    - title: Group discussion
      description: >-
        Compare the roles of openEHR, FHIR, OMOP CDM, SNOMED CT and LOINC using
        examples from the IBD case.
      duration_min: 15
      type: Facilitated Discussion
      level: intermediate
      learning_outcomes:
        - 2
    - title: 'Learning activity: Case-based mapping exercise'
      description: >-
        Participants work individually or in small groups with selected
        variables from the synthetic IBD dataset.


        For each variable, they complete a mapping specification containing:


        1. Data-element name and definition.

        2. Source value and source terminology, where applicable.

        3. Unit and clinical date, where relevant.

        4. Proposed OMOP destination and target concept.

        5. Current mapping status.

        6. Missing information or unresolved questions.

        7. A test that could verify the transformation.


        Participants then choose one variable and describe how they would trace
        it from the source data through openEHR and EOS/OMOCL to the expected
        OMOP record.


        The group discusses a case in which a value reaches openEHR but does not
        appear with the expected OMOP concept. Participants identify what
        evidence would help distinguish a source-data problem from a terminology
        or ETL mapping problem.
      duration_min: 15
      type: Workshop
      level: intermediate
      learning_outcomes:
        - 3
    - title: Pair exercise
      description: >-
        In pairs, complete a mapping specification for an IBD variable,
        including its definition, source code, value, unit, date, target and
        mapping status
      duration_min: 20
      type: Workshop
      level: intermediate
      learning_outcomes:
        - 3
    - title: Group Presentation
      description: >-
        Examine examples of duplicate measurements, generic diagnoses, incorrect
        dates and missing drug exposures. Classify each issue as a source-data,
        metadata, terminology or ETL problem
      duration_min: 10
      type: Group Analysis
      level: expert
      learning_outcomes:
        - 4
        - 5
    - title: Group presentation
      description: >-
        Ask each group to propose a traceable test for one variable and explain
        what evidence would confirm that the mapping worked correctly.
      duration_min: 10
      type: Group presentation
      level: expert
      learning_outcomes:
        - 5
        - 6
  before:
    - title: Independent Learning
      description: >-
        Ask participants to review the lesson overview and write down one
        question about clinical data reuse or interoperability.
      duration_min: 15
      type: Formulating pre-lesson knowledge
      level: beginner
      learning_outcomes:
        - 1
    - title: Independent Learning
      description: >-
        Ask participants to read the FAIR Cookbook’s[ <u>Introducing the FAIR
        Principles</u>](https://faircookbook.elixir-europe.org/content/recipes/introduction/brief-FAIR-principles.html)
        and note one way each FAIR principle could apply to clinical data
      duration_min: 60
      type: Reading
      level: beginner
      learning_outcomes:
        - 1
  after:
    - title: Individual Assignment
      description: >-
        Complete a mapping specification for at least two IBD variables. Mark
        each mapping as confirmed, proposed or unresolved.
      duration_min: 20
      type: Independent Learning
      level: expert
      learning_outcomes:
        - 3
        - 6
    - title: Individual Reflection
      description: >-
        Write a short reflection identifying one risk to data reusability and a
        validation check that could detect it.
      duration_min: 10
      type: Independent Learning
      level: expert
      learning_outcomes:
        - 4
        - 5
    - title: Optional Activity
      description: >-
        Optional extension: prepare a test plan tracing a source value through
        the intended openEHR → EOS/OMOCL → OMOP workflow
      duration_min: 20
      type: Independent or Pair Learning
      level: beginner
      learning_outcomes:
        - 6
    - title: Optional Assessment
      description: >-
        Participants complete a short case-based task in which they:


        1. Explain the difference between source terminology and an OMOP
        standard concept.

        2. Complete a mapping specification for at least two IBD data elements.

        3. Identify at least one metadata, terminology or mapping issue and
        explain why it affects data reuse.

        4. Propose a test to verify the relevant data transformation.


        Assessment should focus on the participants’ reasoning, correct use of
        terminology, traceability of the proposed mapping and ability to
        distinguish confirmed results from unresolved implementation issues.




        The lesson is successful when participants can explain not only what a
        proposed mapping should do, but also what evidence is required to
        demonstrate that it works
      duration_min: 60
      type: Independent Learning
      level: beginner
      learning_outcomes:
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
audience:
  - Data stewards
  - Software stewards
  - Research software consultants
learning_outcomes:
  - title: >-
      Remember: Define the FAIR principles and identify the roles of openEHR,
      HL7 FHIR, OMOP CDM, SNOMED CT, LOINC and appropriate medication
      terminologies in the HAIDAL IBD case study.
    levels:
      - beginner
  - title: >-
      Understand: Explain the difference between syntactic and semantic
      interoperability and describe how metadata, clinical definitions, dates,
      measurement units and terminology support data reusability.
    levels:
      - intermediate
  - title: >-
      Apply: Develop a basic mapping specification for selected (IBD) data
      elements, including their definitions, source terminology, source codes,
      values, units, clinical dates and proposed OMOP destinations.
    levels:
      - expert
  - title: >-
      Analyse: Examine synthetic (IBD) data and mapping specifications to
      identify missing information, inconsistent dates, duplicate measurements,
      incomplete terminology mappings and other potential interoperability
      problems.
    levels:
      - intermediate
  - title: >-
      Evaluate: Assess whether the available metadata and mapping documentation
      are sufficient to support data reuse, distinguishing confirmed mappings
      from proposals that require further validation.
    levels:
      - intermediate
  - title: >-
      Create: Develop a documented test case for tracing a clinical variable
      from synthetic source data through the intended openEHR and EOS/OMOCL
      workflow to its expected representation in OMOP.
    levels:
      - expert
prerequisites:
  - A basic understanding of electronic health records (EHRs) and clinical data.
  - General familiarity with the FAIR principles.
  - An introductory understanding of structured datasets and data models
  - >-
    An interest in health data management, clinical terminologies, data
    interoperability or secondary use of health data.
  - >-
    Previous experience/knowledge with interoperability tools like openEHR, HL7
    FHIR, OMOP CDM, SNOMED CT or LOINC is helpful but not essential
doi: 10.5072/zenodo.657599
zenodo_concept_doi: 10.5072/zenodo.627822
zenodo_hash: 1911c49ce6fddb80
delivery_format: in_person
levels:
  - intermediate
summary: >
  This lesson follows a practical progression from FAIR principles to clinical
  data standardisation, mapping and validation.

  Participants first explore why data reuse requires clear metadata and
  definitions. They then examine the complementary roles of clinical data
  standards and terminologies before applying these concepts to selected
  variables from the synthetic IBD dataset.


  The intended transformation is represented as:


  Synthetic data → Source terminology/code → openEHR → EOS/OMOCL mapping → OMOP
  standard concept

  The workflow provides a framework for investigating how clinical information
  should move between systems. The lesson emphasises that documenting a source
  code or proposing a target concept does not, by itself, establish that the
  mapping has been implemented successfully. The complete transformation must be
  tested and validated in the relevant environment.


  Topic


  FAIR principles and health data management.

  Syntactic and semantic interoperability.

  Clinical metadata, definitions and provenance.

  Clinical terminologies and standard data models.

  Data mapping and transformation between openEHR and OMOP.

  Data quality and validation for secondary use of health data.

  Practical challenges in the reuse of synthetic IBD data.


  Added value


  The lesson connects the FAIR principles and interoperability concepts to
  practical challenges in clinical data management.

  Using the IBD case, participants learn why a clinical value cannot be
  interpreted independently of its definition, unit, date, source terminology
  and provenance. They also learn to distinguish problems in the source dataset
  from problems in terminology mapping or ETL implementation.

  The practical exercise encourages participants to document uncertainty rather
  than invent missing codes or assume that a proposed mapping is correct. These
  skills support transparent, reproducible and responsible reuse of health data
  across institutions and research environments.
tasks:
  - title: 1.0 Prepare the participants for the before the lesson activities
    description: >-
      Assign these tasks to participants prior to the live session to build
      foundational context.
  - title: >-
      2.0 Facilitate the live session in five sequential blocks, moving from
      theory to hands-on clinical data mapping and quality evaluation.
    description: >-
      Introduce FAIR & HAIDAL (10 min | Presentation & Discussion | LO 1):



      Present an overview of the FAIR principles and HAIDAL.



      Prompt participants to identify how metadata and governance directly
      support data reuse (incorporating their pre-lesson notes).



      Compare Standards & Terminologies (15 min | Facilitated Discussion | LO
      2):


      Lead a comparison of the distinct roles of openEHR, FHIR, OMOP CDM, SNOMED
      CT, and LOINC.


      Anchor the discussion using concrete examples from the Inflammatory Bowel
      Disease (IBD) case study.


      Draft a Variable Mapping Specification (20 min | Pair Exercise | LO 3):


      Pair up participants and assign an IBD variable.


      Instruct each pair to complete a full mapping specification covering:
      definition, source code, value, unit, date, target, and mapping status.


      Diagnose Data Quality Issues (15 min | Group Analysis | LO 4–5):


      Form small groups and distribute examples of common mapping pitfalls
      (duplicate measurements, generic diagnoses, incorrect dates, and missing
      drug exposures).


      Have groups classify each error as a source-data, metadata, terminology,
      or ETL problem.


      Design & Present Traceable Tests (10 min | Group Presentation | LO 6):


      Keep participants in their groups and have each group propose a traceable
      test for one variable.


      Ask groups to briefly present their test and explain what specific
      evidence confirms the mapping worked as intended.
  - title: >-
      3.0 Assign these follow-up tasks to consolidate applied mapping and
      validation skills.
    description: >-
      Expand Mapping Specifications (20 min | Individual | LO 3, 6): Have
      participants independently complete mapping specifications for at least
      two additional IBD variables, explicitly marking each status as confirmed,
      proposed, or unresolved.


      Write a Data Reusability Reflection (10 min | Individual | LO 4–5): Ask
      participants to write a brief reflection identifying one specific risk to
      data reusability and proposing a validation check capable of detecting it.


      Optional Extension — End-to-End Test Plan (20 min | Individual or Pair |
      LO 6): Offer advanced participants the option to draft a full test plan
      tracing a single source value through the complete openEHR → EOS/OMOCL →
      OMOP workflow
materials:
  participants: 'Computer and Internet Access '
sources:
  - url: 'Health-RI: The FAIR Metroline – Steps for your FAIRification Workflow'
    title: The FAIR Metroline - Steps for your FAIRification Workflow
    type: Internet
  - title: Health AI& Data Alliance Limburg (HAIDAL)
    url: >-
      https://www.brightlands.com/data-ai-campus/expertises/health-ai-data-alliantie-limburg
  - title: 'OHDSI: Data Standardization'
    url: 'https://www.ohdsi.org/data-standardization/'
  - title: OMOP Common Data Model documentation
    url: 'https://ohdsi.github.io/CommonDataModel/'
  - title: openEHR
    url: 'https://openehr.org/'
  - title: HL7 FHIR
    url: 'https://www.hl7.org/fhir/'
  - title: SNOMED International
    url: 'https://www.snomed.org/'
  - url: 'https://loinc.org/'
    title: LOINC
take_home: >-
  True clinical interoperability isn't just moving data between systems—it's
  preserving its meaning, provenance, and context through documented, validated
  mappings.
---

