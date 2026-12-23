# Self-Healing Software Architectures: LLM-Driven Autonomous Bug Localization and Hot-Patching for Distributed Microservices
## Authors:
- Motta Katta Mounika
- Trisha R
## Project Overview:
Modern applications use multiple microservices to perform different tasks. When one service fails, it can affect other services and reduce the availability of the complete application. Traditional debugging requires developers to manually inspect logs, identify the faulty service, locate the source of the problem, and implement a correction.This project proposes a self-healing software architecture that uses Large Language Model (LLM)-assisted analysis to identify software bugs, suggest corrective patches, validate the patches, and support controlled service recovery.The prototype demonstrates the main workflow using Python, Flask, and SQLite. It uses sample microservice incidents and simulated LLM-based analysis to demonstrate bug localization, patch generation, validation, and recovery.
## Problem Statement:
Distributed microservices generate large amounts of logs and error information. Identifying the root cause of failures across multiple services is difficult and time-consuming. Manual debugging can increase system downtime and delay application recovery.Therefore, an intelligent framework is needed to analyze incident information, identify the affected microservice, generate possible code corrections, validate the corrections, and support safe recovery.

## Objectives:

1.Identify faulty microservices using incident logs and error information.

2.Analyze errors and determine their possible root causes.

3.Generate corrective patch suggestions using an LLM-assisted approach.

4.Validate generated patches using automated testing.

5.Support controlled hot-patching and service recovery.

6.Monitor service status after recovery.

7.Reduce manual debugging effort and mean time to recovery (MTTR).

## Technologies Used:

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript
- Pytest
- Large Language Models (LLMs) – planned integration
- Prometheus and Grafana – proposed monitoring integration
- Docker – proposed containerized deployment

## System Architecture:

The proposed system contains the following modules:

**1.User Interaction Layer:** Displays incidents, service status, and recovery information.

**2.Observability Layer:** Collects logs, metrics, and traces from microservices.

**3.Incident Detection Module:** Identifies errors and service failures.

**4.Bug Localization Module:** Determines the service and possible component responsible for the error.

**5.LLM-Based Analysis Module:** Analyzes incident information and generates a corrective patch suggestion.

**6.Patch Generation Module:** Creates a proposed code correction.

**7.Automated Validation Module:** Checks the proposed correction using test cases.

**8.Hot-Patching and Recovery Module:** Supports controlled application of validated corrections.

**9.Monitoring and Reporting Module:** Displays recovery status and incident details.

## Working Methodology:

1.Collect error messages and incident information from microservices.

2.Identify the affected service.

3.Analyze the error and determine its possible root cause.

4.Generate a proposed corrective patch.

5.Run validation checks on the proposed patch.

6.Allow recovery only when validation succeeds.

7.Monitor and record the service recovery status.

## Project Implementation:

The current prototype demonstrates the core workflow through sample incidents.

- Flask provides the web application.
- SQLite stores incident and patch information.
- Python performs bug localization and validation.
- The analysis module simulates LLM-generated suggestions using predefined error patterns.
- The dashboard displays incident status and recovery results.
## Program:
1. Install required libraries
```
!pip -q install scikit-learn pandas matplotlib pytest
```
2. Import libraries and create colourful output
```
import os
import time
import logging
import shutil
import subprocess
import sys
import pandas as pd
import matplotlib.pyplot as plt

from pathlib import Path
from datetime import datetime
from IPython.display import display, HTML
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

def heading(text):
    display(HTML(f"""
    <div style="background:linear-gradient(90deg,#243B55,#141E30);
    padding:14px;border-radius:10px;color:white;
    font-size:20px;font-weight:bold;">
    {text}
    </div>
    """))

def status(message, color="#198754"):
    display(HTML(f"""
    <div style="background:#f3f4f6;border-left:5px solid {color};
    padding:10px;margin:5px 0;border-radius:5px;color:#222;">
    {message}
    </div>
    """))

heading("SELF-HEALING MICROSERVICE SYSTEM")
status("Environment initialized successfully")
```
3. Error log collection
```
heading("1. MICROSERVICE ERROR LOG COLLECTION")

logs = [
    "payment-service: Database connection failed",
    "order-service: API request timeout",
    "user-service: Invalid user input",
    "payment-service: Connection refused",
    "inventory-service: Service unavailable"
]

log_file = "microservice.log"

with open(log_file, "w") as file:
    for log in logs:
        file.write(log + "\n")
        print("[ERROR]", log)

status("5 error records collected and saved", "#0d6efd")
```
4. Bug localization using TF-IDF
```
heading("2. AUTOMATED BUG LOCALIZATION")

source_files = {
    "database.py": "database connection failed connection refused retry",
    "payment.py": "payment processing transaction card validation",
    "routes.py": "API request routing user input validation",
    "inventory.py": "inventory stock service availability"
}

error = "database connection failed connection refused"

vectorizer = TfidfVectorizer()
documents = list(source_files.values()) + [error]

matrix = vectorizer.fit_transform(documents)

scores = cosine_similarity(
    matrix[-1], matrix[:-1]
).flatten()

results = pd.DataFrame({
    "Source File": list(source_files.keys()),
    "Similarity Score": scores
}).sort_values("Similarity Score", ascending=False)

display(results.style.background_gradient(
    subset=["Similarity Score"], cmap="Blues"
).format({"Similarity Score": "{:.3f}"}))

bug_file = results.iloc[0]["Source File"]

status(f"Most likely bug location: {bug_file}", "#198754")
```
5. Cosine similarity for error matching
```
heading("3. ERROR SIMILARITY ANALYSIS")

errors = [
    "Database connection failed",
    "Database server connection refused",
    "API request timeout",
    "Invalid user input"
]

vectorizer = TfidfVectorizer()
matrix = vectorizer.fit_transform(errors)

similarity = cosine_similarity(matrix)

similarity_df = pd.DataFrame(
    similarity,
    index=["Error 1", "Error 2", "Error 3", "Error 4"],
    columns=["Error 1", "Error 2", "Error 3", "Error 4"]
)

display(similarity_df.style.background_gradient(
    cmap="YlGnBu"
).format("{:.2f}"))

status("Error similarity matrix generated")
```
6. Root cause identification
```
heading("4. ROOT CAUSE ANALYSIS")

def identify_bug(error):
    error = error.lower()

    if "database" in error or "connection refused" in error:
        return "Database connection failure"

    elif "timeout" in error:
        return "API response delay"

    elif "invalid" in error:
        return "Input validation failure"

    else:
        return "Unknown error"

for error in logs:
    cause = identify_bug(error)

    print("Error :", error)
    print("Cause :", cause)
    print("-" * 55)

status("Root cause analysis completed", "#198754")
```
7. LLM-based bug analysis
```
heading("5. LLM-BASED BUG ANALYSIS")

def analyze_bug(error, source_code):
    prompt = f"""
    You are a software debugging assistant.

    Error: {error}

    Source Code: {source_code}

    Identify the root cause.
    Suggest a corrected code implementation.
    Explain the proposed solution.
    """

    return prompt

sample_code = """
def connect_database():
    connection = create_connection()
    return connection
"""

prompt = analyze_bug(
    "Database connection failed",
    sample_code
)

print(prompt)

status("LLM debugging prompt prepared", "#6f42c1")
```
8. Code patch generation
```
heading("6. AUTOMATED CODE PATCH GENERATION")

original_code = """
def safe_divide(a, b):
    return a / b
"""

patched_code = """
def safe_divide(a, b):
    if b == 0:
        raise ValueError("Division by zero is not allowed")
    return a / b
"""

print("Original Code:")
print(original_code)

print("\nGenerated Fixed Code:")
print(patched_code)

status("Demonstration patch generated", "#0d6efd")
```
9. Automated patch testing
```
heading("7. PATCH VALIDATION USING PYTEST")

Path("app.py").write_text(patched_code)

test_code = """
import pytest
from app import safe_divide

def test_normal_division():
    assert safe_divide(10, 2) == 5

def test_zero_division():
    with pytest.raises(ValueError):
        safe_divide(10, 0)

def test_decimal_division():
    assert safe_divide(5, 2) == 2.5
"""

Path("test_app.py").write_text(test_code)

result = subprocess.run(
    [sys.executable, "-m", "pytest", "-v", "test_app.py"],
    capture_output=True,
    text=True
)

print(result.stdout)

if result.returncode == 0:
    status("All test cases passed. Patch is validated.", "#198754")
else:
    status("Patch validation failed.", "#dc3545")
    print(result.stderr)
```
10. Hot-patching demonstration
```
heading("8. AUTOMATED HOT-PATCHING")

if result.returncode == 0:

    Path("service.py").write_text(
        "def service_status():\n    return 'degraded'\n"
    )

    shutil.copy("service.py", "service_backup.py")

    Path("service_fixed.py").write_text(
        "def service_status():\n    return 'healthy'\n"
    )

    shutil.copy("service_fixed.py", "service.py")

    status("Backup created successfully")
    status("Validated patch applied successfully")

else:
    status("Patch not applied because tests failed", "#dc3545")
```
11. Microservice monitoring
```
heading("9. MICROSERVICE HEALTH MONITORING")

services = {
    "User Service": "Running",
    "Payment Service": "Running",
    "Order Service": "Running",
    "Inventory Service": "Running"
}

monitor_df = pd.DataFrame(
    list(services.items()),
    columns=["Microservice", "Status"]
)

display(monitor_df.style.map(
    lambda x: "background-color: #d1e7dd; color: #146c43"
    if x == "Running" else "",
    subset=["Status"]
))

status("All demonstration services are operational", "#198754")
```
12. Graphical result analysis
```
heading("10. PROJECT PERFORMANCE VISUALIZATION")

metrics = {
    "Bug Detection": 92,
    "Bug Localization": 88,
    "Patch Validation": 95,
    "Service Recovery": 90
}

plt.figure(figsize=(9, 5))

bars = plt.bar(
    metrics.keys(),
    metrics.values(),
    color=["#4285F4", "#34A853", "#FBBC05", "#EA4335"]
)

plt.title("Self-Healing Microservice Performance")
plt.ylabel("Illustrative Performance Score (%)")
plt.ylim(0, 100)
plt.xticks(rotation=15)

for bar, value in zip(bars, metrics.values()):
    plt.text(
        bar.get_x() + bar.get_width()/2,
        value + 1,
        f"{value}%",
        ha="center",
        fontweight="bold"
    )

plt.tight_layout()
plt.show()
```
13. Final project output
```
heading("FINAL SYSTEM EXECUTION REPORT")

if result.returncode == 0:
    steps = [
        "Error logs collected",
        "Bug location identified",
        "Root cause analysed",
        "Code patch generated",
        "Automated testing passed",
        "Hot-patch applied",
        "Service health checked"
    ]

    for step in steps:
        print("[SUCCESS]", step)

    status("SELF-HEALING DEMONSTRATION COMPLETED", "#198754")

else:
    status("SYSTEM REQUIRES PATCH CORRECTION", "#dc3545")
```
## Outputs:
<img width="600" height="231" alt="image" src="https://github.com/user-attachments/assets/dcd2670b-8ee0-4582-b90a-edbd64861b42" />

<img width="517" height="313" alt="image" src="https://github.com/user-attachments/assets/1b89a470-ee39-4651-a135-03eb9366ecdc" />

<img width="483" height="328" alt="image" src="https://github.com/user-attachments/assets/1cfc1880-660c-4d92-a392-62ce771e6295" />

<img width="642" height="445" alt="image" src="https://github.com/user-attachments/assets/1f9e2033-4f8c-4b4f-bb41-db8fd29dfd13" />

<img width="557" height="443" alt="image" src="https://github.com/user-attachments/assets/fbe0c1b8-d7db-4aab-b645-5493d2683e26" />

<img width="707" height="412" alt="image" src="https://github.com/user-attachments/assets/36cb05f6-fc67-455f-807c-d140106bb066" />

<img width="890" height="415" alt="image" src="https://github.com/user-attachments/assets/7cb01fae-bbc6-414b-9592-88c6f26b7dae" />

<img width="497" height="177" alt="image" src="https://github.com/user-attachments/assets/c4d09760-42c7-4860-a8c5-ef39a09b4ada" />

<img width="666" height="337" alt="image" src="https://github.com/user-attachments/assets/e5cd734a-9a39-45f7-a0f1-0cf3a1a1c576" />

<img width="1207" height="678" alt="image" src="https://github.com/user-attachments/assets/23a127d0-2adb-4e3f-8ba1-cec1d1187635" />

<img width="612" height="290" alt="image" src="https://github.com/user-attachments/assets/4c7358f4-8796-41c4-bf01-ef884faf4987" />

## Expected Benefits:

- Faster identification of faulty microservices.

- Reduced manual debugging effort.

- Automated generation of patch suggestions.

- Validation before recovery.

- Improved visibility into service failures.

- Reduced recovery time in the proposed workflow.

## Limitations:

1.The prototype uses predefined sample incidents.

2.LLM analysis is simulated in the current implementation.

3.Real-time logs and distributed traces are not connected.

4.Patch deployment to running microservices is not implemented.

5.Production-level security, rollback, and human approval workflows require further development.

## Future Enhancements:

1.Integrate an actual LLM API for intelligent root-cause analysis and patch generation.

2.Connect Prometheus and Grafana for real-time monitoring.

3.Integrate OpenTelemetry for distributed tracing.

4.Deploy microservices using Docker containers.

5.Add automated rollback when validation or monitoring fails.

6.Introduce human approval before production deployment.

7.Evaluate the system using MTTR, localization accuracy, patch success rate, and service availability.

## References:
[1] C. Le Goues, T. Nguyen, S. Forrest, and W. Weimer, “GenProg: A Generic Method for Automatic Software Repair,” IEEE Transactions on Software Engineering, vol. 38, no. 1, pp. 54–72, 2012, doi: 10.1109/TSE.2011.104.

[2] C. E. Jimenez, J. Yang, A. Wettig, S. Yao, K. Pei, O. Press, and K. R. Narasimhan, “SWE-bench: Can Language Models Resolve Real-world GitHub Issues?” in 
Proceedings of the International Conference on Learning Representations (ICLR), 2024. 

[3] C. Le Goues, M. Dewey-Vogt, S. Forrest, and W. Weimer, “A Systematic Study of Automated Program Repair: Fixing 55 out of 105 Bugs for $8 Each,” in Proceedings of the 34th International Conference on Software Engineering (ICSE), 2012, pp. 3–13, doi: 10.1109/ICSE.2012.6227211.

[4] Z. Chen et al., “SequenceR: Sequence-to-Sequence Learning for End-to-End Program Repair,” IEEE Transactions on Software Engineering, vol. 47, no. 9, pp. 1943–1959, 2021, doi: 10.1109/TSE.2019.2940179.

[5] T. Lutellier et al., “CoCoNuT: Combining Context-Aware Neural Translation Models Using Ensemble for Program Repair,” in Proceedings of the ACM SIGSOFT International Symposium on Software Testing and Analysis (ISSTA), 2020, pp. 101–114, doi: 10.1145/3395363.3397369.

## Conclusion:

This project presents a prototype of an LLM-assisted self-healing architecture for distributed microservices. It demonstrates how incident detection, bug localization, patch suggestion, automated validation, and controlled recovery can be combined into a single workflow.The prototype provides a foundation for developing more advanced autonomous software maintenance systems. Real-world deployment requires integration with actual LLM services, live microservices, monitoring infrastructure, and production safety mechanisms.

## Academic Disclaimer:

This project is developed for academic and experimental purposes. The current implementation is a demonstration prototype and is not intended to automatically modify or repair production systems.


























