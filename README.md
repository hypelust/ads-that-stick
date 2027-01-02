# Ads That Stick

A skill for Claude that plans, writes and designs social media ads people notice and remember.

Ads That Stick gives Claude 50 ad formats, each with a template and an example, plus a 5 part script and movement rules for short video ads. It covers static images, carousels, stories and reels.

## What it does

- **Asks for a short brief.** It asks what the product is, who it's for, the offer, the real proof you have, where the ad will run and which ads you like.
- **Checks the offer first.** A good ad cannot save a weak offer, so it asks what people get, why they should believe it, how soon and how much work it is.
- **Gets price and timing right.** One true comparison beside the price, a deadline that really ends, and the days when people are ready to begin something.
- **Picks 3 to 5 formats.** It matches formats to your audience: people who don't know you yet, people comparing options, past visitors, or a new launch.
- **Sells the scene, not the feature.** People forget numbers and remember what they can picture, so the ad shows the moment where the product helps.
- **Keeps one idea per ad.** The hook should read in under 2 seconds on a phone, with about 20 words on the image and one call to action.
- **Keeps it true.** Reviews, numbers, prices and deadlines must be real. If proof is missing, Claude asks for it or picks a format that doesn't need it. AI-generated video is never used as proof.
- **Gives you everything per ad.** You get the text on the image, layout, caption, call to action, size, a simple test plan and what to do after the first results.

## The 50 formats

| Group | Formats | Count |
|---|---|---|
| Bold hooks | Censored, The truth, Don't be an idiot, Zero stars, Avoid this, Side effect, Stat headline | 7 |
| Explain it fast | X for X, Venn diagram, Tier list, Let's talk numbers, X signs you, Daily use does X, Whiteboard | 7 |
| Looks like something else | Song playlist, Science article, Email screenshot, Reddit style, WhatsApp text, Breaking news, Receipt, Notification offer, Google search | 9 |
| Interactive or offer | Tap your goals, Quiz, Free ticket, Demographic callout | 4 |
| Visual style and content | Native, Doodle, Cartoon, Recipes, Sourcing, Greenscreen, Partnership carousels, Text on skin, Filling list, Swipe guide, The moment | 11 |
| Promise, compare and surprise | The promise, With and without, Important update, The apology, Not only you, Turned up to ten | 6 |
| True stories, real doubts and real questions | The test, The expensive lesson, Yes, but, In plain sight, How to without, The everyday why | 6 |

The video script goes: result first, problem, product, time-stamped proof, call to action. Two or three effects at most, each with a job. It also writes six different openings to choose from, and checks the music, the pictures and the caption before you post.

## Install

### Claude app (claude.ai and desktop)

1. [Download ads-that-stick.zip](https://github.com/hypelust/ads-that-stick/releases/latest/download/ads-that-stick.zip). There is no need to unzip it.
2. Open **Plugins** (claude.ai/plugins), choose **Add**, then **Upload plugin** (some menus say **Upload skill**), and select the zip.
3. Make sure it's turned on. Claude then uses it on ad tasks by itself, or you can type `/` in a chat and pick it.

Some accounts still show this under Customize instead of Plugins. On Team and Enterprise plans, an owner may need to allow skills first.

### Claude Code

Get the repo, then copy the inner `ads-that-stick` folder (the one with `SKILL.md` in it) into your personal skills folder:

```bash
git clone https://github.com/hypelust/ads-that-stick.git
mkdir -p ~/.claude/skills
cp -r ads-that-stick/ads-that-stick ~/.claude/skills/
```

### Other AI tools

`ads-that-stick/SKILL.md` is plain Markdown. You can paste it into any tool that takes custom instructions.

## How to use

- "Plan 5 ads for my coffee subscription."
- "Write a receipt ad for this offer."
- "Turn this customer review into a WhatsApp style ad."
- "Write a 30 second video ad script for this product."
- "Make a swipe guide people will save about this topic."

## Works well with

- [Smooth Operator](https://github.com/hypelust/smooth-operator), for websites that feel crafted, not generated.
- [SEO Scout](https://github.com/hypelust/seo-scout), for getting found on Google and in AI answers.
- [appCOD](https://github.com/hypelust/appcod), for apps that are safe, fast and hard to break.
- [Boost Your Mac](https://github.com/hypelust/boostyourmac), for a clean and quick Mac without a paid cleaner app.

## License

MIT. See [LICENSE](LICENSE).
