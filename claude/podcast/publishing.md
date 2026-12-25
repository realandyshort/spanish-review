# Publishing the podcast to Overcast

Each episode goes to Andy's Overcast through an RSS feed hosted on a free GitHub Pages site.

- GitHub user: realandyshort. Repository: `spanish-review` (public). Created 2026-11-12, Pages on, deploy from branch `main`, root.
- Feed address (Andy confirmed it works in Overcast on 2026-11-12): `https://realandyshort.github.io/spanish-review/feed.xml`
- Repo layout: `feed.xml` at the root, MP3s in `episodes/` named `YYYY-MM-DD.mp3`, tools in `tools/`. `tools/build_feed.py` (copy here as `claude/podcast/build_feed.py`) rebuilds `feed.xml` from every MP3 in `episodes/`; the episode title comes from the MP3 title tag, the date from the file name.

## To publish an episode
1. Get push access to `realandyshort/spanish-review` (if the session has an add_repo style tool, request the repo with push access), then clone it.
2. Copy the new MP3 to `episodes/<date>.mp3`, copy the episode JSON to `tools/episodes/`, run `python3 tools/build_feed.py` from the repo root, commit, push to `main`.
3. Check `https://realandyshort.github.io/spanish-review/feed.xml` lists the new episode a minute or two later.
4. Add a line to the log below.

Andy wants this automated. He does not want to upload files by hand each week.

## History
- 2026-11-12: the Cowork session that built episode 1 could not push. First it had no linked GitHub account; after Andy linked it, the error became "GitHub access to this repository is not enabled for this session" and that session had no tool to attach a repo. Andy uploaded the first files by hand through GitHub's web page.
- 2026-11-12: a Friday scheduled task was created to build and publish weekly. Whether a scheduled session can push is unproven until its first run.
- 2026-11-12: first run of the Cowork scheduled task. It built episode 2 but could not push. Cloning worked (the repo is public). `git push origin main` failed with: "remote: access denied by the git proxy: realandyshort/spanish-review is not in this session's authorized repository set, so the proxy will not inject a credential for it. To fix, add the repository to the session's sources." (HTTP 403). The session had no tool for adding a repository; three tool searches found none. So a scheduled session cannot push unless the repository is added to the scheduled task's sources when the task is set up. The MP3 and rebuilt feed.xml were sent to Andy as files to upload by hand. Note for the next run: if 2026-11-12.mp3 is missing from the repo's `episodes/` folder, Andy has not uploaded it yet; the episode JSON is in the project and the MP3 can be rebuilt from it.

## Published episodes (keep this current; it prevents repeats)
| File | Covers session dates | Recap drawn from | Published |
|---|---|---|---|
| episodes/2026-11-10.mp3 | 2026-11-10 | 2026-11-06 | 2026-11-12, by hand |
| episodes/2026-11-12.mp3 | 2026-11-06 | 2026-11-03 (travel and restaurant items) | 2026-11-12, by hand (Claude Code session pushed it) |
| episodes/2026-11-13.mp3 | none (general review of all lessons, per Andy's note) | routine and reflexives (09-24, 10-06), about me, school and work, dogs (10-14, 10-21), body and pain (10-14), food, restaurant, time, numbers, moods, ganas (11-03), fear of heights (10-22); grammar: ser vs estar, gustar, noun gender, command plus pronoun, ir a + infinitive; drills: hacer preterite, acostarse present | 2026-11-13, by scheduled task |
| episodes/2026-11-20.mp3 | 2026-11-19 (weather, describing things, wedding trip, work and tech, pets; direct object pronouns lo, la, los, las; drills: enviar and explicar present, llover) | seasons and weather (11-03), buen clima (09-24), travel: reservar, probar comida local (undated travel set, 11-03), bike theft (10-06), decir preterite (11-10) | 2026-11-20, by scheduled task |
| episodes/2026-11-27.mp3 | none (no sessions this week; whole episode is a general review) | family and describing people (10-14, 10-21, 11-03), fruits and vegetables (11-03), fun rides and scuba (10-14, 10-22), jobs (10-14, 10-21), phrases and slang (11-03, 11-06), driving (11-06); grammar: imperfect vs preterite (tenía, estaba, manejé); drills: tener imperfect, dormirse preterite, gritar present; short look back at 11-19 (boda, ahorrar dinero, las tengo) | 2026-11-27, by scheduled task |
| episodes/2026-12-07.mp3 | none (no sessions this week; whole episode is a general review; run on Monday 12-07 because the Friday 12-04 run did not produce an episode) | days and dates, frequency words, table settings, tastes (11-03), surgery and recovery, dog escapes (10-21), home things: candado, bolsillos (10-06 and home set); grammar: big numbers (cien vs ciento, mil, un millón); drills: perder and conocer preterite (11-03), levantarse preterite (10-22); short look back at 11-10 (avena, playera, echarle la culpa) | 2026-12-07, by scheduled task |
| episodes/2026-12-11.mp3 | none (no sessions this week; whole episode is a general review) | telling time, months and dates, drinks, restaurant requests and ordering (11-03), travel survival questions, places and activities (undated travel set, 11-03), elections and government (11-03, 11-06), volcanoes (10-22); grammar: diminutives (mantita, pizzita, postrecito); drills: pedir and traer present, ir preterite (11-06); short look back at 11-06 (peligroso, el problema, dejar en paz) | 2026-12-11, by scheduled task |
| episodes/2026-12-18.mp3 | none (no sessions this week; whole episode is a general review) | intro questions, trip plans, travel places (undated intro and travel sets), work and tech (09-24, 10-14, 10-21, 10-22), rescuing Papa (10-14), aches and pains (10-14, 10-21), home (10-06, 10-14, 10-21), feelings (10-06, 10-21); grammar: word order with nunca, casi nunca, a veces (10-06); drills: encontrar and pagar preterite, doler present (10-14); short look back at 11-19 (ocupado, renunciar, las tengo) | 2026-12-18, by scheduled task |
| episodes/2026-12-25.mp3 | none (no sessions this week; whole episode is a general review) | morning routine and grooming reflexives (undated routine set, 09-24, 11-03), routine in the past (10-22), school levels and homework (10-14, 10-21), hunger, thirst, hacer el súper, legumes (11-03), numbers 35 to 70 (11-03), tener ganas and sin ganas (11-03); grammar: pronoun placement with two verbs (voy a levantarme, me voy a levantar, antes de acostarme); drills: despertarse and poder present (11-03), dormir preterite (10-22); short look back at 11-10 (uno que otro, débil, yo le dije) | 2026-12-25, by scheduled task |

## Automation since 2026-11-12 (current setup)
- The Cowork scheduled task is paused. Publishing now runs as a **Claude Code scheduled task on Andy's Mac mini** (task id `spanish-review-weekly`, Fridays 8:05am Pacific). It works in the local clone `~/Developer/spanish-review` and pushes with the GitHub login in the Mac's keychain, so no repo-access step is needed.
- The voices and engine are installed once on the mini at `tools/tts/` (gitignored). Engine is sherpa-onnx **v1.13.8**; v2.x removed the built-in phonemizer that `make_episode.py` uses, so do not upgrade it.
- Vocab lives in this repo under `claude/anki/`. Each run also copies any new `spanish_anki_*.csv` from `~/Downloads` into `claude/anki/` before deciding what to build.
- Two feeds: `feed.xml` (audio, Overcast) and `feed-video.xml` (captioned MP4, Apple Podcasts: `https://realandyshort.github.io/spanish-review/feed-video.xml`). `tools/build_feed.py` writes both. Each run builds the MP3 and the MP4. Video episode IDs include a short hash of the MP4, so a re-rendered video shows up as a fresh episode in Apple Podcasts (the app otherwise keeps the copy it already fetched).
- Every Friday an episode is built: that week's sessions (CSVs dated in the past 7 days) plus a general review of older material. The table above records what each episode covered so reviews rotate instead of repeating. After publishing, the run adds a row to the table.

## Next episode plan (the run follows this, then deletes the note)
