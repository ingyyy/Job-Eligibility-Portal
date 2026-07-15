# 🚀 Job Eligibility Portal

A automated screening and filtering command-line application built in Python for a junior role ("Junior Python Developer"). This system filters applicants dynamically based on three core technical questions while preventing program crashes through rigorous input validation and error handling.

---

## 🎯 Project Objectives
* **Logical Operators (`and` / `or`):** Implementing complex conditional logic using correct operator precedence and grouping with parentheses.
* **Input Validation & Exception Handling:** Using `try-except` blocks to handle non-integer values when requesting numerical data.
* **Robust Flow Control:** Utilizing `while` loops to ensure the user provides valid options before proceeding.

---

## 📊 Eligibility Criteria

An applicant is successfully accepted to the next stage only if they meet the following logical requirements:

1. **Must** be fluent/capable in Python coding.
2. **AND** must satisfy at least **one** of these two conditions:
   * Have **2 or more** completed projects or years of experience.
   * **OR** hold a university degree in Computer Science or have finished an intensive bootcamp.

---

## ⚙️ Logic Flowchart (Pseudocode)
```text
IF (knows_python IS True) AND (projects >= 2 OR has_degree_or_bootcamp IS True):
    -> Accept Candidate
ELSE:
    -> Reject Candidate


💻 Sample Runs
Successful Application
=== Welcome to the Job Eligibility Portal ===
Please answer the following screening questions:

1. Do you have a degree in Computer Science or completed a Bootcamp? (1 for Yes, 2 for No): 2
2. Enter the number of your personal projects or experience years: 3
3. Can you code in Python? (1 for Yes, 2 for No): 1

🎉 Congratulations! You have been accepted to the next interview stage.




Unsuccessful Application

=== Welcome to the Job Eligibility Portal ===
Please answer the following screening questions:

1. Do you have a degree in Computer Science or completed a Bootcamp? (1 for Yes, 2 for No): 2
2. Enter the number of your personal projects or experience years: 1
3. Can you code in Python? (1 for Yes, 2 for No): 1

Sorry, your current qualifications do not match our job requirements.
