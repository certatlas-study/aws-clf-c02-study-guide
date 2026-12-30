# AWS Certified Cloud Practitioner (CLF-C02) — Sample Self-Quiz Flashcards

30 original self-quiz flashcards selected proportionally across all 4 official CLF-C02 Exam Guide v1.3 domains from the free 90-card CertAtlas Anki sample deck. Click **Show answer** to reveal each explanation, why it matters, and common exam traps.

> **Disclaimer:** Unofficial independent study aid created with AI assistance and human review. Not affiliated with, sponsored by, or endorsed by Amazon Web Services, Inc. Zero exam dumps or recalled exam questions.

---

## Domain 1: Cloud Concepts (24%)

### 1.1 (Task 1.1)

**Q:** What is the difference between cloud scalability and elasticity?

<details>
<summary>Show answer</summary>

**Answer:** **Scalability** is the ability to handle more load by adding capacity. **Elasticity** automatically adds and removes capacity as demand changes.

- **Why it matters:** Elasticity avoids paying for idle resources after a demand peak.
- **Watch out / Compare:** Vertical scaling makes one resource larger; horizontal scaling adds or removes resource instances.

</details>

### 1.2 (Task 1.1)

**Q:** A museum website should stay online if one data center loses power. Which cloud design best addresses this?

<details>
<summary>Show answer</summary>

**Answer:** Deploy the website across **multiple Availability Zones** in the same Region, behind a load balancer.

- **Why it matters:** Availability Zones have separate power, cooling, and networking, so one zone's failure need not stop the application.
- **Watch out / Compare:** Adding more servers inside a single Availability Zone increases capacity but still leaves that zone as a single point of failure.

</details>

### 1.3 (Task 1.1)

**Q:** The ability to launch and test new resources in minutes, rather than waiting weeks to buy hardware, is called cloud [____].

<details>
<summary>Show answer</summary>

**Answer:** The ability to launch and test new resources in minutes, rather than waiting weeks to buy hardware, is called cloud **agility**.

Agility shortens experimentation and release cycles.

- **Why it matters:** Teams can stop unsuccessful experiments quickly because they do not need a long-term hardware investment.
- **Watch out / Compare:** Agility concerns speed of change; elasticity concerns matching capacity to demand.

</details>

### 1.4 (Task 1.1)

**Q:** Name three benefits a company gains from using the AWS global infrastructure.

<details>
<summary>Show answer</summary>

**Answer:** Rapid deployment in new locations, **lower latency** for users near those locations, and the ability to place data where residency requirements demand.

- **Why it matters:** Choosing locations affects user experience, resilience, and legal obligations.
- **Watch out / Compare:** A global infrastructure does not automatically replicate every resource; customers choose where to deploy and copy data.

</details>

### 1.5 (Task 1.1)

**Q:** A retailer wants customers worldwide to receive its product images from caches located close to each viewer. Which service fits?

<details>
<summary>Show answer</summary>

**Answer:** **Amazon CloudFront**, a content delivery network that caches content at edge locations.

- **Why it matters:** Serving cached content near viewers reduces latency and the load on the origin.
- **Watch out / Compare:** Amazon Route 53 answers DNS queries; it does not itself cache and deliver website images.

</details>

### 1.6 (Task 1.2)

**Q:** Which six pillars make up the AWS Well-Architected Framework?

<details>
<summary>Show answer</summary>

**Answer:** **Operational excellence, security, reliability, performance efficiency, cost optimization,** and **sustainability**.

- **Why it matters:** The pillars give teams a structured way to review a workload and balance tradeoffs.
- **Watch out / Compare:** The AWS Cloud Adoption Framework uses six organizational perspectives instead of these workload pillars.

</details>

### 1.7 (Task 1.2)

**Q:** An engineering team replaces manual server changes with small, reversible, automated deployments and reviews incidents to improve its procedures. Which Well-Architected pillar is the main focus?

<details>
<summary>Show answer</summary>

**Answer:** **Operational excellence**. It covers running and monitoring systems and continuously improving processes.

- **Why it matters:** Small reversible changes reduce the impact of mistakes and make failures easier to learn from.
- **Watch out / Compare:** Reliability focuses on performing intended functions and recovering from failures; the improvement of operating procedures points to operational excellence.

</details>


## Domain 2: Security and Compliance (30%)

### 2.1 (Task 2.1)

**Q:** Under the AWS shared responsibility model, AWS is responsible for security [____] the cloud, and customers are responsible for security [____] the cloud.

<details>
<summary>Show answer</summary>

**Answer:** Under the AWS shared responsibility model, AWS is responsible for security **of** the cloud, and customers are responsible for security **in** the cloud.

AWS protects the physical facilities, hardware, and infrastructure that run its services.

- **Why it matters:** Knowing the boundary prevents customers from assuming AWS secures their data and configuration.
- **Watch out / Compare:** The exact customer tasks vary with the service and the amount of management AWS provides.

</details>

### 2.2 (Task 2.1)

**Q:** For an Amazon EC2 virtual server, which security tasks remain with the customer?

<details>
<summary>Show answer</summary>

**Answer:** Patching the **guest operating system and applications**, configuring firewalls and permissions, and protecting customer data.

- **Why it matters:** EC2 gives the customer control over the operating system, along with responsibility for it.
- **Watch out / Compare:** AWS still manages the hypervisor, physical hosts, and data centers beneath EC2.

</details>

### 2.3 (Task 2.1)

**Q:** A team moves a database from Amazon EC2 to Amazon RDS. Which maintenance responsibility moves to AWS?

<details>
<summary>Show answer</summary>

**Answer:** AWS takes over **managed database infrastructure tasks**, including underlying host and operating system maintenance and managed database patching.

- **Why it matters:** Managed services reduce operational work while leaving customers responsible for their data.
- **Watch out / Compare:** Customers still control RDS access permissions, network access, data classification, and encryption choices.

</details>

### 2.4 (Task 2.1)

**Q:** How does shared responsibility apply to AWS Lambda?

<details>
<summary>Show answer</summary>

**Answer:** AWS manages the underlying servers, operating system, and runtime infrastructure. The customer secures **function code, input data, and IAM permissions**.

- **Why it matters:** Serverless services shift more infrastructure maintenance to AWS.
- **Watch out / Compare:** Using Lambda does not remove the customer's duty to grant the function only necessary permissions.

</details>

### 2.5 (Task 2.1)

**Q:** An auditor asks whether AWS or the customer is responsible for discarding and destroying physical storage devices in an AWS data center. What is the answer?

<details>
<summary>Show answer</summary>

**Answer:** **AWS** is responsible for physical media decommissioning and destruction.

- **Why it matters:** Physical infrastructure is always part of AWS security of the cloud.
- **Watch out / Compare:** The customer is responsible for deciding when to delete its own data and for configuring retention.

</details>

### 2.6 (Task 2.1)

**Q:** Give examples of controls that both AWS and customers perform in shared responsibility.

<details>
<summary>Show answer</summary>

**Answer:** **Patch management, configuration management, and awareness and training** are shared controls. Each party performs them for the layers it controls.

- **Why it matters:** Both sides contribute to security, but they apply these controls to different parts of the stack.
- **Watch out / Compare:** Physical and environmental controls are inherited by customers from AWS; customers do not maintain AWS data centers.

</details>

### 2.7 (Task 2.2)

**Q:** A prospective customer asks a company for AWS SOC reports and ISO certifications. Where can the company download these documents?

<details>
<summary>Show answer</summary>

**Answer:** **AWS Artifact**, the on-demand portal for AWS compliance reports and agreements.

- **Why it matters:** Customers can use these reports as evidence when assessing inherited AWS controls.
- **Watch out / Compare:** Downloading an AWS report does not by itself make the customer's application compliant.

</details>

### 2.8 (Task 2.2)

**Q:** How do AWS CloudTrail, Amazon CloudWatch, and AWS Config differ?

<details>
<summary>Show answer</summary>

**Answer:** **CloudTrail** records API activity. **CloudWatch** collects metrics, logs, and alarms. **Config** records resource configurations and evaluates them against rules.

- **Why it matters:** Together they answer who made a call, how a system is performing, and how a resource changed.
- **Watch out / Compare:** AWS Artifact stores compliance reports; it is not a live monitoring or activity-logging service.

</details>

### 2.9 (Task 2.2)

**Q:** Protecting data while it moves across a network is encryption [____]; protecting stored data is encryption [____].

<details>
<summary>Show answer</summary>

**Answer:** Protecting data while it moves across a network is encryption **in transit**; protecting stored data is encryption **at rest**.

TLS commonly protects data in transit; AWS KMS commonly manages keys for data at rest.

- **Why it matters:** Data can be exposed during either transfer or storage, so both states need protection.
- **Watch out / Compare:** Encrypting a stored file does not automatically encrypt every network connection that transfers it.

</details>


## Domain 3: Cloud Technology and Services (34%)

### 3.1 (Task 3.1)

**Q:** When should a team use the AWS Management Console, and when should it use AWS CloudFormation?

<details>
<summary>Show answer</summary>

**Answer:** Use the **Management Console** for interactive, one-time tasks and visual exploration. Use **CloudFormation** to provision repeatable environments from infrastructure as code templates.

- **Why it matters:** Templates reduce differences between environments and make deployments reproducible.
- **Watch out / Compare:** The AWS CLI and SDKs also automate tasks, but CloudFormation describes and manages a collection of resources declaratively.

</details>

### 3.2 (Task 3.1)

**Q:** A [____] deployment connects cloud resources with on-premises infrastructure that the organization continues to operate.

<details>
<summary>Show answer</summary>

**Answer:** A **hybrid** deployment connects cloud resources with on-premises infrastructure that the organization continues to operate.

A company might keep a legacy database in its own data center while running a new web application in AWS.

- **Why it matters:** Hybrid deployments allow gradual migration and integration with existing systems.
- **Watch out / Compare:** In a cloud deployment, the application runs fully in the cloud; in an on-premises deployment, it runs in the organization's own environment.

</details>

### 3.3 (Task 3.1)

**Q:** A developer wants to automate AWS administration from a Python application. Which access method is most appropriate?

<details>
<summary>Show answer</summary>

**Answer:** The **AWS SDK for Python**, which lets application code call AWS service APIs.

- **Why it matters:** SDKs handle request signing and provide language-specific interfaces.
- **Watch out / Compare:** The AWS CLI suits terminal commands and shell scripts; the console is a browser-based interface.

</details>

### 3.4 (Task 3.2)

**Q:** Each AWS Region contains multiple isolated [____], and each of those zones consists of one or more discrete data centers.

<details>
<summary>Show answer</summary>

**Answer:** Each AWS Region contains multiple isolated **Availability Zones**, and each of those zones consists of one or more discrete data centers.

Zones within a Region are connected by low-latency networking.

- **Why it matters:** This structure supports highly available applications within one geographic area.
- **Watch out / Compare:** Edge locations are separate from Regions and Availability Zones and cache content closer to end users.

</details>

### 3.5 (Task 3.2)

**Q:** An airline needs its booking service to survive a disaster affecting an entire AWS Region. What should it plan for?

<details>
<summary>Show answer</summary>

**Answer:** A **multi-Region disaster recovery** design, with the necessary data and application components replicated to another Region.

- **Why it matters:** A second Region provides geographic separation beyond the protection offered by multiple Availability Zones.
- **Watch out / Compare:** Multi-Region deployments usually add cost and complexity, so use them when business requirements justify it.

</details>

### 3.6 (Task 3.2)

**Q:** What factors commonly determine which AWS Region to choose?

<details>
<summary>Show answer</summary>

**Answer:** Compliance and data residency, proximity and latency to users, availability of required services, and cost.

- **Why it matters:** Service availability and prices can differ between Regions.
- **Watch out / Compare:** Choosing the cheapest Region alone may violate data residency rules or create unacceptable latency.

</details>

### 3.7 (Task 3.3)

**Q:** Match these workloads to EC2 instance families: video encoding, in-memory caching, and machine learning training.

<details>
<summary>Show answer</summary>

**Answer:** Video encoding → **compute optimized**. In-memory caching → **memory optimized**. Machine learning training → **accelerated computing**, such as GPU instances.

- **Why it matters:** Selecting an instance family by workload avoids paying for resources the application does not need.
- **Watch out / Compare:** General purpose instances balance compute, memory, and networking; storage optimized instances suit high local storage I/O.

</details>

### 3.8 (Task 3.3)

**Q:** A team wants to run a short image-processing function whenever a file arrives in Amazon S3, without managing servers. Which compute service fits?

<details>
<summary>Show answer</summary>

**Answer:** **AWS Lambda**. S3 events can invoke the function, and Lambda runs the code without server management.

- **Why it matters:** Lambda automatically scales with incoming events and charges for requests and execution time.
- **Watch out / Compare:** Lambda has a maximum execution duration per invocation; long-running or highly customized workloads may need containers or EC2.

</details>

### 3.9 (Task 3.3)

**Q:** How do Amazon ECS, Amazon EKS, AWS Fargate, and Amazon ECR relate?

<details>
<summary>Show answer</summary>

**Answer:** **ECS** is AWS's container orchestrator; **EKS** is managed Kubernetes. **Fargate** runs containers for ECS or EKS without managing servers. **ECR** stores container images.

- **Why it matters:** Orchestration, compute capacity, and image storage are separate decisions.
- **Watch out / Compare:** Fargate is not a separate container orchestrator; ECS or EKS schedules the containers that Fargate runs.

</details>

### 3.10 (Task 3.3)

**Q:** Amazon EC2 Auto Scaling adds or removes instances to maintain capacity and match demand, while [____] distributes incoming traffic across healthy targets.

<details>
<summary>Show answer</summary>

**Answer:** Amazon EC2 Auto Scaling adds or removes instances to maintain capacity and match demand, while **Elastic Load Balancing** distributes incoming traffic across healthy targets.

Auto Scaling and load balancing commonly work together for elastic, available applications.

- **Why it matters:** Health checks prevent a load balancer from sending traffic to unhealthy targets.
- **Watch out / Compare:** Scaling out adds capacity; load balancing decides where incoming requests go.

</details>


## Domain 4: Billing, Pricing, and Support (12%)

### 4.1 (Task 4.1)

**Q:** A video studio renders short jobs that save checkpoints and can restart after an interruption. Which EC2 purchasing option usually gives the lowest cost?

<details>
<summary>Show answer</summary>

**Answer:** **Spot Instances**, which use spare EC2 capacity at a discount and can be interrupted by AWS.

- **Why it matters:** Fault-tolerant, flexible workloads can benefit from large discounts.
- **Watch out / Compare:** On-Demand is better for short, unpredictable workloads that cannot tolerate interruption.

</details>

### 4.2 (Task 4.1)

**Q:** What commitment does a Compute Savings Plan require?

<details>
<summary>Show answer</summary>

**Answer:** A commitment to a consistent amount of compute usage, measured in **dollars per hour**, for a one- or three-year term.

- **Why it matters:** Compute Savings Plans automatically apply discounts across eligible EC2 usage and also cover Fargate and Lambda.
- **Watch out / Compare:** EC2 Instance Savings Plans offer larger discounts in exchange for committing to an instance family in a Region.

</details>

### 4.3 (Task 4.1)

**Q:** A [____] is a physical EC2 server dedicated to one customer and provides visibility into sockets and cores, which can help with certain BYOL licenses.

<details>
<summary>Show answer</summary>

**Answer:** A **Dedicated Host** is a physical EC2 server dedicated to one customer and provides visibility into sockets and cores, which can help with certain BYOL licenses.

Customers can control how instances are placed on the dedicated server.

- **Why it matters:** Some software licenses are tied to physical cores or sockets.
- **Watch out / Compare:** Dedicated Instances also run on hardware dedicated to one customer but do not provide the same host-level visibility and placement control.

</details>

### 4.4 (Task 4.1)

**Q:** An events company needs EC2 capacity guaranteed in one specific Availability Zone for a product launch, but it does not want a one-year or three-year pricing commitment. What can it use?

<details>
<summary>Show answer</summary>

**Answer:** An **On-Demand Capacity Reservation**, which reserves capacity in a specific Availability Zone without requiring a long-term commitment.

- **Why it matters:** It separates the need for guaranteed capacity from the decision to commit for a discount.
- **Watch out / Compare:** Reserved Instances primarily provide discounted billing; a zonal Reserved Instance also reserves capacity. A Capacity Reservation alone does not provide a term discount.

</details>

