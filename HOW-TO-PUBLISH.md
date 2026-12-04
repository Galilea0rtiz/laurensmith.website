# Lauren's portfolio site: how to put it online (free)

This folder is the whole website: `index.html`, plus an `images` folder.
You don't need any special software. Pick ONE option below.

---

## Option A: GitHub Pages (recommended: free forever, easy to edit in the browser)

Your link will look like **https://YOURNAME.github.io**

1. Make a free account at github.com. Your username becomes part of the link,
   so pick something like `laurensmith` or `laurensmithmarketing`.
2. Click **+** (top right) → **New repository**.
   Name it exactly `YOURUSERNAME.github.io` (for example `laurensmith.github.io`).
   Set it to **Public**, then click **Create repository**.
3. On the next page, click **uploading an existing file**.
   Drag in `index.html` AND the whole `images` folder. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Branch," choose **main** and **/(root)**, then click **Save**.
5. Wait 1–2 minutes and open `https://YOURUSERNAME.github.io`. That's the link for
   applications, your LinkedIn and your résumé.

**To edit text later:** open `index.html` on github.com, click the ✏️ pencil, change the
words, then click **Commit changes**. The site updates in about a minute.
**To swap a photo:** open the `images` folder → **Add file → Upload files**, and upload a
file with the SAME name as the one you're replacing.

---

## Option B: Netlify (fastest to set up, uses drag and drop)

1. Make a free account at netlify.com.
2. Go to **app.netlify.com/drop** and drag this whole folder onto the page.
3. Under **Site configuration → Change site name**, choose a name to get
   `lauren-smith.netlify.app`.

**To update:** open your site → **Deploys**, then drag the updated folder in again.

---

## Adding the photos later
The Behind the Lens section has 5 blank photo frames. To fill them, upload photos to the
`images` folder named `lens-1.jpg` through `lens-5.jpg` (lens-1 is the big one). Each photo
replaces its blank frame automatically. To add frames anywhere else, search `index.html` for
`PHOTO SLOTS` and follow the note there. Names are case-sensitive and must end in `.jpg`.

## Adding the music
1. Name the song `music.mp3` and keep it under 25 MB.
2. In the repository: **Add file → Upload files**, then drag in a folder called `audio` that holds
   `music.mp3`. The file must end up at `audio/music.mp3`.
3. A "Play music" button appears in the bottom-right corner of the site. Browsers never let a site
   start sound on its own, so the visitor has to tap the button once. After that, the music plays
   while they scroll and fades out when they stop.
4. To keep it playing nonstop instead, search `index.html` for `mode:"scroll"` and change it to
   `mode:"background"`.

## Before you send it to recruiters
- **Résumé button:** put your résumé PDF in this folder, named `resume.pdf`. Then, in `index.html`, search
  for `RÉSUMÉ` and follow the one-line note there.
- **Phone number:** I left it off on purpose, because public pages get scraped by spammers.
  Email and LinkedIn are enough for recruiters.
- **More TikToks:** search for `EDIT: add a video` in `index.html`, copy a line, and paste in the new link.
- **Custom domain (optional, ~$12/year):** e.g. laurensmith.co. Both GitHub and Netlify
  let you connect one under the site settings.
