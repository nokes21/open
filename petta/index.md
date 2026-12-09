---
app: petta
---

{% assign a = site.data.apps[page.app] %}
# {{ a.full_name }}

{{ a.summary }}

<ul>
{%- for d in a.docs %}
<li><a href="{{ d.slug }}.html">{{ d.title }}</a></li>
{%- endfor %}
</ul>
