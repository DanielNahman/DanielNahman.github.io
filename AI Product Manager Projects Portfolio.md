## **MedOauth: AI-Powered Patient Health Record Assistant**

**Product Overview**

An enterprise-grade, HIPAA-compliant AI chatbot platform that enables patients to query their health records using natural language. The system securely connects to multiple EHR providers (Epic, Cerner) via OAuth 2.0, retrieves FHIR-standardized health data, and processes it through a Retrieval-Augmented Generation (RAG) architecture to deliver accurate, contextual responses while maintaining strict medical safety guardrails.

**What I Built**

* **AI Conversation Layer**: Containerized chatbot service that intelligently routes queries, distinguishing between authorized health summaries, specific medical record requests, and unauthorized data attempts  
* **Multi-EHR Integration**: Seamless OAuth authentication flow connecting patients to their health data across major healthcare systems  
* **RAG Infrastructure**: End-to-end pipeline including FHIR parser Lambda functions, vector database for embeddings, and structured data storage optimized for semantic search  
* **AWS-Native Architecture**: Scalable serverless system leveraging API Gateway, Lambda, SQS, S3, and DynamoDB that deploys directly to customer environments  
* **Safety Framework**: Intent classification system that prevents medical speculation while providing factual health record information

**Business Impact**

* **Patient Empowerment**: Transforms complex medical jargon into accessible insights, enabling patients to understand their own health data  
* **Healthcare Efficiency**: Reduces administrative burden by deflecting routine patient record requests from clinical staff  
* **Market Differentiation**: Provides healthcare systems with a competitive advantage through cutting-edge patient engagement technology  
* **Scalable Revenue Model**: SaaS deployment model allows rapid expansion across healthcare organizations with minimal implementation friction  
* **Regulatory Confidence**: HIPAA-compliant architecture opens doors to enterprise healthcare customers who require stringent security standards

**GenAI-Powered Customer Support Assistant for Ryvid Electric Motorcycles**

**Product Overview** Developed an intelligent customer support chatbot system that autonomously resolves simple customer inquiries while systematically gathering diagnostic information for complex technical issues requiring human escalation.

**Solution Delivered**

* End-to-end RAG-based conversational AI system built on AWS infrastructure (Bedrock, Lambda, S3, DynamoDB, OpenSearch)  
* Intelligent query classification engine that distinguishes between simple FAQ-type questions and complex diagnostic scenarios  
* Multi-modal support handling text, images, and video inputs for comprehensive problem diagnosis  
* Automated structured ticket generation with detailed customer information, issue classification, and media attachments  
* Seamless integration with existing business systems (Shopify frontend, HubSpot ticketing)

**Business Impact**

* **80%+ accuracy rate** in intent classification and response correctness (validated against golden dataset)  
* **Projected reduction in agent workload** by automating 15-20 daily simple support tickets  
* **Enhanced customer satisfaction** through 24/7 immediate response capability and consistent service quality  
* **Improved escalation quality** by capturing comprehensive diagnostic information before human agent involvement  
* **Scalable foundation** for production deployment with clear ROI through labor cost reduction and staffing optimization

**Technical Approach** Leveraged prompt engineering and agentic workflows with Claude (Amazon Bedrock) rather than fine-tuning, enabling rapid iteration and maintaining flexibility for evolving business needs. Implemented comprehensive knowledge base retrieval across owner manuals, FAQs, technical specifications, and instructional media.

**LeumiBoard: AI-Powered Financial Report Deck Generator**

### **Product Overview**

An AI-driven platform that ingests PDF financial reports from all Israeli banks and automatically transforms them into a board-ready PowerPoint deck. The system uses Retrieval-Augmented Generation (RAG) and LLMs to extract key metrics, normalize bank data into a unified model, generate comparison charts, and surface executive-ready insights — all into a predefined PPT template that matches Bank Leumi’s internal reporting standards.

---

### **What I Built**

* **AI Extraction & RAG Engine**  
   Pipeline that parses heterogeneous PDF reports from multiple banks, extracts financial KPIs (e.g., net income, equity, ROE, trends by quarter/year), and enriches them via RAG to capture both tabular data and narrative explanations from the text.

* **Standardized Bank Data Model**  
   A unified schema that normalizes metrics across all Israeli banks (Leumi, Hapoalim, Mizrahi-Tefahot, Discount, The International) so charts and comparisons are consistent and directly comparable in every deck.

* **PPT Automation & Template Filler**  
   Python-based generation layer that maps AI-extracted values into a fixed PowerPoint template: fills placeholders, updates bar/line charts, and populates insight sections per bank and per period (quarter, half-year, full-year).

* **Insight Generation Layer**  
   LLM prompts and logic that identify key movements and anomalies (e.g., unusual changes in net income, margin shifts, or risk indicators) and translate them into short, board-friendly narratives.

* **Analyst-in-the-Loop Workflow**  
   Flow that allows an analyst to upload reports, trigger generation, review the auto-created deck, and make light edits instead of building everything manually from scratch.

---

### 

### **Business Impact**

* **Time Compression**  
   Reduces preparation of a full board deck from *a full analyst workday* to *a few minutes*, dramatically speeding up reporting cycles.

* **Higher-Value Analyst Work**  
   Frees analysts from repetitive copy-paste and manual chart updates so they can focus on deeper analysis, scenario planning, and strategic recommendations.

* **Consistent, Comparable Reporting**  
   Enforces a unified structure and visual language across all decks and all banks, improving clarity for executives and board members and reducing manual errors.

* **Faster Executive Decision-Making**  
   Enables management and the board to receive fresh, data-driven presentations much closer to report publication dates, improving responsiveness to market changes.

* **Scalable Blueprint**  
   The architecture and data model can be extended to additional banks, markets, and regulatory formats, creating a reusable AI reporting asset for the client.

## **Browsi Insights AI Copilot | AdTech Analytics Platform**

**Product Overview**  
 AI-powered conversational analytics platform that transforms how marketing teams extract insights from campaign performance data. Built on AWS infrastructure using GenAI (AWS Bedrock) with natural language to SQL query generation, enabling non-technical users to access complex advertising metrics through simple conversation.

**What I Built**  
 Developed an end-to-end text-to-SQL chatbot that interprets natural language marketing questions and delivers multi-modal responses combining:

* **Data-driven text insights** with competitive benchmarking  
* **Dynamic graph visualizations** (bar charts, line charts, tables)  
* **Creative performance examples** with URLs for underperforming assets  
* **Actionable recommendations** based on 12 interconnected Snowflake tables covering campaign metrics, creative metadata, inventory placements, and competitor intelligence

**Technical Architecture**

* AWS Lambda API with structured request/response schemas  
* LLM prompt engineering with few-shot learning and chain-of-thought reasoning  
* Role-based access control ensuring users only see their account data  
* Multi-turn conversation context management with session history  
* SQL query generation with semantic schema understanding and guardrails against hallucination

**Business Impact for Browsi**

* **Accelerated time-to-insight**: Reduced manual dashboard navigation and cross-referencing for campaign managers  
* **Democratized data access**: Enabled non-technical marketers to query complex KPIs (CTR, attention scores, viewability, CPM) conversationally  
* **Enhanced competitive intelligence**: Surfaced competitor benchmarks and portfolio performance gaps in seconds vs. hours  
* **Increased platform engagement**: Target of 60%+ multi-turn interaction rate and 80%+ user satisfaction  
* **Customer retention lever**: Sticky AI feature differentiating Browsi's Insight Hub from competitors

**Success Criteria (POC → Production)**

* ≥90% query accuracy with zero hallucinations  
* Graph visualization retrieval success rate \>95%  
* Measurable reduction in support tickets related to data interpretation  
* User engagement metrics: session length increase, follow-up question rate

### **Meshkei Ram: Solar Energy Billing Modernization**

**Product Overview** An enterprise-grade billing module expansion for a major utility contractor (serving the Israel Electric Corporation). The project involved upgrading a mission-critical, on-premises legacy system to support the end-to-end management, calculation, and invoicing of renewable solar energy. The solution bridges the gap between traditional electricity consumption and modern solar production metering, enabling complex bi-directional billing workflows.

**What I Built**

* **Green Energy Module:** Led the "Zero-to-One" development of a dedicated solar billing domain within an existing monolith system, defining logic for production-vs-consumption netting and tariff calculations.  
* **Legacy UX Modernization:** Directed the complete UI/UX redesign of core billing screens, transforming a complex, data-heavy legacy interface into an intuitive, task-oriented workspace for financial controllers.  
* **Data Model Re-engineering:** Managed critical database schema modifications (DB restructuring) to accommodate new solar data entities without disrupting existing live billing operations.  
* **Billing Engine Optimization:** Defined the functional requirements that automated manual calculation steps, integrating them into a unified "One-Click" billing generation flow.

**Business Impact**

* **50% Efficiency Gain:** Dramatically optimized the operational workflow, cutting the time required for the monthly bill generation cycle by approximately **50%**.  
* **Market Adaptation:** Enabled the client to scale their operations to meet the booming market demand for solar energy management, a capability that previously did not exist in their infrastructure.  
* **Reduced Operational Risk:** Replaced manual Excel-based side calculations with system-enforced logic, significantly reducing human error in financial reporting and invoicing.  
* **Enhanced Usability:** Improved employee satisfaction and productivity by delivering a modern, user-centric interface that simplified complex utility data management.

### **SkyGuard: Cloud-Native Predictive Maintenance Ecosystem**

**Product Overview** A mission-critical AI ecosystem deployed on the government AWS cloud (Nimbus) designed to transition the Air Force fleet from schedule-based to predictive maintenance. The system fuses massive IoT sensor telemetry with real-time computer vision analysis to detect mechanical anomalies in Unmanned Aerial Vehicles (UAVs). By bridging Edge computing (on-aircraft) with Cloud analytics, the platform provides real-time safety alerts during flight and long-term fleet health forecasting.

**What I Built**

* **Hybrid Cloud/Edge Architecture:** Architected an end-to-end pipeline that ingests data from IoT sensors and on-board cameras, syncing it via secure offloading stations to the AWS Nimbus cloud for deep learning analysis.  
* **Embedded Computer Vision System:** Led the product definition for an on-board, real-time visual monitoring unit. This system uses lightweight cameras to perform Edge Inference on critical aircraft components inaccessible to humans, alerting operators to mechanical deviations in real-time.  
* **IoT Data Lake & Analytics:** Managed the cloud infrastructure strategy to aggregate petabytes of sensor data, enabling ML algorithms to train on historical flight patterns and identify pre-failure signatures.  
* **Fleet Health Dashboard:** Designed the visualization layer that translates complex ML inference into actionable "System Health Graphs," allowing technical officers to monitor trends and make data-driven grounding decisions.

**Business Impact**

* **Massive Cost Reduction:** Saved the organization **tens of millions of NIS annually** by eliminating redundant maintenance actions and enabling a shift to condition-based part replacement.  
* **Operational Reliability:** Increased aircraft availability and mission readiness by approximately **30%**, significantly reducing unexpected downtime and technical aborts.  
* **Flight Safety:** Enhanced mission safety by providing unprecedented real-time visibility into critical mechanical systems during flight, preventing potential catastrophic failures.  
* **Digital Transformation:** Pioneered the adoption of Cloud-Native maintenance within the Air Force, setting a scalability standard for future defense IoT initiatives.

## **AI-Powered Betting Ticket Recommendation Engine**

### **Product Overview**

Developed an intelligent recommendation system for Playgems, a multi-regional sports betting platform operating in Ethiopia and South Sudan. The solution leverages machine learning to generate personalized multi-game betting tickets that increase user engagement and platform revenue.

### **Core Product Capabilities**

* **Behavioral Pattern Recognition**: Analyzes users' last 100 bets to identify preferences across teams, leagues, betting markets (1X2, Over/Under), odds ranges, and stake patterns  
* **Real-Time Recommendation Engine**: Containerized AI service deployed on AWS Lambda/Fargate that generates optimized multi-selection tickets (average 5 events per ticket)  
* **Smart Ticket Generation**: REST API endpoint delivering JSON-formatted betting recommendations that seamlessly integrate with existing platform infrastructure  
* **Adaptive Learning**: Differentiates between existing users (personalized recommendations) and new users (popularity-based suggestions)

### **Business Impact**

* **Increased Ticket Adoption Rate**: Personalized recommendations drive higher conversion by matching user preferences with available betting opportunities  
* **GGR Optimization**: AI-generated ticket combinations balance user behavior patterns with business profitability margins  
* **Scalability**: Serverless architecture on AWS ensures cost-effective scaling across multiple regional markets  
* **Seamless Integration**: Zero-disruption deployment through containerized solution that works with existing MyBet database schema

### **Technical Architecture**

Engineered a production-ready ML system utilizing AWS Bedrock/SageMaker/Personalize, integrated with complex relational data structures (MyBet transactions, Events, EventTeams, EventSelections tables). Delivered complete solution including AWS cost estimation, deployment architecture, and validation against golden datasets.

### **Key Differentiator**

Transformed traditional rule-based betting recommendations into an adaptive AI system that learns continuously from user behavior while maintaining strict business constraints—demonstrating expertise in balancing user personalization with enterprise profitability goals in high-stakes, real-time environments.

**GoGlobal: AI Supplier Performance Analytics Copilot**

**Product Overview**  
 An AI-powered analytics copilot for a global hotel wholesaler, built on **AWS Bedrock** and **Amazon Redshift**. The system consolidates dozens of raw tables into a **curated supplier-performance dataset**, then exposes it via a **natural-language chatbot** that uses Text-to-SQL to answer questions about hotel suppliers, KPIs, and optimization opportunities—without requiring users to write a single query.

**What I Built**

* **Curated Data Layer:** Designed a reduced, business-oriented Redshift schema that aggregates and normalizes supplier, booking, and performance data for hotel comparison.

* **Text-to-SQL Chatbot:** Implemented an AWS Bedrock–based conversational layer that translates natural-language questions into SQL over the curated dataset and returns clear, structured insights.

* **Insight Experience:** Defined the UX and response formats (tables, rankings, explanations) so non-technical stakeholders can quickly understand supplier performance and trade-offs.

* **AI & Data Architecture:** Collaborated with the client’s data and BI teams to define the end-to-end flow from raw Redshift tables to AI-ready data, ensuring reliability, governance, and extensibility.

**Business Impact**

* **Faster Decisions:** Reduced the time analysts need to answer board and executive questions about supplier performance—from manual deep-dive cycles to near real-time responses.

* **Democratized Analytics:** Enabled sales, procurement, and management teams (not just data analysts) to self-serve complex supplier insights through a simple chat interface.

* **Supplier Optimization:** Provided a data-driven way to compare suppliers by market, hotel, and performance KPIs, supporting smarter contracting and margin optimization strategies.

* **Strategic Visibility:** The solution was selected and **showcased at an international travel exhibition in South Korea**, positioning the client as an innovator in AI-powered travel analytics.

### **Janus: AI-Driven Satellite Intelligence Platform**

**Product Overview** A secure, on-premises geospatial analytics platform that automates the detection of Radio Frequency Interference (RFI) by transforming raw satellite data into actionable visual intelligence. The system ingests complex signal data (SAR, Hyperspectral) via API or manual upload, processes it through local Machine Learning algorithms, and renders the results on an interactive map to enable rapid threat analysis and response for civil security markets.

**What I Built**

* **Dual-Mode Data Ingestion:** Designed a robust pipeline capable of handling both manual heavy-file uploads (GeoTIFF, HDF5, Shapefile) and automated API streaming from major satellite providers including Sentinel-1, ALOS-2, RadarSat-2, and SAOCOM.  
* **Geospatial Visualization Layer:** Created a dynamic multi-layer map interface that allows analysts to overlay RFI detection points on hyperspectral imagery, featuring interactive tools for polygon selection, distance measurement, and signal strength analysis.  
* **"Black Box" ML Architecture:** Defined the requirements for a secure, air-gapped hardware/software solution running on a local Kubernetes cluster (64 vCPU/128GB RAM), ensuring sensitive data is processed entirely within the client's network.  
* **Analytical Dashboard:** Developed a comprehensive workspace where users can filter detections by confidence score, time, and frequency, and generate exportable CSV reports for downstream investigation.  
* **MVP Strategy & Roadmap:** Scoped "Phase A" as a 3-4 month MVP focused on validating core detection capabilities, successfully defining the bridge between raw signal processing and user-facing value.

**Business Impact**

* **Operational Velocity:** Automates the traditionally manual and complex process of detecting interference, significantly reducing the "time-to-insight" for security analysts identifying real-time threats.  
* **Data Sovereignty:** The on-premises "Black Box" model provides a unique competitive advantage by guaranteeing data security for clients handling sensitive national or commercial infrastructure data.  
* **Strategic Market Entry:** Positioned the client to successfully enter the Civil Market with a B2B2C model, transforming their raw data processing capabilities into a commercial software product.  
* **Commercialization of Data:** Unlocked new value from existing satellite integrations (Sentinel, ALOS-2) by visualizing hidden data patterns that were previously inaccessible to non-technical users.

### **IBI: AI-Powered Automated Onboarding Engine**

**Product Overview** An intelligent document processing (IDP) solution integrated into IBI’s digital trading platform that automates the extraction of sensitive user data from "Proof of Account Ownership" documents. The system utilizes advanced AI and OCR (Optical Character Recognition) technologies to parse unstructured PDF files, verify account details, and auto-populate onboarding forms, creating a frictionless account opening experience for new investors.

**What I Built**

* **High-Precision OCR Engine:** Managed the development-to-production lifecycle of a purpose-built AI model optimized for financial document structures, achieving a **98% extraction accuracy rate** in the live environment.  
* **Seamless Platform Integration:** Led the integration of the AI service into the client’s core trading platform, enabling real-time data parsing during the user's signup flow without latency.  
* **Data Extraction Pipeline:** Architected a flow that accepts raw PDF uploads, classifies document types, and extracts specific PII (Personally Identifiable Information) and bank details required for regulatory compliance.  
* **Validation Logic:** Implemented strict data verification protocols to ensure extracted details meet banking standards before populating the user interface.

**Business Impact**

* **Frictionless User Experience:** Significantly reduced user effort and "time-to-trade" by replacing tedious manual data entry with instant, automated form filling.  
* **Increased Conversion Rates:** Lowered the barrier to entry in the onboarding funnel, directly addressing the drop-off rate associated with complex financial form completion.  
* **Operational Efficiency:** Reduced the manual workload for back-office banking staff by delivering high-fidelity, digitized data that requires minimal human intervention.  
* **Production Reliability:** Delivered a production-grade AI solution with 98% precision, establishing high trust in automated compliance checks for the organization.

