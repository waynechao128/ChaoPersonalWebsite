---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

{% assign pub_years = site.publications | group_by_exp:"post", "post.date | date: '%Y'" | sort: "name" | reverse %}
{% for year_group in pub_years %}
  <h2>{{ year_group.name }}</h2>
  {% assign sorted_pubs = year_group.items | sort: "date" | reverse %}
  {% for post in sorted_pubs %}
    {% include archive-single.html %}
  {% endfor %}
{% endfor %}
