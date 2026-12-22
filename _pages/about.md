---
layout: about
title: about
permalink: /
subtitle: 'Postdoctoral Researcher · <a href="https://www.tue.nl/en/research/research-groups/control-systems">Control Systems Group</a>, Eindhoven University of Technology (TU/e)'

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Control Systems Group</p>
    <p>Department of Electrical Engineering</p>
    <p>TU Eindhoven, Flux Building</p>
    <p>Groene Loper 19, 5612 AP Eindhoven</p>
    <p>Netherlands</p>
    <p><a href="https://www.tue.nl/en/research/researchers/anil-alan">TU/e staff profile</a></p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: false
  limit: 3
---

I am a Postdoctoral Researcher in the [Control Systems Group](https://www.tue.nl/en/research/research-groups/control-systems), Department of Electrical Engineering, Eindhoven University of Technology (TU/e), where I am part of the [Autonomous Motion Control Lab](https://www.tue.nl/en/research/research-groups/control-systems/autonomous-motion-control-lab). I work on the Horizon Europe project [AIGGREGATE](https://aiggregate.eu/) (AI for Collective and Resilient Automated Driving), where I develop [traffic-level control to improve safety and performance](/projects/aiggregate/) in mixed urban traffic with connected and automated vehicles. Previously, I was a Postdoctoral Researcher at the Delft Center for Systems and Control (DCSC), TU Delft (2024–2026), working with [Prof. Bart De Schutter](https://www.tudelft.nl/staff/b.deschutter/) on the ERC Advanced Grant project [CLariNet](https://www.tudelft.nl/en/innovatie-impact/project-cases/projects-2023/clarinet).

My research is on **safety-critical control across scales**, from single dynamical systems to large populations of interacting agents. During my Ph.D. and my postdoc at TU Delft, I developed safety filters with formal guarantees for individual systems, with a focus on robustness to real-world uncertainty. My current work builds on this foundation and asks: how can a central controller make a large population meet specifications on its aggregate density, while every agent remains provably safe? To address this question, I use **mean-field control** to design safety filters that act on the population's density rather than on each agent, which lets them scale to large populations. The main application of my methods is connected and automated road vehicles, from safety filters for heavy-duty trucks, validated in highway experiments, to density-level control of mixed urban traffic.

I serve on the **Conference Editorial Board of ECC 2027** and am co-organizing an invited session on *Scalable Safety Guarantees for Multi-Agent Systems* for ECC 2027.

I received my Ph.D. in Mechanical Engineering from the University of Michigan in 2024, advised by [Prof. Gábor Orosz](https://public.websites.umich.edu/~orosz/), and was recognized with the **Prof. Pierre T. Kabamba Award** (2025), a **Rackham Predoctoral Fellowship** (2023), and the **Best Student Paper Award** by ASME (Dynamic Systems and Controls Division) at ACC 2023. I hold an M.Sc. from Bilkent University (2017) and a B.Sc. from the Middle East Technical University (2013).

## Selected Projects

<style>
  .card img.card-img-top[src*="aiggregate_leftturn"], .card img.card-img-top[src*="clarinet_sim"], .card img.card-img-top[src*="truck_experiment"] { width: 75% !important; display: block; margin: 0.75rem auto 0; }
</style>

{% assign sorted_projects = site.projects | sort: "importance" %}
<div class="projects">
  <div class="container">
    <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects limit:3 %}
      {% include projects.liquid %}
    {% endfor %}
    </div>
  </div>
</div>
