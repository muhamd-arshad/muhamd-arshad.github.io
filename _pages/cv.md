---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
description: 'Curriculum vitae of Dr. Muhammad Arshad: education, postdoctoral appointments, teaching, supervision, publications, talks and posters.'
redirect_from:
  - /resume
---

{% include base_path %}

**Dr. Muhammad Arshad, M.Sc., Ph.D.** — Postdoctoral Fellow, Biotechnology  
Institute of Biology, Faculty IV (Natural Sciences and Technology), [University of Siegen](https://www.uni-siegen.de/)  
Artur-Woll-Haus, Room AE-B-001, Am Eichenhang 50, 57076 Siegen, Germany · [muhammad.arshad@uni-siegen.de](mailto:muhammad.arshad@uni-siegen.de)

## Professional Profile

A dedicated cardiovascular researcher focused on uncovering novel molecular and cellular pathways and identifying innovative therapeutic targets to develop advanced treatments for vascular diseases. Deeply committed to education, leading essential modules for biomedical students at the University of Siegen, with the aim of empowering the next generation of biomedical professionals with the knowledge and skills to make a significant impact in the field.

## Education

**Doctor of Human Biology (Dr. biol. hom.)** · March 2003 – March 2006  
Institute of Physiology, [Justus-Liebig University Giessen](https://www.uni-giessen.de/), Germany
* Thesis: *Transient hypoxia induces proliferation and sprouting via p38 MAPK alpha in endothelial cells*
* Grade: *summa cum laude* (with highest honours)

**Master of Science (M.Sc.) in Zoology** · May 1999 – May 2001  
[University of the Punjab](https://pu.edu.pk/), Lahore, Pakistan — First class

**Bachelor of Science (B.Sc.) in Botany and Zoology** · May 1997 – May 1999  
[Islamia University of Bahawalpur](https://www.iub.edu.pk/), Pakistan — First class

## Scientific Appointments

**Postdoctoral Fellow** · September 2021 – present  
Institute of Biology, Biotechnology, [University of Siegen](https://www.uni-siegen.de/), Germany

**Postdoctoral Fellow** · March 2019 – April 2020  
Department of Vascular and Endovascular Surgery, University Hospital Heidelberg, Germany

**Postdoctoral Fellow** · December 2015 – August 2017  
Department of Physiological Chemistry, University Hospital Essen, Germany

**Postdoctoral Fellow** · October 2012 – December 2014  
Department of Cardiology and Angiology, University Hospital Münster, Germany

**Postdoctoral Fellow** · August 2009 – August 2011  
Department of Cardiology and Angiology, University Hospital Giessen and Marburg, Germany

**Postdoctoral Fellow** · June 2008 – August 2009  
Institute of Physiology, [Justus-Liebig University Giessen](https://www.uni-giessen.de/), Germany

## Teaching

* **University of Siegen** (since 2021) — Biomedical technology courses at bachelor's and master's level: *Current Topics in Biomedical Technologies I* (seminars), *Application of Biomedical Technologies I and II* (practicals), *Molecular Biology and Biochemistry of Diseases I* (lectures and practicals).
* **University Hospital Essen** (2015 – 2017) — Biochemistry (seminars).
* **Justus-Liebig University Giessen**, Faculty of Medicine (2008 – 2009) — Human Physiology (practical courses).

Full course list: [Teaching](/teaching/).

## Research Supervision

* **1 master's thesis** (University of Siegen, 2025) — *Role of PDK-1 and von Willebrand Factor in Angiogenesis*
* **13 bachelor's theses** (University of Siegen, 2022 – 2025) — on von Willebrand factor in angiogenesis and endothelial permeability
* **Doctoral research guidance** (University of Giessen, 2007 – 2012) — *Activation of AMP-activated kinase at reperfusion protects the endothelial barrier against reperfusion-induced failure*

All thesis titles: [Teaching → Thesis Supervision](/teaching/#thesis-supervision).

## Publications

Full list with details: [Publications](/publications/).

{% assign pubs = site.publications | sort: "date" | reverse %}
<ol>{% for post in pubs %}
  <li>{{ post.cite }}{% if post.doi != "" %} <a href="{{ post.doi }}">Access paper here</a>{% endif %}</li>
{% endfor %}</ol>

## Talks

{% assign talks = site.talks | sort: "date" | reverse %}
<ol>{% for post in talks %}{% if post.category == "talk" %}
  <li>{{ post.authors_str }} ({{ post.dates | slice: -4, 4 }}). <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>. <i>{{ post.venue }}</i>, {{ post.location }}.</li>
{% endif %}{% endfor %}</ol>

## Posters

<ol>{% for post in talks %}{% if post.category == "poster" %}
  <li>{{ post.authors_str }} ({{ post.dates | slice: -4, 4 }}). <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>. <i>{{ post.venue }}</i>, {{ post.location }}.</li>
{% endif %}{% endfor %}</ol>

## Training

* Laboratory animal science course (FELASA B; functions A1, A2, D1 and D2) for the licence to work with research animals — University of Heidelberg (2019)
* siRNA transfection of primary human umbilical vein endothelial cells, human aortic smooth muscle cells and human aortic endothelial cells
* Workshop on FACS analysis — Graduate School GK534 "Biological Basis of Vascular Medicine", Institute of Physiology, Justus-Liebig University Giessen

## Lab Skills

**Cellular and molecular biochemistry**
* Isolation and cultivation of primary endothelial cells (human umbilical vein and porcine aortic endothelial cells); human platelet isolation
* Cell cycle analysis; proliferation and apoptosis assays (BrdU incorporation, Annexin-PI staining); ATP measurement; ROS production (Amplex Red H₂O₂ detection)
* Chemotaxis and migration assays; 2D/3D angiogenesis assays on Matrigel and spheroid sprouting; endothelial cell-permeability assays
* Gel electrophoresis, immunoprecipitation, immunocytochemistry, FACS analysis, laser-scanning confocal microscopy
* siRNA transfection, RNA extraction, cDNA synthesis, RT-qPCR, DNA and RNA quantification

**Instrumentation**
* Bio-Rad imaging system, Western blotting, ELISA microplate reader, NanoDrop, DeNovix CellDrop, light and immunofluorescence microscopy, LTA aggregometry, FACS

**Software**
* ImageJ, GraphPad Prism, Quantity One (Bio-Rad), EndNote, Adobe Photoshop and Illustrator, Microsoft Office — used in more than 26 institutional, national and international presentations
