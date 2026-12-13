---
layout: page
title: Projects
permalink: /research/projects/
description: Ongoing and Completed Research Projects
nav: false
---

{% comment %}
  Each file in _projects/ is one project. A project is listed under Ongoing until
  its `end` month ("YYYY-MM") has passed, then under Completed. Newest start first.
{% endcomment %}
{% assign this_month = site.time | date: '%Y-%m' %}
{% assign sorted_projects = site.projects | sort: "start" | reverse %}
{% assign groups = "ongoing,completed" | split: "," %}

<div class="projects">
  {% for group in groups %}
  <a id="{{ group }}" href=".#{{ group }}">
    <h2 class="category">{{ group | capitalize }}</h2>
  </a>
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% assign end_month = project.end | append: '' | slice: 0, 7 %}
      {% assign status = "ongoing" %}
      {% if end_month != '' and end_month < this_month %}
        {% assign status = "completed" %}
      {% endif %}
      {% if status == group %}
        {% include projects.liquid %}
      {% endif %}
    {% endfor %}
  </div>
  {% endfor %}
</div>
