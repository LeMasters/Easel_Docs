> **Caveat lector:** Mostly written by Claude AI. Questions and corrections to Garrison LeMasters (ETBD).

# Easel Docs

*Last Updated: 30 December 2026*

How undergraduates in Miami University's Department of Emerging Technology in Business and Design, ETBD and Games + Simulation majors alike, build and publish professional portfolios. This page is the quick overview for faculty reviewers and is kept up to date; the files listed at the end go deeper.

## What this is

Students in both majors publish their portfolios with **Easel**, a free Portfolio engine at prototype version 0.8.3 (December 2026). A student fills in web forms; the site builds and publishes itself. No coding, no hosting fees.

Four terms, used the same way throughout:

- **Easel** is the Portfolio engine: the template, the web forms, and the steps that build and publish a site.
- **Alexander** is the Easel theme: how the site looks.
- An **Artifact** is any piece of work, from a sketch to a whole game.
- A **Presentation** is how an Artifact is shown: **Case Study**, **Feature**, or **Note**.

Alexander is a custom theme Garrison LeMasters designed as a flexible starting point for this project. It is one-size-fits-all, and therefore imperfect. Over time we can introduce other themes, also custom-built by us, and/or give students the documentation to build their own theme (not a beginner-friendly project at all).

## Sample portfolios

New sample portfolios are being prepared for Easel 0.8. They will be listed here, with links, when they are ready. Until then, the [Easel template repository](https://github.com/LeMasters/Easel_Template_Alexander) shows the starting point.

## How it works

Three free services do the work. Students use only the second.

| Service | What it does | Link |
| --- | --- | --- |
| GitHub | Holds each student's copy of the template and publishes the site at `username.github.io/repository` | [Easel template repository](https://github.com/LeMasters/Easel_Template_Alexander) |
| Pages CMS | The web forms students fill in: Profile, Artifacts, Gallery, Experience, Education, Tools, Appearance, Analytics | [pagescms.org](https://pagescms.org) |
| Hugo | Turns what students typed into the web site, on every save | [gohugo.io](https://gohugo.io) |

1. A student copies the template on GitHub (**Use this template**) and turns on publishing. This is done once.
2. The student fills in the forms in Pages CMS and uploads images.
3. Each save rebuilds the site; changes appear within a minute or two.

Student content is stored as plain text files, separate from the design, so it can move to another theme later.

## What the stored files look like

Each Artifact is one Markdown file: labelled fields at the top (title, Presentation, caption, image, sections), then the description as ordinary text. Pages CMS writes these files; Hugo turns them into pages. Examples will be added with the new sample portfolios.

## More in this repository

**For faculty**
- [Instructor setup guide](faculty/instructor-setup-guide.md): the platform's current state, setup steps, a verification checklist, troubleshooting, lessons learned, roadmap.

**Example Docs That Might Come With Portfolio Setup Kit**
- [Start Here](student-guides/start-here.md): the home page of the student guides site, <https://lemasters.github.io/Easel_Docs/>, which publishes `student-guides/` only. The site's menu is built from Start Here: its headings and the lists of links under them, in the same order. To change the menu, edit that page.
- [Setup instructions](student-guides/setup-instructions.md): from copying the template to the first published page, in four parts plus troubleshooting.
- [Easel worksheets](student-guides/worksheets.md): how students get their own copy of the [Google Doc](https://docs.google.com/document/d/12yaauPlc98Qg9u0XlSeD8kxzGNL-Jy3Ck0ooLbg5Mqg/edit), with a tab for each kind of content, to fill in before opening Pages CMS. The Google Doc is the current version. The Markdown files in `worksheets/` are the earlier copies: not on the site, and no longer kept up to date.
- [Organizing your work](student-guides/organizing-your-work.md)
- [Portfolio worksheet](archive/portfolio-worksheet.md): the earlier single worksheet, kept for its Appearance and Analytics sections.
- [Best practices](student-guides/best-practices.md): image sizes, files, writing, testing.
- [Guidelines for setting up your first portfolio](student-guides/first-portfolio-guidelines.md): twelve short habits.
- [How Hugo works](student-guides/how-hugo-works.md) | [Search engines and AI](student-guides/search-engines-and-ai.md) | [Your own domain name](student-guides/own-domain.md)

**Reviewing portfolios**
- [Prototype Guidelines for ETBD Games Portfolio (INTERNAL)](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/five-guidelines.md): what a portfolio must communicate
- [Five More Guidelines: The Hiring-Side View](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/five-guidelines-hiring-side.md): how studios filter portfolios (a companion set)
- Earlier handouts: [General points](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/general-points-portfolios.pdf) | [Portfolio explainer](https://github.com/LeMasters/ETBD_Portfolio_Project/blob/main/portfolio-reviews/portfolio-explainer.pdf)

**Elsewhere**
- [Easel Demo Docs](https://github.com/LeMasters/Easel_Demo_Docs): the fictional students behind the sample portfolios. New ones are in preparation; the [persona method](https://github.com/LeMasters/Easel_Demo_Docs/blob/main/persona-method.md) explains how they are made.
- [Easel template repository](https://github.com/LeMasters/Easel_Template_Alexander): the template students copy; its `docs/DESIGN.md` explains how Easel and the Alexander theme work and why.

---

The student guides and the portfolio worksheet here began as Markdown copies of Claude Docs (23 November 2026). The copies here are now the newer ones: their terms were updated for Easel on 27 December 2026. Not included: working notes for the AI assistant that helped build the platform, and the calibration review of a real student's portfolio.

Garrison LeMasters | Department of Emerging Technology in Business and Design, College of Creative Arts, Miami University
