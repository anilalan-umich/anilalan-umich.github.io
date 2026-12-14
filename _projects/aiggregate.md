---
layout: page
title: AIGGREGATE
description: AI for Collective and Resilient Automated Driving · Horizon Europe (2026–present)
importance: 1
category: work
related_publications: false
---

[**AIGGREGATE**](https://aiggregate.eu/) (AI for Collective and Resilient Automated Driving) is a Horizon Europe research and innovation project on Cooperative, Connected and Automated Mobility (CCAM). It develops a framework for resilient, hybrid and trustworthy AI that supports collective awareness and decision-making in connected and automated mobility, combining AI with vehicle and infrastructure (V2X) data to build shared situational awareness. The consortium brings together industry, research institutes and universities across Europe, including TU Eindhoven.

At TU Eindhoven, I work within **Task 4.4: traffic-level control to improve safety and performance**, and I oversee the progress of Work Package 4.

**Traffic-level control for urban intersections.** My work targets the *Traffic Management* use case, where automated vehicles meet everyday urban traffic. One example is a left-turn bay in which turning vehicles are predominantly automated and accept gaps conservatively: when the opposing through traffic rarely offers a safe gap, the bay fills up, spills back, and blocks through traffic, even though the intersection nominally has capacity left. I design a **mobility-level controller** that prevents this kind of gridlock by:

- monitoring the queue in the turning bay, the gaps in the opposing stream, and the mix of connected and human-driven vehicles;
- sending references to individual vehicles, namely a **time-headway reference** for connected automated vehicles and a **speed reference** that applies to all vehicles, so that safe gaps appear where they are needed;
- working on top of the vehicle-level collective decision-making developed in the project, in a two-level hierarchy.

This work connects directly to my research interest: scalable control of large populations of interacting agents to satisfy macro-level specifications, with safety guaranteed at the agent level.

<p style="font-size:0.85em; color:#888; margin-top:2rem;">
AIGGREGATE is funded by the European Union under the Horizon Europe programme. Views and opinions expressed are those of the author only and do not necessarily reflect those of the European Union or the granting authority. Neither the European Union nor the granting authority can be held responsible for them.
</p>
