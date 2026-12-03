---
layout: page
permalink: /repositories/
title: repositories
description: My GitHub profile, public repositories, and Google Scholar page.
nav: true
nav_order: 4
---

{% if site.data.repositories.github_users %}

## GitHub users

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos %}

## GitHub Repositories

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
---

## Repositories

- [dual_translation](https://github.com/chenzhang9476/dual_translation) — Dual-frequency diffusion for medical image translation on SynthRAD data.
- [SSAT-swin](https://github.com/chenzhang9476/SSAT-swin) — SSAT-Swin: deep learning-based spinal ultrasound feature segmentation for scoliosis using a self-supervised Swin Transformer.

---

## Google Scholar

My publications and citation record are on my [Google Scholar profile](https://scholar.google.com/citations?user=VueokFcAAAAJ&hl=en).
