> **Caveat lector:** Mostly written by Claude AI.

# Walt Whitman: problems log

Test completion of the Easel 0.9 worksheets and Pages CMS forms, in the role of Walt Whitman, student | 30 December 2026

- Site: https://lemasters.github.io/whitman_portfolio/
- Filled worksheet: https://docs.google.com/document/d/168jTOjzx8L6BswbrQTgBR0a3jxRFRzbs_p6el0-LKvk/edit
- Archive copy: https://docs.google.com/document/d/1YRnhfYQbuEfRhR9jTFmvNjS6WM0morrpgppQpqoM-kI/edit

## Timer

| Stage | Eastern time | Took |
|---|---|---|
| Write and enter the worksheet answers, make the archive | 6:58:52 to 7:02:37 pm | 3 min 45 s |
| Enter everything in Pages CMS | 7:02:37 to 7:15:30 pm | 12 min 53 s |
| Check the live site, correct one sentence | 7:15:30 to 7:17:48 pm | 2 min 18 s |
| **Total** | | **18 min 56 s** |

**Don't use this as an estimate for students.** Three things flatter it:

- The clock was restarted after the Miami sign-in. In the first attempt (6:53:32 pm, a minute or two) I had already read the persona, the worksheets and the images.
- The persona file supplied most of the short answers, all the image choices, and pictures already cropped and named.
- I wrote the worksheet answers into the Google Doc in one batch, and pasted into most of the Pages CMS fields by script.

The proportions may still be useful: data entry took over three times as long as the worksheet.

**Entered:** Profile, 2 Case Studies (7 Sections), 2 Features (4 Sections), 2 Notes, 5 Gallery Images, 4 Experience, 1 Education, 6 Tools, 21 images. Appearance and Analytics were left at their defaults.

## Fix these first

1. **Pasting from the worksheet loses paragraph breaks in Sections.** I copied a two-paragraph Section text from the Google Doc and pasted it into Pages CMS. The blank line between paragraphs disappeared. The Text box needs that blank line, and the site's settings don't turn single line breaks into paragraphs, so the two would run together. I put the breaks back before saving, so I didn't see it happen on the site. Every student who writes two paragraphs in a Section will meet this. The form's hint mentions the blank line; the worksheet doesn't. *Possible fixes: a line in the worksheet, or a rich-text box for Section text, like the one Description has.*
2. **The two halves disagree about what is required.** The worksheets say every field is required unless marked "Optional". Online, only a few are: Your name; Title; Role; Degree; and the Gallery's Title and Image. By those marks, a Case Study could be saved with no image, caption or Description (not tried).
3. **The Pages CMS form can be submitted while an image is still uploading.** "Create entry" stays active, and the only sign is a small "Uploading file" message in the corner. One upload took more than six seconds. I waited each time, so I don't know what is lost if a student doesn't.
4. **The site can look out of date after a save.** The Tools section was missing from the home page for a few minutes, although inner pages already listed it in the menu. The browser was showing a stored copy. A student will think the save failed.

## Worksheets: confusions and gaps

5. **Related Artifact is one box on paper and three lists online.** The worksheet explains this, but the student still has to remember which Presentation the Artifact has.
6. **Field order differs.** Experience, Education and Gallery Image start with Order in the worksheet. Online, Order comes near the end. In the Gallery, Caption is third on paper and last online. Case Studies, Features and Notes match.
7. **"Main page" (worksheets) against "home page" (forms).** Already on the list. It was noticeable in every form.
8. **Tags:** commas in the worksheet, one box per tag online. A pasted list would become a single tag.
9. **A duplicated tab keeps its old heading.** Tools has four tabs and Walt has six tools. The new tabs were easy to make and rename, but the page inside still says "Tool Item 4".
10. **Section tabs don't say which Case Study they belong to.** Section Item 1.2 and 2.2 have the same heading on the page. Only the tab list tells them apart.
11. **No place to say "no picture, on purpose".** Walt's "From home plate" Section has text alone. The blank box looks like an oversight.
12. **Section pictures can't have a caption.** The persona file says the captions must explain that the *Eight Bars Rest* pictures are closer than the film. The form has no field for that, so it went into the Description.
13. **"Most recent first" doesn't settle ongoing roles.** Walt's volunteer work is his only current role. By the hint it might go first; the persona puts it fourth. I followed the persona.
14. **Appearance and Analytics** are never mentioned in the worksheets. Already on the list.
15. **The Tools advice and the Tools list pull apart.** The worksheet says not to list HTML or CSS; the list offers HTML5 and CSS3. Premiere Pro isn't on the list, and neither is After Effects. Toon Boom Harmony isn't either.
16. **Spelling.** "Colour scheme", "coloured pencil" and "flat-colour" sit beside "color".

## Pages CMS: confusions and gaps

17. **Seven suggested Sections mean a lot of deleting.** Walt used four and three, so seven had to go. Each takes three clicks: menu, Remove item, Remove.
18. **"Search references..."** is the prompt in the Related Artifact lists. It is Pages CMS's wording, and a student may not see that it means "choose your Case Study".
19. **A hint is in the wrong place.** "Delete every entry to hide the Gallery" appears under Caption, where it reads as an instruction about the caption.
20. **The form says the name is shown on "your home page".** The worksheet says every page. The worksheet is right.
21. **The Profile already held "As indicated."** under Area of expertise. I took it for test text and replaced it.
22. **Old-style Pages CMS addresses fail.** Links need `/github/` in them, for example `app.pagescms.org/github/LeMasters/whitman_portfolio/main`. Any guide with the older form will show "Page not found".

## What the finished site shows

23. **My mistake:** *Eight Bars Rest* said "the picture above", but the picture comes after the text. Corrected on the site and in the filled worksheet. The archive still has the original. Nothing in the worksheet tells a student where the picture will fall.
24. **The heading stays on screen and is tall.** In a window about 1020 pixels wide, Walt's name wraps to two lines and the heading covers about a quarter of the height.
25. **Square thumbnails cut the exit signs in half.** The worksheet does warn about this. The other two thumbnails on the home page survive.
26. **The wide card trims the top of Bernice's hair.** Her face and glare are intact.
27. **Not checked:** phone width, Links (Walt has none), Appearance choices, and the worksheet's `/copy` link. I made the copy through Google Drive instead.

## Inconsistencies in Walt's file

28. **He calls himself a 2D animator and leads with a 3D model.** Area of expertise says "2D character animator", the first thing on the page is Bernice, and Maya is last in Tools with "one course". A reviewer would ask about it.
29. **The glove problem isn't in the pictures.** The story turns on a glove hiding Bernice's face. The clay model has no glove at all.
30. **Joe's note isn't on the storyboard.** The text quotes "Lose the phone number"; the picture shows no writing.
31. **The storyboard's alt text was wrong.** It said the mechanic listens in the first panel. He has a hand cupped to his mouth. I rewrote it.
32. **Clothes.** The file gives Bernice a borrowed jersey over her good blouse. The pictures show a button-front vest. I left the clothes out of the text.
33. **How many singers react at once?** The file says "all four looked at once", but only three look; the fourth stops polishing his glasses. I wrote "they all".
34. **A published game with no link.** The file says *Hold My Place* is on itch.io with 212 plays. I wrote only that the team published it. Readers will still look for the button.

## Wild guesses

All in Walt's voice and not in his file. Please check them.

| Where | What I supplied |
|---|---|
| Every Artifact | The tags |
| Bernice, "Who she is" | The gold hoops came later than the body |
| Bernice, "From home plate" | "Next time the camera goes to home plate first" |
| Bernice, "The windup" | A rig is what he would build next |
| Noise, "Forty-three noises" | The four profiles grew out of the invoice drawings |
| Noise, "Joe's notes" | The phone number was taken out |
| *Hold My Place* | Defending the seat with dirty looks was his "first plan" |

**Left out on purpose:** the $350 fee; the woman whose stance Bernice borrows; the 1,200% engagement figure. Walt's file gives reasons for the last two. The first was my call.
