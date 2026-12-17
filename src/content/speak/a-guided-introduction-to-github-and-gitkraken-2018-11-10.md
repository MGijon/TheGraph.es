---
title: 'A guided introduction to GitHub and GitKraken'
date: '2018-11-10'
kind: workshop
event: 'Citython Barcelona 2018'
location: 'Barcelona, Spain'
eventUrl: 'https://carnetbarcelona.com/citython/2018barcelona/'
image: '/images/citython-2018-github-gitkraken/versions-chaos.webp'
tags:
  - Git
  - GitHub
  - Version Control
showOnHome: false
related:
  - speak/representing-geographical-information-with-qgis-and-python-2018-11-10
description: 'A 30-minute hands-on TechPill at Citython Barcelona 2018: why version control matters, and a first GitHub account, GitKraken setup and commit for hackathon teams mixing urban planners and data scientists.'
---

A TechPill (a short, hands-on training session) at [Citython Barcelona 2018](https://carnetbarcelona.com/citython/2018barcelona/), a three-day hackathon (6, 10 and 11 November) organised by CARNET as part of Barcelona City Council's Smart City Week, held at Ca l'Alier, a former factory in Poblenou. I was working at CARNET as a project coordinator at the time. Teams of urban planners, architects, sociologists and data scientists had to propose strategies for the most overcrowded tourist spaces in Barcelona's historic centre; three teams won €1,500 prizes and presented their projects at the Smart City Expo.

Many participants had never used version control, and every team was about to spend a weekend sharing code, data and documents. This session got everyone set up before the hacking started.

<figure>
  <div style="position: relative; aspect-ratio: 16 / 9">
    <iframe
      src="https://www.youtube-nocookie.com/embed/FVs_uiwgeZk"
      title="Citython Barcelona 2018, event video by CARNET Barcelona"
      style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0; border-radius: 0.5rem"
      loading="lazy"
      allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
    ></iframe>
  </div>
  <figcaption>The event, in CARNET Barcelona's <a href="https://www.youtube.com/watch?v=FVs_uiwgeZk">video of Citython Barcelona 2018</a>.</figcaption>
</figure>

## Goals

1. Create a GitHub account and understand its basic usage.
2. Download and install GitKraken, and connect it to the GitHub account.
3. Create a first repository and make a first commit.

## Why version control?

Without a tool, versioning a project usually means copying folders. With one or two people it's manageable:

![Hand-drawn folders labelled V1, V1.2, V1.3, V2.1, V2.2 and V3, with arrows showing each copy branching from an earlier one](/images/citython-2018-github-gitkraken/versions-by-hand.webp)

Once the project grows, or more people join, the copies multiply and finding the right version becomes hopeless:

![Dozens of hand-drawn folders branching in every direction, with no clear way to tell which is the latest](/images/citython-2018-github-gitkraken/versions-chaos.webp)

Version control systems exist to solve exactly this: they record every version of a project, who changed what, and how the different lines of work relate to each other.

## The tools

- **[GitHub](https://github.com)** keeps the project safe in the cloud and adds what a team needs to work together: sharing, reviewing and assigning tasks. Microsoft had announced its acquisition earlier that year, for 7.5 billion dollars.
- **[GitKraken](https://www.gitkraken.com)** is a graphical Git client. It gives you a local version control system and a visual bridge between your computer and your GitHub account, which made it a gentle starting point for participants who had never used the command line.

## Hands-on

The rest of the session was a live walkthrough, with everyone following on their own laptop:

1. Create a GitHub account.
2. Download GitKraken, sign in with GitHub and set it up.
3. Create a repository and make the first commit.

More about the event: the [listing on hackathon.com](https://www.hackathon.com/event/citython-barcelona-2018-50731776108) and the [announcement by the Barcelona School of Informatics (FIB, UPC)](https://www.fib.upc.edu/es/noticias/citython-barcelona-2018), in Spanish.
