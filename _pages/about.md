---
permalink: /
title: "Home"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

**Hello! Welcome to my website**

![bmo-dancing](/images/bmo-dancing.gif)

I'm a Computer Science major at **[UC San Diego](https://www.ucsd.edu/)**, expected 2029.

I love the world of robotics, with my two main interests being **autonomy / navigation software** and **embedded systems**.

I also love making and eating food, especially Korean food!

## Favorite Projects

{% include base_path %}

<!-- {% assign projects = site.portfolio | sort: "path" | slice: 0, 3 %} -->
{% assign featured_projects = "02-Polar-One.md,03-PSD17-Devboard.md,04-Tiny-Thinker.md" | split: "," %}

<table>
  <tr>
    {% for post in projects %}
      <td align="center" width="33%">
        <a href="{{ base_path }}{{ post.url }}">
          {% if post.header.teaser %}
            <img src="{{ post.header.teaser | prepend: base_path }}"
                 alt="{{ post.title }}"
                 width="280">
          {% endif %}
        </a>
        <br>
        <b>
          <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>
        </b>
        <br>
        {{ post.date_label }}
      </td>
    {% endfor %}
  </tr>
</table>


## Education

| College | Major | Date |
| --- | --- | --- |
| [UC San Diego](https://ucsd.edu/) | *B.S. Computer Science* | **Expected 2029** |
| [Irvine Valley College](https://www.ivc.edu/) | *Coursework in Computer Science* | **Spring 2025** |
| [Fullerton College](https://www.fullcoll.edu/) | *Coursework in Computer Science* | **Fall 2025 - Spring 2026** |