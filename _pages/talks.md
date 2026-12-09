---
layout: page
title: Talks & Workshops
permalink: /talks/
description: Seminar series and workshops.
nav: true
nav_order: 4
---

<link rel="stylesheet" href="{{ '/assets/css/zero.css' | relative_url }}">

<nav class="zg-subnav" aria-label="Talks and workshops sections">
  <a href="#regular-series">Seminar series</a>
  <a href="#workshop">Workshop</a>
</nav>

<section class="zg-page-section" id="regular-series">
  <h2 class="zg-section-title">Seminar series</h2>
  <div class="zg-card zg-section">
    <h3>Game on! seminar series <span class="zg-status">Season 2 · Jan 2027</span></h3>
    <p>A seminar series on game theory, control, and intelligent systems. Talks are streamed live on Zoom and recorded to YouTube. Season 1 has concluded with 20 talks; the series returns in January 2027.</p>
    <div class="zg-facts">Online · Zoom · Recordings on YouTube · Contact: Emilio Benenati</div>
    <div class="zg-tags">
      <a href="https://gameonseminars.info/">All talks and mailing list</a>
      <a href="https://www.youtube.com/@gameonseminars">YouTube</a>
    </div>
  </div>
</section>

<section class="zg-page-section" id="workshop">
  <h2 class="zg-section-title">Workshop</h2>

  {% for workshop in site.data.talks.workshops %}
  <article class="zg-card zg-workshop">
    <header>
      <p class="zg-facts">{{ workshop.date | escape }} · {{ workshop.venue | escape }}</p>
      <h3>{% if workshop.url %}<a href="{{ workshop.url | escape }}">{{ workshop.title | escape }}</a>{% else %}{{ workshop.title | escape }}{% endif %}</h3>
      {% if workshop.organizers %}<p>{{ workshop.organizers | escape }}</p>{% endif %}
    </header>
    {% if workshop.talks.size > 0 %}
    <h4>Talks</h4>
    <ul class="zg-workshop-talks">
      {% for talk in workshop.talks %}
      <li>
        <div>
          <div class="zg-facts">{{ talk.speaker | escape }}</div>
          <strong>{{ talk.title | escape }}</strong>
        </div>
        {% if talk.slides_url and talk.slides_url != empty %}
        <div class="zg-tags">
          <a href="{{ talk.slides_url | escape }}" aria-label="Slides for {{ talk.title | escape }}">Slides</a>
        </div>
        {% endif %}
      </li>
      {% endfor %}
    </ul>
    {% endif %}
  </article>
  {% endfor %}
</section>
