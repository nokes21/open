---
app: petta
lang: en
---

{% assign a = site.data.apps[page.app] %}
# {{ a.full_name_en }}

{{ a.summary_en }}

<ul>
{%- for d in a.docs %}
<li><a href="{{ d.slug }}.html">{{ d.title_en }}</a></li>
{%- endfor %}
</ul>
