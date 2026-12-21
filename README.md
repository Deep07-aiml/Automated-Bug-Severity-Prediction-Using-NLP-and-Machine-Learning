# Automated Bug Severity Prediction Using NLP and Machine Learning

## Abstract

Software bug reports are an important part of software maintenance.
Assigning an appropriate severity level helps development teams
understand the impact of reported issues and prioritize their
investigation. This project explores an automated approach to predicting
software bug severity from the **short description** of a bug report
using Natural Language Processing (NLP) and Machine Learning.

The project uses the Eclipse Bugzilla dataset and considers six severity
classes: **Blocker, Critical, Major, Minor, Normal, and Trivial**. Text
descriptions are transformed into numerical features using **TF-IDF**,
and multiple machine-learning classifiers are evaluated. The tuned
Linear Support Vector Machine (Linear SVM) achieved the best Macro
F1-score among the evaluated models. A Streamlit application is also
included to demonstrate severity prediction from user-entered bug
descriptions.

The system is intended to support human bug triage by providing a
predicted severity label. Its predictions should be reviewed by a
developer or triager before being used for decisions.

## Project Structure

``` text
Automated-Bug-Severity-Prediction/
│
├── README.md
├── app/
├── data/
├── notebooks/
├── reports/
├── results/
├── poster/
└── screenshots/
```

## Project Information

-   **Project:** Automated Bug Severity Prediction Using NLP and Machine
    Learning
-   **Dataset:** Eclipse Bugzilla
-   **Input:** Short bug description
-   **Text representation:** TF-IDF
-   **Best-performing model by Macro F1:** Tuned Linear SVM
-   **Application:** Streamlit

## Author

**Deep Patel**\
M.E. Software Engineering\
Gujarat Technological University\
Enrollment No.: 260280773006

**Project Guide:** Professor Tushar Champaneria
