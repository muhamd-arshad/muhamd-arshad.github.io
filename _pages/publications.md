---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
description: 'Peer-reviewed journal articles by Dr. Muhammad Arshad on angiogenesis, endothelial barrier function, hypoxia signalling and aortic aneurysms.'
---

{% include base_path %}

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% assign pubs = site.publications | sort: "date" | reverse %}

{% assign groups = "journal|Peer-Reviewed Journal Articles" | split: "," %}
{% for g in groups %}
{% assign parts = g | split: "|" %}
<h2>{{ parts[1] }}</h2>
{% for post in pubs %}{% if post.category == parts[0] %}
<div class="list__item">
  <article class="archive__item">
    <h3 class="archive__item-title"><a href="{{ base_path }}{{ post.url }}" rel="permalink">{{ post.title }}</a></h3>
    <p>Published in <i>{{ post.venue }}</i>, {{ post.date | date: "%Y" }}</p>
    <p style="font-size: smaller">{{ post.cite }}</p>
    {% if post.doi != "" %}<p><a href="{{ post.doi }}">Access paper here</a></p>{% endif %}
  </article>
</div>
{% endif %}{% endfor %}
{% endfor %}
