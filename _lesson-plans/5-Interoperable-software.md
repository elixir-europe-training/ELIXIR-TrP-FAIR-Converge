---
number: 6.5
title: Interoperable Software
status: in_progress
layout: lesson-plan
permalink: "/plan/interoperable-software/"
redirect_from:
- "/units/fair-software/topics/5-Interoperable-software/"
authors:
- 0000-0001-9334-7190
- 0000-0002-1322-1553
reviewers: 
fair_elements:
- I
activities:
  before: []
  during:
  - title: Test whether two languages interpret the same CSV identifiers
    description: |-
      Give each pair the three-row fictional comma-separated values (CSV) file from the resource below. Ask them to predict what happens to the identifiers 001, 1 and 010 before they run any code.

      1. Save the sample file as `csv-identifier-check.csv`. In Python, use the standard library reader:

         ```python
         import csv
         with open("csv-identifier-check.csv", encoding="utf-8", newline="") as f:
             ids = [row["ExternalID"] for row in csv.DictReader(f)]
         print(ids, len(set(ids)))
         ```

      2. Read the same file in R. Compare the values with the source file and count the distinct identifiers:

         ```r
         ids <- read.csv("csv-identifier-check.csv")$ExternalID
         print(ids)
         length(unique(ids))
         ```

      3. Repeat in R with the type declared at import. Check that all three original identifiers remain distinct:

         ```r
         ids <- read.csv("csv-identifier-check.csv",
                         colClasses = c(ExternalID = "character"))$ExternalID
         print(ids)
         length(unique(ids))
         ```
      4. Ask each pair to describe the input contract they would document for another developer. Include the field's meaning, type, and an example of a valid value.

      **Trainer note:** Python preserves 001, 1 and 010 as strings with the default reader. Default R import infers 1, 1 and 10, so the number of distinct identifiers drops from three to two. Declaring the type on import restores the expected representation. An open format alone does not specify how every reader interprets its fields.
    duration_min: 15
    type: Group activity
    level: beginner
    learning_outcomes:
    - 3
  after: []
audience:
- Data stewards
- Software stewards
- Research software consultants
learning_outcomes:
- title: Be able to define vendor locking and why it is important to FAIR research software.
- title: Understand why the programming language itself can determine interoperability.
- title: Critique common data formats (e.g., csv) in the context of research software.
materials:
  participants: A computer with Python and R, and the example CSV file.
  trainer: The example CSV file, a text editor, and a prepared terminal or notebook.
additionalResources:
- title: 'Preserve CSV identifiers with leading zeros in R'
  url: https://spreadsheettoapp.ai/guides/r-csv-identifiers
  authors: Spreadsheet to App
doi: 10.5072/zenodo.627871
zenodo_concept_doi: 10.5072/zenodo.627830
zenodo_hash: 5916a153de9e59d5
---
## Topic, definition and scope

* Open-source programming languages
* Input/output data
* Instructional documentation
* Vendor locking

---

## Exercises

* What programming languages do your research colleagues typically use? Are they open?
* What data formats are recommended within your organisation? Do they align with DANS?
* How might a research software be 'locked' (untentionally or unintentionally) by the developer?

---

## Recommended reading

* Dealing with software collapse [(Hinsen, 2019)](https://doi.org/10.1109/MCSE.2019.2900945)
