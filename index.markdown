---
layout: default
title: Home
---

<section class="home-hero">
  <div class="home-intro">
    <h1>Yongjae Kim</h1>
    <p class="lead">
      I am a Postdoctoral Researcher at the Institute for Data Innovation in Science, Seoul National University. I received my Ph.D. in Statistics from Seoul National University in 2026, advised by Prof. <a href="https://jung.snu.ac.kr/">Sungkyu Jung</a>.
    </p>
  </div>
  <div class="portrait-frame">
    <picture>
      {%- assign portrait_webp = site.static_files | where: 'path', '/assets/img/profile.webp' | first %}
      {% if portrait_webp %}<source srcset="{{ portrait_webp.path | relative_url }}" type="image/webp">{% endif %}
      <img src="{{ '/assets/img/profile.jpg' | relative_url }}" width="1233" height="1818" alt="Yongjae Kim" onerror="this.parentElement.style.display='none'; this.parentElement.nextElementSibling.style.display='flex';">
    </picture>
    <div class="portrait-placeholder">Yongjae Kim</div>
  </div>
  <div class="home-details">
    <p>
    My research focuses on statistical inference, especially nonparametric methods for measuring dependence, association, and conditional association in mixed-type and high-dimensional data. I am interested in characterizing complex relationships without relying on restrictive parametric models, with connections to distribution-free inference, feature screening, variable selection, and modern biomedical data analysis.
    </p>
    <p>
    Another line of my research concerns privacy and disclosure risk in synthetic data. I develop general frameworks for assessing attribution disclosure risk, aiming to quantify how much sensitive information may be revealed by synthetic data while accounting for both data utility and privacy protection.
    </p>
    <p class="contact-line">
      cherrycooky [at] snu.ac.kr<br>
      Institute for Data Innovation in Science<br>
      Seoul National University
    </p>
    <p class="links-line">
<!--      
      <a href="https://orcid.org/0009-0006-5982-3118">ORCID</a>
      <span class="dot">·</span>
-->
      <a href="https://github.com/cherrrycooky/">GitHub</a>
      <span class="dot">·</span>
      <a href="{{ '/cv.pdf' | relative_url }}">CV</a>
    </p>
  </div>
</section>

<section class="news-section">
  <h2>News</h2>
  {% include news-list.html limit=5 %}
  <p><a href="{{ '/news/' | relative_url }}">View all news</a></p>
</section>
