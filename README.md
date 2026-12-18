# The Heart of Technology: Data

> A practical, interview-focused pocket guide to the 26 layers and domains that create, move, protect, and turn data into useful outcomes.

Technology is connected by data. A sensor, browser, payment, or user action creates it; software captures and transforms it; networks move it; storage preserves it; security controls access; analytics and applications turn it into value.

**How to use this guide:** choose a topic in the contents, review the ten interview questions, then follow the application examples and references. Answers are intentionally concise; expand them with a project, trade-off, or metric from your own experience.

## Contents

1. [Devices and hardware](#1-devices-and-hardware)
2. [Operating systems](#2-operating-systems)
3. [Application ecosystem](#3-application-ecosystem)
4. [Frontend engineering](#4-frontend-engineering)
5. [Backend engineering](#5-backend-engineering)
6. [Databases and storage](#6-databases-and-storage)
7. [Infrastructure](#7-infrastructure)
8. [Cloud computing](#8-cloud-computing)
9. [Artificial intelligence and machine learning](#9-artificial-intelligence-and-machine-learning)
10. [Quantum computing](#10-quantum-computing)
11. [DevOps and platform engineering](#11-devops-and-platform-engineering)
12. [Cybersecurity and privacy](#12-cybersecurity-and-privacy)
13. [Networking and communication](#13-networking-and-communication)
14. [Data engineering](#14-data-engineering)
15. [Analytics and business intelligence](#15-analytics-and-business-intelligence)
16. [Multimedia and digital media](#16-multimedia-and-digital-media)
17. [Software testing and quality](#17-software-testing-and-quality)
18. [Observability and monitoring](#18-observability-and-monitoring)
19. [Distributed systems](#19-distributed-systems)
20. [Software architecture](#20-software-architecture)
21. [Automation and robotics](#21-automation-and-robotics)
22. [Blockchain and Web3](#22-blockchain-and-web3)
23. [Digital business and e-commerce](#23-digital-business-and-e-commerce)
24. [Research and emerging technology](#24-research-and-emerging-technology)
25. [Healthcare technology](#25-healthcare-technology)
26. [Banking and finance](#26-banking-and-finance)
27. [End-to-end data architecture](#end-to-end-data-architecture)
28. [Application case studies](#application-case-studies)
29. [Code pocket: safe data ingestion](#code-pocket-safe-data-ingestion)
30. [Glossary and reference library](#glossary-and-reference-library)

---

## 1. Devices and hardware

Computers, tablets, IoT sensors, cameras, smart TVs, vehicles, robots, and scanners are sources or consumers of digital data. Wearables are a particularly clear example: small sensors capture activity and health signals, then transfer them to a phone or cloud service.

### Top 10 interview questions

1. **What is hardware in a computing system?** Physical components that sense, process, store, or transmit data, such as a CPU, memory, disk, camera, or network adapter.
2. **How do CPU and RAM differ?** The CPU executes instructions; RAM temporarily holds the data and instructions currently in use.
3. **What is an embedded device?** A computer built into a larger product to perform a focused function, often with limited power, memory, and connectivity.
4. **How does an IoT sensor produce data?** It measures a physical signal, converts it to a digital representation, and sends readings through a device interface or network.
5. **What is edge processing?** Processing data near the device that produced it, reducing delay and the volume sent elsewhere.
6. **What hardware factors affect data collection?** Sensor accuracy, sampling rate, clock quality, storage capacity, power, and connectivity.
7. **How should a device handle an offline period?** Buffer data locally, label it with reliable timestamps or sequence numbers, and synchronize safely when connectivity returns.
8. **What is firmware?** Low-level software stored on a device that controls its hardware and startup behavior.
9. **How do wearables protect collected data?** Minimize collection, encrypt device storage and transmission, require authenticated pairing, and provide clear consent and retention controls.
10. **How would you troubleshoot missing device readings?** Check power and sensor state, device logs, clock and configuration, connection quality, and downstream ingestion acknowledgements.

**Application connection:** Wearables, vehicle telemetry, and security cameras capture real-world events; their readings become useful only after validation, transfer, storage, and interpretation.

**References:** [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/) · [Bluetooth specifications](https://www.bluetooth.com/specifications/)

[Back to contents](#contents)

## 2. Operating systems

An operating system (OS) manages hardware resources and provides services used by applications. Examples include Linux, Windows, macOS, Android, and iOS.

### Top 10 interview questions

1. **What does an operating system do?** It manages processes, memory, files, devices, users, and networking while exposing standard interfaces to applications.
2. **What is a process?** A running program with its own execution context and allocated resources.
3. **What is a thread?** A unit of execution within a process; threads share process memory but have separate execution state.
4. **What is virtual memory?** An abstraction that gives processes a protected address space and allows the OS to manage physical memory efficiently.
5. **What is a system call?** A controlled request from an application to the OS kernel for a service such as file access or network communication.
6. **How do permissions improve security?** They restrict which users and processes can read, modify, or execute resources.
7. **What is a container?** An isolated process environment that shares the host kernel while packaging application dependencies and configuration.
8. **How does an OS support data persistence?** It provides file systems and storage interfaces that organize data and coordinate reads and writes.
9. **What is the difference between a kernel and a shell?** The kernel manages core system resources; a shell provides a user or command interface to the system.
10. **How would you investigate an application using too much memory?** Inspect process and OS metrics, reproduce the workload, examine allocation patterns, and identify leaks or oversized data structures.

**Application connection:** A mobile mapping app depends on the phone OS for location permissions, background execution, storage, and network access.

**References:** [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) · [Microsoft Learn: Windows](https://learn.microsoft.com/windows/)

[Back to contents](#contents)

## 3. Application ecosystem

An application ecosystem is the set of applications, services, APIs, identity systems, and integrations that work together. A user-facing app may rely on separate services for search, payments, recommendations, messaging, and analytics.

### Top 10 interview questions

1. **What is an application ecosystem?** A connected set of software products and services that exchange capabilities or data through defined interfaces.
2. **What is an API?** A documented contract that lets one software component request data or behavior from another.
3. **What is the difference between an application and a service?** An application delivers a user or business capability; a service is a component that provides a specific capability, often over a network.
4. **Why use third-party integrations?** They can provide specialized capabilities quickly, but introduce dependency, privacy, availability, and vendor risks.
5. **What is single sign-on (SSO)?** A user authenticates with an identity provider and can access multiple trusted applications without signing in separately to each one.
6. **Why version an API?** To evolve its contract while giving existing clients a safe migration path.
7. **What is an event-driven integration?** A component publishes an event when something happens, and interested consumers react asynchronously.
8. **How do you prevent duplicate actions in an integration?** Use idempotency keys, stable event identifiers, and deduplication at the consumer.
9. **What is an application ecosystem dependency risk?** A failure or change in one provider can affect dependent applications; timeouts, fallbacks, monitoring, and exit plans reduce the impact.
10. **How would you integrate a new service?** Define the contract and data needs, review security and privacy, implement bounded retries and observability, and test failure behavior.

**Application connection:** Amazon-style commerce combines catalog, inventory, payments, delivery, customer support, and recommendation capabilities into one shopping journey.

**References:** [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) · [OAuth 2.0](https://oauth.net/2/)

[Back to contents](#contents)

## 4. Frontend engineering

Frontend engineering builds the browser or device experience with HTML, CSS, JavaScript, and related tools. Strong frontend work also covers accessibility, responsive design, performance, and user experience.

### Top 10 interview questions

1. **What are HTML, CSS, and JavaScript responsible for?** HTML structures content, CSS styles it, and JavaScript implements behavior.
2. **What is semantic HTML?** Elements that describe the meaning and role of content, improving accessibility and machine interpretation.
3. **What is responsive design?** Layout and interaction patterns that adapt to different screen sizes and input methods.
4. **What is the DOM?** The browser's in-memory tree representation of a document, which scripts and browser APIs can inspect or update.
5. **What is client-side validation?** Immediate feedback in the interface; it improves usability but must be repeated on the server for security and correctness.
6. **How do you improve frontend performance?** Reduce unnecessary JavaScript, optimize images, cache appropriate assets, and measure rendering and network costs.
7. **What is accessibility?** Designing so people with different abilities can use the product, including keyboard, screen-reader, and contrast support.
8. **What is state in a user interface?** Data that determines what the interface displays and how it responds to user actions.
9. **Why avoid storing secrets in frontend code?** Browser-delivered code is visible to users; secrets belong on trusted servers.
10. **How would you debug a page that works locally but not in production?** Compare build configuration and API responses, inspect browser console/network errors, and verify deployed assets and environment settings.

**Application connection:** YouTube's player and video page must adapt controls and content to different screens while keeping playback accessible and responsive.

**References:** [MDN Web Docs](https://developer.mozilla.org/) · [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)

[Back to contents](#contents)

## 5. Backend engineering

Backend services implement business rules, authenticate requests, access data stores, and expose APIs. They commonly run behind a load balancer and need clear error handling and operational visibility.

### Top 10 interview questions

1. **What does a backend service do?** It validates requests, applies business rules, coordinates data and integrations, and returns a defined response.
2. **What is stateless request handling?** Each request carries the information needed to process it instead of relying on local memory from a previous request.
3. **Why validate input on the server?** Clients can be bypassed or modified; server validation protects data integrity and security.
4. **What is authentication versus authorization?** Authentication establishes who a caller is; authorization decides what that caller may do.
5. **What is a REST API?** An HTTP interface organized around resources and standard methods, with representations exchanged between clients and servers.
6. **What is idempotency?** Repeating an operation with the same input produces the same intended result, preventing duplicate effects in retries.
7. **How should a service handle a slow dependency?** Use timeouts, bounded retries where safe, circuit breaking or load shedding, and clear degraded behavior.
8. **Why use a connection pool?** It reuses database connections and limits connection creation overhead and resource exhaustion.
9. **What belongs in an API error response?** A stable error code and useful message, without leaking secrets, stack traces, or sensitive internals.
10. **How do you scale a backend?** Measure bottlenecks, optimize hot paths, add capacity or replicas, and remove shared bottlenecks while preserving consistency requirements.

**Application connection:** A GitHub-style backend coordinates repositories, permissions, pull requests, code review, and notifications through APIs and events.

**References:** [HTTP Semantics (RFC 9110)](https://www.rfc-editor.org/rfc/rfc9110) · [OWASP API Security](https://owasp.org/www-project-api-security/)

[Back to contents](#contents)

## 6. Databases and storage

Databases organize data for reliable retrieval and updates. Relational databases use tables and constraints; NoSQL systems include document, key-value, wide-column, and graph models. Warehouses and object stores serve different access patterns.

### Top 10 interview questions

1. **When would you choose a relational database?** When structured relationships, transactions, constraints, and expressive queries are important.
2. **When might a NoSQL store fit better?** When access patterns, scale, flexible records, or specialized models favor a document, key-value, graph, or wide-column design.
3. **What is a database index?** An auxiliary structure that speeds selected queries at the cost of storage and write overhead.
4. **What is normalization?** Organizing relational data to reduce duplication and update anomalies.
5. **What does ACID mean?** Atomicity, consistency, isolation, and durability—properties that support reliable transactions.
6. **What is a data warehouse?** A system optimized for analytical queries over integrated, often historical data.
7. **What is object storage suited for?** Durable storage of large unstructured objects such as images, video, backups, and data lake files.
8. **What is a backup, and why test recovery?** A recoverable copy of data; restore tests verify that it can meet recovery objectives.
9. **What is a schema migration?** A controlled change to data structures, ideally backward-compatible during rolling application updates.
10. **How do you diagnose a slow query?** Examine its execution plan and scanned rows, verify indexes and statistics, then tune the query or data model.

**Application connection:** Netflix-like streaming platforms store video assets in object storage while using databases for accounts, catalogs, playback state, and operational data.

**References:** [PostgreSQL documentation](https://www.postgresql.org/docs/current/) · [MongoDB documentation](https://www.mongodb.com/docs/) · [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

[Back to contents](#contents)

## 7. Infrastructure

Infrastructure is the compute, memory, storage, networking, and virtualization foundation on which systems run. It may be physical, virtual, cloud-hosted, or a combination.

### Top 10 interview questions

1. **What is infrastructure in software systems?** The compute, network, storage, and supporting services needed to run applications.
2. **What is virtualization?** Abstracting physical resources into isolated logical machines or environments.
3. **What is a hypervisor?** Software that creates and manages virtual machines on a physical host.
4. **How do CPU-bound and memory-bound workloads differ?** CPU-bound workloads need more processing capacity; memory-bound workloads are constrained by available or efficiently used memory.
5. **What is capacity planning?** Estimating future resource needs from demand, growth, redundancy, and performance targets.
6. **Why use redundant infrastructure?** To reduce service interruption when a component or location fails.
7. **What is a load balancer?** A component that distributes requests across multiple servers according to a policy and health state.
8. **How do you reduce infrastructure cost?** Measure utilization, right-size resources, remove idle capacity, and align purchase or scaling with demand.
9. **What is Infrastructure as Code (IaC)?** Version-controlled definitions used to create and manage infrastructure consistently.
10. **How do you design for a hardware failure?** Identify failure domains, replicate or replace critical components, and test recovery procedures.

**Application connection:** Google Maps-style services need globally distributed compute and storage so map tiles, search, and route requests remain responsive.

**References:** [NIST virtualization security guidance](https://csrc.nist.gov/pubs/sp/800/125/r1/final) · [Terraform documentation](https://developer.hashicorp.com/terraform/docs)

[Back to contents](#contents)

## 8. Cloud computing

Cloud computing provides on-demand compute, storage, networking, and managed services. Public cloud, private cloud, hybrid cloud, containers, and serverless are different deployment choices—not automatic guarantees of reliability or lower cost.

### Top 10 interview questions

1. **What is cloud computing?** On-demand access to configurable computing resources that can be provisioned and released with limited manual effort.
2. **What are IaaS, PaaS, and SaaS?** Infrastructure, platform, and complete software services, with progressively more provider-managed layers.
3. **What is serverless computing?** A model where the provider manages server capacity and the customer deploys functions or services, usually billed by use.
4. **What is a hybrid cloud?** An architecture that connects private or on-premises environments with public cloud services.
5. **What is a cloud region?** A geographic area containing cloud data centers; availability zones provide separate failure domains within some regions.
6. **What is the shared responsibility model?** The provider secures the cloud infrastructure, while customers remain responsible for their configured services, identities, data, and applications.
7. **How can cloud cost be controlled?** Tag resources, set budgets, measure unit cost, right-size workloads, and review data transfer and idle resources.
8. **What is autoscaling?** Automatically adjusting service capacity in response to demand or defined signals.
9. **What is vendor lock-in?** Switching costs caused by reliance on provider-specific services, formats, or operating models.
10. **How do you choose a cloud service?** Compare workload needs, security and compliance, latency, resilience, portability, operational effort, and total cost.

**Application connection:** A video platform may use cloud object storage for media, elastic compute for catalog APIs, and content delivery networks (CDNs) near viewers.

**References:** [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) · [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) · [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)

[Back to contents](#contents)

## 9. Artificial intelligence and machine learning

AI includes methods that perform tasks associated with intelligence. Machine learning (ML) learns patterns from data; generative AI creates new content. NLP, computer vision, and recommendation systems are common application areas.

### Top 10 interview questions

1. **What is machine learning?** Methods that learn patterns from data to make predictions, decisions, or representations.
2. **How do supervised and unsupervised learning differ?** Supervised learning uses labeled examples; unsupervised learning seeks structure in data without target labels.
3. **What is overfitting?** A model fits training examples too closely and performs poorly on unseen data.
4. **Why split data into training, validation, and test sets?** To fit the model, select settings, and estimate generalization on data not used for those steps.
5. **What is a recommendation system?** A system that ranks or suggests items using signals such as user behavior, item attributes, and context.
6. **How does NLP differ from computer vision?** NLP focuses on language data; computer vision analyzes images or video.
7. **What is generative AI?** Models that generate text, images, audio, code, or other outputs based on learned patterns and prompts.
8. **What is data leakage in ML?** Training uses information unavailable at prediction time, creating misleading evaluation results.
9. **How do you evaluate an ML model?** Choose metrics tied to the task and costs of errors, evaluate on representative held-out data, and monitor after deployment.
10. **What risks should be assessed before deploying AI?** Privacy, bias, security, reliability, explainability, harmful outputs, and human oversight needs.

**Application connection:** Netflix- or YouTube-style recommendations rank content; Google Maps-like systems can use ML for traffic estimates, while still needing robust data and evaluation.

**References:** [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) · [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

[Back to contents](#contents)

## 10. Quantum computing

Quantum computing uses quantum states such as qubits and operations such as gates. It is an emerging field with specialized potential; it is not a general replacement for classical computing.

### Top 10 interview questions

1. **What is a qubit?** A quantum information unit whose state can be a superposition of basis states until measured.
2. **How does a qubit differ from a classical bit?** A classical bit is 0 or 1; a qubit can encode amplitudes over 0 and 1, with measurement yielding a classical result.
3. **What is superposition?** A quantum state represented as a combination of possible basis states.
4. **What is entanglement?** A relationship between quantum systems whose joint state cannot be described as independent states.
5. **What is a quantum gate?** A reversible operation that transforms one or more qubits.
6. **What is quantum measurement?** An operation that yields a classical outcome according to probabilities determined by the quantum state.
7. **What is quantum error correction?** Encoding quantum information across multiple physical qubits to detect and correct certain errors.
8. **What is a quantum algorithm?** A procedure that uses quantum operations and measurement to solve a problem or sample outcomes.
9. **What is quantum simulation?** Using quantum hardware or models to study quantum systems that are difficult to simulate classically.
10. **When might quantum computing be useful?** For specific future or research workloads where a quantum method offers a verified advantage; practical benefit must be benchmarked.

**Application connection:** Quantum machine learning and optimization are research areas; production applications should compare them with mature classical approaches before adoption.

**References:** [IBM Quantum learning](https://quantum.ibm.com/learning) · [Microsoft Quantum documentation](https://learn.microsoft.com/azure/quantum/)

[Back to contents](#contents)

## 11. DevOps and platform engineering

DevOps combines practices that improve collaboration and reliable software delivery. Platform engineering provides reusable internal tools and workflows; CI/CD automates integration, testing, and deployment.

### Top 10 interview questions

1. **What is DevOps?** A set of cultural and technical practices that brings development and operations together to deliver and operate software reliably.
2. **What is CI/CD?** Continuous integration verifies changes frequently; continuous delivery or deployment automates releasing validated changes.
3. **What should a CI pipeline do?** Build reproducibly, run relevant tests and checks, produce traceable artifacts, and report failures clearly.
4. **What is a deployment rollback?** Returning to a known-good version or state when a release causes unacceptable behavior.
5. **What is a deployment strategy?** A controlled release method such as rolling, blue-green, or canary deployment.
6. **What is platform engineering?** Building a supported internal platform and self-service capabilities for product teams.
7. **What is a developer portal such as Backstage used for?** Discovering services, documentation, ownership, and standardized engineering workflows.
8. **Why use Terraform or another IaC tool?** To review, reproduce, and manage infrastructure changes through versioned configuration.
9. **What is a software supply chain?** The source, dependencies, build systems, artifacts, and processes used to produce software.
10. **How do you measure delivery performance?** Track deployment frequency, change lead time, failure rate, and recovery time alongside user and reliability outcomes.

**Application connection:** A GitHub-hosted project can run automated tests on each pull request and deploy only approved, traceable artifacts.

**References:** [DORA](https://dora.dev/) · [GitHub Actions documentation](https://docs.github.com/actions) · [Backstage documentation](https://backstage.io/docs/)

[Back to contents](#contents)

## 12. Cybersecurity and privacy

Security protects systems and data from unauthorized access, alteration, disclosure, or disruption. Privacy governs appropriate collection and use of personal data. Threat detection helps identify suspicious behavior.

### Top 10 interview questions

1. **What is the CIA triad?** Confidentiality, integrity, and availability—the core security properties often used to assess controls.
2. **What is least privilege?** Giving each identity only the permissions needed for its tasks and only for as long as needed.
3. **What is encryption at rest and in transit?** At-rest encryption protects stored data; in-transit encryption protects data moving between systems.
4. **How do authentication and authorization differ?** Authentication verifies identity; authorization checks permitted actions.
5. **What is multi-factor authentication (MFA)?** Authentication using at least two distinct factor types, such as possession and knowledge.
6. **What is a threat model?** A structured analysis of assets, trust boundaries, threats, and mitigations.
7. **What is a data breach?** Unauthorized exposure, access, alteration, or loss of protected information.
8. **How does data minimization support privacy?** Collecting only necessary information reduces exposure and limits unnecessary use.
9. **What is a security incident response plan?** A documented way to prepare for, detect, contain, investigate, and recover from incidents.
10. **How should secrets be managed?** Store them in an access-controlled secret manager, rotate them when appropriate, and never embed them in source or client code.

**Application connection:** A banking or commerce app should protect credentials and payment-related data, log security events carefully, and avoid placing personal data in analytics by default.

**References:** [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) · [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [NIST Privacy Framework](https://www.nist.gov/privacy-framework)

[Back to contents](#contents)

## 13. Networking and communication

Networking moves data among devices and services. The Internet protocol suite, DNS, HTTP, TCP, TLS, and APIs are foundational technologies for modern applications.

### Top 10 interview questions

1. **What is DNS?** The distributed naming system that maps domain names to records such as IP addresses.
2. **What is an IP address?** A network-layer address used to identify an interface or destination for packet routing.
3. **What is the difference between TCP and UDP?** TCP provides ordered, reliable byte-stream delivery; UDP provides datagrams without those guarantees.
4. **What is HTTP?** An application protocol for exchanging requests and responses, commonly used by web services.
5. **What does TLS provide?** Encryption, integrity protection, and authenticated server identity when correctly configured.
6. **What is a port?** A transport-layer number used to direct traffic to an application endpoint on a host.
7. **What is an API gateway?** An entry point that can route API traffic and apply cross-cutting policies such as authentication or rate limits.
8. **What is latency?** The time taken for a request or data transfer to travel and be processed.
9. **What is a CDN?** A distributed network that serves cached content closer to users to reduce latency and origin load.
10. **How do you troubleshoot a connection failure?** Check name resolution, route and reachability, ports and firewall rules, TLS, service health, and application logs.

**Application connection:** Video streaming and map tiles use CDNs to deliver large or frequently accessed content from locations near users.

**References:** [Cloudflare Learning Center](https://www.cloudflare.com/learning/) · [MDN: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) · [RFC Editor](https://www.rfc-editor.org/)

[Back to contents](#contents)

## 14. Data engineering

Data engineering builds reliable systems that collect, validate, transform, and deliver data. ETL means extract, transform, load; ELT loads raw data before transforming it in the destination. Streaming handles events continuously or with low delay.

### Top 10 interview questions

1. **What is a data pipeline?** A sequence of steps that moves and transforms data from producers to useful destinations.
2. **How do ETL and ELT differ?** ETL transforms before loading into the destination; ELT loads first and transforms there.
3. **What is batch processing?** Processing a bounded collection of records on a schedule or trigger.
4. **What is stream processing?** Processing continuously arriving events, often with low-latency outputs.
5. **What is Kafka commonly used for?** Durable event streaming and decoupling producers from consumers through topics and partitions.
6. **How do you improve data quality?** Validate schema, required fields, ranges, uniqueness, freshness, and business rules; monitor failures and correction rates.
7. **What is idempotent ingestion?** Reprocessing the same input does not create unintended duplicate effects.
8. **How do you handle late-arriving events?** Define event-time and processing-time behavior, allow an appropriate lateness window, and support corrections or reprocessing.
9. **What is a data lineage?** A record of where data originated and how it was transformed and used.
10. **How do you make a pipeline reliable?** Use checkpoints or offsets, retries with limits, dead-letter handling, schema evolution rules, monitoring, and replayable inputs.

**Application connection:** Google Maps-like traffic estimates can ingest device and road events, filter invalid readings, aggregate by location and time, and publish fresh estimates to routing services.

**References:** [Apache Kafka documentation](https://kafka.apache.org/documentation/) · [Apache Airflow documentation](https://airflow.apache.org/docs/) · [Great Expectations documentation](https://docs.greatexpectations.io/)

[Back to contents](#contents)

## 15. Analytics and business intelligence

Analytics turns data into evidence for decisions. Business intelligence (BI) commonly provides governed metrics, reports, and dashboards for operational and strategic use.

### Top 10 interview questions

1. **What is business intelligence?** Practices and tools for organizing and presenting business data to support decisions.
2. **What is a KPI?** A key performance indicator: a defined measure connected to an important objective.
3. **What is the difference between a metric and a dimension?** A metric is a measured value; a dimension describes how to group or filter it.
4. **What is a star schema?** An analytical model with a central fact table connected to descriptive dimension tables.
5. **What is a dashboard?** A visual summary of selected measures and trends, ideally designed for a specific decision or audience.
6. **What is a leading versus a lagging indicator?** A leading indicator may signal future outcomes; a lagging indicator records outcomes that have already occurred.
7. **Why define metrics centrally?** Shared definitions reduce conflicting reports and make decisions comparable.
8. **What is cohort analysis?** Comparing groups that share a meaningful starting event or characteristic over time.
9. **How do you avoid misleading charts?** Use accurate scales, clear labels, representative periods, appropriate comparisons, and disclose missing or uncertain data.
10. **How do you assess an experiment?** Define the hypothesis and success metrics, protect against bias, and interpret uncertainty and side effects.

**Application connection:** An e-commerce team might measure checkout completion, delivery time, returns, and repeat purchases, with agreed definitions shared across reports.

**References:** [Microsoft Power BI guidance](https://learn.microsoft.com/power-bi/) · [Google Analytics documentation](https://developers.google.com/analytics)

[Back to contents](#contents)

## 16. Multimedia and digital media

Digital media includes images, audio, video, graphics, animation, 3D, and augmented or virtual reality. Media systems must balance quality, file size, formats, delivery speed, and accessibility.

### Top 10 interview questions

1. **What is a codec?** A method for encoding and decoding audio or video, often with compression.
2. **What is the difference between a container and a codec?** A container packages streams and metadata; a codec encodes or decodes a media stream.
3. **What is adaptive bitrate streaming?** Selecting among media quality levels as network conditions and device capability change.
4. **Why use image compression?** To reduce transfer and storage costs while preserving acceptable visual quality.
5. **What is metadata in media?** Descriptive or technical information such as duration, dimensions, format, language, or capture time.
6. **How do you make video accessible?** Provide captions and transcripts, accessible controls, and audio description where appropriate.
7. **What is a thumbnail?** A small preview image used to help identify or select media.
8. **What is AR versus VR?** AR overlays digital content on the perceived real world; VR presents a primarily simulated environment.
9. **How do you handle large media uploads?** Use resumable or multipart transfers, validate type and size, scan as appropriate, and store outside the application server.
10. **What affects streaming quality?** Available bandwidth, latency, buffering, codec support, device capability, and CDN performance.

**Application connection:** YouTube- or Netflix-style systems ingest original media, create multiple renditions, store them, and deliver an appropriate version to each viewer.

**References:** [Web video and audio (MDN)](https://developer.mozilla.org/en-US/docs/Web/Media) · [W3C WebVTT](https://www.w3.org/TR/webvtt1/)

[Back to contents](#contents)

## 17. Software testing and quality

Testing verifies expected behavior and reduces risk. A balanced strategy includes unit, integration, system, performance, security, and automated regression tests.

### Top 10 interview questions

1. **What is a unit test?** A focused test of a small piece of code, usually isolated from external systems.
2. **What is an integration test?** A test that checks interactions between components, such as an application and a database.
3. **What is an end-to-end test?** A test of a complete user or system workflow across major components.
4. **What is a regression test?** A test that checks existing behavior after changes.
5. **What is test-driven development?** A workflow that writes a failing test, implements behavior, then refactors while keeping tests passing.
6. **What is a flaky test?** A test whose outcome varies without a relevant code change, often due to timing, shared state, or environment dependence.
7. **What is performance testing?** Measuring behavior under defined workloads, including latency, throughput, and resource usage.
8. **What is security testing?** Assessing whether controls resist threats such as unauthorized access, injection, and insecure configuration.
9. **Why mock dependencies?** To isolate behavior and control test conditions, while retaining integration tests for real interactions.
10. **How do you prioritize tests?** Focus on high-impact risks, critical user journeys, complex logic, and failure-prone boundaries.

**Application connection:** A checkout test should cover validation, payment-provider failure, duplicate submissions, order persistence, and user-visible confirmation.

**References:** [ISTQB](https://www.istqb.org/) · [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

[Back to contents](#contents)

## 18. Observability and monitoring

Observability helps teams infer system behavior from outputs. Logs describe events, metrics quantify measurements over time, and traces follow requests across services. Monitoring alerts on conditions that need action.

### Top 10 interview questions

1. **What is observability?** The ability to understand internal system behavior from its external outputs, including logs, metrics, and traces.
2. **How do logs and metrics differ?** Logs capture event details; metrics are numerical measurements aggregated over time.
3. **What is distributed tracing?** Following a request across services using trace and span identifiers.
4. **What is an SLI?** A service level indicator: a measured reliability or performance signal.
5. **What is an SLO?** A target for an SLI over a defined period.
6. **What is an SLA?** A formal service commitment, often with consequences if targets are missed.
7. **What makes a useful alert?** It signals actionable user or system impact with clear context and a responsible response path.
8. **What is cardinality in metrics?** The number of distinct label combinations; excessive cardinality can increase storage and query costs.
9. **Why correlate telemetry?** Shared request, service, and time context helps connect symptoms across components.
10. **How do you investigate a latency increase?** Compare SLI trends, inspect traces and dependency timings, check recent changes, and confirm whether impact is localized or broad.

**Application connection:** A streaming service can monitor startup delay, playback errors, buffering, and API latency rather than relying only on server CPU.

**References:** [OpenTelemetry](https://opentelemetry.io/docs/) · [Prometheus documentation](https://prometheus.io/docs/) · [Grafana documentation](https://grafana.com/docs/)

[Back to contents](#contents)

## 19. Distributed systems

Distributed systems coordinate independent computers that communicate over networks. Microservices, message queues, and event-driven systems can improve independent scaling, but add latency and failure modes.

### Top 10 interview questions

1. **What is a distributed system?** Multiple independent nodes that coordinate over a network to provide a service or process.
2. **Why are network calls unreliable?** They can be delayed, dropped, duplicated, reordered, or fail while the caller cannot tell whether the operation completed.
3. **What is eventual consistency?** Replicas may temporarily differ but are expected to converge if updates stop and synchronization succeeds.
4. **What is a message queue?** A brokered mechanism for producers to send work or events to consumers asynchronously.
5. **What is at-least-once delivery?** A delivery guarantee where a message may be received more than once, so consumers should handle duplicates.
6. **What is a dead-letter queue?** A destination for messages that could not be processed successfully after defined attempts.
7. **What is the CAP theorem in practical terms?** During a network partition, a distributed data system must make trade-offs between always serving consistent reads and always serving responses.
8. **What is service discovery?** Finding the network location of service instances dynamically.
9. **When are microservices useful?** When independently deployable domains and teams justify the operational and consistency complexity.
10. **How do you handle partial failure?** Use timeouts, bounded retries, idempotency, fallback or degraded behavior, and clear monitoring.

**Application connection:** A GitHub-like event flow can publish a pull-request update once, then let independent notification, search-index, and analytics consumers process it.

**References:** [Google SRE book](https://sre.google/sre-book/table-of-contents/) · [Apache Kafka documentation](https://kafka.apache.org/documentation/)

[Back to contents](#contents)

## 20. Software architecture

Software architecture describes a system's major components, boundaries, interactions, and quality attributes. Good designs make important trade-offs explicit rather than choosing a pattern by trend.

### Top 10 interview questions

1. **What is software architecture?** The structure of a system and the decisions that shape its components, interactions, and quality attributes.
2. **What is a design pattern?** A reusable approach to a recurring design problem, not a ready-made implementation.
3. **What is a monolith?** An application deployed as a single unit; it may still have well-separated internal modules.
4. **What is a microservice?** A small independently deployable service organized around a bounded capability or domain.
5. **What is a trade-off in system design?** A choice that improves one property, such as consistency or speed, while affecting another.
6. **What is a bounded context?** A domain boundary within which a model and its terminology have consistent meaning.
7. **How do you choose synchronous versus asynchronous communication?** Use synchronous calls for immediate responses where coupling is acceptable; use asynchronous messaging for decoupling and deferred work.
8. **What are non-functional requirements?** Quality goals such as latency, availability, security, accessibility, maintainability, and cost.
9. **What should a system design interview answer include?** Requirements, scale assumptions, APIs, data model, architecture, key trade-offs, failures, and security.
10. **How do you keep architecture maintainable?** Make boundaries explicit, automate tests and deployment, document consequential decisions, and revisit them with evidence.

**Application connection:** Google Maps-like architecture separates map delivery, geocoding, routing, location updates, and traffic analysis while connecting them through well-defined contracts.

**References:** [C4 model](https://c4model.com/) · [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

[Back to contents](#contents)

## 21. Automation and robotics

Automation uses software or machines to perform repeatable tasks. Robotics combines sensors, control, software, and actuators to interact with the physical world. RPA automates structured user-interface or business workflows.

### Top 10 interview questions

1. **What is industrial automation?** Using control systems and machines to monitor or operate industrial processes.
2. **What is a robot's basic control loop?** Sense the environment, estimate state, plan or select an action, actuate, and measure the result.
3. **What is RPA?** Software automation that performs repetitive, rule-based tasks through applications or interfaces.
4. **How does a robot use sensor data?** It interprets measurements such as position, force, or vision to estimate conditions and adjust behavior.
5. **What is a PLC?** A programmable logic controller used to control industrial equipment and processes.
6. **Why is latency important in robotics?** Delayed sensing or control can make actions inaccurate or unsafe, especially for real-time tasks.
7. **How do you validate an automation before production?** Test normal, boundary, failure, recovery, and safety cases in simulation or controlled environments.
8. **What is a digital twin?** A digital representation of a physical asset or process, updated with data for analysis or simulation.
9. **What are key risks in automation?** Unsafe actions, sensor errors, unexpected states, security exposure, and insufficient human oversight.
10. **How should an automated workflow handle exceptions?** Detect them, stop or move to a safe state, preserve diagnostic context, and route to a human when needed.

**Application connection:** A warehouse robot combines camera or scanner input, mapping, task queues, control software, and safety constraints.

**References:** [ROS 2 documentation](https://docs.ros.org/en/rolling/) · [NIST Smart Manufacturing](https://www.nist.gov/programs-projects/smart-manufacturing-systems-design-and-analysis)

[Back to contents](#contents)

## 22. Blockchain and Web3

Blockchains are distributed ledgers in which participants follow a consensus protocol to agree on ordered records. Web3 is a broad term for applications using blockchains, wallets, and smart contracts; not every use case benefits from them.

### Top 10 interview questions

1. **What is a blockchain?** A replicated ledger where records are grouped and cryptographically linked, with updates governed by a consensus mechanism.
2. **What is a smart contract?** Code executed by a blockchain platform according to its rules and transaction inputs.
3. **What is consensus?** A protocol by which distributed participants agree on valid ledger updates.
4. **What is a wallet?** Software or hardware that manages cryptographic keys used to authorize blockchain actions.
5. **Why are private keys sensitive?** Anyone who controls a key may be able to authorize actions associated with it.
6. **What is a public versus private blockchain?** Public networks allow broad participation; permissioned networks restrict participation according to governance rules.
7. **What is a blockchain transaction fee?** A payment that compensates for network resources or transaction processing under a network's fee model.
8. **Can blockchain data always be changed or deleted?** Often it is difficult to alter finalized records, which creates privacy and correction challenges; sensitive personal data should not be placed on-chain casually.
9. **What is a decentralized application (dApp)?** An application whose important logic or state interacts with a decentralized network, often through a client and smart contract.
10. **When is blockchain appropriate?** When multiple parties need shared, verifiable state and the trust/governance trade-offs justify the cost and complexity.

**Application connection:** Supply-chain participants might use a shared ledger for provenance events, while keeping detailed or personal records in governed off-chain systems.

**References:** [Ethereum documentation](https://ethereum.org/developers/docs/) · [NIST blockchain overview](https://www.nist.gov/publications/blockchain-technology-overview)

[Back to contents](#contents)

## 23. Digital business and e-commerce

Digital businesses connect customer experiences to catalog, inventory, payment, fulfillment, support, ERP, and CRM systems. The data must remain accurate and timely across the customer and supply-chain journey.

### Top 10 interview questions

1. **What is e-commerce?** Buying and selling products or services through digital systems.
2. **What is ERP?** Enterprise resource planning software that coordinates business processes such as finance, procurement, and inventory.
3. **What is CRM?** Customer relationship management software for organizing customer interactions and related workflows.
4. **What is a conversion rate?** The share of eligible users or sessions that complete a defined desired action.
5. **Why is inventory accuracy important?** Incorrect stock data leads to failed orders, delays, cancellations, and poor customer experience.
6. **What is an order lifecycle?** The sequence from cart and payment through fulfillment, delivery, returns, and reconciliation.
7. **How should payment integrations be designed?** Use provider tokenization where available, secure callbacks, idempotency, reconciliation, and clear handling of pending or failed states.
8. **What is a supply chain?** The organizations, processes, and logistics involved in sourcing, producing, and delivering goods.
9. **How can personalization be misused?** It may expose sensitive inferences, create unfair outcomes, or reduce user trust without transparency and controls.
10. **What makes a digital checkout reliable?** Clear validation, resilient payment handling, duplicate prevention, accessible UX, and accurate order confirmation.

**Application connection:** An Amazon-like shopping experience ties search and recommendations to catalog, inventory, payment, shipping, and customer-service data.

**References:** [PCI Security Standards Council](https://www.pcisecuritystandards.org/) · [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)

[Back to contents](#contents)

## 24. Research and emerging technology

Emerging technologies include edge computing, digital twins, spatial computing, the Internet of Things, and bio-computing. Evaluate them by measurable user or operational value, not novelty alone.

### Top 10 interview questions

1. **What is edge computing?** Processing data near its source to reduce latency, bandwidth use, or dependence on a distant cloud.
2. **What is a digital twin?** A data-connected model of a physical object, process, or system used for observation, analysis, or simulation.
3. **What is spatial computing?** Computing that uses spatial context, such as position, depth, and interaction with physical environments.
4. **What is the Internet of Things?** A network of physical devices that sense, communicate, and sometimes act on data.
5. **What is bio-computing?** An emerging area that explores biological materials or processes for computation or information processing.
6. **Why is edge security challenging?** Devices may be physically accessible, resource-constrained, inconsistently updated, and deployed in less controlled environments.
7. **How do you evaluate an emerging technology?** Define a problem and baseline, run a bounded proof of concept, measure value and risk, and assess operational readiness.
8. **What is a proof of concept (PoC)?** A limited experiment that tests whether a proposed approach can meet critical assumptions.
9. **How does a PoC differ from a production system?** A PoC demonstrates feasibility; production needs security, reliability, scale, support, and lifecycle planning.
10. **How should emerging-tech uncertainty be communicated?** Separate proven results from assumptions, disclose limitations, and state what evidence would change the decision.

**Application connection:** A digital twin for a vehicle or factory can combine sensor streams with simulation, while safety-critical decisions still require validated controls.

**References:** [NIST IoT Cybersecurity](https://www.nist.gov/itl/applied-cybersecurity/nist-cybersecurity-iot-program) · [Azure Digital Twins documentation](https://learn.microsoft.com/azure/digital-twins/)

[Back to contents](#contents)

## 25. Healthcare technology

Healthcare systems manage sensitive records, medical images, prescriptions, and monitoring data. Interoperability, privacy, safety, and trustworthy identity are essential.

### Top 10 interview questions

1. **What is an electronic health record (EHR)?** A digital record of a patient's clinical and administrative information used by authorized healthcare providers.
2. **Why is healthcare data sensitive?** It can reveal highly personal details and may cause harm if exposed or misused.
3. **What is interoperability in healthcare?** The ability of different systems to exchange and meaningfully use health information.
4. **What is HL7 FHIR?** A standard for exchanging healthcare information using resources and modern web technologies.
5. **How should medical images be stored?** Preserve diagnostic quality and metadata in a suitable imaging system, with access controls, retention, and backup.
6. **How do you protect a prescription workflow?** Verify authorized identities, validate the order and context, maintain an audit trail, and prevent unauthorized modification.
7. **What is de-identification?** Removing or transforming identifiers to reduce the ability to link data to an individual; residual re-identification risk still needs assessment.
8. **Why is audit logging important in healthcare?** It supports accountability and investigation of access to protected records.
9. **What is clinical decision support?** Software that presents relevant evidence or alerts to support—not silently replace—clinical judgment.
10. **How should health AI be evaluated?** Use representative clinical data, assess safety and subgroup performance, monitor drift, and retain appropriate human oversight.

**Application connection:** A wearable may send user-approved measurements into a health app, but clinical interpretation should be clearly distinguished from consumer wellness features.

**References:** [HL7 FHIR](https://hl7.org/fhir/) · [HHS HIPAA](https://www.hhs.gov/hipaa/index.html) · [DICOM standard](https://www.dicomstandard.org/)

[Back to contents](#contents)

## 26. Banking and finance

Financial systems manage accounts, transactions, credit decisions, and risk. They require strong controls, reliable records, fraud detection, and careful handling of sensitive information.

### Top 10 interview questions

1. **What is a financial transaction?** A recorded movement or change in financial value between accounts or parties.
2. **Why is transaction integrity important?** Errors or unauthorized changes can cause financial loss, regulatory issues, and loss of trust.
3. **What is a credit score?** A score derived from defined credit-related information to estimate credit risk; its use must follow applicable laws and fairness requirements.
4. **What is fraud detection?** Identifying transactions or behavior that may be unauthorized or deceptive using rules, analytics, or ML.
5. **How do you prevent duplicate payments?** Use idempotency keys, transaction identifiers, and reconciliation against the payment provider or ledger.
6. **What is a ledger?** An ordered record of financial entries used to track balances and support reconciliation.
7. **Why separate authorization from settlement?** Authorization confirms a transaction may proceed; settlement completes the transfer of funds, often later.
8. **What is reconciliation?** Comparing independent records to identify missing, duplicate, or inconsistent transactions.
9. **How should financial data be protected?** Apply least privilege, encryption, secure key management, audit controls, monitoring, and retention policies.
10. **How do you explain a declined transaction to a customer?** Provide a clear, safe next step without disclosing sensitive fraud signals or exposing internal controls.

**Application connection:** A banking app combines authenticated account access, transaction processing, fraud signals, credit services, statements, and customer support.

**References:** [PCI Security Standards Council](https://www.pcisecuritystandards.org/) · [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

[Back to contents](#contents)

## End-to-end data architecture

The diagram summarizes how data moves from real-world devices through ingestion and transformation to products and decisions. Security, quality, governance, and observability apply across the full lifecycle.

```mermaid
flowchart LR
    A[Devices and applications] --> B[Capture: APIs, events, files]
    B --> C[Ingestion and validation]
    C --> D[Stream or batch processing]
    D --> E[(Operational stores and data lake)]
    E --> F[Warehouse and governed datasets]
    F --> G[Analytics, ML, and reporting]
    G --> H[Apps, decisions, and customer value]
    H -->|Feedback and new events| B
    S[Identity, security, privacy] -. controls .-> B
    S -. controls .-> D
    S -. controls .-> E
    O[Quality, lineage, observability] -. evidence .-> C
    O -. evidence .-> D
    O -. evidence .-> G
```

### Importing data reliably: practical checklist

1. **Identify the source and owner.** Confirm authorization, purpose, sensitivity, and expected volume.
2. **Define the contract.** Specify format, schema, encoding, timezone, units, identifiers, and versioning rules.
3. **Capture provenance.** Record source, ingestion time, event time, batch or offset, and transformation version.
4. **Validate before use.** Check required fields, types, ranges, duplicates, malformed records, and domain rules.
5. **Handle errors explicitly.** Quarantine invalid records with safe diagnostics; do not silently discard or mislabel them as successful.
6. **Make retries safe.** Use checkpoints, stable identifiers, deduplication, and idempotent writes.
7. **Protect the data.** Apply access controls, encryption, retention limits, and redaction or minimization where needed.
8. **Monitor the outcome.** Track volume, freshness, rejected records, processing lag, and downstream availability.
9. **Support replay and recovery.** Keep suitable raw inputs and document backfills, correction, and restore procedures.
10. **Verify business meaning.** Reconcile counts and totals with the source and have a domain owner approve critical definitions.

### Example: an event travelling through the stack

```text
Wearable step sensor
  -> phone app validates units and consent
  -> authenticated API accepts an idempotent event
  -> ingestion records event time and device provenance
  -> stream processor filters duplicates and aggregates intervals
  -> encrypted store retains data under a defined policy
  -> user-facing chart displays the result with freshness context
```

[Back to contents](#contents)

## Application case studies

These are illustrative mappings of common product capabilities to technology layers—not claims about any company's private implementation.

| Application | Data created or captured | Processing and storage | User-facing value |
|---|---|---|---|
| **Amazon-style e-commerce** | Searches, carts, orders, inventory, delivery scans | Backend APIs, transaction databases, event pipelines, analytics | Product discovery, checkout, order tracking |
| **GitHub-style collaboration** | Commits, issues, pull requests, reviews, workflow results | Git/object storage, APIs, permissions, event processing, CI | Code collaboration, review, automation |
| **Netflix-style streaming** | Media uploads, playback events, ratings, device/network signals | Media transcoding, object storage, CDN, catalog and recommendation systems | Reliable playback and content discovery |
| **YouTube-style video** | Uploads, captions, views, comments, playback quality | Media processing, metadata storage, search, moderation, analytics | Video publishing, playback, discovery |
| **Google Maps-style mapping** | Map data, location signals, road events, search requests | Geospatial processing, routing, traffic estimation, tile delivery | Search, directions, live route choices |
| **Wearable technology** | Activity, motion, and user-approved biometric signals | Phone/edge filtering, secure synchronization, time-series analysis | Personal trends and wellness insights |

### Interview-ready example: explain a map request

1. A user enters a destination in the client.
2. The frontend validates the input and sends an authenticated, bounded API request.
3. Backend services resolve places and query routing data.
4. Routing combines map, restrictions, and traffic signals; the response includes route options and relevant timestamps.
5. The client renders the result and may request map tiles from a CDN.
6. Telemetry measures latency and errors; location data is handled according to user permission and retention policy.

[Back to contents](#contents)

## Code pocket: safe data ingestion

This small Python example validates records before accepting them. Production pipelines should also define schema evolution, durable checkpoints, privacy controls, structured logging, and a quarantine/replay process.

```python
from datetime import datetime
from typing import Any


def validate_event(row: dict[str, Any]) -> dict[str, Any]:
    required = {"event_id", "event_time", "device_id", "steps"}
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Missing required fields: {sorted(missing)}")

    if not isinstance(row["event_id"], str) or not row["event_id"].strip():
        raise ValueError("event_id must be a non-empty string")
    if not isinstance(row["device_id"], str) or not row["device_id"].strip():
        raise ValueError("device_id must be a non-empty string")
    if isinstance(row["steps"], bool) or not isinstance(row["steps"], int) or row["steps"] < 0:
        raise ValueError("steps must be a non-negative integer")

    # Require an explicit timezone so event times are unambiguous.
    event_time = datetime.fromisoformat(row["event_time"].replace("Z", "+00:00"))
    if event_time.tzinfo is None:
        raise ValueError("event_time must include a timezone")

    return {**row, "event_time": event_time.isoformat()}


def ingest(rows: list[dict[str, Any]]) -> tuple[list[dict[str, Any]], list[dict[str, Any]]]:
    accepted = []
    rejected = []
    seen_ids = set()

    for row in rows:
        try:
            event = validate_event(row)
            if event["event_id"] in seen_ids:
                raise ValueError("Duplicate event_id in this batch")
            seen_ids.add(event["event_id"])
            accepted.append(event)
        except (TypeError, ValueError) as error:
            # Keep only safe error context; avoid logging sensitive row contents.
            rejected.append({"reason": str(error)})

    return accepted, rejected
```

**Production notes:** Batch-local duplicate checks are not a substitute for a durable idempotency store. Preserve rejected-record references securely if replay is required, and avoid retaining personal fields that are not needed.

[Back to contents](#contents)

## Glossary and reference library

### Quick glossary

- **API:** Contract for software components to exchange data or capabilities.
- **Batch / stream:** Bounded scheduled processing / continuous event processing.
- **CDN:** Distributed cache and delivery network for content.
- **CI/CD:** Automated integration checks and delivery or deployment workflow.
- **ETL / ELT:** Extract-transform-load / extract-load-transform.
- **IAM:** Identity and access management.
- **IoT:** Internet of Things; networked physical devices that sense or act.
- **KPI:** Key performance indicator linked to an objective.
- **ML:** Machine learning.
- **Observability:** Understanding system behavior from logs, metrics, traces, and related signals.
- **PII:** Personally identifiable information, subject to applicable definitions and laws.
- **SLO:** Service level objective.

### Selected documentation

- [MDN Web Docs](https://developer.mozilla.org/) — browser, HTML, CSS, JavaScript, and HTTP.
- [GitHub Docs](https://docs.github.com/) — repositories, collaboration, and GitHub Actions.
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) — cloud design and operations.
- [Microsoft Learn](https://learn.microsoft.com/) — Azure, Windows, Power BI, and developer documentation.
- [AWS Architecture Center](https://aws.amazon.com/architecture/) — cloud architecture guidance.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — cybersecurity risk management.
- [OWASP](https://owasp.org/) — application security projects and guidance.
- [OpenTelemetry](https://opentelemetry.io/docs/) — instrumentation and telemetry standards.
- [Apache Kafka](https://kafka.apache.org/documentation/) — event streaming.
- [PostgreSQL](https://www.postgresql.org/docs/current/) — relational database documentation.
- [HL7 FHIR](https://hl7.org/fhir/) — healthcare data exchange.

**Interview tip:** Give a direct definition, explain one design choice or trade-off, and connect it to a concrete example. For system questions, state assumptions before proposing a design.

[Back to contents](#contents)
