# robxbridges.com

Portfolio site for Rob Bridges. The pages are a static Astro site. The works themselves live in one file: `references/links.md`.

## Run it locally

```bash
npm install
npm run dev
```

Open http://localhost:4321

## Change the works

Edit `references/links.md`. The notes at the top of that file explain how to add a track, a film, a credit, or a social link.

Then check the file before you publish:

```bash
npm test
npm run build
```

`npm test` fails when a line in `references/links.md` is incomplete or points at the wrong kind of page. A film must be a YouTube or Vimeo link, and a Vimeo film needs a `poster` still. A Chinese Dictionary piece must be an Instagram post with a still and a clip. Aryk stays first.

## Fonts

Two lines at the top of `src/styles/global.css` choose the fonts: `--font-display` for headings and `--font-ui` for everything else. Both are Outfit for now, and the name on the home page uses `--font-display`. To try another font, install it from Fontsource (for example `npm install @fontsource/manrope`), import its weights in `src/layouts/Base.astro`, and change those lines.

## Home video

The home background is `public/videos/home.mp4`, a silent loop that plays as soon as the page opens. `public/images/home-poster.jpg` is its first frame. It shows while the video loads, and instead of the video for visitors whose device asks for less motion.

To use another video, keep the same file names. Shrink it first, because a large file makes the home page slow and `npm test` fails above 12MB. This command makes a 1280-wide, silent copy and its poster:

```sh
ffmpeg -i new.mp4 -an -vf scale=1280:-2 -c:v libx264 -preset slow -crf 31 -pix_fmt yuv420p -movflags +faststart public/videos/home.mp4
ffmpeg -i public/videos/home.mp4 -frames:v 1 -q:v 4 public/images/home-poster.jpg
```

In HandBrake the same settings are: H.264, 1280 wide, Constant Quality 31, no audio track, "Web Optimized" on.

## Music

The music page plays every release under Music in `references/links.md`, in that order. Each release is a heading, then the Bandcamp link, the player number, and the cover file in `public/images/covers/`. A single is just those three lines. An album lists its tracks under them. A track with a video uses a YouTube link and an indented `player` line. A track without a video is the title, then that `player` line. The site does not draw a player for each track, but the weekly check asks Bandcamp about every one, so a track pulled from an album is noticed. `Credit` shows above the player on that release. A cover should be about 800 pixels on the long side. A much larger file fails `npm test`.

The large cover is the release in view, with its name above it. Bandcamp’s player sits on the right, joined to the cover by a small gap at any window size, and on a phone it sits under the cover. The play button on that player starts the music, and the timeline and track times stay in the player. The release name inside the player links to its Bandcamp page. Under the cover, Previous, the counter (such as 01 / 20), and Next sit over a row of small covers for every release. The lit one is in view and slides to the middle of the row. Each end of the row fades to dark while there are more covers that way. Choosing a small cover moves to that release. While Bandcamp’s player loads, a dark outline of its track list holds that space, so the list never flashes white. On the page’s first load the outline covers the top of the player too. It lifts on its own after 8 seconds at most. If it has not loaded after 8 seconds, a Listen on Bandcamp link takes its place. A release taken down on Bandcamp gets a gray “Not available right now :(” panel instead of Bandcamp’s white “Sorry” box. The site asks Bandcamp about every player while it builds, so this needs no editing (see Publish). With a mouse or trackpad, scrolling over the large cover moves one release at a time. Anywhere else, the page scrolls as usual. Previous, Next, and the left and right arrow keys also move one release. On a phone, a sideways swipe on the cover moves one release. A track with a video shows its still under the player. Pressing it opens the video over the page.

The small covers are made from the large ones by `scripts/make-thumbs.ts`. It runs by itself before `npm run dev` and `npm run build`, so there is nothing extra to do when you add a cover.

## Films

The films page shows every film under Films in `references/links.md`, in that order. A film is a YouTube or Vimeo link. Each film is a still with a Play button, and nothing plays until the visitor presses it. Starting a second film pauses the first. A YouTube link's `t=` time (or `#t=90s` at the end of a Vimeo link) sets where the film starts. Vimeo gives no still from a link, so a Vimeo film needs an indented `poster` line pointing at a 16:9 JPG in `public/images/films/`, such as `public/images/films/aryk.jpg`. A YouTube film uses YouTube's still unless it has a `poster` line too. Under each film are its title, then the indented `year`, `summary`, and `credits` lines when they are there, and a link to the film on YouTube or Vimeo.

Chinese Dictionary pieces follow the films as small squares, three across (two on a phone). The `Year` and `Summary` lines under the Chinese Dictionary heading describe the whole group. An `Instagram` line there, the Instagram post for Night (the piece in the permanent installation at Hong Kong airport), adds an Instagram link under that description. A piece needs an Instagram post link, a `poster` line such as `public/films/flow.jpg`, and a `video` line such as `public/films/flow.mp4`. Pressing a square plays the clip over the page at once, with an Instagram link under it. Close, Escape, or a click outside it closes it.

The clips live on this site, so nothing waits on Instagram. A clip downloads only when someone presses its square.

### Add or replace a clip

1. Install ffmpeg once (Mac: `brew install ffmpeg`, Ubuntu: `sudo apt install ffmpeg`).
2. Run `scripts/encode-video.sh path/to/original.mov flow` (any video file works; `flow` is the short name).
3. That makes `public/films/flow.mp4`, about 2–6 MB, and a still `public/films/flow.jpg` if there isn't one yet. Swap in a nicer still any time, but keep it the same shape as the clip.
4. Add the piece to `references/links.md`:

   ```
   - Flow: https://www.instagram.com/p/DGVfSDux34g/
     - poster: public/films/flow.jpg
     - video: public/films/flow.mp4
   ```

`npm test` fails if a clip is missing, too heavy to stream smoothly (over 2.6 Mbps or 25 MB), or not made with the script.

## Collaborations and about

Collaborations are the bullets under Collaborations in `references/links.md`, newest first. Each one is a name and an https link. `project`, `role`, and `year` are optional indented lines. They show under the name. An indented `cover` line (a square picture about 800 pixels wide, saved in `public/images/collabs/`) shows the record beside the words. An indented `player` line, the Bandcamp track number (Share / Embed on the track's Bandcamp page, the number after `track=`), puts a player in that row. It works like the Music player: a gray outline while it loads, a Listen on Bandcamp link if it has not loaded after 8 seconds, and a gray panel if Bandcamp has taken the track down. An indented `instagram` line adds an Instagram link under it. An empty section leaves one line on the page: selected work with others will be listed here.

The bio is the paragraphs under About. A blank line starts a new paragraph. Those words, and the contact form, sit at the bottom of every page. A photo is one bullet, `Photo: public/images/about.jpg`, and that file has to exist. Until the paragraphs are written, the About heading is there on its own.

To link a work from the bio, put its exact title in square brackets: `[Aryk!]` jumps to Aryk! on the Films page, and `[LUNA EP]` opens that release on the Music page. To show other words, add the title after them in round brackets: `[his duo](not/local)`. Films, releases, tracks, collaborations, and the pages `Music`, `Films`, and `Collaborations` all work. `[music videos](LUNA EP videos)` goes straight to that release's video stills, and so does a track that has a video. A link to another site is `[words](https://...)` and opens in a new tab. A name that matches nothing fails `npm test` and names the link, so a typo never goes live.

## Publish

Edit `references/links.md`. Commit, then push `main`.

GitHub runs the checks. The live site changes only when they pass.

A red check means a line in the catalog is incomplete, or the build failed. On your machine, run `npm test` and `npm run build`, fix the file, and push again.

The contact form emails robbridgesmusic@gmail.com through Resend (resend.com), from `contact@robxbridges.com`. Hitting Reply answers the visitor. The address lives in `api/contact.ts` and must match the Site `Email` in `references/links.md` (a test checks). The form only sends on the live site, or locally with `vercel dev`; `npm run dev` shows "That did not send". See _Contact form email_ below for the one-time setup.

### When a release disappears from Bandcamp

Every Monday GitHub rebuilds and republishes the site on its own, so a release that has been taken down on Bandcamp switches to the gray “Not available right now :(” panel. That run then fails, and GitHub emails about it, naming the release. Fix its line in `references/links.md` or remove that release, then publish as usual. To check by hand, run `npm run check-players`. If Bandcamp cannot be reached, the build treats every player as fine and still publishes.

GitHub pauses the Monday run after 60 days with no pushes to the repo. Its Actions tab shows a button to turn it back on.

## First-time host setup

Do this once. The publisher is GitHub Actions, on a Vercel Hobby project.

1. From this folder, run `npx vercel@64.5.0 link`. Sign in, pick your account, and create a project. Leave Git unconnected. If Vercel later shows a repository under Project, Settings, Git, disconnect it.
2. Open `.vercel/project.json`. It has `orgId` and `projectId`. That folder stays off git.
3. In Vercel, open Account Settings, Tokens, and create a token. Copy it once.
4. On GitHub, open BrunoPosa/robxbridges.com, then Settings, Secrets and variables, Actions. Add three repository secrets:
   - `VERCEL_TOKEN` is the token.
   - `VERCEL_ORG_ID` is `orgId`.
   - `VERCEL_PROJECT_ID` is `projectId`.

The next push to `main` publishes the site. Until those three secrets exist, the checks still run and the publish step skips.

## Contact form email

Done once, by whoever owns the Resend account.

1. Sign up at resend.com. Under Domains, add `robxbridges.com` and add the DNS records it shows at the registrar. Wait until it says Verified.
2. Under API Keys, create a key with "Sending access" for that domain.
3. In the Vercel project, Settings, Environment Variables: add `RESEND_API_KEY` with that key, for Production. Then redeploy (push, or re-run the GitHub action).

Free tier: 3,000 emails a month, 100 a day.

## Domain

Register `robxbridges.com`. In the Vercel project, open Domains and add that name. At the registrar, add the DNS records Vercel shows.

Until that domain is attached, the pages ask search engines not to index the site. After it is, delete the robots meta tag in `src/layouts/Base.astro` and change `public/robots.txt` back to `Allow: /`.

## Moving the site to Rob later

In Vercel, transfer the project to Rob's account. Or have Rob create a project and replace the three GitHub secrets with his. The GitHub repo can move to his account the same way.
