# AWS Well-Architected & Cloud Adoption Framework Lab

This repository contains the deliverables for the lab: **"Design and Evaluate an AWS Solution Using the Well-Architected and Cloud Adoption Frameworks"**.

## Project Overview
The goal of this lab is to evaluate a traditional two-tier on-premises web application and design a cloud-native architecture on AWS that aligns with best practices. The assessment uses the **AWS Well-Architected Framework (WAF)** and the **AWS Cloud Adoption Framework (CAF)** to ensure operational excellence, security, reliability, performance, and cost-efficiency.

## Deliverables
1.  **[aws_waf_caf_assessment.md](aws_waf_caf_assessment.md)**: The core report containing:
    -   **Review the Existing Architecture**: Review of the existing architecture and risk identification.
    -   **Evaluate the Workload Using the AWS Well-Architected Framework**: WAF assessment table with observations, improvements, and recommendations.
    -   **Apply the AWS Cloud Adoption Framework (CAF)**: CAF readiness summary across six perspectives (Business, People, Governance, Platform, Security, Operations).
    -   **Design an Improved Architecture**: Description and diagrams of the improved AWS architecture.
    -   **Reflection**: A brief summary of learning outcomes.

## Approach
-   **Step 1: Baseline Analysis**: I started by defining a standard suboptimal on-premises environment (single DB, manual scaling) to identify common risks like SPOFs and manual management overhead.
-   **Step 2: WAF Evaluation**: Each pillar was evaluated to find one strength and one improvement area, linking them to specific AWS services like CloudWatch, IAM, and Auto Scaling.
-   **Step 3: CAF Strategy**: I wrote detailed summaries for each CAF perspective (150-200 words each) to address organizational readiness and key migration enablers.
-   **Step 4: Design**: A Multi-AZ, load-balanced architecture was designed to satisfy all WAF pillars, visualized using Mermaid.

## How to View
The architecture diagrams are available within the `aws_waf_caf_assessment.md` file. This includes a static image located in the `imgs/` directory and a dynamic Mermaid diagram that can be viewed directly on GitHub or any markdown viewer that supports Mermaid.
