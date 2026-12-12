---
layout: page
permalink: /publications/
title: Publications
description: Selected papers from the group.
nav: true
nav_order: 1
---

<link rel="stylesheet" href="{{ '/assets/css/zero.css' | relative_url }}">

<!-- Sections: set the `topic` field of an entry in _bibliography/papers.bib
     (games, optimization, energy, mobility, social). Entries without a topic are not listed. -->

<ul class="zg-topics">
  <li><a href="#theory">Game Theory</a></li>
  <li><a href="#optimization">Optimization &amp; Learning</a></li>
  <li><a href="#energy">Application: power &amp; energy systems</a></li>
  <li><a href="#mobility">Application: mobility</a></li>
  <li><a href="#social">Application: social networks</a></li>
</ul>

<div class="publications">

<h2 id="theory">Game Theory</h2>
{% bibliography -q @*[topic=games] %}

<h2 id="optimization">Optimization &amp; Learning</h2>
{% bibliography -q @*[topic=optimization] %}

<h2 id="energy">Application: power &amp; energy systems</h2>
{% bibliography -q @*[topic=energy] %}

<h2 id="mobility">Application: mobility</h2>
{% bibliography -q @*[topic=mobility] %}

<h2 id="social">Application: social networks</h2>
{% bibliography -q @*[topic=social] %}

</div>
