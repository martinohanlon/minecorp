# Conference proposal: Mining for Meaning

Call for papers text for presenting MineCorp at technology conferences. Draft v3, 2026-11-23 (adds the interim benchmark results).

| | |
|---|---|
| **Slot** | 30 minutes |
| **Audience** | developers, architects and technical leaders |
| **Format** | talk with a live demo |
| **Product naming** | say "graph database" in the abstract, not Neo4j (the product comes out in the talk) |

## Title

**Mining for Meaning: A Knowledge Layer for Agents**

## Abstract

AI agents are only as reliable as the knowledge they can reach. Put everything in the prompt and it gets expensive and stale. Give the agent free rein over your databases and it guesses what your schema means. A knowledge layer is a better answer: a shared, governed graph between your data and your agents, so the agents stay light and the substrate does the remembering.

This talk shows what that means by building one for an unlikely domain: MineCorp, a fictional company in the game Minecraft that turns raw materials into higher-value products. An agent supports its workers (the players) by answering questions about complex use cases ("what do I need for a diamond pickaxe?", "where do I find diamonds?", "how do I avoid the Endermen?"). MineCorp's knowledge lives in a graph database: domain data (recipes, mobs, biomes, villager trades, enchantments), defined step-by-step processes, and unstructured text from the community wiki. Agent memory sits alongside it, linked to the player.

Every part has an enterprise twin. Recipes are a bill of materials, processes are runbooks, the wiki is your internal documentation, read-only tools are access control, candidate versus confirmed knowledge is human approval, and the decision trace is the audit trail.

You will learn:

- How a knowledge layer compares with prompt-stuffing, retrieval on its own, and free-form text-to-query for agents, and when it is not worth it.
- The architecture: ontology, data and memory, behind a thin client and an agent that can only call purpose-built, read-only tools.
- How to structure the graph: a domain graph from authoritative data, a lexical graph from text, a bridge between them, and a decision trace for every answer. Machine-extracted knowledge stays a candidate until a person confirms it.
- How to build and govern it: loading from the source of truth, keeping the model as a validated spec that is tested against the live graph, and evals that catch drift. I will also show what went wrong, including a similarity threshold that threw away the right answer.
- What it buys, measured: early benchmark results on accuracy and cost, comparing a small model with the graph against a large model without it. The results are indicative, not conclusive, and I will say where they could mislead.

You will see MineCorp in action in a live demo, including the in-game chat and explanation that shows the graph path behind each answer.

You will leave with a reusable pattern for any domain built on catalogues and processes: runbooks, supply chains, support, operations.

## Medium version

AI agents are only as reliable as the knowledge they can reach. Stuff it all in the prompt and it gets expensive and stale; let the agent loose on your databases and it guesses what your schema means. A knowledge layer is the alternative: a shared, governed graph between your data and your agents.

I build one for an unlikely company: MineCorp, a fictional business in Minecraft that turns raw materials into higher-value products. An agent answers its workers' questions ("what do I need for a diamond pickaxe?") from a graph holding domain data, processes, community wiki text and its own memory, through read-only tools. There is a live demo.

You will learn:

- When a knowledge layer fits, and when it does not.
- The architecture: ontology, data and memory, with read-only tools.
- How to structure the graph: domain, lexical and bridge, with candidate versus confirmed knowledge.
- How to build and test it, and what went wrong along the way.
- Early benchmark results on accuracy and cost, with and without the graph.

Take away a pattern for any domain built on catalogues and processes.

## Short version

What makes an agent trustworthy? A knowledge layer: a governed graph between your data and your agents. I build one for a Minecraft company, covering when a graph is the right tool, the architecture, how to structure the graph, how to build and test it, and a live demo. Take away a pattern for any process-heavy domain.

## Takeaways (for the "what will attendees learn" box)

- When a knowledge layer is the right choice for agents, and when it is not.
- The three parts of a knowledge layer (ontology, data, memory) and where the agent's tools sit relative to it.
- A practical graph structure: domain, lexical and bridge graphs, with candidate versus confirmed knowledge.
- A build and testing approach: source-of-truth loaders, a spec checked against the graph, and evals for the agent.
- Early evidence on what a knowledge layer buys in accuracy and cost, from one indicative benchmark.

## Table of contents (topics in the talk)

| # | Topic | In a line |
|---|---|---|
| 1 | Why agents need a knowledge layer | An agent is only as reliable as the knowledge it can reach. |
| 2 | What a knowledge layer is | A shared, governed graph between your data and your agents, and when it is the right choice. |
| 3 | MineCorp: an unlikely domain | A fictional Minecraft company, its workers, and the questions they ask. |
| 4 | Structuring the graph | Domain, lexical and bridge graphs, a trace for every answer, and candidate versus confirmed knowledge. |
| 5 | Building and governing it | Loaders from the source of truth, a spec tested against the graph, evals, and the lessons learned. |
| 6 | Live demo | In-game chat, and the explanation that shows the graph path behind each answer. |
| 7 | What it buys, measured | A small model with the graph against a large model without it, on accuracy and cost. |
| 8 | The enterprise twin and the pattern to take home | Recipes are a bill of materials, processes are runbooks: a reusable pattern. |

### What each topic covers

**1. Why agents need a knowledge layer.** An agent is only as reliable as the knowledge it can reach. Put everything in the prompt and it gets expensive and stale; give the agent free rein over your databases and it has to guess what your schema means. The talk starts from what an agent needs in order to be trusted with real work.

**2. What a knowledge layer is.** A shared, governed graph that sits between your data and your agents, so the agents stay light and the graph does the remembering. Its three parts are the ontology, the data and the memory, with a thin client and an agent that can only call purpose-built, read-only tools. How it compares with prompt-stuffing, retrieval on its own and free-form text-to-query, and when it is the right choice for your problem.

**3. MineCorp: an unlikely domain.** MineCorp is a fictional company in Minecraft that turns raw materials into higher-value products. Its workers are the players, and the agent answers their questions ("what do I need for a diamond pickaxe?", "where do I find diamonds?", "how do I avoid the Endermen?"). What its graph holds: recipes, mobs, biomes, villager trades and enchantments, defined step-by-step processes, text from the community wiki, and agent memory linked to the player.

**4. Structuring the graph.** A domain graph built from authoritative data, a lexical graph built from text, and a bridge between them, plus a decision trace for every answer. Knowledge that a machine extracts stays a candidate until a person confirms it. Why this structure lets the agent find the right source for each question.

**5. Building and governing it.** Loading from the source of truth, keeping the model as a validated spec that is tested against the live graph, and evals that catch drift. The lessons learned along the way, including a similarity threshold that threw away the right answer.

**6. Live demo.** MineCorp in action: questions in the in-game chat, then the explanation that opens in the game and shows the graph path behind each answer.

**7. What it buys, measured.** Early benchmark results on accuracy and cost, comparing a small model with the graph against a large model without it. The results are indicative, and the talk says how they were measured and where they could mislead.

**8. The enterprise twin and the pattern to take home.** Every part of MineCorp has an enterprise twin: recipes are a bill of materials, processes are runbooks, the wiki is your internal documentation, read-only tools are access control, candidate versus confirmed knowledge is human approval, and the decision trace is the audit trail. You leave with a reusable pattern for any domain built on catalogues and processes: runbooks, supply chains, support and operations.

## Where the content comes from in this repo

- The knowledge layer framing: the two Neo4j posts listed in [AGENTS.md](../AGENTS.md) under Sources.
- The graph structure: [ontology.md](ontology.md) and [model/ontology.yaml](../model/ontology.yaml) (the spec that a test checks against the built graph).
- The architecture: [architecture.md](architecture.md) and [agent-tools.md](agent-tools.md).
- The benchmark numbers: [benchmark.md](benchmark.md) (run 2026-11-18; slide 29 of [presentation.md](presentation.md)). Re-run before submitting if the data, agent or prices change, and keep the "indicative" wording: the answers are checked against the same graph the agent reads, so it shows faithful retrieval, not that the data is right.
- Memory and decision traces: [agent-memory.md](agent-memory.md).
- The in-game book of sources: [explain-book.md](explain-book.md).
- "What went wrong" stories: the similarity threshold (the "Wiki fallback" section of [agent-tools.md](agent-tools.md)) and the category that could not be crafted (the 2026-10-22 "Wool fixes" entry in AGENTS.md).
