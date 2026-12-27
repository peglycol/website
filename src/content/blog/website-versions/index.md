---
title: "Personal Website v3"
description: ""
date: 2026-12-26
image: ./assets/thumbnail.png
tags:
  - misc
---

<style>
  img[alt="404 Not Found"] {
    width: 75%;
  }
</style>

## Introduction

This website is my third attempt at building my personal website, and I can finally say that I am happy with the result and plan to use it for a while. In this blog post, I'll be talking about my experiences with these attempts and how they led to the one I have now.

## Personal Website v1

You can currently access the [deployment](https://peglycol.github.io/oldsite1/) and [repository](https://github.com/peglycol/oldsite1) for v1.

### Design

I built v1 with classic HTML, CSS, and JS. The external libraries I used were [Bootstrap 5](https://getbootstrap.com/docs/5.0/getting-started/introduction/) for UI elements, [jQuery](https://api.jquery.com/) to help with writing JavaScript, and [Isotope](https://isotope.metafizzy.co/) to make the grid layout. I also used external icons from Boxicons and Font Awesome. The font is Avenir with a fallback to Comic Sans. You can see this pretty easily at the top of `index.html` and in `style.css`.

At the time I was making this, JavaScript was modern enough to make jQuery unnecessary. However, I believe that I used it because I was newer to web dev at the time, and I was referencing many old Stack Overflow posts that used it.

I think the coolest part of this website is the use of Isotope to create a filterable and searchable grid layout. This is what it looks like:

![projects screenshot](./assets/v1-ss1.png)

You can filter the cards by clicking the subcategories in the sidebar and search the titles and descriptions in the search bar. The cards have a really smooth moving and disappearing animation whenever you do anything to change how many show up. You can also click on the cards to open a modal with more details.

The gallery page has a similar card layout, except you can hover over a card to play animations. The animations have a badge in the corner that indicates it is hoverable. Of course, I didn't want to autoplay all the animations as that would be too overwhelming. When you click on a card here, a modal opens up with a bigger version of the artwork. There are previous and next arrows that allow you to go through the gallery without closing the modal.

I also built the sidebar from scratch. You can open dropdowns, shrink the sidebar, and hover over icons when shrunk.

![gallery screenshot](./assets/v1-ss2.png)

### Issues

One issue I encountered was that it was extremely tedious to build components from scratch. I remember spending a lot of time trying to make the sidebar and cards look nice and function as expected. Though, Bootstrap did help with other components like modals.

Another problem was that it was hard to modularize and reuse code. Interestingly, in an attempt to modularize the code, it looks like I simulated a single-page application in `script.js` that loads HTML fragments into `index.js`. However, I still had repeated HTML for every card and modal on the site. I definitely can write a script to address that now, but I wasn't sure how to at the time.

### Thoughts

I actually still like this website enough to repurpose it in the future. Maybe I will just fill it with art and silly things. I like that it doesn't use a fancy framework and isn't bloated, which is especially hard to come by in this day and age.

One of my friends was inspired by my website to use Isotope in their own, which I felt flattered by. It took a while to find a way to get the cards animating as I envisioned. Isotope is truly a hidden gem!

I also had a good time making this website, back when I was newer to coding. I made most of it when I was in China, obsessing over details and reading Stack Overflow posts on the subway. It's unfortunate that I didn't make more projects this way, because even though I spent a long time on a project considered very simple now, I feel like I experienced the old, passionate way of coding and learned quite a bit.

## Personal Website v2

You can currently access the [deployment](https://peglycol.github.io/oldsite2/) and [repository](https://github.com/peglycol/oldsite2) for v2.

### Design

I built v2 with React and Vite. This time, I designed the UI on Figma, found [here](https://www.figma.com/design/qPlZp4H6IKuIATldbnnXFD/website-v2). I remember feeling unsatisfied with the Figma design while I was building the website, so I didn't follow it exactly. Looking back though, I think it would've looked better if I did.

If you compare the Figma and the code, you'll notice that I decided not to include a resume. This project was meant to be seen by recruiters, but I still wanted it to be public and didn't want to dox myself, so I thought a lot about how much information to put on this site. Since then, I've come up with a balance that I'm happy with.

I decided to follow a similar starry night theme and card layout for v2. I used the [Motion](https://motion.dev/) library to animate the cards. This time, you can also sort the projects by newest/oldest and filter by one or more tags.

The navbar is on the top in v2 instead of the side like in v1. I'm not sure how I feel about the fact that I took inspiration from the [Roblox Marketplace](https://www.roblox.com/catalog) navbar to make mine... though obviously, mine isn't as nice and polished.

![Roblox Screenshot](assets/rblx.png)

![alt text](assets/v2-ss1.png)

In v1, the starry background was just a static image, but the stars in v2 are slightly-moving particles that are generated by the [tsParticles](https://particles.js.org/) library.

A new addition to this website is the blog page. I wanted to write the blog posts in Markdown, so I added `MarkdownRenderer.jsx`, which uses [react-markdown](https://www.npmjs.com/package/react-markdown) to convert the Markdown into React components, [remark-gfm](https://www.npmjs.com/package/remark-gfm) to add some extra Markdown features found on GitHub, and [react-syntax-highlighter](https://www.npmjs.com/package/react-syntax-highlighter) to highlight code.

### Issues

An improvement from v1 to v2 was that it was easier and less tedious to make the UI. There are plenty of powerful libraries for React that can do things for you. The downside is that using React and all these dependencies is overkill for my small static site. The content is fixed for all users, so it's not really necessary to spend time and resources on dynamic rendering with JavaScript when we can just build the HTML beforehand.

A specific mysterious problem was that whenever I reloaded the page, I got:

![404 Not Found](assets/404.png)

Why does this happen? Read on for the explanation.

What even is a website, exactly? According to the MDN docs, a [website](https://developer.mozilla.org/en-US/docs/Glossary/Site) is a collection of [web pages](https://en.wikipedia.org/wiki/Web_page) served from the same domain. A web page is the document a browser displays given a [URL](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL), which usually consists of an HTML file and other files it depends on (CSS, JS, images, etc.). Whenever you load or reload a web page, the client (your browser) sends an [HTTP request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages) to the server requesting that web page (unless it is already in the browser's cache). The browser puts the URL in the HTTP request so that the server can identify the page needed. Then, the server responds with the main HTML file for the page, which the client scans for dependencies. The client then sends one HTTP `GET` request for each dependency. 

My website v2 is a [Single Page Application (SPA)](https://en.wikipedia.org/wiki/Single-page_application) generated from the React + Vite default, which means it dynamically updates relevant parts on a single page on the client, rather than requesting new pages from the server. Whenever I navigated to a new page, the React [`BrowserRouter`](https://reactrouter.com/api/declarative-routers/BrowserRouter) caught the change and updated the URL and page without sending a new request to the server. However, reloading the page sent a request with the URL before `BrowserRouter` could run, and since the server didn't have a separate HTML file for that URL, I got a 404.

One possible fix is using a URL rewrite rule or SPA fallback, which tells the server to send `index.html` for any URL that doesn't match a file. However, v2 is hosted on GitHub pages, which only supports static hosting (it stores and sends files to the browser without modifying their content) and doesn't allow configuring rewrite rules. Alternatively, I could have handled the 404s on the client side by putting a script in a `404.html` file that redirects the browser back to `index.html`. The tradeoff with this approach is that search engines and other tools will think that the actual website pages don't exist.

I ended up switching from `BrowserRouter` to [`HashRouter`](https://reactrouter.com/api/declarative-routers/HashRouter). This puts the route after a `#` in the URL [fragment](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment) that is not sent to the server, preventing the 404. So for example, `https://peglycol.github.io/oldsite2/projects` becomes `https://peglycol.github.io/oldsite2/#/projects`. I thought this looked kinda ugly lol, but it was a simple fix.

### Thoughts

I didn't end up finishing some functionality on v2, but I don't plan on using it right now anyways. Overall though, it was good React practice. I made v2 as part of a club program that guided us through making our own websites. (I was so happy to get accepted because I previously had some difficulty getting involved in any CS club. It wasn't that serious, but I think it helped me get into another club that I still do stuff for today.) I was already thinking of remaking my website with more modern tools, so this was a fitting opportunity for me.

## Personal Website v3

You're here!

### Design

This time, I wanted a light, convenient, and flexible tool suitable for a small personal site. I decided that the framework [Astro](https://astro.build/) satisfied these qualities well. I also started getting into CTF circles at this time, in which I separately both came across and was recommended [enscribe](https://enscribe.dev/)'s Astro template, [astro-erudite](https://github.com/jktrn/astro-erudite).

Originally, I was wary of using templates because I wanted my website to better reflect myself. However, I liked what astro-erudite offered and it seemed flexible enough to customize in a way I wanted. I'm glad I went with it because it saved me a lot of work, and I didn't think that spending more time building a personal website was worth it over doing other things. You have probably noticed that I don't have actual content on v1 and v2. This is partially because I focused on making it functional instead of what to put on it.

I made some changes to the template:
- The navbar stays at the top for all screen sizes. 
- In [Blog](/blog) and [Projects](/projects), I added a search bar and tags for filtering. 
- Each project has its own page now in case I want to describe it in more detail.
- I removed the feature for multiple authors.
- I customized the light and dark mode backgrounds.
- The home page has a cool mosaic now.
- Previous and next buttons at the bottom of blog posts.

Unlike the previous two, this website doesn't have card animations, but I think that's cleaner for this style.

This is also the first time I'm deploying on a custom domain. I'm using a free one from the GitHub Student Developer Pack right now.

### Issues

I don't have anything to say here yet. We'll see.

### Thoughts

I won't lie, I heavily used AI to make the changes above. It is really good at this stuff now, so it saved me a lot of time while allowing me to keep control over the design. I definitely want to go back and look over the whole codebase to understand both what the template and AI added better.

Overall, I'm really happy with v3! I'm glad that I'm finally adding content to it.