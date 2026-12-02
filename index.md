---
layout: default
title: Home
---

<img class="headshot" src="{{ '/images/cds_photo.jpeg' | relative_url }}" alt="Photo of Zak Hussain">

# Zak Hussain

Technical AI safety researcher, educator, and consultant, based in Melbourne.

I'm a computational cognitive scientist. I did my PhD at the University of Basel, Switzerland, where I compared how humans and large language models (LLMs) process information. That research, and my work in the year since finishing it, left me seriously concerned about the risks posed by advanced AI, including risks at a global scale.

My research now focuses on AI evaluations: how we measure what AI systems can do and how they behave. I'm currently a Technical AI Safety Research Fellow at [Illuminate Tech](https://illuminatetech.co.uk/).

I also teach. So far that has mostly meant teaching academic researchers how to use LLMs in their work. I'd like to extend this to industry and government, with a focus on AI safety and risk.

[See what I offer](/services/) or [get in touch](/contact/).

## Organisations I've worked with

<ul>
{% for org in site.data.organisations %}
  <li><a href="{{ org.url }}">{{ org.name }}</a>: {{ org.role }}</li>
{% endfor %}
</ul>
