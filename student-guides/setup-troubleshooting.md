> **Caveat lector:** Mostly written by Claude AI.

# Troubleshooting

*For Easel 0.10 | Last Updated: 30 December 2026*

| What you see | Likely cause | What to do |
| --- | --- | --- |
| Red X in Actions at the "configure-pages" step | Publishing not turned on | [Part 1](setup-1-copy-easel.md), step 4; then re-run |
| Run stuck at "Queued" for many minutes | GitHub is having an outage | Check githubstatus.com and wait; saving again won't help |
| Your repository isn't listed in Pages CMS | Pages CMS lacks access | Follow steps 1–5 in [Part 2](setup-2-connect-pages-cms.md), "If your repository isn't listed" |
| A form or field described here is missing in Pages CMS | Pages CMS is showing the forms it loaded earlier | Reload app.pagescms.org |
| Your site's address shows a "404" page, though the run is green | Wrong capital letters in the repository part of the address (it is case-sensitive) | Copy the address from Settings → Pages |
| Saved, run is green, page unchanged, or changed on one page and not another | Browser showing a saved copy | Shift-reload, or wait 10 minutes |
| Lots of canceled runs in Actions | Normal: a newer save replaced them | Nothing. Only the top run matters |
| Pasted text is all bold | Google Docs adds hidden formatting | Select it and click **B**. Next time, paste with Cmd-Shift-V (Windows: Ctrl-Shift-V) |
| A yellow "Analytics:" warning on a run in Actions | The statistics code in the Analytics form wasn't recognized | Paste the code again; your site publishes without statistics meanwhile |
| A photo looks soft | The original is smaller than the recommended size | See [Best Practices](best-practices.md), Photos |
| The site shows only "Your Name" | Normal for a new copy: nothing has been filled in yet | Fill in Profile and save |
| Your edits are in Pages CMS but not on the site | You left the form without saving, so they are a draft | **Overview → Drafts**: open it and save, in the same browser |
| Turning on publishing isn't possible | The repository is private | **Settings → General → Danger Zone**: change it to Public |
| Page shows plain text with no design | A setup problem in your copy | Ask your instructor; send your site's address |
