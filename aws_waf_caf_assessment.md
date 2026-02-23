# AWS WAF & CAF Assessment Report

## Task 1 – Review the Existing Architecture

### Baseline Workload Components
The current on-premises architecture consists of a legacy two-tier stack:
1.  **Presentation Tier:** Two physical web servers running Apache, managed manually.
2.  **Database Tier:** A single dedicated MySQL server.
3.  **Networking:** A hardware load balancer distributing traffic to the web servers.
4.  **Security:** A corporate firewall at the perimeter with wide-open internal rules between the application and database tiers.
5.  **Lifecycle Management:** Manual deployments and patching; backups are performed weekly to local tape storage.

### Potential Risks and Weaknesses
-   **Single Point of Failure (SPOF):** The single database server and hardware load balancer are critical failure points.
-   **Limited Scalability:** Adding capacity requires purchasing and installing physical hardware, leading to downtime or long lead times.
-   **Manual Operations:** Errors in manual configuration and lack of automated recovery increase the Risk of Downtime.
-   **Inadequate Backup Strategy:** Weekly backups to physical tape are slow to recover and prone to media failure.
-   **Overly Permissive Security:** Lack of micro-segmentation allows lateral movement if one server is compromised.

---

## Task 2 – Evaluate the Workload Using the AWS Well-Architected Framework

| Pillar | Observation (Strength) | Improvement Area | Recommendation | Supporting AWS Service |
| :--- | :--- | :--- | :--- | :--- |
| **Operational Excellence** | Established manual runbooks for server maintenance. | Lack of automated deployment and system visibility. | Implement Infrastructure as Code (IaC) and centralized logging. | **AWS CloudFormation** / **Amazon CloudWatch** |
| **Security** | Perimeter firewall restricts external access. | Overly permissive internal security groups and lack of fine-grained access control. | Implement Security Groups (stateful firewalls) and IAM roles for least-privilege access. | **AWS IAM** / **VPC Security Groups** |
| **Reliability** | Redundant web servers provide some frontend availability. | Single-AZ deployment and manual recovery processes. | Deploy across multiple Availability Zones with automated health checks. | **Amazon Route 53** / **Multi-AZ RDS** |
| **Performance Efficiency** | Dedicated physical resources ensure low-latency local access. | Fixed capacity cannot handle traffic spikes efficiently. | Use Auto Scaling to dynamically adjust resources based on demand. | **Amazon EC2 Auto Scaling** |
| **Cost Optimization** | Low operating costs for already amortized hardware. | High CapEx for new capacity and pay-for-idle during low traffic. | Adopt a Pay-As-You-Go model with rightsizing and reserved instances. | **AWS Cost Explorer** / **AWS Trusted Advisor** |

---

## Task 3 – Apply the AWS Cloud Adoption Framework (CAF)

### Business Perspective
The Business Perspective ensures that IT investments are directly aligned with organizational goals and financial outcomes. For our two-tier application, moving to AWS isn't just a technical shift but a strategic opportunity. By migrating, we can transform fixed CapEx into variable OpEx, allowing the business to pay only for the resources used. This perspective involves key actions like defining a business case that highlights improved time-to-market for new features and better ROI through cost-optimized services like RDS and Auto Scaling. We must also identify business-critical KPIs, such as system availability and user transaction success rates, to measure the migration's success. Engaging stakeholders from finance and product management is essential to ensure the cloud strategy supports broader business agility. This ensures that the migration delivers tangible value, such as the ability to scale globally in minutes rather than months, directly impacting the company's competitive advantage in the digital marketplace.

### People Perspective
The People Perspective focuses on organizational readiness, culture, and skills development. Transitioning from on-premises manual server management to cloud-native operations requires a significant shift in the team's skillset. We need to identify skills gaps—such as a lack of familiarity with AWS IAM, VPC configurations, and automated deployment tools—and implement a comprehensive training and certification plan. This perspective also involves evolving traditional IT roles; for instance, system administrators may transition into Cloud Engineers or DevOps Specialists who focus on automation rather than hardware maintenance. Fostering a culture of experimentation and fast failure is also critical, as the cloud enables teams to test new ideas with minimal risk. By prioritizing people, we ensure that the staff is empowered to manage the new AWS environment effectively, reducing burnout and institutional resistance to change during the cloud transformation journey.

### Governance Perspective
The Governance Perspective focuses on orchestrating cloud initiatives while managing risks and ensuring compliance. To ensure a successful migration, we must establish a cloud program management office (PMO) to oversee the transition. This involves defining clear ownership for cloud resources and establishing guardrails to prevent unauthorized spending or security breaches. Key actions include setting up AWS Organizations with Service Control Policies (SCPs) to enforce compliance at the account level. We must also implement a tagging strategy to track costs by department and project, which facilitates better financial accountability and budget management. By integrating cloud governance into existing risk management frameworks, we ensure that the organization can innovate safely. This prevents "shadow IT" and ensures that all cloud activities align with corporate standards and regulatory requirements, such as GDPR or HIPAA, providing a stable foundation for long-term cloud growth.

### Platform Perspective
The Platform Perspective deals with the design, implementation, and optimization of the technical environment. For our two-tier workload, this means moving away from physical servers toward scalable, managed services. The primary action here is to design a landing zone on AWS that includes a well-structured VPC (Virtual Private Cloud) with private subnets for the database and public or NAT-protected subnets for the web servers. We should prioritize managed services like Amazon RDS to offload the heavy lifting of database administration, such as patching and backups. Additionally, we must adopt Infrastructure as Code (IaC) using tools like AWS CloudFormation or Terraform to ensure that the platform is reproducible and consistent across environments (Dev, Test, Prod). This shift reduces the "manual setup" burden and provides a robust, high-performance platform that can automatically scale based on workloads, ensuring that the technology stack is ready to support future application demands.

### Security Perspective
The Security Perspective focuses on protecting data, identities, and infrastructure in the cloud. Migration provides a chance to implement a "Zero Trust" architecture, where security is integrated at every layer rather than just at the perimeter. Essential actions include implementing fine-grained IAM roles to ensure that users and services have only the permissions they need (least privilege). We should also enable encryption for data at rest and in transit using AWS Key Management Service (KMS) and SSL/TLS certificates from AWS Certificate Manager. Centralized logging and threat detection through services like Amazon GuardDuty and AWS CloudTrail are critical for identifying and responding to security incidents in real-time. By automating security guardrails, we can ensure that security remains consistent as the application scales. This perspective transforms security from a roadblock into a business enabler, protecting the organization's reputation and customer data against evolving cyber threats.

### Operations Perspective
The Operations Perspective ensures that the cloud environment is managed efficiently and reliably. Moving from manual on-premises processes to the cloud allows us to adopt "Operations as Code." This involves automating routine tasks like patching, backups, and health monitoring. A key action is setting up Amazon CloudWatch to gain deep visibility into application performance and system health, with automated alerts and auto-recovery actions. We should also refine our incident management processes to leverage cloud elasticity—for instance, using automated snapshots and Multi-AZ failover to minimize recovery time objectives (RTO). Implementing CI/CD pipelines ensures that application updates are deployed safely and consistently. By focusing on operations, we ensure that the team can maintain high service levels with minimal manual intervention, allowing them to focus on high-value tasks that drive innovation rather than "keeping the lights on."

---

## Task 4 – Design an Improved Architecture

### Revised AWS Architecture Description
The improved architecture migrates the two-tier application to a highly available, secure, and scalable AWS environment. 

1.  **Network Topology:** A custom VPC spanning two Availability Zones (AZs) to ensure high availability.
2.  **Public Subnets:** Housing an Application Load Balancer (ALB) that distributes incoming traffic across the web servers.
3.  **Private Subnets (App Tier):** Amazon EC2 instances running the web server software, managed by an Auto Scaling Group (ASG) for dynamic scaling.
4.  **Private Subnets (Data Tier):** An Amazon RDS instance with Multi-AZ enabled for automated failover and synchronous data replication.
5.  **Security:** Security Groups act as virtual firewalls at each tier, restricting traffic only to necessary ports (e.g., ALB only accepts port 80/443, EC2 only accepts traffic from ALB).
6.  **Persistence & Backup:** S3 is used for long-term storage of logs and database backups via automated RDS snapshots.

### Architecture Diagram (Mermaid)

```mermaid
graph TD
    User([User]) -->|HTTPS| ALB[Application Load Balancer]
    
    subgraph VPC ["AWS VPC (Multi-AZ)"]
        subgraph AZ1 ["Availability Zone A"]
            subgraph PublicSubnetA ["Public Subnet"]
                ALB
            end
            subgraph PrivateAppSubnetA ["Private App Subnet"]
                ASG_EC2_A[EC2 Web Server]
            end
            subgraph PrivateDBSubnetA ["Private DB Subnet"]
                RDS_Primary[(RDS - Primary)]
            end
        end
        
        subgraph AZ2 ["Availability Zone B"]
            subgraph PublicSubnetB ["Public Subnet"]
                ALB
            end
            subgraph PrivateAppSubnetB ["Private App Subnet"]
                ASG_EC2_B[EC2 Web Server]
            end
            subgraph PrivateDBSubnetB ["Private DB Subnet"]
                RDS_Standby[(RDS - Standby)]
            end
        end
    end

    ASG_EC2_A --> RDS_Primary
    ASG_EC2_B --> RDS_Primary
    RDS_Primary -.->|Sync Replication| RDS_Standby

    subgraph Monitoring ["Management & Governance"]
        CW[CloudWatch]
        IAM[IAM Roles]
        S3[(Amazon S3 - Backups)]
    end

    ASG_EC2_A -.-> CW
    ASG_EC2_B -.-> CW
    RDS_Primary -.-> S3
```

### Alignment with WAF Pillars
-   **Operational Excellence:** Automated deployments via ASG and centralized monitoring with CloudWatch.
-   **Security:** Multi-layered defense with Security Groups, Private Subnets, and IAM roles.
-   **Reliability:** Multi-AZ deployment for both EC2 and RDS ensures no single point of failure.
-   **Performance Efficiency:** ALB and Auto Scaling respond dynamically to traffic patterns.
-   **Cost Optimization:** Pay-as-you-go pricing and rightsizing instances based on CloudWatch metrics.

---

## Reflection
Through this lab, I learned that migrating to the cloud is as much about organizational transformation as it is about technical infrastructure. Applying the AWS Well-Architected Framework (WAF) highlighted the critical importance of de-coupling components and ensuring high availability through Multi-AZ designs. I realized that on-premises risks, such as single points of failure and manual scaling, can be systematically mitigated using AWS managed services like RDS and Auto Scaling. 

Furthermore, using the Cloud Adoption Framework (CAF) allowed me to see the broader picture—from business value and people readiness to governance and operations. It became clear that a successful cloud journey requires a holistic approach, where technical excellence is supported by strategic planning and team empowerment. Designing the improved architecture reinforced how integrated AWS services work together to create a resilient, secure, and cost-effective environment, ultimately shifting the focus from infrastructure maintenance to business innovation.
