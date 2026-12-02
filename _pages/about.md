---
layout: about
title: about
permalink: /
subtitle: M.S.E. student, Applied Mathematics and Statistics, Johns Hopkins University

profile:
  align: right
  image: Leo_headshot.jpg
  image_circular: false # crops the image to make it circular

selected_papers: false # the manuscript is rendered inline below, in the Publications & Presentations section
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I'm an M.S.E. student in Applied Mathematics and Statistics at Johns Hopkins University, where I also completed a B.S. in Applied Mathematics and Statistics and Computer Science. I work with Prof. Tamás Budavári and Prof. Alex Szalay on the AstroPath project, developing methods to separate overlapping fluorescence signals in whole-slide multiplex immunofluorescence images. My current work treats spectral unmixing as a noise-aware, nonnegative inverse problem and solves it at whole-slide scale on multiple GPUs.

I'm broadly interested in inverse problems in imaging, where the goal is to recover what actually produced an observation. Working with real tissue data has taught me that the hard part often comes after the model is written down, such as estimating noise and checking results when there is no ground truth, or tracing the small artifacts that make an estimate unreliable. I hope to bring these questions to imaging problems well beyond microscopy.

I was born and raised in Korea and came to the United States for high school. Outside of research, I play golf, tennis, and guitar.

<a href="{{ '/assets/pdf/Taehoon_Han_CV_Public.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Download CV</a>

## Education

**Johns Hopkins University**, Baltimore, MD

- M.S.E. in Applied Mathematics and Statistics, expected May 2027
- B.S. in Applied Mathematics and Statistics & Computer Science, May 2026
- Honors: General Honors; Departmental Honors in Applied Mathematics and Statistics and in Computer Science
- Thesis: Constrained spectral unmixing for multiplex immunofluorescence (Advisor: Prof. Tamás Budavári)

## Research

**Research Assistant, AstroPath Project, Johns Hopkins University**, Feb 2025 – Present<br>
Advisors: Prof. Tamás Budavári & Prof. Alex Szalay

- Developed UnmixingMM, a noise-aware, nonnegativity-constrained spectral unmixing method for whole-slide multiplex immunofluorescence, adapting the majorization–minimization scheme of ImageMM from astronomical imaging.
- Reduced the variance of abundance estimation errors by factors of 2 to 4 for fluorophores with strongly overlapping spectra, compared with the field-standard unconstrained least squares.
- Built a multi-GPU PyTorch solver that enables whole-slide processing in approximately 30 minutes.

## Publications & Presentations

**Manuscripts in preparation**

<div class="publications">
{% bibliography --group_by none --query @*[selected=true]* %}
</div>

**Presentations**

- **T. Han**. "Constrained Spectral Unmixing for AstroPath: Progress and Future Directions." Talk, _The Mark Foundation for Cancer Research Site Visit_, Johns Hopkins University, Baltimore, MD, December 2026 (scheduled).
- **T. Han**, T. Budavári, and A. S. Szalay. "UnmixingMM: Unmixing in Whole-Slide Multiplex Immunofluorescence with Majorization–Minimization." Poster, _Data Science and AI Institute (DSAI) Fall Symposium_, Johns Hopkins University, Baltimore, MD, October 2026.
- **T. Han**, T. Budavári, and A. S. Szalay. "UnmixingMM: Unmixing in Whole-Slide Multiplex Immunofluorescence with Majorization–Minimization." Poster, _Institute for Data Intensive Engineering and Science (IDIES) Annual Symposium_, Johns Hopkins University, Baltimore, MD, October 2026.

## Teaching

**Course Assistant, User Interfaces and Mobile Applications (EN.601.290)**, Johns Hopkins University, Spring 2025 & Spring 2026<br>
Mentored 20+ students across five teams building Android applications; delivered lectures on Figma, Android Studio, and Firebase.

## Experience

- **Kakao Mobility Co., Ltd.**, Intern, Investment Strategy Team, Seongnam, South Korea, Jul 2024 – Aug 2024
- **Republic of Korea Army, KATUSA**, Sergeant, Senior KATUSA, Military Intelligence Company, 2nd Infantry Division, Camp Hovey, South Korea, Oct 2021 – Apr 2023
- **Timefolio Asset Management**, Intern, Alternative Investment Department, Seoul, South Korea, Jun 2021 – Sep 2021
