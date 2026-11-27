---
layout: post
title: "Open-Sourcing brain: A Second Brain Built from Agent CLIs"
date: 2026-11-27
tags: [AI, agents, tools, open source]
subhed: How I split a personal AI system into a public engine and a private memory
author: Ioannis Exarchos
author-title: Journal Entry
comments: true
summary: How I split a personal AI system into a public engine and a private memory
description: Notes on brain, a git-based second brain shared by Claude Code and Codex, and on separating its design from the personal data it holds.
keywords: AI agents, second brain, Claude Code, Codex, Hindsight, knowledge graph, open source, privacy
_styles: |
  .post .post-header {
    text-align: center;
    margin-bottom: 0;
  }

  .post .post-title {
    margin: 0 0 0.35rem;
    font-size: clamp(2rem, 4vw, 2.8rem);
    line-height: 1.15;
    text-align: center;
    text-wrap: balance;
  }

  .post .post-meta,
  .post .post-tags {
    display: none;
  }

  .post-content {
    margin: 0 5%;
    font-size: 1.06rem;
    line-height: 1.85;
  }

  .post-content .hed-rule {
    width: 50%;
    margin: 0.75rem auto 1rem;
    border: 0;
    border-top: 1px solid #111;
  }

  .post-content .subhed {
    margin: 0 0 0.6rem;
    font-size: clamp(1.2rem, 2.6vw, 1.45rem);
    line-height: 1.35;
    text-align: center;
    color: #707070;
  }

  .post-content .byline {
    margin: 0 0 1.4rem;
    font-size: 1rem;
    font-weight: 400;
    text-align: center;
  }

  .post-content .featured-image-container {
    display: flex;
    justify-content: center;
    margin-bottom: 1.5rem;
  }

  .post-content .featured-image {
    display: inline-block;
    max-width: 70%;
    margin: 0;
    text-align: center;
  }

  .post-content .featured-image img {
    width: 100%;
    height: auto;
  }

  .post-content .featured-image figcaption {
    margin-top: 0.45rem;
    font-size: 0.92rem;
    text-align: right;
    color: #666;
  }

  .post-content .share-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.5rem;
    margin: 0.4rem 0 1.7rem;
  }

  .post-content .share-btn {
    display: inline-block;
    padding: 0.38rem 0.7rem;
    border: 1px solid #bbb;
    border-radius: 5px;
    background: #fff;
    color: #222;
    font-size: 0.9rem;
    line-height: 1.1;
    text-decoration: none;
    cursor: pointer;
    transition: background-color 0.15s ease, border-color 0.15s ease;
  }

  .post-content .share-btn:hover {
    background: #f3f3f3;
    border-color: #999;
  }

  .post-content p,
  .post-content li {
    margin: 0 0 1.2rem;
    text-align: justify;
    text-justify: inter-word;
    text-wrap: pretty;
    overflow-wrap: anywhere;
    hyphens: auto;
  }

  .post-content h2 {
    margin-top: 2rem;
    margin-bottom: 0.85rem;
    font-size: clamp(1.25rem, 2.2vw, 1.55rem);
    line-height: 1.35;
    text-align: left;
    text-wrap: pretty;
    overflow-wrap: anywhere;
  }

  .post-content blockquote {
    margin: 0 0 1.2rem;
    padding: 0.8rem 1rem;
    border-left: 3px solid #333;
    background: #f7f7f7;
  }

  .post-content blockquote p {
    margin: 0;
    font-style: italic;
    text-align: justify;
    text-justify: inter-word;
  }

  html[data-theme='dark'] .post-content blockquote {
    border-left-color: rgba(255, 255, 255, 0.35);
    background: rgba(255, 255, 255, 0.08);
  }

  html[data-theme='dark'] .post-content blockquote p {
    color: var(--global-text-color);
  }

  .post-content a {
    text-decoration-thickness: 0.08em;
    text-underline-offset: 0.12em;
  }

  .post-content .footnotes {
    margin-top: 2.25rem;
    padding-top: 1rem;
    border-top: 1px solid rgba(127, 127, 127, 0.25);
  }

  .post-content .footnotes p {
    margin-bottom: 0.6rem;
  }

  @media (max-width: 767px) {
    .post-content {
      margin: 0 2%;
      font-size: 1rem;
      line-height: 1.75;
    }

    .post .post-title {
      font-size: clamp(1.7rem, 8vw, 2.25rem);
    }

    .post-content .hed-rule {
      width: 80%;
    }

    .post-content .featured-image {
      max-width: 100%;
    }

    .post-content .share-row {
      justify-content: flex-start;
    }

    .post-content h2 {
      font-size: clamp(1.15rem, 5.3vw, 1.35rem);
      margin-top: 1.7rem;
    }
  }
---

<hr class="hed-rule" />
<h2 class="subhed">{{ page.subhed }}</h2>
{% assign author_title = page["author-title"] %}
{% if page.author and author_title %}
<h3 class="byline">{{ page.author }}, {{ author_title }} | {{ page.date | date: "%B %-d, %Y" }}</h3>
{% else %}
<h3 class="byline">{{ page.date | date: "%B %-d, %Y" }}</h3>
{% endif %}

{% assign featured_image = page["featured-image"] %}
{% if featured_image and featured_image.path %}
<div class="featured-image-container">
  <figure class="featured-image">
    <img src="{{ featured_image.path }}" alt="{{ featured_image['alt-text'] | default: '' }}" />
    <figcaption>{{ featured_image.cutline }}{% if featured_image.credit %} - Photo by {{ featured_image.credit }}{% endif %}</figcaption>
  </figure>
</div>
{% endif %}
{% assign article_url = page.url | absolute_url %}
{% assign article_url_encoded = article_url | url_encode %}
{% assign article_title_encoded = page.title | url_encode %}
<div class="share-row" aria-label="Share this article">
  {% if site.disqus_shortname %}
  <a class="share-btn" href="#disqus_thread">Comment</a>
  {% endif %}
  <a class="share-btn" href="https://twitter.com/intent/tweet?url={{ article_url_encoded }}&text={{ article_title_encoded }}" target="_blank" rel="noopener noreferrer">Share on X</a>
  <a class="share-btn" href="https://www.linkedin.com/sharing/share-offsite/?url={{ article_url_encoded }}" target="_blank" rel="noopener noreferrer">Share on LinkedIn</a>
  <a class="share-btn" href="https://www.facebook.com/sharer/sharer.php?u={{ article_url_encoded }}" target="_blank" rel="noopener noreferrer">Share on Facebook</a>
  <button class="share-btn" id="copy-link-btn" type="button">Copy Link</button>
</div>
<script>
  (function () {
    var btn = document.getElementById("copy-link-btn");
    if (!btn) return;
    var url = "{{ article_url }}";
    btn.addEventListener("click", function () {
      if (!navigator.clipboard) {
        window.prompt("Copy this link:", url);
        return;
      }
      navigator.clipboard.writeText(url).then(function () {
        var original = btn.textContent;
        btn.textContent = "Copied";
        setTimeout(function () { btn.textContent = original; }, 1200);
      }, function () {
        window.prompt("Copy this link:", url);
      });
    });
  })();
</script>

Over the past few weeks I have been building **brain**: a personal AI workspace that several agents share, running on a small always-on Linux server. Today I made its engine public at [github.com/iexarchos/brain](https://github.com/iexarchos/brain).

## What it is

At its core, brain is a folder of plain Markdown notes in git: one note per project, person, organization or topic, linked with wikilinks. Any agent CLI (Claude Code, Codex, and others) works in the same directory and reads the same instructions file, so switching models means running a different command, not migrating a memory.

Around the notes sit a few pieces that make it useful day to day:

- **A memory index.** [Hindsight](https://github.com/vectorize-io/hindsight) runs locally and turns past sessions into facts that are recalled at the start of every new one. It is a derived index: the notes stay the source of truth, and the index can be rebuilt from them.
- **A nightly reflect job.** Each night an agent folds new facts from the day's sessions into the notes and opens a pull request. Nothing automated reaches the notes without my review.
- **A multi-model council.** For decisions that deserve a second opinion, the same question goes to two models independently, and a third call merges the answers, with a claim-by-claim agreement table. When the models disagree, I know to be careful.
- **Phone access over Signal.** A small bridge lets me message the system from my phone, end-to-end encrypted.

Everything runs through subscription CLIs rather than pay-per-token APIs, on a host with 1 GB of RAM.

## The hard part: sharing the design without the data

A personal system is, by definition, full of personal data. I wanted to share the design without sharing myself, so I split it into two repositories:

- **The engine** (public): scripts, prompts, skills, service files and documentation.
- **The data** (private): the notes, archived answers, memory backups, and a small file of personal settings.

The data repository is checked out inside the engine's folder, and git ignores it there. The useful consequence is that *the file you touch decides where a change goes*: a new fact is committed to the private repository, a fix to a script to the public one. There is no filtering or mirroring step to get wrong.

The design alone doesn't stop an agent from writing my name into a public commit, so the engine has a guard: commit and push hooks check every change, message and author against a private list of identifying strings, plus common secret formats, and block anything that matches. The list itself lives in the private repository, so it can't leak either.

## Try it

The repository includes a skeleton for the private half and a script that sets it up for a new owner. If you build something with it, or have ideas for the memory design, I'd be glad to hear about it.
