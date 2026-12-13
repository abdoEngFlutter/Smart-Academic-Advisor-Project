# Smart Academic Advisor

## 1. Project overview

Smart Academic Advisor is a small knowledge-based academic advising system built as an OWL ontology in Protégé. It demonstrates how a reasoner can infer whether a student is eligible to enroll in **Programming II** based on completed prerequisite courses.

This is a fictional teaching example. Student names, IDs, and course records are sample data only.

## 2. Problem definition

- **Intended user:** an academic advisor or a student checking course eligibility.
- **Problem:** manually checking prerequisite completion can be repetitive and error-prone.
- **Knowledge needed:** students, courses, course categories, completed courses, and prerequisite relationships.
- **Question answered:** which students have completed Programming I and are therefore eligible for Programming II?

## 3. Scope and assumption

For this demonstration, Programming I is the only prerequisite for Programming II. A student is classified as eligible when the ontology contains a `hasCompletedCourse` relationship from that student to an individual belonging to the `ProgrammingI` class.

The project demonstrates prerequisite-based eligibility only. It does not model GPA, seat availability, registration dates, fees, academic warnings, or other university regulations.

## 4. Ontology structure

### Classes

| Class | Meaning |
|---|---|
| `Person` | General person class |
| `Student` | A person who studies at the university |
| `Course` | A university course |
| `ComputingCourse` | A computing course; subclass of Course |
| `ProgrammingCourse` | A programming course; subclass of ComputingCourse |
| `IntroductoryProgrammingCourse` | An introductory programming course |
| `ProgrammingI` | The first programming course |
| `ProgrammingII` | The second programming course |
| `MathematicsCourse` | A mathematics course |
| `EligibleForProgrammingII` | A defined class whose members are inferred by the reasoner |

### Object properties

| Property | Domain | Range | Meaning |
|---|---|---|---|
| `hasCompletedCourse` | Student | Course | Connects a student to a completed course |
| `hasPrerequisite` | Course | Course | Connects a course to one of its prerequisites |

### Data properties

| Property | Domain | Range | Meaning |
|---|---|---|---|
| `studentID` | Student | xsd:string | Student identifier; functional |
| `fullName` | Student | xsd:string | Student's name |
| `courseCode` | Course | xsd:string | Course code; functional |
| `courseTitle` | Course | xsd:string | Course title |

### Sample individuals

- Courses: `Programming_I`, `Programming_II`, and `Mathematics_I`.
- Students: `Student_Alice`, `Student_Sara`, and `Student_Omar`.
- Alice and Sara have completed Programming I.
- Omar has completed Mathematics I only.
- Programming II has Programming I as its prerequisite.

The same sample records are summarized in `Sample_Data.csv` and are already included in the OWL ontology.

## 5. Logical definition and expected inference

The class `EligibleForProgrammingII` is defined using an OWL equivalent-class axiom:

`EligibleForProgrammingII ≡ Student AND (hasCompletedCourse SOME ProgrammingI)`

In plain language: an individual belongs to `EligibleForProgrammingII` if it is a Student and has completed at least one course that is an instance of `ProgrammingI`.

Expected inferred members with the supplied data:

- `Student_Alice`
- `Student_Sara`

`Student_Omar` is not inferred as eligible because the supplied data links Omar only to `Mathematics_I`.

No SWRL rules are used. The inference is produced by the OWL class definition and the reasoner.

## 6. How to open and run the project in Protégé

1. Install and open **Protégé Desktop**.
2. Select **File > Open** and open `Smart_Academic_Advisor.owl`.
3. Check that the ontology loads without parsing errors.
4. Open the **Reasoner** menu and select **HermiT** (or another OWL 2 DL-compatible reasoner available in your Protégé installation).
5. Select **Reasoner > Start reasoner**.
6. Open the **Classes** tab and expand `EligibleForProgrammingII`.
7. Check the inferred instances. Alice and Sara should appear under the inferred class membership.
8. Open **Window > Tabs > DL Query** if the DL Query tab is not visible.
9. Enter the queries listed in `Queries.dlq` and execute them. Make sure the reasoner is running and the DL Query tab is set to show inferred results where that option is available.

Menu names can vary slightly between Protégé versions.

## 7. Queries

The project uses Protégé's DL Query tab with Manchester-style class expressions. The query expressions and their purposes are documented in `Queries.dlq`.

## 8. Testing

Use the test cases in `Test_Cases.md`.

- Baseline test: Alice and Sara should be inferred as eligible.
- Change-input test: remove Sara's `hasCompletedCourse` link to `Programming_I`, run the reasoner again, and check that Sara is no longer inferred as eligible.

Important OWL note: OWL uses the **open-world assumption**. If Sara is no longer inferred as eligible after the assertion is removed, that does not prove she has failed Programming I; it means the ontology no longer has sufficient asserted information to infer eligibility.

After completing the change-input test, restore the original assertion if you want to return the ontology to its baseline state.

## 9. Reproducibility

All required baseline ontology data is stored in `Smart_Academic_Advisor.owl`. To reproduce the baseline result, reopen the original file and start the reasoner. To reproduce the changed-input test, remove the specified assertion in Protégé and start the reasoner again.

## 10. Files in this package

- `Smart_Academic_Advisor.owl` — OWL ontology, axioms, sample courses, and sample students.
- `Sample_Data.csv` — readable summary of the sample data.
- `Queries.dlq` — DL Query expressions and explanations.
- `Test_Cases.md` — test inputs, expected results, and actual-result recording guidance.
- `Discussion_Guide_Arabic.md` — Arabic explanation and suggested live-demo sequence.
