# Architecture Mapping

## Reference Stack for This Workshop

The most useful architecture framing for this site is a four-layer model.

```mermaid
flowchart TB
    A[Edge and OT Connectivity] --> B[Unified Data Foundation]
    B --> C[Knowledge and AI Layer]
    C --> D[Business and Process Experiences]
    E[Security and Governance] --- A
    E --- B
    E --- C
    E --- D
```

## Layer Mapping

| Layer | Microsoft pattern | Relevance to OYAK discussion |
|---|---|---|
| **Edge and OT connectivity** | Azure IoT Operations, Arc-enabled edge patterns, OT connectors | Needed where plant signals, historians, and quality or maintenance events must move into a reusable data plane |
| **Unified data foundation** | Microsoft Fabric, OneLake, real-time analytics, semantic models | Best match for the existing data-lake and advanced-analytics storyline |
| **Knowledge and AI layer** | Azure AI Foundry, Azure OpenAI, Azure AI Search, Copilot Studio | Supports quality copilots, maintenance knowledge systems, planning assistance, and agentic workflows |
| **Business and process experiences** | Teams, Microsoft 365, Power BI, Dynamics integration points | Puts AI into maintenance, planning, engineering, and executive workflows |
| **Security and governance** | Entra, Defender, Purview, access and lineage controls | Necessary to make industrial AI acceptable at enterprise scale |

## Architecture Principles for the First Wave

### Reuse the same foundation across multiple use cases

The workshop should avoid one-off architecture discussions. The same backbone should support:

- quality signal ingestion
- maintenance and work-order intelligence
- planning and optimization models
- knowledge copilots grounded in plant documentation

### Keep the first agentic steps narrow

The credible progression is:

1. descriptive visibility
2. recommendation support
3. human-approved action triggers
4. limited autonomy in constrained domains

### Partner depth is part of the design

Industrial AI usually depends on system-specific integration into:

- MES
- QMS
- historians
- ERP and planning systems
- engineering environments

So the architecture page should be used to reinforce the delivery model, not just the technology stack.

## Workshop Translation

When the customer asks, "What would this actually look like?" this is the answer:

- one governed operational data foundation
- a small number of high-value domain models and copilots on top
- workflow integration into maintenance, planning, and quality
- clear human control, lineage, and security from day one
