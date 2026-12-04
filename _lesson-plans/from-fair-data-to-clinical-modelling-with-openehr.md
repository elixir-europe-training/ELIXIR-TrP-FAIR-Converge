---
number: ''
title: From FAIR Data to Clinical Modelling with openEHR
status: draft
layout: lesson-plan
authors:
  - 0009-0006-7885-1114
reviewers:
  - 0000-0002-7398-0594
summary: >-
  A beginner lesson of about 2.5 to 3 hours with a break. Starting from two
  hospitals recording “BP” differently, learners see how FAIR leads to the need

  for shared clinical models, compare the main health data standards, and build
  and export an openEHR template for the 6-7 clinic.
fair_elements:
  - I
  - R
learning_outcomes:
  - title: 'Remember: name the four FAIR principles and the four EIF layers'
    levels:
      - beginner
  - title: >-
      Understand: explain why a record can be opened but still misread, and why 
      FAIR does not mean public data.
    levels:
      - beginner
  - title: >-
      Apply: build and export an openEHR template from CKM archetypes in
      Archetype Designer.
    levels:
      - intermediate
  - title: |-
      Analyze: differentiate openEHR, FHIR, OMOP, SNOMED CT, LOINC and ATC by
       the question each one answers.
    levels:
      - intermediate
      - expert
  - title: >-
      Evaluate: check that their template holds only what the clinic needs and
      defend each entry set to 0..0.
    levels:
      - intermediate
      - expert
  - title: 'Create (optional stretch): design a second template for a new scenario.'
    levels:
      - intermediate
      - expert
activities:
  before:
    - title: Test the materials
      description: Run the exercise once yourself and check that all links open.
      duration_min: 15
      type: Test
      level: beginner
      learning_outcomes:
        - 3
        - 4
        - 5
        - 6
    - title: Prepare practical exercise
      description: "Keep the three ADL files saved locally in case CKM is slow or an export\_fails."
      duration_min: 10
      type: Prepare practical exercise
      level: beginner
      learning_outcomes:
        - 3
        - 4
        - 5
        - 6
    - title: Prepare a practical exercise
      description: >-
        Have a shared login or a pre-built repository ready in case sign-ups
        fail.
      duration_min: 10
      type: Prepare practical exercise
      level: beginner
      learning_outcomes:
        - 3
        - 4
        - 5
        - 6
  during:
    - title: Welcome
      description: >-
        Welcome the group and have everyone create their Archetype Designer
        account before teaching starts.
      duration_min: 10
      type: Welcome
      level: beginner
      learning_outcomes:
        - 1
        - 2
    - title: Initial Lecture
      description: |-
        The following topics should be covered:



        Why a record can be opened and still misread



        FAIR principles and the four EIF layers



        Differentiate openEHR, FHIR, OMOP, SNOMED CT, LOINC and ATC


        The content can be found in the content section of this lesson plan.
      duration_min: 20
      type: Presentation
      level: beginner
      learning_outcomes:
        - 1
        - 2
    - title: Knowledge sharing
      description: >-
        Open with the BP puzzle. Let learners list their own questions before
        you show the lesson’s.
      duration_min: 10
      type: Knowledge sharing
      level: beginner
      learning_outcomes:
        - 1
        - 2
    - title: Knowledge sharing
      description: >-
        Hand out the standards table with the last column blank and let pairs
        match each standard to its question.
      duration_min: 15
      type: Knowledge sharing
      level: beginner
      learning_outcomes:
        - 3
    - title: Practical exercise
      description: >-
        After the break, open one archetype in CKM and say plainly what an




        Entry, a data type, and a cardinality are, so beginners do not meet
        these words for the first time while clicking.



        Run the template exercise in pairs, pausing four times: after the CKM
        downloads, after the import, after the 0..0 step, and before the export.




        Explain yourself, since the lesson does not define it: the entry is not
        allowed in this template, and the archetype in CKM stays unchanged.




        Repeat this at the third pause.



        Pairs swap form previews and ask each other why a field is or is not
        there.
      duration_min: 20
      type: Practical exercise
      level: beginner
      learning_outcomes:
        - 3
    - title: Plenary discussion
      description: >-
        Close with each learner explaining archetype vs. template as if to a
        clinician.
      duration_min: 10
      type: Plenary discussion
      level: beginner
      learning_outcomes:
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
  after:
    - title: Check Training Deliverables
      description: >-
        The Trainer should check the following:



        Deliverables: the exported OPT file, a screenshot of the form preview,
        and a two-sentence definition of archetype and template.



        Success criterion: The template contains only the requested fields plus
        the elements inherited from the encounter archetype, and the learner can
        say why unused entries were constrained rather than deleted.
      duration_min: 20
      type: Check Training Deliverables
      level: beginner
      learning_outcomes:
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
prerequisites:
  - >-
    Basic idea of what a patient record or a form field is. No coding,    
    modelling, or standards experience needed.
terms4FAIRskills: []
additionalResources: []
delivery_format: in_person
levels:
  - intermediate
  - expert
sources:
  - title: OpenEHR learning pages
    url: 'https://openehr.org/the-ultimate-openehr-foundational-guide/'
  - title: The European Interoperability Framework in detail
    authors: Interoperable Europe Portal
    url: >-
      https://interoperable-europe.ec.europa.eu/collection/iopeu-monitoring/european-interoperability-framework-detail
  - title: Clinical Knowledge Manager
    url: 'https://ckm.openehr.org/ckm/'
  - title: Archetype Designer
    url: 'https://tools.openehr.org/designer/#/'
  - title: Index - FHIR v5.0.0
    url: 'https://www.hl7.org/fhir/'
  - title: LOINC Codes - Logical Observation Identifiers Names and Codes
    url: 'https://www.findacode.com/loinc/'
  - title: SNOMED CT - Home
    url: 'https://snomedbrowser.org/'
  - title: ATCDDD - ATC/DDD Index
    url: 'https://atcddd.fhi.no/atc_ddd_index/?code=N02BE01'
  - title: >-
      LOINC - LOINC is the international standard for identifying health
      observations, measurements, and documents.
    url: 'https://loinc.org/'
doi: 10.5072/zenodo.654767
zenodo_concept_doi: 10.5072/zenodo.654756
zenodo_hash: 4fb700c4f63c9d5f
---

