# Condensate Core Wiki

Welcome to the **Condensate Core** Wiki. Condensate is an open-source, local-first Memory Operating System and Canoncial Data Protocol designed specifically for AI Agents. It provides structured, verifiable, and long-term memory for LLMs, effectively replacing brittle RAG pipelines with a rigorous ontology and cryptographic verification.

---

## Navigation Focus

- **[Architecture & Data Structures](#architecture--data-structures)** - How the Condensate Merkle-DAG tracks state.
- **[Design Philosophy & Core Properties](#design-philosophy--core-properties)** - Conflict-Free replication, Sovereignty, Offline-First.
- **[Cognitive Processing Engine](#cognitive-processing-engine)** - Hebbian Learning, Entity Extraction.
- **[Threat Model & Security](#threat-model--security)** - Cryptography, HITL, Byzantine resilience.
- **[Integration Examples](#integration-examples)** - Connecting Condensate to ADK, OpenAI, and AWS.
- **[Official Links](#official-links)** - Find the SDKs, specs, and whitepaper.

---

## Architecture & Data Structures

The core data structure in Condensate is an immutable **Directed Acyclic Graph (DAG)**. Instead of blindly embedding strings, Condensate forces semantic clarity: Intent, Entities, Decisions, and Outcomes are decoded into specific structures. Nodes represent memory snapshots; edges represent differential operations.

```typescript
// Core Data Type Structure
interface CondensateNode {
  hash: string;         // SHA-256 hash of the node payload
  parents: string[];    // Array of parent hashes (causality)
  payload: Operation[]; // The semantic diff applied (intent, entities, action)
  signature: string;    // Ed25519 signature of the author node
}
```

---

## Design Philosophy & Core Properties

Condensate is built on the belief that developers, businesses, and organizations must own their agents' final insights and logic graphs. 

*   **Absolute Data Sovereignty & Portability:** You own your data. Condensate acts as an overarching, platform-agnostic central memory state. Whether your agents live in GCP, AWS, or OpenAI, they can all plug into your self-hosted system. Your distilled graphs become incredibly high-quality datasets for future model fine-tuning.
*   **Decentralized Concurrency (CRDT-like):** Multiple edge agents can mutate local memory state simultaneously. Condensate embraces Strong Eventual Consistency (SEC)—concurrent divergent states merge deterministically without conflict upon data sync, enabling multi-agent local execution.
*   **Cryptography-First:** Every state change is hashed and signed, forming an immutable provenance chain. You can definitively prove *why* an agent made a decision by walking back its cognitive graph.
*   **Offline-First:** Local reads and writes hit the daemon with zero network latency.

---

## Cognitive Processing Engine

Condensate transcends basic CRUD by integrating biological memory concepts into the persistence layer.

*   **Hebbian Learning:** "Neurons that fire together, wire together." Memories co-retrieved directly during successful agent actions form stronger semantic edge weights automatically.
*   **Entity Extraction:** Integrated GLiNER NER models identify canonical entities (People, Organizations, and Locations) in real-time as episodic logs are ingested, populating the Knowledge Graph silently.
*   **Spreading Activation:** Rather than simple vector search, relevant queries trigger an activation "wave" through the knowledge graph, pulling connected 2nd and 3rd order relationships into your agent's context window.

---

## Threat Model & Security

1.  **Byzantine Peer Resilience:** Because Condensate relies on deterministic hash-chaining, malicious peers cannot forge an agent's history without possessing the private Ed25519 key.
2.  **Human-in-the-Loop (HITL) Assertions:** Defend against autonomous data poisoning (prompt injection) via configurable guardrails. Every extracted assertion passes through instruction-injection heuristics and confidence thresholds before finalizing.
3.  **Default Encryption:** AES-256-GCM secures data at rest and over transport. P2P synchronization connections are negotiated via X25519 Diffie-Hellman handshakes.

---

## Integration Examples

Condensate provides native SDKs that act as a universal plug for varied agent frameworks.

### Python SDK (Raw Client)
```python
pip install condensate

from condensate.client import CondensateClient
client = CondensateClient("http://localhost:8000", "api_key")
client.add_item(project_id="proj_1", source="api", text="User requested scheduling")
```

### TypeScript SDK
```typescript
npm install @condensate-io/sdk

import { CondensatesClient } from '@condensate-io/sdk';
const client = new CondensatesClient("http://localhost:8000", "api_key");
await client.addItem({ project_id: "proj_1", source: "api", text: "User requested scheduling" });
```

### Google Agentic Development Kit (ADK / MCP)
```python
from google_adk import Agent
from condensate.mcp import CondensateMCP

memory_tools = CondensateMCP(project_id="adk-agent-1").get_tools()
agent = Agent(model="gemini-2.5-pro", tools=memory_tools)
```

### OpenAI Swarm & Assistants
```python
import openai
from condensate.client import CondensateClient
client = CondensateClient("http://localhost:8000", "api_key")

def save_memory(intent: str, text: str):
    return client.add_item(project_id="openai-agent", source="tool", text=text)
```

---

## Official Links
- **Definitive Technical Reference:** [https://condensate.io/](https://condensate.io/)
- **Core Repository:** [https://github.com/condensate-io/core](https://github.com/condensate-io/core)
- **Contact:** contact@condensate.io
