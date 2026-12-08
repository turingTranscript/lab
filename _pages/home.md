---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research' | relative_url }}" class="chip">Sex chromosome evolution</a>
<a href="{{ '/research' | relative_url }}" class="chip">Sex chromosomes and sex bias in disease</a>
</div>

Why do the sexes differ, and what role do sex chromosomes play?

Sex chromosomes decide whether an individual develops as male or female, yet they have evolved very differently across species. How do they form, and what happens to their genes over time? When one sex has a single X and the other has two, how do cells keep gene activity in balance, and have beetles, fishes, snakes and humans solved this problem in the same way? The answers matter for our health too. Why are autoimmune diseases more common in women, and many cancers more common in men? Which X-linked genes escape silencing, why are some more likely to escape than others, and what evolutionary forces shaped them? Using genomics, computation and machine learning, our lab follows sex chromosomes from their evolutionary origins to their role in disease.

<div class="banner-frame" markdown="0">
<img src="{{ '/images/banner/infographic.jpg' | relative_url }}" alt="Feynman diagrams" width="1400" height="449" loading="lazy">
<div class="banner-caption">The Dosage Problem in Sex Chromosome Evolution</div>
</div>

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

## About me

Hi, I am Balan. I study sex chromosomes, which mostly means I spend my days asking beetles very personal questions. Along the way I have worked on rattlesnakes, toxic toads, pipefish (where the dads get pregnant) and a fish that lives fast and dies young, so my lab notebooks read like a strange zoo guide. I trained in Texas and Idaho and now run my lab at Mahindra University in Hyderabad, where I teach students Python and try to convince them that X chromosomes are the most dramatic part of the genome. When my code is running, you will find me on the badminton court. I don't win much, but I am very quick at chasing down shots that I go on to miss anddd thats okay. :/
