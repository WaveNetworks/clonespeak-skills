---
name: clonespeak-funnels
description: Build, edit and improve video funnels in Clonespeak through its connector. Use whenever someone asks to make, change, copy, review or A/B test a Clonespeak funnel, write the words their AI clone says, branch a funnel on viewers' answers, or read how a funnel is doing (stats, leads, render cost).
---

# Building Clonespeak funnels

Clonespeak turns a person into an AI clone (their face and voice, made from one 45-second recording) and lets them
build **funnels**: a chain of short video pages where the clone talks to a viewer, asks questions, and sends them
on depending on what they answer. You work on the person's own account through the Clonespeak connector. Everything
you do runs as them, through the same checks the app uses.

## The tools

| Tool | What it does |
|---|---|
| `get_guide` | This guide. Call it first if you have not read it. |
| `list_funnels` | Their funnels: id, title, page count, which one is the default (Disclosure) funnel, archived or not. |
| `get_funnel` | One funnel as a **graph** (the format below), with `warnings` the app found. |
| `create_funnel` | A new funnel with a Start page. Returns its graph. |
| `copy_funnel` | A copy of a funnel (a variation to test). Returns the new graph. |
| `save_funnel` | Saves a whole graph. All or nothing: if anything is refused, nothing changes and you get the reason. |
| `start_video_upload` | A one-time address to send an edited video to, for a page (see Editing a page's video). |
| `quote_render` | What making the clone videos would cost, which parts are already made (free) and which would be made. |
| `get_stats` | Visits, conversions and per-page drop-off. |
| `list_leads` | People who reached the end or left their details. |
| `clone_status` | Whether their clone is ready (no funnel can be built before it is). |
| `archive_funnel` / `restore_funnel` | Archive is never deletion; restore brings it back. |
| `list_presentations` / `get_presentation` | Their Presentations (slide decks the clone presents) and one deck's slides: the text on each slide, what the clone says on it, how it shows. |
| `get_slide_picture` | Look at a slide (its design, or the text of a PDF slide). |
| `set_slide_words` | What the clone says on one slide. |
| `add_title_slide` / `add_presenter_slide` | A heading slide in the app's style, or the clone talking full screen, after a slide (0 = first). |
| `set_slide_caption` / `set_presentation_captions` | Captions over one slide, or every slide: off, top or bottom. Free, no new video. |
| `set_slide_show` / `move_slide` / `remove_slide` | Voice over the slide, the clone in a circle (spot 1-8) or full screen; order; take out (restorable). |
| `list_funnel_languages` / `make_funnel_language_copy` / `update_funnel_language_copy` | A funnel's languages (each with its state, videos and the price to translate or update); a translated language version, linked to the original; bring the original's changes over (the person's edits kept). Translating costs a little and you never spend: these return the price and the person presses Translate / Translate changes in the Languages panel. |
| `list_presentation_languages` / `make_presentation_language_copy` / `update_presentation_language_copy` | The same for a presentation: only what the clone says is translated. |
| `get_protected_words` / `set_protected_words` | Names and terms never translated (their company, products). |
| `get_looks` / `make_look` / `get_looks_and_stages` / `set_default_look` / `set_default_stage` | The person's looks (as recorded, polished, one per outfit) and stages (rooms); make a look in an outfit; the default every video uses. Free. |
| `get_video_look` / `set_video_look` | One video's own look and stage: a funnel page (`page_id`) or a presentation (`deck_id`). Free; see Looks and stages. |

**You never spend their money.** Rendering videos is paid; you can build and quote, and the person presses
Render in the app. Tell them the quote and where the button is.

## Working loop

1. `clone_status`. If the clone is not ready, stop and tell them to finish Your 45 in the app.
2. `list_funnels`, then `get_funnel` for the one you work on.
3. Change the graph you got back (keep every id you did not mean to change), then `save_funnel` with the whole thing.
4. Read the returned graph's `warnings` and fix them, then save again.
5. `quote_render`, and tell the person the price and that Render is on the funnel's screen.

Never rebuild a funnel from nothing when editing: unknown ids become new pages, and anything you leave out is
deleted (pages, elements, steps and links you drop are removed on save).

## The graph

```json
{
  "funnel_id": 12, "title": "Book a discovery call",
  "start": 101,            // the page a viewer sees first (a page id)
  "pitch": 0,              // the Cover page id, or 0 (see Cover below)
  "pages": [ { "id": 101, "title": "Start", "x": 80, "y": 200,
               "video_kind": "clone", "script": "Hi {first_name}, ...", "video_url": "",
               "locked": false,
               "elements": [ { "id": 501, "type": "paragraph", "content": "..." },
                             { "id": 502, "type": "button", "label": "Book a call" } ] } ],
  "nodes": [ { "id": 301, "kind": "condition", "title": "Business?", "x": 400, "y": 200,
               "rules": { "var": "need", "op": "eq", "value": "Business" } } ],
  "links": [ { "from": { "kind": "element", "id": 502, "port": "out" },
               "to":   { "kind": "page", "id": 102, "url": "" } } ],
  "variables": [ { "name": "first_name", "fallback": "there", "value": null, "source": "profile" } ]
}
```

New things get a **string id you invent** (`"tmp-intro"`, `"tmp-btn-yes"`); links may use those ids. The saved graph
comes back with real numeric ids: use those from then on.

### Pages
- `video_kind`: `clone` (the clone says `script`), `youtube` (`video_url` is a YouTube link), `external`
  (`video_url` is an https video file), or `none`.
- Give every page a video: `clone` with a `script`, unless the person asks for a text-only page. A page without one is
  marked incomplete on their map, and `quote_render` lists it under `incomplete_pages`. Fix those before you tell them to generate.
- `script` is what the clone **says**. Write it to be spoken: short sentences, natural pauses, 10 to 40 seconds
  per page. Longer pages cost more and lose viewers.
- `shapes` (clone pages): which versions of the video are made. `tall` (the default) is what every viewer sees. `wide` is
  for YouTube and websites, `both` makes two videos: twice the time and up to twice the price. Use `wide` or `both` only when the
  person wants to download a wide video.
- `caption` (clone pages): the words the clone says, shown over the video: `""` (off, the default), `"top"` or
  `"bottom"`. Use `"top"` when something sits at the bottom of the page's video. Free; it never makes the video again.
- `x`, `y` place the card on the canvas. Lay pages out left to right in the order a viewer meets them, about
  320 apart across and 260 apart down, so the person can read the funnel at a glance.

### Editing a page's video
The app makes the clone talk; you can do the editing. Slides, graphics, captions, B-roll, music, several clips in one:
1. `get_funnel`. A clone page whose video is made has `video_src`: download that file (an MP4). No `video_src` means it
   is not made yet, so the person has to press Generate first.
2. Edit it with your own tools. Keep 9:16 for a page (a wide video is cropped or small on a phone), keep the sound, and export **MP4, H.264
   video, AAC sound, with the index at the front** (`ffmpeg ... -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart`).
   At most 200 MB and 15 minutes.
3. `start_video_upload`, then send the file: `curl -T video.mp4 "<upload_url>"`. The answer holds its `video_url`.
4. Set the page to `video_kind: "external"` with that `video_url`, **leave `script` as it is**, and `save_funnel`. To go
   back to the plain clone video, set `video_kind` to `clone` again: with the same script it is already made, so it is free.

Good to know, and worth telling the person:
- An edited video is the same for everyone: `{first_name}` is not said per viewer in it.
- Only edit video of the person themself, and do not change what they say. Keep the words "AI" honest: if the video is
  also posted elsewhere, it must be labelled as AI-made there (editing removes the file's hidden "made with AI" record).
- Someone who copies the funnel gets the script said by their own clone, not this video.
- If you cannot send files from where you run, a YouTube link (`video_kind: "youtube"`) or any direct https MP4 link
  works too. YouTube pages also count what was watched and move on at the end.

### Elements (in page order)
| type | fields | notes |
|---|---|---|
| `paragraph` | `content` | Text under the video. May contain variables. |
| `text_input` | `label`, `var_name`, `input_type` (`text`, `email`, `phone`), `required` | The answer becomes the variable `var_name`. |
| `select` | `label`, `var_name`, `options: [{id, label}]` | Each option can link somewhere. |
| `multiple_choice` | `label`, `var_name`, `multi` (0/1), `options` | A question on the page's form: the answer is kept in `var_name`. The viewer picks and presses Continue; the page's `page_next` `submit` link decides where to go, so to go different ways by the answer, link `submit` to a condition on `var_name`. Its options don't link. |
| `button` | `label` | Links to a page, a step, a website, or Back. **Choices that only take the viewer somewhere ("what would you like to see first?") are buttons, one per place, never a multiple choice** (owner 2026-12-22: "it's odd to show multiple choices as buttons instead of using buttons"). |
| `phone_consent` | none | The US SMS consent checkbox. **Required on any page with a phone input.** |

`var_name`: lowercase letters, digits and `_`, starting with a letter.

### Links (the arrows)
One link per output. Outputs (`from`):
- `{kind: "element", id: <button or option id>, port: "out"}`
- `{kind: "page_next", id: <page id>, port: "out"}`: where the page goes when its video ends.
- `{kind: "page_next", id: <page id>, port: "submit"}`: where the page goes when the viewer sends its form (the player
  shows a Continue button). On a page with questions use this and leave `out` unlinked: linking `out` too moves
  viewers on when the video ends, before they have finished answering.
- `{kind: "node", id: <condition id>, port: "yes" | "no" | "otherwise"}`
- `{kind: "node", id: <A/B split id>, port: "b0" ... "b5"}`: one per branch.

Targets (`to`): `{kind: "page", id}`, `{kind: "node", id}`, `{kind: "external", url: "https://..."}` (a full
https address: a booking page, a checkout, another funnel's link) or `{kind: "back"}` (the page they came from).
**Book a call with me**: link the button to `{kind: "external", url: "https://clonespeak.com/clonespeak/f/?book=1"}`, never
to the person's own scheduler address. The player opens the funnel owner's saved booking link (Profile › My booking link:
Lunacal, Zoom Scheduler, Calendly...), so copies of the funnel book calls with whoever owns the copy. Until the owner has
saved one, viewers don't see that button: tell the person to add their booking link.
**My Clonespeak referral link**: `{kind: "external", url: "https://clonespeak.com/clonespeak/f/?invite=1"}`. The player
swaps in the funnel owner's own invite link (sign-ups make a clone and join their Circle); copies use their owner's.
**Pictures**: an element `{type: "image", content: "<picture address>", label: "<what it shows>"}`. Only pictures the
person added in the app (addresses like `https://clonespeak.com/clonespeak/f/?img=...`) are kept; any other address is
dropped on save. You can't upload one: keep the ones already there, or ask the person to add the picture in the app.
**My original recording** as a page's video: `video_kind: "external"`, `video_url: "https://clonespeak.com/clonespeak/f/?real=me"`.
The player plays the funnel owner's own Your 45 recording, labelled as the real person, not AI; copies play their owner's.
Loops are allowed. Every button and option should lead somewhere: an unlinked one is a warning and a dead end
for the viewer.

### Steps (nodes)
- **Condition**: `rules: {var, op, value}` with `op` one of `eq`, `neq`, `gt`, `lt`, `contains`, `empty`.
  Outputs `yes`, `no`, `otherwise`. Use it for multi-answer questions, numbers ("budget gt 5000"), or a variable
  from earlier pages. A single-answer question does not need one: link its options directly.
- **A/B split**: `rules: {weights: [50, 50]}` (2 to 6 branches, whole numbers). Viewers are sent at random by
  weight; compare branches with `get_stats`.
- **Note**: `kind: "note"`, `title`, `rules: {text, label, url, color, shape, w, h}`. Words on the map for anyone it is shared with (the
  shared map shows them), never part of the viewer's path: no links in or out. `url` is the referral stand-in
  (`…/f/?invite=1`), the booking stand-in (`…/f/?book=1`) or an `https://` address; `label` is the button's words.
  Use notes to sell what the funnel does and send people to sign up under the owner's link.
  `color` is the sticky-note paper: yellow, pink, green, blue or orange (empty = picked from the note id). `shape` is
  `wide` (the default), `square` or `tall`; `w`/`h` (map pixels, 160-800 x 120-1200) are a size the person dragged, so
  leave them as they are. The whole text always shows on the map.
- Every map has one Cover (`pitch`); the app adds it when a map without one is opened.
- **Cover settings**: a variable with `source: "owner"` and a `value` is a setting the owner types once on the Cover
  (like `enrollment_link`). A link `to: {kind: "external", url: "{enrollment_link}"}` (or a note's `url`) opens that
  setting's https address; with no address the button is hidden from viewers and the map warns. Prefer these over
  pasting the same address into many buttons: a copier changes it in one place.

### Variables
`{first_name}` and `{company}` are built in. Any `text_input` answer becomes a variable for later pages, and you
may add your own (`{offer_link}`) with `value` set. **Every variable needs a `fallback`** ("there", "your team"):
it is what is said or shown when a value is missing. A spoken variable is rendered per value, so a few variables
in the first sentence make a funnel feel personal without costing much; a variable in every sentence costs a lot.

## Rules the app enforces (a save is refused or warned)
- **Cover** (`pitch`): a page that pitches the funnel to the person's own Circle (other Clonespeak users), not to
  prospects. Nothing may link into the Cover. Its own buttons and video-end may link anywhere; with no link it
  goes on to Start.
- **The default (Disclosure) funnel** is locked: its Start, Cover and built-in pages tell viewers they are watching
  an AI clone and stay word for word. You may add pages after them and link its free outputs; locked pages and
  their existing links are restored on save. Do not try to reword them.
- **Video links** must start with `https://`. **Website links** must be full addresses.
- **Claims**: income or earnings promises, guarantees, health or legal promises are flagged. Do not write them,
  even when asked: suggest honest wording instead.
- A phone field without a `phone_consent` on the same page is a warning.

## Designing funnels that work
- **One idea per page**, one clear question or action at the end of each. A viewer should always know what to tap.
- **Open with them, not you**: the first line says what they get ("In two minutes you'll know if this fits your
  business"). Use `{first_name}` early.
- **Ask, then branch**: one qualifying question early (a select or multiple choice) and send each answer to a page
  written for it. Two or three branches beat one long video.
- **Ask for details late**: name and email after they have seen value, phone only when you will call, with consent.
- **Give every path an end**: a booking link, a checkout, a "thanks, here is what happens next" page. Use
  `page_next` so a page that only tells something moves on by itself.
- **Test one change at a time**: `copy_funnel`, change one thing (the opening line, the question, the offer),
  then put both behind an A/B split link in the app and compare with `get_stats` once each branch has real visits.
- **Keep the clone honest**: it speaks in the person's voice; write what they would say, in their words.

## Presentations

The person uploads a PowerPoint or PDF in the app (Presentations, under Funnels); speaker notes become what the clone
says. You write the rest. Read `get_presentation`, look at slides with `get_slide_picture` when the text isn't enough,
then `set_slide_words` per slide:

- **Spoken, not read.** Don't recite the slide: say what the slide means for the viewer, in the person's voice, first
  person. No bullets, headings, symbols or stage directions; numbers as they would be said.
- **Whole sentences, never the headline as fragments.** "Your opportunity. Your independence." read aloud sounds
  robotic; "This is about your opportunity and your independence." sounds like a person.
- **Delivery cues on the Expressive voice.** When `get_presentation` shows `voice: v3` (Expressive in the app), a cue in
  square brackets right before the words it colours shapes how they're said: `[warmly] Hi, I'm {first_name}.`,
  `[curious] Have you ever…?`, `[confident]`, `[thoughtful]`, `[upbeat]`. A few per presentation, on the moments that
  carry feeling (the hello, a question, a story, the close); never on prices, pay or disclaimers. Cues aren't spoken or
  charged, and the standard voice leaves them out.
- **Short.** About 2.5 words a second; most slides one to four sentences. A dense slide gets its one point, not all of it.
  New speech is paid when the person makes the video, so length is their money. Voice-over slides cost a quarter of
  talking ones (circle, presenter): keep the clone talking where it earns attention, like the opening and close.
- **An opening that earns attention:** who they are and what the viewer gets, in two or three sentences
  (`add_title_slide` at 0, or `add_presenter_slide` for a personal hello). A close with one clear next step.
- **Wildcards for anything about the presenter.** Write `{first_name}`, `{last_name}`, `{full_name}` or `{company}`
  (or `{{first_name}}`), never their actual name: "Hi, I'm {first_name}". The app fills them from the presenter's
  Profile (with how their name is said) when the video is made, so the same deck works for anyone it is shared with.
  Here they mean the PRESENTER; in a funnel `{first_name}` is the viewer. Any other `{name}` is refused, and
  `get_presentation` lists `wildcard_problems` (unknown, or empty in Profile) that stop Make video.
  For the VIEWER use `{viewer_first_name}` and `{viewer_company}`: the one video says a fallback ("there", "your
  business", or your own: `{viewer_first_name|friend}`), and videos made for each viewer will say theirs. Write them so
  the fallback reads naturally ("Hi {viewer_first_name}" → "Hi there").
- **Clear every claim warning.** `get_presentation` (and every `set_slide_words` reply) lists each slide's `claims`:
  income figures, "everyone gets this" wording, guarantees, health or legal outcomes, testimonials, false urgency.
  `warn` = rewrite it using its `fix`; `note` = acceptable because a disclosure is in the words or printed on the slide,
  so keep that disclosure beside the figure. Funnels get the same checker in `warnings`. Tell the person which you left.
- **Facts only from the deck or the person.** Never add claims, earnings, prices or guarantees that are not on a slide;
  regulated offers (insurance, legal, financial, income) especially.
- **Captions.** Each slide has `caption`: off (`""`), `top` or `bottom`. Bottom suits most slides; put `top` on a slide
  with a disclosure, footnote or figures along its bottom edge (look with `get_slide_picture`). Captions are shown over
  the video and change without making it again.
- Making the video is the person's: tell them the price `get_presentation` shows and that they press **Make video**.

## Looks and stages
A look is the person: polish and clothes, named for the outfit. The room behind them is a stage, never part of a look.
Outfits are single pieces anyone can pick (never chosen by gender); the picture keeps their face, hair and build so it fits
them. Their own clothes, polished, is always there; other outfits need them to have said they are 18 or older. Make one
with `make_look` (free, about a minute), then use it as the default or for one video.
Every video uses the person's **default** look and stage (set on the Clone page, or with `set_default_look` /
`set_default_stage`) unless it picks its own. To change just one video, `get_video_look` with the page's numeric id from
`get_funnel` (or the presentation's `deck_id`), then `set_video_look` with a `look_id` from it (0 = the default look) and
a `stage` (a slug, `""` = no stage, `"-"` = the default stage). Choosing is free. The video is made in its new look when
the person presses Generate (funnel) or Make video (presentation), which is paid as usual; until then the video it has
keeps playing, and going back to a look used before plays what was made in it. A look on a stage that was never made
takes about 4 minutes first (`pending`: Generate waits for it) and counts toward a few new stages a day. Tell the person
where to press and that nothing is charged until they do. The toolbar under each video in the app does the same.

## Other languages
When the person wants a funnel or presentation in another language (Spanish today), it becomes a language version of the
same funnel, not a separate funnel: they see every version and its state in the Languages panel on the map or the
presentation. Check `get_protected_words` first and add their company and product names if missing. Then
`list_funnel_languages` / `list_presentation_languages` gives each language's state and the price to translate or update.
Translating costs a little from their balance and you cannot spend money: tell them the price and that they press
Translate (or Translate changes) in the Languages panel. When the price is 0 (nothing new to translate) `make_..._language_copy`
makes it for them. A subscriber gets the creator's languages on their own (free); a locked subscriber can't translate,
so the creator makes the language. Always tell them translations are made by AI and a native speaker should review each one before they use it. Read a version back (`get_funnel` / `get_presentation`) and fix anything that reads
oddly with `save_funnel` / `set_slide_words`. Videos for a version are theirs to make: tell them the price and that they
press Generate or Make video in it.

## Talking to the person
Say what you built in plain words (the pages, what each answer leads to), the warnings you fixed, the render price,
and what they press next. Do not paste the graph at them.
