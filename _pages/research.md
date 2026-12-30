---
layout: page
title: research
permalink: /projects/
description:
nav: true
nav_order: 2
display_categories: [population-scale single-cell genomics, genetic engineering, tissue atlasing, cancer immunology, cancer genomics]
horizontal: false
---
<p>Currently, I am interested in how population-scale cell atlases connected to genetic and clinical data can identify cell composition-based subtypes of tissues (archetypes) such as blood, as well as decipher extreme states informing mechanisms and limits of cell state control. In parallel, I work on genetic perturbation screens with multimodal readouts in patient-relevant models such as induced pluripotent stem cells and patient-derived cancer organoids to engineer cell states informed by atlases. Below are examples of research projects I have worked on.</p>

<div class="projects">
  {% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
    {% for category in page.display_categories %}
      <h2 class="category">{{ category }}</h2>
      {% assign categorized_projects = site.projects | where: "category", category %}
      {% assign sorted_projects = categorized_projects | sort: "importance" %}
      <!-- Generate cards for each project -->
      {% if page.horizontal %}
        <div class="container">
          <div class="row row-cols-2">
          {% for project in sorted_projects %}
            {% include projects_horizontal.html %}
          {% endfor %}
          </div>
        </div>
      {% else %}
        <div class="grid">
          {% for project in sorted_projects %}
            {% include projects.html %}
          {% endfor %}
        </div>
      {% endif %}
    {% endfor %}

  {% else %}
  <!-- Display projects without categories -->
    {% assign sorted_projects = site.projects | sort: "importance" %}
    <!-- Generate cards for each project -->
    {% if page.horizontal %}
      <div class="container">
        <div class="row row-cols-2">
        {% for project in sorted_projects %}
          {% include projects_horizontal.html %}
        {% endfor %}
        </div>
      </div>
    {% else %}
      <div class="grid">
        {% for project in sorted_projects %}
          {% include projects.html %}
        {% endfor %}
      </div>
    {% endif %}

  {% endif %}

</div>
