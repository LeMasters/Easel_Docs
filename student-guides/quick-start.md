# Quick Start
## Create an Empty Portfolio

*For Easel 0.9 | Last Updated: 30 December 2026*

Creating an empty Portfolio with Easel Portfolio Engine is easy.  Making that Portfolio into an accurate reflection of who you are is not as easy!  Let's get started.

Steps:
1. Create the empty Portfolio online using the Alexander theme;
2. Fill out your Portfolio Worksheets;
3. Enter that content into the empty Portfolio.
 
This document covers Step 1.  The other two steps are covered in [Fill Out the Worksheets](worksheets.md) and [Fill in the forms](setup-3-fill-in-the-forms.md).

For step 1, you just need a web browser and about 15 minutes. Everything is free; the content is non-proprietary and portable.

## On GitHub

1. If you don't already have a GitHub account, **Make an account** at [github.com](https://github.com/signup). Your username will be part of your site's address, so use your real name if you can.
2. **Copy the Easel template.** Open [the Easel template](https://github.com/LeMasters/Easel_Template_Alexander) on my GitHub page and click **Use this template**.  Then click **Create a new repository**. Name it `portfolio`, leave it **Public**, and click **Create repository**.
3. **Turn on publishing.** In your new repository, click **Settings** along the menu bar at the top, then choose **Pages**. Find **Source** on that page, and then choose **GitHub Actions**. Ignore anything else it suggests.

This often creates an error, but that is expected.  If GitHub emails you that "a run failed," just ignore it. Your first save in Pages CMS (step 6) starts a new run, which should succeed.

## On Pages CMS

4. **Sign in** at [app.pagescms.org](https://app.pagescms.org) with your **GitHub** credentials (it is important to use those credentials). When Pages CMS asks to be installed, choose **Only select repositories**, pick `portfolio`, and click **Install**.
5. Once that is complete, **open** `portfolio` from the list.
6. Now let's test:  **Click Profile**, replace "Your Name" at the top of the form with, well, your name, and then click **Save**.

   Like every other save in Pages CMS, this triggers a GitHub Build Action. That means that a lot is happening behind the scenes, and none of it is instant.

## Check your site

7. First, you need to **wait two minutes**.
8. Then go to `https://your-username.github.io/portfolio/`. You should see your name at the top!

That's it! From now on, you can ignore GitHub, and only work on things in Pages CMS: fill in a form, click **Save**, and your site updates itself.  But remember:  Every save will trigger a number of scripts in the background, so be patient.

**Stuck?** See the [full instructions](setup-instructions.md) or [Troubleshooting](setup-troubleshooting.md).
