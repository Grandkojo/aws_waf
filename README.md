# AWS Well-Architected & Cloud Adoption Framework Lab

This repository contains the deliverables for the lab: **"Design and Evaluate an AWS Solution Using the Well-Architected and Cloud Adoption Frameworks"**.

## Project Overview
The goal of this lab is to evaluate a traditional two-tier on-premises web application and design a cloud-native architecture on AWS that aligns with best practices. The assessment uses the **AWS Well-Architected Framework (WAF)** and the **AWS Cloud Adoption Framework (CAF)** to ensure operational excellence, security, reliability, performance, and cost-efficiency.

## Deliverables
1.  **[aws_waf_caf_assessment.md](aws_waf_caf_assessment.md)**: The core report containing:
    -   **Task 1**: Review of the existing architecture and risk identification.
    -   **Task 2**: WAF assessment table with observations, improvements, and recommendations.
    -   **Task 3**: CAF readiness summary across six perspectives (Business, People, Governance, Platform, Security, Operations).
    -   **Task 4**: Description and Mermaid diagram of the improved AWS architecture.
    -   **Reflection**: A brief summary of learning outcomes.

## Approach
-   **Step 1: Baseline Analysis**: I started by defining a standard suboptimal on-premises environment (single DB, manual scaling) to identify common risks like SPOFs and manual management overhead.
-   **Step 2: WAF Evaluation**: Each pillar was evaluated to find one strength and one improvement area, linking them to specific AWS services like CloudWatch, IAM, and Auto Scaling.
-   **Step 3: CAF Strategy**: I wrote detailed summaries for each CAF perspective (150-200 words each) to address organizational readiness and key migration enablers.
-   **Step 4: Design**: A Multi-AZ, load-balanced architecture was designed to satisfy all WAF pillars, visualized using Mermaid.

## How to View
The architecture diagram is embedded within the `aws_waf_caf_assessment.md` file using Mermaid syntax. It can be viewed directly on GitHub or any markdown viewer that supports Mermaid.
