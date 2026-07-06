# Atlas SLM Demo

This page provides a static visual walkthrough of the Atlas Sensor Language
Modeling (SLM) prototype. It shows how an Atlas-style raw sensor event is
enriched with static sensor description and runtime context, then transformed
into a semantic representation that can support downstream reasoning.

## 1. Pipeline Overview

![SLM pipeline](images/pipeline.png)

The prototype starts from an **Atlas Raw Sensor Event** containing a sensor id,
service, timestamp, and value. The event is interpreted through two sources of
semantics:

- **IoT-DDL++ Static Descriptor**: location, entity, service, keywords,
  phrases, output description, and value semantics.
- **Atlas Runtime Dynamic Context**: recent activation counts, time since the
  previous event, and sensor-local activation profiles.

These sources are merged into a **Semantic Event Frame**, which preserves the
raw event while attaching static semantics and dynamic context.

## 2. Demo Overview

![Demo overview](images/demo_overview.png)

The demo view has three parts:

- **Atlas Raw Sensor Events**: the incoming sensor event stream.
- **Semantic Construction Layer**: the intermediate semantic artifacts produced
  by SLM.
- **Foundation Model Reasoning**: downstream reasoning over an episode context
  pack.

The example shown here uses a kitchen episode in which cupboard, fridge, and
microwave sensors are activated within a short time window.

## 3. Raw Sensor Event

Example raw event:

```text
timestamp: 2008-02-25T09:53:22
sensor: GroceriesCupboard
value: 1
```

At this stage, the observation is still a low-level sensor reading. It records
what changed, but not yet what that change means in the smart-space context.

## 4. Static and Dynamic Semantic Construction

For the current event, SLM combines static and dynamic information.

Static grounding from the IoT-DDL++ descriptor:

```text
location: Kitchen
entity: GroceriesCupboard
value semantics: 1 means opened / accessed
```

Dynamic context from the Atlas runtime:

```text
recent activation count within 300 seconds: 2
time since previous same-sensor event: 163 seconds
episode: kasteren:episode:4
```

Together, these fields explain why the system does not only say that a numeric
or binary value was observed. It can describe the value in relation to the
sensor, its location, and its recent behavior.

## 5. Semantic Event Frame

![Semantic Event Frame](images/semantic_event_frame.png)

The **Semantic Event Frame** is the central intermediate artifact. It binds one
raw event to its static descriptor fields and runtime dynamic context.

Simplified example:

```json
{
  "entity_id": "GroceriesCupboard",
  "current_value": 1,
  "location": "Kitchen",
  "dynamic_context": {
    "count_300s": 2,
    "seconds_since_previous": 163
  },
  "linguistic_candidates": {
    "subject": ["kitchen groceries cupboard"],
    "predicate": ["was opened"],
    "descriptive_modifiers": ["multiple times recently", "again"]
  }
}
```

## 6. Sensor Semantic Realization

From the Linguistic Candidates, SLM can produce a lightweight human-readable
semantic message:

```text
The kitchen groceries cupboard was opened multiple times recently.
```

This sentence is grounded in:

- the raw event value,
- the IoT-DDL++ descriptor,
- the recent activation history, and
- the learned sensor-local profile.

## 7. Episode Context Pack and Downstream Reasoning

![Foundation Model Reasoning](images/reasoning_output.png)

For downstream tasks, SLM aggregates multiple selected Semantic Event Frames
into an **Episode Context Pack**. The context pack can include selected frames,
profiles, Linguistic Candidates, and traceable raw-event references.

In the kitchen episode shown here, the context pack contains repeated cupboard,
fridge, and microwave interactions. A downstream foundation model can then use
that bounded semantic context to produce higher-level reasoning such as:

```text
Between 09:49:27 and 09:53:22 in the Kitchen, repeated cupboard, fridge,
and microwave interactions suggest food preparation and kitchen object
retrieval.
```

## 8. What This Shows

This prototype demonstrates the semantic construction layer around Atlas-style
sensor events. The walkthrough follows the evidence-preserving path from raw
sensor observations to Semantic Event Frames, Linguistic Candidates, Sensor
Semantic Realization, and Episode Context Packs.
