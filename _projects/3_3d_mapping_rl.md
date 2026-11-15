---
layout: page
title: Task-Aware 3D Mapping on a Memory Budget
description: An RL policy that decides how much of a multi-resolution 3D map to coarsen or refine under a hard memory budget. Submitted to CVPR 2027.
importance: 3
category: research
related_publications: false
authors:
  - Lorenzo Baggi
  - Marco De Negri
  - Vassili De Palma
  - Alessio Salvatore
more_authors:
  - Daniel Barath
  - Jelena Trisovic
group: Computer Vision and Geometry Lab, ETH Zürich
period: Spring 2026 – present
website: https://marcodene.github.io/3dv.github.io/
---

_This page is still a work in progress — for now it's just a quick summary of the project._

**Computer Vision and Geometry Lab, ETH Zürich** (Prof. Marc Pollefeys, Dr. Daniel Barath) — Spring 2026 – present · Submitted to CVPR 2027

Trained with PPO a policy that decides at each step how much of a multi-resolution voxel map to coarsen or refine, by relevance to the planned route under a hard memory budget.

Trained on HM3D only, the policy transfers zero-shot to MP3D and Gibson and beats fixed resolutions and a greedy allocator.
