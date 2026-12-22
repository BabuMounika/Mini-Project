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

p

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


























