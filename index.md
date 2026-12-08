---
layout: default
title: About
hero: true
---

## The Yeshiva

Yeshivat HaHakshava is a network of learners interested in listening to texts, not in imposing meaning on them, nor in using them as tools to advance a pre-set agenda. Some of us are clustered in locations such as Jerusalem, California, and New York, and others of us are more remote. That means our programming is both in-person and online. Some students concurrently study at dati leumi, modern orthodox or halakhic egalitarian institutions; others are in the working world.

## What Sets Us Apart

<div class="highlights">
  <div class="highlight">
    <h3>Our derekh limud</h3>
    <p>Hakshava: a careful method for hearing what the author of a text is actually saying, described below.</p>
  </div>
  <div class="highlight">
    <h3>Hoshen Mishpat</h3>
    <p>We teach selected areas of Hoshen Mishpat, a field rarely offered by other programs in our world.</p>
  </div>
  <div class="highlight">
    <h3>Nistar</h3>
    <p>We give shiurim in Nistar, which is likewise hard to find elsewhere.</p>
  </div>
</div>

## Hakshava

There is a method to reading a source's words in a manner that allows one to listen accurately to what its author is saying about navigating life. It is something that we all develop intuitively in childhood to understand ordinary conversations – so in a way, you already know it. But although this same method was used for Torah study for most of Jewish history, it can be hard to apply to texts. That is because in texts, all we have are the author's words, without the further real-life cues we would have gotten from facial expression, tone of voice, and sharing the same physical space. Moreover, it can be especially hard to apply to legal material, which uses shorthand phrases and rules of thumb that can easily be misunderstood.

At Yeshivat ha-Hakshava, we draw on a full range of relevant disciplines in order to spell out methodological steps which teach us how to hear the author of a text. We do not pursue academics. But we draw on all relevant disciplines in order to illuminate Torah and clearly hear what sages have had to say about it across time and cultures.

## Who Teaches

<div class="teachers">
{% for t in site.data.teachers %}
  <div class="teacher">
    <h3>{{ t.name }}</h3>
    {% if t.location %}<p class="location">{{ t.location }}</p>{% endif %}
    <p>{{ t.bio }}</p>
  </div>
{% endfor %}
</div>
