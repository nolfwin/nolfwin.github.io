---
layout: page
permalink: /publications/
title: Publications
description: Publications including preprints and workshop articles. An asterisk (*) indicates equal contribution.
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

{% capture pub_count %}{% bibliography_count %}{% endcapture %}
<style>
  .publications abbr.badge div { color: #fff; }
  /* Number the papers from the total down to 1 (newest first). */
  .publications { counter-reset: pub {{ pub_count | strip | plus: 1 }}; }
  .publications ol.bibliography > li { counter-increment: pub -1; }
  .publications ol.bibliography > li .title::before { content: counter(pub) ". "; font-weight: 400; opacity: 0.6; }
</style>

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
