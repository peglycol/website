---
title: "Personal Website v3"
description: ""
date: 2026-12-26
authors:
  - peglycol
image: ./assets/banner.png
tags:
  - misc
---

<style>
  dim-span {
    opacity: 0.6;
  }

  delta-down {
    color: light-dark(oklch(48% 0.12 150), oklch(83% 0.1 150));
  }

  click-counter button {
    padding: var(--space-3xs) var(--space-2xs);
    border: 2px solid var(--border);
    border-radius: var(--radius-md);
    cursor: pointer;
  }
</style>

## Introduction

This website is my third attempt at building my personal website, and I can finally say that I am happy with the result and plan to use it for a while. In this blog post, I'll be talking about my experiences with these attempts and how they led to the one I have now.

## Personal Website v1

You can currently access both the [deployment](https://peglycol.github.io/oldsite1/) and [repository](https://github.com/peglycol/oldsite1) for v1.

### Design

I built v1 with classic HTML, CSS, and JS. The external libraries I used were [Bootstrap 5](https://getbootstrap.com/docs/5.0/getting-started/introduction/) for UI elements, [jQuery](https://api.jquery.com/) to help with writing JavaScript, and [Isotope](https://isotope.metafizzy.co/) to make the grid layout. I also used external icons from Boxicons and Font Awesome. The font is Avenir with a fallback to Comic Sans. You can see this pretty easily at the top of `index.html` and in `style.css`.

At the time I was making this, JavaScript was modern enough to make jQuery unnecessary. However, I believe that I used it because I was newer to web dev at the time, and I was referencing many old Stack Overflow posts that used it.

I think the coolest part of this website is the use of Isotope to create a filterable and searchable grid layout. This is what it looks like:

![projects screenshot](./assets/v1-ss1.png)

You can filter the cards by clicking the subcategories in the sidebar and search the titles and descriptions in the search bar. The cards have a really smooth moving and disappearing animation whenever you do anything to change how many show up. You can also click on the cards to open a modal with more details.

The gallery page has a similar card layout, except for you can hover over a card to play animations. The animations have a badge in the corner that indicates it is hoverable. Of course, I didn't want to autoplay all the animations as that would be too overwhelming. When you click on a card here, a modal opens up with a bigger version of the artwork. There are previous and next arrows that allow you to go through the gallery without closing the modal.

I also built the sidebar from scratch. You can open dropdowns, shrink the sidebar, and hover over icons when shrunk.

![gallery screenshot](./assets/v1-ss2.png)

### Issues

One issue I encountered was that it was extremely tedious to build components from scratch. I remember spending a lot of time trying to make the sidebar and cards look nice and function as expected. Though, Bootstrap did help with other components like modals.

Another problem was that it was hard to modularize and reuse code. Interestingly, in an attempt to modularize the code, it looks like I simulated a single-page application in `script.js` that loads HTML fragments into a div found in `index.js`. However, I still had repeated HTML for every card and modal on the site. I definitely can write a script to address that now, but I wasn't sure how to at the time.

### Thoughts

I actually still like this website enough to repurpose it in the future. Maybe I will just fill it with art and silly things. I like that it doesn't use a fancy framework and isn't bloated, which is especially hard to come by in this day and age.

One of my friends was inspired by my website to use Isotope in their own, which I felt flattered by. It took a while to find a way to get the cards animating as I envisioned. Isotope is truly a hidden gem!

I also had a good time making this website, back when I was newer to coding. I made most of it when I was in China, obsessing over details and reading Stack Overflow posts on the subway. It's unfortunate that I didn't make more projects this way, because even though I spent a long time on a project considered very simple now, I feel like I experienced the old, passionate way of coding and learned quite a bit.

## Personal Website v2

You can currently access the [repository](https://github.com/peglycol/oldsite2) for v2.

I made v2 as part of a club program that guided us in making our own websites. (I was so happy to get accepted because I previously had some difficulty getting involved in any CS club. Looking back though, it really wasn't that serious lol, but I think it helped me get into another club that I still do stuff for today.) I was already thinking of remaking my website with more modern tools, so this was a fitting opportunity for me.

### Design

I built v2 with React and Vite.