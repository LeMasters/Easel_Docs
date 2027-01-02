> **Caveat lector:** Mostly written by Claude AI. Questions and corrections to Garrison LeMasters (ETBD).

# Easel Docs

*Last Updated: 1 January 2027*

How undergraduates in Miami University's Department of Emerging Technology in Business and Design, ETBD and Games + Simulation majors alike, build and publish professional portfolios. This page is the quick overview for faculty reviewers and is kept up to date; the files listed at the end go deeper.

## What this is

Students in both majors publish their portfolios with **Easel**, a free Portfolio engine at prototype version 0.11.0 (January 2027). A student fills in web forms; the site builds and publishes itself. No coding, no hosting fees.

Four terms, used the same way throughout:

- **Easel** is the Portfolio engine: the template, the web forms, and the steps that build and publish a site.
- **Alexander** is the Easel theme: how the site looks.
- **A work** is anything a student made or contributed to, from a sketch to a whole game.
- A **Presentation Format** is how a work is shown: **Case Study**, **Project**, **Sample**, or **Gallery Item**.

Alexander is a custom theme Garrison LeMasters designed as a flexible starting point for this project. It is one-size-fits-all, and therefore imperfect. Over time we can introduce other themes, also custom-built by us, and/or give students the documentation to build their own theme (not a beginner-friendly project at all).

## Sample portfolios

New sample portfolios are being prepared for Easel 0.8. They will be listed here, with links, when they are ready. Until then, the [Easel template repository](https://github.com/LeMasters/Easel_Template_Alexander) shows the starting point.

## How it works

Three free services do the work. Students use only the second.

| Service | What it does | Link |
| --- | --- | --- |
| GitHub | Holds each student's copy of the template and publishes the site at `username.github.io/repository` | [Easel template repository](https://github.com/LeMasters/Easel_Template_Alexander) |
| Pages CMS | The web forms students fill in: Profile, Case Studies, Projects, Samples, Gallery, Experience, Education, Tools, Appearance, Analytics | [pagescms.org](https://pagescms.org) |
| Hugo | Turns what students typed into the web site, on every save | [gohugo.io](https://gohugo.io) |

1. A student copies the template on GitHub (**Use this template**) and turns on publishing. This is done once.
2. The student fills in the forms in Pages CMS and uploads images.
3. Each save rebuilds the site; changes appear within a minute or two.

Student content is stored as plain text files, separate from the design, so it can move to another theme later.

## What the stored files look like

Each work is one Markdown file, in a folder named for its Presentation Format: labeled fields at the top (title, caption, image, sections), then the description as ordinary text. Pages CMS writes these files; Hugo turns them into pages. Examples will be added with the new sample portfolios.

## More in this repository

**For faculty**
- [Instructor setup guide](faculty/instructor-setup-guide.md): the platform's current state, setup steps, a verification checklist, troubleshooting, lessons learned, roadmap.

**Example Docs That Might Come With Portfolio Setup Kit**
- [Start Here](student-guides/start-here.md): the home page of the student guides site, <https://lemasters.github.io/Easel_Docs/>, which publishes `student-guides/` only. The site's menu is built from Start Here: its headings and the lists of links under them, in the same order. To change the menu, edit that page.
- [Setup Instructions](student-guides/setup-instructions.md): from copying the template to the first published page, in four parts plus troubleshooting.
- [Filling Out the Worksheets](student-guides/worksheets.md): how students get their own copy of the [Google Doc](https://docs.google.com/document/d/12yaauPlc98Qg9u0XlSeD8kxzGNL-Jy3Ck0ooLbg5Mqg/edit), with a tab for each kind of content, to fill in before opening Pages CMS. The Google Doc is the current version. The Markdown files in `worksheets/` are the earlier copies: not on the site, and no longer kept up to date.
- [Organizing Your Portfolio](student-guides/organizing-your-portfolio.md): what a work is, and how to choose its Presentation Format
- [Portfolio worksheet](archive/portfolio-worksheet.md): the earlier single worksheet, kept for its Appearance and Analytics sections.
- [Best Practices](student-guides/best-practices.md): image sizes, files, writing, testing.
- [First Portfolio Guidelines](student-guides/first-portfolio-guidelines.md): twelve short habits.
- [How Hugo Works](student-guides/how-hugo-works.md) | [Search Engines and AI](student-guides/search-engines-and-ai.md) | [Setting Up Your Own Domain](student-guides/own-domain.md)

**Reviewing portfolios**
- [Prototype Guidelines for ETBD Games Portfolio (INTERNAL)](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/five-guidelines.md): what a portfolio must communicate
- [Five More Guidelines: The Hiring-Side View](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/five-guidelines-hiring-side.md): how studios filter portfolios (a companion set)
- Earlier handouts: [General points](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/general-points-portfolios.pdf) | [Portfolio explainer](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/portfolio-explainer.pdf)

**Elsewhere**
- [Easel Demo Docs](https://github.com/LeMasters/Easel_Demo_Docs): the fictional students behind the sample portfolios. New ones are in preparation; the [persona method](https://github.com/LeMasters/Easel_Demo_Docs/blob/main/persona-method.md) explains how they are made.
- [Easel template repository](https://github.com/LeMasters/Easel_Template_Alexander): the template students copy; its `docs/DESIGN.md` explains how Easel and the Alexander theme work and why.

---

The student guides and the portfolio worksheet here began as Markdown copies of Claude Docs (23 November 2026). The copies here are now the newer ones: their terms were last updated on 1 January 2027, for Easel 0.11. Not included: working notes for the AI assistant that helped build the platform, and the calibration review of a real student's portfolio.

Garrison LeMasters | Department of Emerging Technology in Business and Design, College of Creative Arts, Miami University
