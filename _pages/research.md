---
layout: page
title: research
permalink: /research/
nav: true
nav_order: 2
---

<section class="research-section" aria-labelledby="papers">
  <h2 id="papers">papers</h2>
  {% bibliography --template publication %}
</section>

<section class="research-section" aria-labelledby="projects">
  <h2 id="projects">projects</h2>
  {% assign sorted_projects = site.projects | sort: "importance" %}

  <ul class="post-list">
    {% for project in sorted_projects %}
      <li id="{{ project.slug }}">
        <h3>
          {% if project.links.first.url %}
            <a class="post-title" href="{{ project.links.first.url }}" target="_blank" rel="noopener noreferrer">{{ project.title }}</a>
          {% else %}
            <span class="post-title">{{ project.title }}</span>
          {% endif %}
        </h3>
        {% if project.links %}
          <p class="post-meta project-links">
            {% for link in project.links -%}
              <a href="{{ link.url }}" target="_blank" rel="noopener noreferrer">
                {% if link.icon %}<i class="{{ link.icon }}"></i>{% endif %}
                {{ link.name }}
              </a>
              {%- unless forloop.last %} &nbsp; &middot; &nbsp; {% endunless -%}
            {%- endfor %}
          </p>
        {% endif %}
        {% if project.description %}
          <p>{{ project.description }}</p>
        {% endif %}
      </li>
    {% endfor %}
  </ul>
</section>
