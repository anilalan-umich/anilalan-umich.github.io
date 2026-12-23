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

I am a Postdoctoral Researcher in the [Control Systems Group](https://www.tue.nl/en/research/research-groups/control-systems), Department of Electrical Engineering, Eindhoven University of Technology (TU/e), where I am part of the [Autonomous Motion Control Lab](https://www.tue.nl/en/research/research-groups/control-systems/autonomous-motion-control-lab). My research is on **safety-critical control across scales**, from individual agents to large populations of interacting agents.

As autonomous systems are deployed in ever larger numbers, the shape of control problems is changing. Connectivity and smart infrastructure now make it possible to sense and act on entire populations of agents, not only on each agent separately. This widens the scope of safety. Individual requirements, such as collision avoidance, can be certified by each agent from local information, but they do not, in general, add up to guarantees for the population. Population-level requirements, such as capping the density of agents in a region, must therefore be addressed as well. My long-term goal is a **rigorous theory of safety** in which guarantees at both levels hold together.

Toward this goal, I design safety filters for individual agents that are robust to real-world uncertainty. For populations, I develop safety filters that enforce specifications on the aggregate density, using **mean-field control** so that they remain tractable as the number of agents grows. My main application is connected and automated vehicles, from [robust safety filters for heavy-duty trucks](/projects/2_project/) to [density-level control of mixed urban traffic](/projects/aiggregate/), which I currently pursue in the Horizon Europe project [AIGGREGATE](https://aiggregate.eu/). I also aim to extend my methods to other large-scale systems, such as robotic swarms, pedestrian crowds, and populations of flexible loads in power grids.

Before joining TU/e, I was a Postdoctoral Researcher at the Delft Center for Systems and Control (DCSC), TU Delft (2024–2026), where I worked with [Prof. Bart De Schutter](https://www.tudelft.nl/staff/b.deschutter/) on the ERC Advanced Grant project [CLariNet](https://www.tudelft.nl/en/innovatie-impact/project-cases/projects-2023/clarinet). I received my Ph.D. in Mechanical Engineering from the University of Michigan in 2024, advised by [Prof. Gábor Orosz](https://public.websites.umich.edu/~orosz/), and was recognized with the **Prof. Pierre T. Kabamba Award** (2025), a **Rackham Predoctoral Fellowship** (2023), and the **Best Student Paper Award** by ASME (Dynamic Systems and Controls Division) at ACC 2023. I hold an M.Sc. from Bilkent University (2017) and a B.Sc. from the Middle East Technical University (2013).

I serve on the **Conference Editorial Board of ECC 2027** and am co-organizing an invited session at the same conference on *Scalable Safety Guarantees for Multi-Agent Systems*.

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
