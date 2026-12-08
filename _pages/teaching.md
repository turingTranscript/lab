---
title: "Teaching"
layout: page
permalink: /teaching/
---

# Teaching

{%- comment -%}
  Semester timeline built from _data/teaching.yml.
  Each course lists its offerings (term + students); the page groups them by term, newest first.
  Term names should be "<Season> <Year>": Spring, Summer, Fall/Autumn/Monsoon, Winter.
{%- endcomment -%}

{%- assign keys = "" | split: "" -%}
{%- for c in site.data.teaching -%}
  {%- for o in c.offerings -%}
    {%- assign parts = o.term | split: " " -%}
    {%- case parts[0] -%}
      {%- when "Winter" -%}{%- assign s = 1 -%}
      {%- when "Spring" -%}{%- assign s = 2 -%}
      {%- when "Summer" -%}{%- assign s = 3 -%}
      {%- when "Fall", "Autumn", "Monsoon" -%}{%- assign s = 4 -%}
      {%- else -%}{%- assign s = 0 -%}
    {%- endcase -%}
    {%- capture key -%}{{ parts[1] }}{{ s }}|{{ o.term }}{%- endcapture -%}
    {%- assign keys = keys | push: key -%}
  {%- endfor -%}
{%- endfor -%}
{%- assign keys = keys | uniq | sort | reverse -%}

{% if keys.size > 0 %}
<p class="tl-hint" markdown="0">Click a course to see its description and details.</p>

<div class="tl" markdown="0">
{%- for key in keys -%}
  {%- assign term = key | split: "|" | last -%}
  {%- assign term_total = 0 -%}
  {%- for c in site.data.teaching -%}{%- for o in c.offerings -%}
    {%- if o.term == term and o.students -%}{%- assign term_total = term_total | plus: o.students -%}{%- endif -%}
  {%- endfor -%}{%- endfor -%}

  <section class="tl-term">
    <div class="tl-when">
      <span class="tl-term-name">{{ term }}</span>
      {%- if term_total > 0 %}<span class="tl-term-sub">{{ term_total }} students</span>{% endif %}
    </div>
    <div class="tl-courses">
    {%- for c in site.data.teaching -%}{%- for o in c.offerings -%}{%- if o.term == term -%}
      <details class="tl-course">
        <summary>
          <span class="tl-code">{{ c.course }}</span>
          <span class="tl-title">{{ c.title }}</span>
          <span class="tl-meta">
            {%- if o.students -%}{{ o.students }} students{%- endif -%}
            {%- if c.credits -%}{% if o.students %} · {% endif %}{{ c.credits }} cr{%- endif -%}
            {%- if c.coteacher %} · with {{ c.coteacher }}{%- endif -%}
          </span>
          <span class="tl-chev" aria-hidden="true"></span>
        </summary>
        <div class="tl-more">
          {%- if c.description %}<p>{{ c.description }}</p>{% endif %}
          <dl>
            {%- if c.level or c.type %}<dt>Level</dt><dd>{{ c.level }}{% if c.level and c.type %}, {% endif %}{{ c.type }}</dd>{% endif %}
            {%- if c.credits %}<dt>Credits</dt><dd>{{ c.credits }}{% if c.ltp %} ({{ c.ltp }} L-T-P){% endif %}</dd>{% endif %}
            {%- if c.audience %}<dt>For</dt><dd>{{ c.audience }}</dd>{% endif %}
            {%- if c.coteacher %}<dt>Co-taught</dt><dd>{{ c.coteacher }}</dd>{% endif %}
            {%- if c.offerings.size > 1 %}<dt>Offered</dt><dd>
              {%- for x in c.offerings -%}{{ x.term }}{% if x.students %} ({{ x.students }}){% endif %}{% unless forloop.last %} · {% endunless %}{%- endfor -%}
            </dd>{% endif %}
            {%- if c.url or c.syllabus %}<dt>Links</dt><dd>
              {%- if c.url %}<a href="{{ c.url }}">Course site &rarr;</a>{% endif %}
              {%- if c.syllabus %} <a href="{{ c.syllabus | relative_url }}">Syllabus (PDF)</a>{% endif %}
            </dd>{% endif %}
          </dl>
        </div>
      </details>
    {%- endif -%}{%- endfor -%}{%- endfor -%}
    </div>
  </section>
{%- endfor -%}
</div>
{% else %}
<p class="text-muted">No courses listed yet. Add entries to <code>_data/teaching.yml</code>.</p>
{% endif %}
