> **Caveat lector:** Mostly written by Claude AI.

# Part 1: Get your copy of Easel

*For Easel 0.10 | Last Updated: 30 December 2026*

1. **Make a GitHub account** at github.com, if you don't have one, and verify your email. Choose the username with care: it appears in your site's address. A plain form of your name works best.
2. **Open the Easel template:** [github.com/LeMasters/Easel_Template_Alexander](https://github.com/LeMasters/Easel_Template_Alexander). Click **Use this template → Create a new repository**.
3. **Name the repository**, for example `portfolio`. Leave it **Public**: GitHub won't publish a private one on a free account. Click **Create repository**.
4. **Turn on publishing.** In your new repository: **Settings → Pages**. Under **Build and deployment → Source**, choose **GitHub Actions**.
   - GitHub then suggests starter workflows (Jekyll, Static HTML). Ignore them: your copy already has its own.
5. **Run the first build.** Open the **Actions** tab. The first run, "Publish site", has probably failed, because publishing wasn't on yet. That is expected. Open the run and click **Re-run all jobs**.
   - No run listed? Click **Publish site** on the left, then **Run workflow**.
   - Wait until both stages, **build** and **deploy**, show green check marks (about a minute).
6. **Visit your site** at `https://<your-username>.github.io/portfolio/`. The address also appears under **Settings → Pages**. The template starts empty, so for now you will see only "Your Name". [Part 3](setup-3-fill-in-the-forms.md) fills it in.
