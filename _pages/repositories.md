---
layout: page
permalink: /repositories/
title: Code
description:
nav: true
nav_order: 4
---

<p class="repo-intro">
  Research code, course materials, and seminar recordings. More at
  <a href="https://github.com/dbaranchuk">github.com/dbaranchuk</a>.
</p>

<div class="repo-grid">
  {% assign repos_by_stars = site.data.repositories.github_repos | sort: 'stars' %}
  {% for repo in repos_by_stars reversed %}
    {% include repository/repo.liquid repo=repo %}
  {% endfor %}
</div>
