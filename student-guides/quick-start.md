# Quick Start
## Create an Empty Portfolio

*For Easel 0.11 | Last Updated: 1 January 2027*

Creating an empty Portfolio with Easel Portfolio Engine is easy.  Making that Portfolio into an accurate reflection of who you are is not as easy!  So let's start with the easy part.

In this Quick Start document, you will:
1. Create an empty Easel Portfolio online using the Alexander theme;
2. Fill out your Portfolio Worksheets on Google Docs;
3. Enter that content into the empty Portfolio.
 
This Quick Start document covers Step 1.  The other two steps are covered in [Filling Out the Worksheets](worksheets.md) and [Part 3: Fill In the Forms](setup-3-fill-in-the-forms.md).

For step 1, you just need a web browser and about 15 minutes. Everything is free; the content is non-proprietary and portable.

## On GitHub

1. If you don't already have a GitHub account, **Make an account** at [github.com](https://github.com/signup). Your username will be part of your site's address, so use your real name if you can.
2. **Copy the Easel template.** Open [the Easel template](https://github.com/LeMasters/Easel_Template_Alexander) on my GitHub page and click the big green **Use this template** button on the upper right hand of the window. Click **Create a new repository**. In the **Create Repository** screen, name the repo `portfolio`.  Leave it **Public**, and click **Create repository**.  When you see the result, it will be filled with files.  Good!
3. **Turn on publishing.** In your new repository, click **Settings** along the menu bar at the top, then choose **Pages** along the choices on the left-hand side of the screen. Find **Build And Deployment** then **Source** on that page: The default will be "Deploy from a Branch," but you'll click the dropdown and choose **GitHub Actions**. Ignore anything else it suggests. You don't have to save anything.

>NB this step sometimes creates an error, but that is expected.  If GitHub emails you that "a run failed," just ignore it. Your first save in Pages CMS (step 6) starts a new run, which will succeed.

## On Pages CMS

4. **Sign in** at [app.pagescms.org](https://app.pagescms.org) with your **GitHub** credentials (it is important to use those credentials). Look for "Install GitHub App" and click it.  It will ask where to install PagesCMS:  Pick your User Name and then choose "Only Select Repositories."  to install to:   Pages CMS asks to be installed, choose **Only select repositories**, and in the dropdown, pick the `portfolio` repo we made earlier.  Click the green **Install** button at the bottom of the page.
5. You'll see a new page open up, with your 'portfolio' identified and a button that says **open**. Click **open** and you'll see your empty portfolio in the browser window. This is the place from which you will create your masterpiece.
6. First: Let's test.  On the left-hand side of the window, look for **Profile** and click. A form will pop up.  Replace "Your Name" at the top of that form with, well, your name, and then click **Save** in the upper right-hand corner. In the lower right-hand corner, a tiny pop-up will confirm it was saved back to GitHub.

   But wait:  Like every other **save** in Pages CMS, this triggers a complex GitHub Build Action. That means that a lot is happening behind the scenes, and none of it is **instant**. This means pages load fast for your readers, but saving can be slow for you.

## Check your site

7. First, you need to **wait two minutes**.
8. Then go to `https://your-username.github.io/portfolio/`. You should see your name at the top!
9. Do you get a 404 Error? Possibly, you're being impatient. Give it a minute or two. On the other hand, GitHub Actions is sometimes "degraded." I'll add more here on how to address this issue at some point in the future.

That's it! From now on, you can ignore GitHub, and only work on things in Pages CMS: fill in a form, click **Save**, and your site updates itself.  But remember:  Every save will trigger a number of scripts in the background, so be patient.

**Stuck?** See the [full instructions](setup-instructions.md) or [Troubleshooting](setup-troubleshooting.md).
