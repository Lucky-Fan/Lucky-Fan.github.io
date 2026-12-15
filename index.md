---
layout: home
title: "Home"
---

<section class="profile" aria-labelledby="profile-name">
  <figure class="profile-portrait">
    <img src="{{ '/assets/images/fan4.jpg' | relative_url }}" width="828" height="1026" alt="Fan Wu" fetchpriority="high">
  </figure>
  <div class="profile-copy">
    <h1 id="profile-name">Fan Wu <span lang="zh">吴帆</span></h1>
    <p class="profile-role">AI Researcher &amp; Project Lead （人工智能研究员）</p>
    <p class="profile-affiliation">Center for Artificial Intelligence Technology Application （人工智能基础技术应用研究中心）<br>CICO Research Global Co., Ltd. （浙江省交通集团技术研究总院有限责任公司）</p>
    <p>I joined CICO Research Global Co., Ltd. on December 9, 2026. It is the central research institute of Zhejiang Communications Investment Group (CICO), a <a href="https://fortune.com/company/zhejiang-communications-investment-group/">Fortune Global 500</a> enterprise.</p>
    <p>Previously, I held postdoctoral positions at Korea Advanced Institute of Science and Technology and University of Alberta, where I earned my Ph.D. I hold a master’s from Harbin Institute of Technology and a bachelor’s from Southeast University.</p>
    <div class="profile-links" aria-label="Academic links">
      <a href="https://scholar.google.com/citations?user=mFMgvMEAAAAJ&amp;hl=en">Google Scholar</a>
      <a href="https://orcid.org/0000-0001-6220-8323">ORCID</a>
      <a href="https://www.linkedin.com/in/fan-wu-lucky/">LinkedIn</a>
      <a href="{{ '/cv/' | relative_url }}">CV</a>
      <a href="mailto:wufan@cncico.com">Email</a>
    </div>
  </div>
</section>

<section id="research" class="home-section" aria-labelledby="research-title">
  <div class="section-heading"><h2 id="research-title">Research Interests</h2></div>
  <ul class="research-topics">
    <li>Autonomous Driving</li>
    <li>AI for Transportation</li>
    <li>Intelligent Transportation System</li>
  </ul>
  <p>I develop AI methods for autonomous driving and traffic management, with a focus on how vehicles and roadside infrastructure can work together in mixed traffic. An intersection captures the challenge: when only some vehicles share their trajectories, how can we tell where queues are forming, time signals for people waiting to cross, and guide automated vehicles safely through the intersection?</p>
  <p>My work connects these questions through traffic state estimation from sparse trajectory data, signal optimization that accounts for pedestrians, and reinforcement learning for automated vehicle control. Across these areas, I am particularly interested in how knowledge of traffic flow and vehicle dynamics can help AI systems make reliable decisions in unfamiliar traffic conditions. I now aim to advance safe, robust, and trustworthy AI-driven decision-making in real-world transportation systems.</p>
</section>

<section id="news" class="home-section" aria-labelledby="news-title">
  <div class="section-heading"><h2 id="news-title">Recent News</h2></div>
  <ul class="news-list">
    {% for item in site.data.news limit:5 %}
    <li><time datetime="{{ item.date }}">{% if item.date_label %}{{ item.date_label | escape }}{% else %}{{ item.date | date: '%b %Y' }}{% endif %}</time><div>{{ item.text | escape }}{% if item.url %} <a href="{{ item.url | escape }}">{{ item.link_text | default: 'Read more' | escape }}</a>{% endif %}</div></li>
    {% endfor %}
  </ul>
  <details class="older-news">
    <summary>Earlier news</summary>
    <ul class="news-list">
      {% for item in site.data.news offset:5 %}
      <li><time datetime="{{ item.date }}">{% if item.date_label %}{{ item.date_label | escape }}{% else %}{{ item.date | date: '%b %Y' }}{% endif %}</time><div>{{ item.text | escape }}{% if item.url %} <a href="{{ item.url | escape }}">{{ item.link_text | default: 'Read more' | escape }}</a>{% endif %}</div></li>
      {% endfor %}
    </ul>
    <a class="archive-link" href="{{ '/2020-11-08/archived-news.html' | relative_url }}">News archive</a>
  </details>
</section>

<section id="publications" class="home-section" aria-labelledby="publications-title">
  <div class="section-heading">
    <h2 id="publications-title">Selected Publications</h2>
    <a href="https://scholar.google.com/citations?user=mFMgvMEAAAAJ&amp;hl=en">Full list on Google Scholar</a>
  </div>
  {% assign featured_count = 5 %}
  <ol class="publication-list publication-highlights">
    {% for paper in site.data.publications limit:featured_count %}
    {% include publication.html paper=paper %}
    {% endfor %}
  </ol>
  {% if site.data.publications.size > featured_count %}
  <details class="more-publications">
    <summary>More selected publications ({{ site.data.publications.size | minus: featured_count }})</summary>
    <ol class="publication-list" start="{{ featured_count | plus: 1 }}">
      {% for paper in site.data.publications offset:featured_count %}
      {% include publication.html paper=paper %}
      {% endfor %}
    </ol>
  </details>
  {% endif %}
</section>

<section id="contact" class="home-section contact-section" aria-labelledby="contact-title">
  <div>
    <h2 id="contact-title">Get in touch</h2>
    <p>For research inquiries and collaboration, please get in touch by email.</p>
    <a class="contact-email" href="mailto:wufan@cncico.com">wufan@cncico.com</a>
  </div>
  <div class="contact-profiles">
    <p class="small-heading">Elsewhere</p>
    <a href="https://github.com/Lucky-Fan">GitHub</a>
    <a href="https://openreview.net/profile?id=%7EFan_Wu47">OpenReview</a>
    <a href="https://www.researchgate.net/profile/Fan_Wu33">ResearchGate</a>
  </div>
</section>
