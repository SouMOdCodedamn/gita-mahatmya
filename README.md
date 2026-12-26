# Gītā-māhātmyam

The seven verses of the Gītā-māhātmyam by Śrī Ādi Śaṅkarācārya as a video page in English, Hindi and Gujarati.

**[Watch it live](https://soumodcodedamn.github.io/gita-mahatmya/)** · [हिन्दी](https://soumodcodedamn.github.io/gita-mahatmya/#hindi) · [ગુજરાતી](https://soumodcodedamn.github.io/gita-mahatmya/#gujarati)

![The page: a language switch, the seven verses, and the video](docs/screenshot.png)

## What it does

- One page with a separate film for each language
- Switch language with one tap, or link straight to one with `#hindi` or `#gujarati`
- Tap a verse to jump to it in the video

## Run it

```bash
git clone https://github.com/SouMOdCodedamn/gita-mahatmya.git
cd gita-mahatmya
npx serve
```

The download is about 90 MB because the three videos are part of the repository.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The whole page: design, verse list and player |
| `videos/` | One MP4 for each language |
| `posters/` | The picture shown before each video starts |

It is hosted on GitHub Pages: a push to `main` updates the live page.
