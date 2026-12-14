---
layout: page
title: Safety-Critical Control for Automated Trucks
description: Robust safety-critical controllers experimentally validated on highway-driving heavy-duty trucks · Navistar, Inc. (2021–2022)
importance: 3
img: assets/img/projects/truck_experiment.jpg
category: work
related_publications: true
---

In collaboration with **Navistar, Inc.**, we designed and experimentally validated safety-critical controllers for heavy-duty automated trucks operating on public highways. The project focused on improving the robustness of Control Barrier Function (CBF)-based controllers against real-world uncertainties such as sensor noise, communication delays, and aerodynamic disturbances.

<figure style="margin: 1.5rem auto;">
  <img src="{{ '/assets/img/projects/truck_experiment.jpg' | relative_url }}" alt="Experiment with a connected automated truck and a connected lead vehicle that brakes" class="img-fluid rounded z-depth-1" style="width:100%;">
  <figcaption style="font-size:0.9em; color:#666; margin-top:0.5rem; text-align:center;">Experiment with a connected automated truck following a connected lead vehicle that brakes at t = 2 s, with information shared over V2X communication. The nominal controller fails to keep a safe distance (top), while the robust safety-critical controller stops the truck safely behind the lead vehicle (bottom).</figcaption>
</figure>

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden; max-width:640px; margin: 1.5rem 0;">
  <iframe style="position:absolute; top:0; left:0; width:100%; height:100%;"
    src="https://www.youtube.com/embed/QX1f45XKJgg"
    title="Safety-Critical Control for Automated Trucks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</div>

- Disturbance observer-based CBFs to compensate dynamic uncertainties in real time
- Input-to-state safe CBFs providing formal robustness guarantees
- Hardware validation on a Class-8 truck platoon on public highways

<figure style="width:70%; margin: 1.5rem auto;">
  <img src="{{ '/assets/img/projects/truck_dob.png' | relative_url }}" alt="Disturbance observer-based safety-critical control of a connected automated truck" class="img-fluid rounded z-depth-1" style="width:100%;">
  <figcaption style="font-size:0.9em; color:#666; margin-top:0.5rem; text-align:center;">Disturbance observer-based safety-critical control: an observer estimates the disturbance acting on the connected automated truck (CAT), such as road grade, while it follows a connected human-driven vehicle (CHV), and the safety-critical controller compensates for it to keep the system within the safe set.</figcaption>
</figure>

<figure style="width:85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/img/projects/truck_parameterized.png' | relative_url }}" alt="Parameterized barrier functions characterize safety under uncertainty" class="img-fluid rounded z-depth-1" style="width:100%;">
  <figcaption style="font-size:0.9em; color:#666; margin-top:0.5rem; text-align:center;">Parameterized barrier functions: the safety guarantee of a controller acting on an uncertain system is characterized by a parameter h*, which indicates safety degradation (h* &lt; 0), exact safety (h* = 0), or conservativeness (h* &gt; 0).</figcaption>
</figure>

**Related publications:** {% cite alan2023cbf_iss alan2023disturbance alan2022safe alan2023parameterized vanwijk2024uncertainty %}
