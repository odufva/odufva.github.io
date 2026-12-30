---
layout: page
permalink: /publications/
title: publications
description:
years: [2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019, 2018, 2017, 2016, 2015, 2014]
selected_papers: true
nav: true
nav_order: 1
---

<p class="author-legend"><sup>*</sup> co-first authors &nbsp;·&nbsp; <sup>#</sup> co-last authors</p>

<div class="publications">
  <h2>selected publications</h2>
  {% bibliography -f papers -q @*[selected=true]* %}
</div>



<div class="publications">
<h2>all publications</h2>
{% for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>
