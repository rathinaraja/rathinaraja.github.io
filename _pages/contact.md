---
layout: page
permalink: /contact/
title: Contact
nav: true
nav_order: 6
toc: false
---

{% assign resume = site.data.cv.cv %}

<style>
/* Scoped CV design: compact profiles, stronger hierarchy, and responsive cards. */
.cv-profile{max-width:1120px;margin:0 auto;line-height:1.7;--cv-accent:var(--global-theme-color,#2563eb);}
.cv-actions{display:flex;flex-wrap:wrap;gap:.7rem;margin:.8rem 0 1.65rem;justify-content:flex-end;}
.cv-action{display:inline-flex;align-items:center;gap:.6rem;padding:.68rem 1.15rem;border:1px solid var(--cv-accent);border-radius:11px;text-decoration:none!important;font-weight:700;transition:background .2s,transform .2s,box-shadow .2s;}
.cv-action:hover,.cv-action:focus-visible{background:var(--cv-accent);color:white!important;transform:translateY(-2px);box-shadow:0 5px 16px rgba(0,0,0,.13);}
.cv-profile-links{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:.35rem;margin:.75rem 0 1.6rem;}
.cv-profile-links a{display:flex;align-items:center;justify-content:flex-start;gap:.42rem;min-width:0;white-space:nowrap;text-decoration:none!important;font-size:.76rem;font-weight:600;line-height:1.25;padding:.37rem .44rem;border:1px solid var(--global-divider-color,#ddd);border-radius:9px;background:var(--global-card-bg-color,transparent);transition:border-color .18s,background .18s,transform .18s,box-shadow .18s;}
.cv-profile-links a i{color:var(--cv-accent);font-size:.9rem;flex:0 0 1rem;text-align:center;}
.cv-profile-links .cv-profile-logo{width:1rem;height:1rem;object-fit:contain;flex:0 0 1rem;vertical-align:middle;}
.cv-profile-links a span{overflow:hidden;text-overflow:ellipsis;}
.cv-profile-links a:hover,.cv-profile-links a:focus-visible{border-color:var(--cv-accent);background:rgba(100,120,180,.07);transform:translateY(-2px);box-shadow:0 3px 10px rgba(0,0,0,.07);}
.cv-profile h2{margin:2.2rem 0 1rem;padding:0 0 .65rem;border-bottom:2px solid var(--global-divider-color,#ddd);font-size:1.5rem;font-weight:750;letter-spacing:-.02em;}
.cv-profile h2::before{content:"";display:inline-block;width:5px;height:1.05em;vertical-align:-.14em;background:var(--cv-accent);border-radius:5px;margin-right:.62rem;}
.cv-profile h3{display:flex;align-items:center;gap:.45rem;font-size:1.12rem;line-height:1.45;font-weight:750;color:var(--cv-accent);margin:1.35rem 0 .5rem;padding:.48rem .75rem;border-left:3px solid var(--cv-accent);background:rgba(100,120,180,.07);border-radius:0 8px 8px 0;}
.cv-profile h3 i{font-size:1rem;}
.cv-entry{margin:.6rem 0;padding:.85rem 1rem;border:1px solid var(--global-divider-color,#ddd);border-radius:10px;background:var(--global-card-bg-color,transparent);}
.cv-entry-head{display:flex;justify-content:space-between;align-items:baseline;gap:.6rem 1rem;flex-wrap:wrap;}
.cv-date{color:var(--global-text-color-light);font-size:.88em;white-space:nowrap;font-weight:600;}
.cv-subtle{color:var(--global-text-color-light);}
.cv-profile ul,.cv-profile ol{padding-left:1.5rem;}
.cv-profile li{padding:.13rem 0;}
@media(max-width:1000px){.cv-profile-links{grid-template-columns:repeat(4,minmax(0,1fr));}}
@media(max-width:720px){.cv-profile-links{grid-template-columns:repeat(3,minmax(0,1fr));}.cv-profile h2{font-size:1.33rem;}}
@media(max-width:490px){.cv-profile-links{grid-template-columns:repeat(2,minmax(0,1fr));}.cv-profile-links a{font-size:.78rem;padding:.43rem .5rem;}.cv-entry{padding:.75rem;}}
@media(prefers-reduced-motion:reduce){.cv-action,.cv-profile-links a{transition:none;}.cv-action:hover,.cv-profile-links a:hover{transform:none;}}
/* Keep page titles in navigation, not repeated above the content. */
.post-header .post-title,.post-header h1,.page-header .page-title{display:none!important}

/* Hide only the automatic duplicate page heading, preserving all content headings. */
.post-header,.page-header{display:none!important}
</style>

<div class="cv-profile">
  <h2>Contact Information</h2>
  <p><strong>{{ resume.name }}</strong><br>AI/ML Researcher<br>{{ resume.location }}<br>
  {% for email in resume.emails %}<a href="mailto:{{ email }}">{{ email }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>

  <div class="cv-profile-links" aria-label="Professional profiles">
    {% for profile in resume.profile_links %}
      {% unless profile.name == "Official" %}
      <a href="{{ profile.url }}" target="_blank" rel="noopener noreferrer" aria-label="{{ profile.name }}">
        {% case profile.name %}
        {% when 'Official' %}<i class="fa-solid fa-building-columns" aria-hidden="true"></i>
        {% when 'LinkedIn' %}<i class="fa-brands fa-linkedin" aria-hidden="true"></i>
        {% when 'GitHub' %}<i class="fa-brands fa-github" aria-hidden="true"></i>
        {% when 'alphaXiv' %}<img class="cv-profile-logo" src="https://www.alphaxiv.org/favicon.ico" alt="" aria-hidden="true" loading="lazy">
        {% when 'Google Scholar' %}<i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>
        {% when 'ResearchGate' %}<i class="fa-brands fa-researchgate" aria-hidden="true"></i>
        {% when 'OpenReview' %}<i class="fa-solid fa-file-pen" aria-hidden="true"></i>
        {% when 'Web of Science' %}<i class="fa-solid fa-book-open" aria-hidden="true"></i>
        {% when 'ORCID' %}<i class="fa-brands fa-orcid" aria-hidden="true"></i>
        {% when 'Scopus' %}<i class="fa-solid fa-book" aria-hidden="true"></i>
        {% when 'DBLP' %}<i class="fa-solid fa-database" aria-hidden="true"></i>
        {% when 'Semantic Scholar' %}<i class="fa-solid fa-brain" aria-hidden="true"></i>
        {% when 'SciProfiles' %}<i class="fa-solid fa-user-graduate" aria-hidden="true"></i>
        {% endcase %} <span>{{ profile.name }}</span></a>
    {% endunless %}
    {% endfor %}
  </div>

</div>
