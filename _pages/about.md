---
permalink: /
title: "Hongyi Jing's Personal Website"
excerpt: "Last Updated on Oct. 30th"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
{% include base_path %}
<h2 id="about">About</h2>

I am a first-year CS PhD student at [University of Southern California](https://www.cs.usc.edu/), working with [Prof. Yue Wang](https://yuewang.xyz/) at [Physical Superintelligence(PSI) Lab](https://psi-lab.ai/). My research mainly focuses on Robotics, particularly **humanoid foundation models** and **whole-body loco-manipulation**. I aim to develop intelligent systems that enable humanoid robots to perform coordinated, dynamic, and physically interactive tasks in the real world.

Before this, I received my Master's degree in Computer Science at [University of Southern California](https://www.cs.usc.edu/) and my Bachelor's degree at [Huazhong University of Science and Technology](https://english.hust.edu.cn/).

I am open to research collaborations and industry internships. Please contact me if you're interested!


<hr />

<h2 id="talks">Invited Talks</h2>

<ul style="margin:0.75rem 0 1rem 0;">
  <li><strong>RoboPapers</strong> &middot; <a href="https://www.youtube.com/watch?v=lYWxqcdHN9M" target="_blank" rel="noopener">Humanoid Everyday</a> &middot; Dec 2025</li>
</ul>

<hr />

<h2 id="publications">Publications <span class="pub-note" style="font-size:0.66em;font-weight:400;color:var(--global-text-color-light);">(* denotes equal contribution · † denotes corresponding author(s))</span></h2>

<!-- New style rendering if publication categories are defined -->
{% for post in site.publications reversed %}
  {% include archive-single-publication.html %}
{% endfor %}

<hr />

<h2 id="service">Service</h2>

<ul style="margin:0.75rem 0 1rem 0;">
  <li><strong>Conference Reviewer:</strong> International Conference on Learning Representations (ICLR), Conference on Robot Learning (CoRL), IEEE International Conference on Robotics and Automation (ICRA)</li>
</ul>

<hr />

{% comment %}
Talks, Teaching, Portfolio, and Blog sections temporarily disabled.
{% endcomment %}

<h2 id="cv">CV</h2>
<div class="cv-button-group" style="display: flex; gap: 1rem; flex-wrap: wrap; margin: 1.5rem 0;">
  <a class="btn btn--primary btn--large" href="{{ '/CV/CV_HongyiJing.pdf' | relative_url }}" target="_blank" rel="noopener">CV</a>
</div>
  
