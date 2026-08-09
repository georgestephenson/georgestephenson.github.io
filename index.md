---
layout: default
# No title here so jekyll-seo-tag uses "George Stephenson | Tech Lead"
# (site title + tagline) for the landing page.
description: George Stephenson - Tech Lead in London. I build enterprise systems and grow the teams behind them.
# Explicit page-level image so jekyll-seo-tag emits og:image / twitter:image reliably.
image: /img/george.webp
---

<section class="hero">
  <img class="hero-portrait" width="300" height="300" fetchpriority="high" decoding="async" src="{{ '/img/george.webp' | relative_url }}" alt="George Stephenson">
  <div class="hero-body">
    <p class="hero-eyebrow">
      <span class="eyebrow-item">
        <svg class="eyebrow-icon" viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="7" width="20" height="14" rx="2"></rect><path d="M8 7V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>Tech Lead</span>
      <span class="eyebrow-item">
        <svg class="eyebrow-icon" viewBox="0 0 24 24" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 10c0 6-9 12-9 12s-9-6-9-12a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>London, UK</span>
    </p>
    <h1 class="hero-title">I build enterprise systems - and grow the teams behind them.</h1>
    <p class="hero-lede">
      9 years delivering mission-critical software for Fortune&nbsp;500 clients and
      global companies. I lead architecture, modernise legacy codebases, and ship
      complex integrations - while mentoring the developers who
      keep them running.
    </p>
    <p class="hero-actions">
      <a class="btn btn-primary" href="{{ '/blog/' | relative_url }}">Read the blog</a>
      <a class="btn" href="mailto:george@geosona.com">Get in touch</a>
    </p>
  </div>
</section>

{% comment %} The current role is always shown; the rest of the timeline and the
certifications live in the collapsible region below, revealed by the button.
Everything renders expanded without JS - the toggle script collapses it on load. {% endcomment %}
<ol class="timeline timeline-lead">
  <li>
    <span class="timeline-when">2026 –</span>
    <span class="timeline-node" aria-hidden="true"></span>
    <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/engage.webp' | relative_url }}" alt="Engage Partners UK logo">
    <div class="timeline-main">
      <span class="timeline-role">Lead Software Developer</span>
      <span class="timeline-org">Engage Education · London</span>
      <p>Building an onshore development team from scratch and leading the re-platforming
      of an enterprise .NET Framework solution to .NET&nbsp;10 on Azure with microservices
      and message-driven architecture. Established automated testing (XUnit, Vitest,
      Playwright) and Azure DevOps CI/CD, and pioneered spec-driven AI development
      workflows with Claude Code.</p>
    </div>
  </li>
</ol>

<div class="collapsible" id="more-experience">
  <div class="collapsible-inner">
    <ol class="timeline">
      <li>
        <span class="timeline-when">2022 – 2026</span>
        <span class="timeline-node" aria-hidden="true"></span>
        <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/pdms.webp' | relative_url }}" alt="PDMS logo">
        <div class="timeline-main">
          <span class="timeline-role">Lead Software Developer &amp; Team Lead</span>
          <span class="timeline-org">PDMS · Isle of Man</span>
          <p>Lead engineer for GSIS - a global BOM system handling 100,000+ product revisions
          and 500,000+ parts across 30+ brands - and for major enhancements to BORIS, a
          vessel and crew management system for one of the world's largest ship registries.
          Managed a hybrid team of 6 while staying hands-on, refactored a legacy ASP.NET
          codebase (DI with Autofac, XUnit) for measurable gains in code health and delivery
          speed, delivered 10+ SAP ERP interfaces, and ran Power BI consultancy workshops.</p>
        </div>
      </li>
      <li>
        <span class="timeline-when">2020 – 2022</span>
        <span class="timeline-node" aria-hidden="true"></span>
        <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/pdms.webp' | relative_url }}" alt="PDMS logo">
        <div class="timeline-main">
          <span class="timeline-role">Software Developer</span>
          <span class="timeline-org">PDMS · Isle of Man</span>
          <p>Built scalable C# .NET Core applications (SQL Server, Angular) for clients
          including Stanley Black &amp; Decker and the Bahamas Maritime Authority. Led the
          BORIS back-office system and Angular public portal for a registry with 50M+ gross
          tonnage, and spearheaded REST/SAP ERP integration through clean abstraction layers.</p>
        </div>
      </li>
      <li>
        <span class="timeline-when">2019</span>
        <span class="timeline-node" aria-hidden="true"></span>
        <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/abacus.webp' | relative_url }}" alt="Abacus logo">
        <div class="timeline-main">
          <span class="timeline-role">Software Developer</span>
          <span class="timeline-org">Abacus · Isle of Man</span>
          <p>Developed and maintained a bespoke C# .NET and SQL Server financial client
          administration system, building web services to integrate third-party systems and
          supporting roll-outs to three newly acquired international offices under tight deadlines.</p>
        </div>
      </li>
      <li>
        <span class="timeline-when">2016 – 2019</span>
        <span class="timeline-node" aria-hidden="true"></span>
        <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/capula.webp' | relative_url }}" alt="Capula logo">
        <div class="timeline-main">
          <span class="timeline-role">Graduate Software Engineer</span>
          <span class="timeline-org">Capula · Cumbria</span>
          <p>Engineered ASP.NET applications for the nuclear industry (C# .NET, VB.NET, T-SQL,
          Oracle PL/SQL) under strict security and regulatory standards. Delivered a SCADA
          reporting solution end to end, and automated IT operations with PowerShell.</p>
        </div>
      </li>
      <li>
        <span class="timeline-when">2016 – 2017</span>
        <span class="timeline-node" aria-hidden="true"></span>
        <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/cumbria.png' | relative_url }}" alt="University of Cumbria logo">
        <div class="timeline-main">
          <span class="timeline-role">BSc (Hons) Computing and IT</span>
          <span class="timeline-org">University of Cumbria</span>
        </div>
      </li>
      <li>
        <span class="timeline-when">2011 – 2013</span>
        <span class="timeline-node" aria-hidden="true"></span>
        <img class="timeline-logo" width="52" height="52" loading="lazy" decoding="async" src="{{ '/img/york.png' | relative_url }}" alt="University of York logo">
        <div class="timeline-main">
          <span class="timeline-role">DipHE Computer Science</span>
          <span class="timeline-org">University of York</span>
        </div>
      </li>
    </ol>

    <ul class="certs" aria-label="Certifications">
      <li>
        <a href="https://aws.amazon.com/certification/certified-solutions-architect-associate/" target="_blank" rel="noopener" title="AWS Certified Solutions Architect – Associate">
          <img loading="lazy" decoding="async" width="208" height="208" src="{{ '/img/solutions-architect-associate.webp' | relative_url }}" alt="AWS Certified Solutions Architect – Associate">
        </a>
      </li>
      <li>
        <a href="https://learn.microsoft.com/en-us/credentials/certifications/azure-developer/" target="_blank" rel="noopener" title="Microsoft Certified: Azure Developer Associate">
          <img loading="lazy" decoding="async" width="208" height="208" src="{{ '/img/azure-developer-associate.webp' | relative_url }}" alt="Microsoft Certified: Azure Developer Associate">
        </a>
      </li>
      <li>
        <a href="https://learn.microsoft.com/en-us/credentials/certifications/power-bi-data-analyst-associate/" target="_blank" rel="noopener" title="Microsoft Certified: Power BI Data Analyst Associate">
          <img loading="lazy" decoding="async" width="208" height="208" src="{{ '/img/power-bi-data-analyst.webp' | relative_url }}" alt="Microsoft Certified: Power BI Data Analyst Associate">
        </a>
      </li>
      <li>
        <a href="https://www.hashicorp.com/certification/terraform-associate" target="_blank" rel="noopener" title="HashiCorp Certified: Terraform Associate (004)">
          <img loading="lazy" decoding="async" width="208" height="208" src="{{ '/img/terraform-associate.webp' | relative_url }}" alt="HashiCorp Certified: Terraform Associate (004)">
        </a>
      </li>
    </ul>
  </div>
</div>

<div class="expand-toggle-wrap" hidden>
  <span class="expand-toggle-when" aria-hidden="true">Previous</span>
  <span class="expand-toggle-node" aria-hidden="true"></span>
  <button type="button" class="expand-toggle" aria-expanded="false" aria-controls="more-experience">
    <span class="expand-toggle-text">Show full experience</span>
    <svg class="expand-toggle-icon" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 9l6 6 6-6"></path></svg>
  </button>
</div>

## Projects

<ul class="post-list">
  {% for project in site.data.projects limit:3 %}
    <li>
      <a href="{{ project.url }}" target="_blank" rel="noopener">{{ project.name }}</a>
      <span class="post-list-date">{{ project.tagline }}</span>
      <p class="post-list-excerpt">{{ project.summary }}</p>
    </li>
  {% endfor %}
</ul>

<p><a href="{{ '/projects/' | relative_url }}">See all projects →</a></p>

## Writing

<ul class="post-list">
  {% for post in site.posts limit:2 %}
    <li>
      <span class="post-list-date">{{ post.date | date: "%b %-d, %Y" }}</span>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% if post.excerpt %}<p class="post-list-excerpt">{{ post.excerpt | strip_html | truncatewords: 25 }}</p>{% endif %}
    </li>
  {% endfor %}
</ul>

<p><a href="{{ '/blog/' | relative_url }}">Read the blog →</a></p>

<script>
  (function () {
    var toggle = document.querySelector('.expand-toggle');
    var region = document.getElementById('more-experience');
    if (!toggle || !region) return;
    var wrap = toggle.closest('.expand-toggle-wrap');

    // Progressive enhancement: the section renders expanded for no-JS visitors.
    // Now that JS can reveal it on demand, collapse it and show the toggle.
    // Collapse before the transition class is added so the first paint doesn't animate.
    region.classList.add('collapsed');
    region.setAttribute('inert', '');
    region.setAttribute('tabindex', '-1');
    if (wrap) wrap.hidden = false;
    requestAnimationFrame(function () { region.classList.add('animate'); });

    // Expanding is one-way: reveal the section and remove the toggle entirely.
    toggle.addEventListener('click', function () {
      toggle.setAttribute('aria-expanded', 'true');
      region.classList.remove('collapsed');
      region.removeAttribute('inert');
      if (wrap) wrap.hidden = true;
      region.focus({ preventScroll: true });
    });
  })();
</script>
