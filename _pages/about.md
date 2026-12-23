---
layout: about
title: about
permalink: /
subtitle: Ph.D. Candidate in Computer Engineering at <a href='https://www.northeastern.edu/'>Northeastern University</a> · Deep Learning · Sequence Modeling · Computer Vision

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>GenomeTechLab</p>
    <p>Northeastern University</p>
    <p>Boston, MA</p>

selected_papers: false # the full publication list is rendered in the page body below
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news is rendered in the page body below, right after the bio
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<link rel="stylesheet" href="{{ '/assets/css/al-folio-cv.css' | relative_url | bust_file_cache }}">

Computer Engineering Ph.D. candidate specializing in deep learning, transformer-based sequence modeling, and computer vision. Builds multitask models for classifying and segmenting large-scale, noisy time-series signals, with first-author publications in bioinformatics and computer vision. Experienced in PyTorch, end-to-end model development, and multi-GPU training, with prior industry experience in data science and software engineering. Seeking Machine Learning Engineering and Applied Research internships.

<h2 class="section-heading"><a href="{{ '/news/' | relative_url }}" style="color: inherit">news</a></h2>
{% include news.liquid limit=true %}

<h2 id="experiences" class="section-heading">experiences</h2>
{% assign entries = site.data.cv.cv.sections.Experience | al_cv_sort_by_date %}
{% include cv/experience.liquid %}

<h2 id="education" class="section-heading">education</h2>
{% assign entries = site.data.cv.cv.sections.Education | al_cv_sort_by_date %}
{% include cv/education.liquid %}

<h2 id="publications" class="section-heading">publications</h2>
<p class="section-note">† denotes equal contribution. See also my <a href="https://scholar.google.com/citations?user=w0AgmS8AAAAJ">Google Scholar profile</a>.</p>
<div class="publications">
{% bibliography %}
</div>
