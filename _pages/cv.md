---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p style="margin-bottom: 1.75em;">
  <a href="{{ base_path }}/files/cv.pdf" class="btn btn--primary" download>
    <i class="fas fa-file-pdf" aria-hidden="true"></i>&nbsp; Download CV (PDF)
  </a>
</p>

## Education
* **Ph.D. Candidate** in *[Field / Department]*, *[University]*, *YYYY – Present (expected YYYY)*
  * Thesis: *[Working Dissertation Title]*
  * Advisor: *[Advisor Name]*
* **M.D. / Medical Degree** *(or M.Sc.)*, *[Medical School / University]*, *YYYY – YYYY*

## Clinical Training & Medical Experience
* **YYYY – YYYY:** *[Clinical Role / Residency / Clerkship / Rotation]*
  * *[Hospital / Medical Center, Department]*
  * Key responsibilities: *[Patient care, diagnostics, clinical procedures, or multidisciplinary rounds]*
* **YYYY – YYYY:** *[Clinical Rotation / Externship]*
  * *[Hospital / Institution]*

## Research Experience
* **YYYY – Present:** Graduate Research Assistant / Ph.D. Researcher
  * *[Lab / Research Unit, University]*
  * Focus: *[Translational / clinical / biomedical research focus]*
  * Supervisor: *[PI Name]*
* **YYYY – YYYY:** Research Intern / Assistant
  * *[Institution]*
  * Focus: *[Study design, data analysis, or wet-lab / computational methods]*

## Publications
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

## Presentations & Talks
<ul>{% for post in site.talks reversed %}
  {% include archive-single-talk-cv.html %}
{% endfor %}</ul>

## Teaching & Mentorship
<ul>{% for post in site.teaching reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

## Honors, Grants & Fellowships
* **YYYY:** *[Fellowship / Scholarship / Travel Award]*, *[Granting Organization]*
* **YYYY:** *[Academic / Clinical Distinction]*, *[Institution]*

## Skills, Certifications & Languages
* **Clinical & Medical:** *[Certifications, clinical skills, or licensure]*
* **Research & Analysis:** *[Biostatistics, R, Python, systematic reviews, clinical trial methodology]*
* **Languages:** *[e.g., Arabic, French, English]*
