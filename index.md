---
layout: default
title: Home
---

<img src="{{ '/images/WU_talk.jpeg' | relative_url }}" alt="Zak Hussain giving a talk to a seated audience">

# Zak Hussain

Technical AI safety researcher, educator, and consultant.

I'm a computational cognitive scientist. [My PhD thesis](https://edoc.unibas.ch/entities/publication/c2ad611e-6dfe-48ee-aeba-aaca039e5a28) compared how humans and large language models (LLMs) process information. That research, and my work since, left me seriously concerned about global catastrophic risks posed by frontier AI. 

My work now focuses on AI evaluations: measuring what AI systems can do and how they tend to behave. I'm a Technical AI Safety Research Fellow at [Illuminate Tech](https://illuminatetech.co.uk/), and an [independent scientific researcher](/publications/). 

I also give talks, lead workshops, and teach winter/summer schools on frontier AI risks and opportunities. 

[See what I offer](/services/) or [get in touch](mailto:{{ site.email }}).

## Organisations I've worked with

<ul class="org-logos">
{% for org in site.data.organisations %}
  <li><a href="{{ org.url }}"{% if org.logo_class %} class="{{ org.logo_class }}"{% endif %}>{% if org.logo %}<img src="{{ org.logo | relative_url }}" alt="{{ org.name }}" title="{{ org.name }}">{% else %}{{ org.name }}{% endif %}</a></li>
{% endfor %}
</ul>
