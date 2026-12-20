---
title: Understanding the Data Landscape
publish: true
type: strategy
tags:
  - strategy
  - wardley-map
  - data-governance
  - architecture
description: "Exploring the 'Context' pillar: mapping the Lead-to-Cash funnel and identifying the strategic priorities in organizational data flow."
read_previous_link:
read_next_link:
last_updated: 2026-12-20
---
>***Product Note:** This page establishes the 'Context' pillar of our strategy. Before we map movement (Wardley), we must first define the territory. This section validates the 'Product Management' focus on understanding User Needs by identifying the silos that exist before data integration begins.
> To accurately navigate the complexity of the data landscape, I have adopted a Dual-Track Strategy.
> - **Data Product:** Focuses on Functional Requirements. This track tracks the movement of entities (e.g., Leads, Orders) through the business funnel. Use this to understand what value we are delivering to the stakeholders.
> - **Data Platform:** Focuses on Non-Functional Requirements. This track covers the "plumbing"—the reliability, scalability, and tooling of our pipelines. Use this to understand how we ensure the system remains robust and performant.*

The first step in deciding *what* to build and *when* is understanding the landscape in which you are operating. And the only way to understand the landscape is to talk to people. Typically, most people will understand their own corner of the organisation (their own 'vertical') in great depth, but will have only a surface-level understanding of what's going on the next department over.
## The data team as a process hub

Data teams are often one of the few places in the organisation where those verticals meet and someone starts to join those silos together to understand a full end-to-end process.

I'll give an example. A Lead to Cash funnel might pass through several systems, and even within the same system different stages of the process might sit with different teams and individuals:

- **CRM:** Leads and opportunities are identified and sized; sales managers are assigned; communication with the customer is tracked
- **Orders:** Quotes are calculated and revised; orders are placed; order statuses are tracked
- **Provisioning:** The thing that was ordered is provided to the customer; supply chains and activities are choreographed; status updates are fed to relevant systems and stakeholders
- **Billing:** This could be a one-off, a subscription, or some combination of the two. Discounts are calculated; money changes hands; invoices are generated and distributed.

```mermaid
sequenceDiagram
    autonumber
    participant Sales as Sales Team (CRM)
    participant Orders as Order System
    participant Provision as Provisioning Team
    participant Billing as Billing/Finance
    participant Data as Data Team (Hub)

    Note over Sales, Billing: The Lead-to-Cash Funnel

    Sales->>Orders: Submit Order & Quote
    Note right of Orders: Data moves into Order System
    
    Orders->>Provision: Trigger Fulfillment
    Note over Provision: "The Dead Zone" (Visibility Gap)
    
    Provision->>Billing: Complete Fulfillment
    Note right of Billing: Billing/Invoicing Triggered
    
    %% The "Data Team" interaction
    Note over Data: Data Team "Process Hub" View
    Sales-->>Data: Query: "What's the status?"
    Provision-->>Data: Real-time updates
    Billing-->>Data: Billing logs
    Data-->>Sales: Unified Status Update (The Solution)

    Note over Data: Providing "Strategic Visibility" to Executive Team
```

It wouldn't be at all unusual for three or four different systems to hand-off between each-other over the course of this process. It's very likely that the CRM is the only one of these systems that your first point of customer contact (the Sales team) can access, so even as the order flow moves right along the funnel, updates are being passed back to the far left so your customer liaison has up-to-date information about the status of the order.

But your data team consumes information from each of these systems and, in order to build their lead to cash data product, they need to understand the whole process of *what we sell*, *how we sell* and *how we bill it*. They are not only consolidating data related to the process, the team are likely some of the few people in the organisation with the end-to-end view of the sales, orders and billing flow.

## Turning this into a landscape

### Anchors

I'm a big fan of [Simon Wardley's writing](https://www.swardleymaps.com/writings-books) about using maps to understand the business landscape, and in Simon's process we start by understanding our anchors.

The anchors are the context for the Wardley map. In this case we'll be using personas, and we'll be drastically simplifying to just the core, primary needs of our personas for their lead to cash funnel.
#### 1. Anchor: Sales team
- **The Need:** I need to know if the customer's order is being fulfilled so I can manage their expectations. (N1)
- **The Pain Point:** They can see the CRM (Lead), but they are "blind" once the order moves to Provisioning. They need information from other departments to get answers.
- **Pain Reliever:** The data product should provide visibility across the hand-off.
####  2. Anchor: Operations/Provisioning Team
- **The Need:** I need to know if I'm meeting my SLAs for getting products provisioned and online. (N2)
- **The Pain Point:** Order validation can mean orders are rejected at point of entry. Information gets "lost in translation" or degraded as it moves from the CRM to the Order system.
- **Pain Reliever:** The data product ensures data integrity across the flow.
#### 3. Anchor: Finance/Billing Team
- **The Need:** I need to reconcile that *what is currently provisioned* is the same as *what is currently billed* to ensure activations, terminations or upgrades/downgrades haven't been lost in the provisioning/billing integration. (N3)
- **The Pain Point:** They have to manually reconcile three different systems to ensure the discount was applied correctly.
- **Pain Reliever:** The data product provides actionable insights for automated reconciliation.
#### 4. Anchor: Executive/Leadership Team
- **The Need:** I need to know where the bottlenecks are in our entire lifecycle. (N4)
- **The Need:** I need to know what products are generating a profit, the active base, and what their trajectory is across both of those measures over time. (N5)
- **The Pain Point:** They see the "Lead" and they see the "Revenue," but they can't see the "Dead Zone" in the middle where orders get stuck, and they don't see how revenue stacks up against cost of provision.
- **Pain Reliever:** The data product provides strategic visibility into the "Value Chain" and product orders over time. It can also incorporate data from outside the lead to cash flow, showing actual profit after expense.

### Components

Anchors and needs in place, we list out the components that represent our technical capability.
####  The Experience Layer (User Needs & Actionable Insights)

- **BI Visualisation:** The front-door for human users.
- **Agentic Analytics:** The "new" frontier—AI agents performing reasoning and multi-step analysis.
- **MCP Server (Model Context Protocol):** Critical for your "Agentic" goal. This allows agents to safely access your data tools and context.
- **API:** The bridge between your data products and other software, can be RESTful or GraphQL depending on need.

#### The Logic & Governance Layer (Data Integrity & Value Delivery)

- **Semantic Layer:** (Crucial) This is where "Business Logic" lives (e.g., "What is a 'Lead'?"). It prevents logic from being duplicated in every report.
- **Data Transformation:** The "ETL/ELT" logic that shapes raw data into usable facts.
- **Orchestration:** The "Conductor"—manages the timing and dependencies of your data workflows.
- **Data Observability / Quality Monitoring:** The "Integrity" guardian. It ensures that the Semantic Layer and Data Transformation logic are actually producing accurate results.
- **Metadata Catalog:** Defines the meaning of the data. It’s the bridge between the technical raw data and the user’s need to find it.
- **Vector Database:** Enables machines to find information based on "meaning" and context rather than just exact keywords and acts as the back-end for your Agentic Analytics interface.

#### The Movement & Storage Layer (Flow & Integrity)

- **Data Ingestion:** The "Pipe" that brings data from the CRM, Order systems, etc.
- **Data Storage:** Your "Warehouse" or "Lake" (the physical home of the data).
- **BI Engine:** The "Calculator"—the high-performance engine that powers the heavy lifting of BI.

#### The Foundation Layer (Infrastructure & Deployment)

- **Data Platform:** The managed environment hosting your stack.
- **Compute:** The raw horsepower (CPU/GPU) required for processing.
- **Infrastructure as Code (IaC):** Ensuring your landscape is reproducible and versioned.
- **Source Control:** The "Truth" of your code/logic.
- **Secret Management:** Secure storage for connector secrets that keeps them out of ingestion and orchestration tools.

## Drawing it out - the Wardley Map

First we list out the components that are needed to serve the business need. 

For example: you might be building your own source control platform, but Wardley asks you to consider whether that's really your differentiator? Is that where you want to invest your time and money given you can buy a cloud hosted service and reassign those engineers to genuinely revenue-moving tasks?

I'm going to draw two maps, and we'll follow them down separate threads in subsequent pages.

1. **Data architecture:** What data do we ingest? What currently exists as a product? Where do we need to evolve our data product offering to deliver on these users needs?
2. **Data tool architecture:** How do we need to evolve our platform and tool offering to deliver on these users needs?

### The Data Tools

Each of these components represents a capability that can be mapped to a specific tool (or possibly tools) that exist in the organisation. Note that in Wardley mapping we are assessing the maturity of a component by whether it's a solved problem in the **market**, not whether it's a solved problem in **your organisation**. 

| Component | Wardley Stage (Market) | Strategic Signal | 
| :--- | :--- | :--- | 
| Compute | Commodity | Foundation / Buy | 
| DataPlatform | Commodity | Foundation / Buy | 
| BIEngine | Commodity | Foundation / Buy | 
| SecretManagement | Commodity | Foundation / Buy | 
| DataStorage | Commodity | Foundation / Buy | 
| InfrastructureAsCode | Commodity | Foundation / Buy | 
| SourceControl | Commodity | Foundation / Buy | 
| DataIngestion | Product | Marketplace tool | 
| DataOrchestration | Product | Marketplace tool | 
| BIVisualisation | Product | Marketplace tool | 
| API | Marketplace tool | 
| MetadataCatalogue| Product | Marketplace tool | 
| Observability | Product | Marketplace tool | 
| DataTransformation| Product | Marketplace tool | 
| DataGovernance | Transition | Internal Logic / Build | 
| SemanticLayer | Transition | Internal Logic / Build | 
| VectorIndex | Transition | Emerging Tech / Build | 
| MCPServer | Transition | Internal Logic / Build | 
| AgenticAnalytics | Genesis | Unique Innovation |

The we place them on a map scoring each by visibility to the anchor (end user) and **market** maturity. By convention the anchors - users and needs - are spread out to make the map easier to read, we don't try to rank them by maturity.

> ***Product Note:** Platform Map iteration 1: Focus on identifying visibility gaps and understanding crunch points in our existing stack.*

```mermaid
wardley-beta
title Data Landscape: Lead-to-Cash Visibility
size [1100, 800]

%% Anchors
anchor Sales [0.95, 0.20]
anchor Ops [0.95, 0.40]
anchor Finance [0.95, 0.60]
anchor Executive [0.95, 0.80]

Sales -> "Order fulfilled?"
Ops -> "Proivisioning SLAs?"
Finance -> "Reconcile to billing"
Executive -> "Understand bottlenecks"
Executive -> "Product KPIs"

%% User needs
anchor "Order fulfilled?" [0.87,0.2]
anchor "Proivisioning SLAs?" [0.9,0.4]
anchor "Reconcile to billing" [0.87, 0.6]
anchor "Understand bottlenecks" [0.9,0.75]
anchor "Product KPIs" [0.87,0.85]

"Order fulfilled?" -> BIVisualisation
"Order fulfilled?" -> AgenticAnalytics
"Order fulfilled?" -> API
"Proivisioning SLAs?" -> BIVisualisation
"Proivisioning SLAs?" -> API
"Reconcile to billing" -> BIVisualisation
"Understand bottlenecks" -> AgenticAnalytics
"Product KPIs" -> BIVisualisation
"Product KPIs" -> API

%% Experience Layer
component AgenticAnalytics [0.8, 0.28]
component BIVisualisation [0.8, 0.65] (inertia)
component API [0.79, 0.540]
component ExcelSpreadsheets [0.742, 0.70] (inertia)

AgenticAnalytics -> MCPServer
BIVisualisation -> SemanticLayer
BIVisualisation -> MetadataCatalogue
BIVisualisation -> ExcelSpreadsheets
API -> SemanticLayer
API -> MetadataCatalogue

%% Logic & Governance Layer
component SemanticLayer [0.68, 0.45]
component MCPServer [0.750, 0.350]
component VectorIndex [0.66, 0.405]
component DataTransformation [0.63,0.55]
component DataGovernance [0.54, 0.46]
component Observability [0.50, 0.55]
component MetadataCatalogue [0.61, 0.7]

MCPServer -> SemanticLayer
MCPServer -> VectorIndex
SemanticLayer -> DataTransformation
VectorIndex -> DataGovernance
DataGovernance -> DataTransformation
DataGovernance -> Observability
DataGovernance -> MetadataCatalogue
Observability -> DataOrchestration
Observability -> DataIngestion

%% Movement & Storage Layer
component DataOrchestration [0.44, 0.58]
component DataIngestion [0.41, 0.66]
component DataStorage [0.2, 0.78]
component SourceControl [0.25, 0.7]

DataGovernance -> DataOrchestration
DataGovernance -> SourceControl
DataOrchestration -> InfrastructureAsCode
DataOrchestration -> SecretManagement
DataOrchestration -> DataIngestion
DataIngestion -> SecretManagement
DataIngestion -> BIEngine
DataIngestion -> InfrastructureAsCode
DataIngestion -> DataStorage
InfrastructureAsCode -> SourceControl
DataStorage -> DataPlatform

%% Foundation Layer
component DataPlatform [0.1, 0.9]
component InfrastructureAsCode [0.3,0.7]
component BIEngine [0.28, 0.8]
component Compute [0.2, 0.9]
component SecretManagement [0.35, 0.8]

SecretManagement -> DataPlatform
BIEngine -> Compute
Compute -> DataPlatform

%% Strategic Notes
note "Dashboards: unfashionable but still well used" [0.794, 0.69]
note "Spreadsheets: They will not die" [0.735, 0.74]
note "Analyst Challenge: Finding the right data" [0.60, 0.72]
note "Semantic layer: productise ASAP" [0.68, 0.05]
note "Governance: Everything relies on this" [0.54, 0.50]
```

This view is useful in itself, it quickly becomes apparent where your bottlenecks and critical paths are. See how the map funnels from top left to bottom right - this indicates that we might be in broadly the right place.

Our heaviest customisation goes into components that are most visible to end users - they are our differentiators. You can start to pick out some inertia around dashboards and excel data sources. You can see that all paths pass through Governance, so this process deserves disproportionate attention.

But the map is going to become a whole lot noisier in the next section where we start adding a view of our internal organisational position and our best estimates of how the market will move over the next period of time. This is where Wardley mapping really shines and where having a map allows you to start making more informed decisions.
