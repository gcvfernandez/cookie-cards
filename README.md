# Cookie's Cards

A collectible-card gift app: tap a printed card with your phone and open one new memory of Cookie each day.

This is a personal project, made as a gift for family and friends, so everyone can relive memories of Cookie, one card at a time.

Every memory (a photo or a short video) becomes a card. The front is a cartoon version drawn by Gemini, and the back is the real photo or video. Friends and family tap the NFC sticker on a printed card, enter their name and a 3-digit PIN once, and then collect one random card a day until they've found them all. Series 1 has 64.

## How it works

- **Tap to open:** the NFC sticker points to the app. No install and no account, just a name and a 3-digit PIN the phone remembers.
- **One card a day:** each person gets one random card per day (Manila time), never a duplicate, until the collection is complete.
- **Two card types:** photos become cards with a cartoon front; videos become shiny cards with the real video on the back.
- **Admin studio** at `/admin`: upload memories, let Gemini draw the cartoon and suggest a title, review or regenerate, then publish to the pool.
- **A real printed card:** a two-sided print with the NFC sticker spot, instructions and a 64-box checklist (see Reference materials below).

**Tech:** Node 20 · Express · PostgreSQL · Gemini (image and text) · Railway with a persistent volume for media · NFC (NTAG213/215)

## Run it on Railway

1. **New project → Deploy from GitHub repo** and pick this repo. Railway detects Node and runs `npm start`.
2. **Add a PostgreSQL database** to the project, then on the app service add the variable `DATABASE_URL` referencing the database's `DATABASE_URL`.
3. **Add a volume** to the app service, mounted at `/data`. This keeps the photos and videos across deploys.
4. **Set these variables** on the app service:

   | Variable | Value |
   | --- | --- |
   | `MEDIA_DIR` | `/data` |
   | `ADMIN_PASSWORD` | a long password only you know |
   | `GEMINI_API_KEY` | your Gemini API key (see below) |

   Optional: `APP_TIMEZONE` (default `Asia/Manila`), `GEMINI_IMAGE_MODEL` (default `gemini-3.1-flash-image`), `GEMINI_TEXT_MODEL` (default `gemini-3.8-flash`).
5. **Generate a domain** under the service's Settings → Networking. That address is what the NFC tag points to.

## Getting the Gemini API key

1. Open Google AI Studio (aistudio.google.com) signed in with the Google account that owns your GCP project.
2. Choose **Get API key → Create API key** and select your GCP project.
3. Image generation needs billing enabled on that project.
4. Paste the key into Railway as `GEMINI_API_KEY`. Never put it in the code or the repo.

## Adding memories

Open `https://<your-domain>/admin`, sign in with `ADMIN_PASSWORD`, and upload photos and videos. Each one is drawn as a cartoon and titled, then waits as a draft. Edit the title or date, ask for a new cartoon if you don't like it, and press **Publish** to put it in the pool.

Videos: MP4 (H.264) plays on every phone. Upload from a browser that can play the file, because the cartoon is drawn from a still frame taken in the browser.

## Writing the NFC tag

Use any NFC writer app (for example "NFC Tools"), choose **Write → Add a record → URL**, enter `https://<your-domain>/`, and hold the tag to the phone. NTAG213/215 stickers work with both iPhone and Android.

## Run locally

```
npm install
DATABASE_URL=postgres://localhost/ctc ADMIN_PASSWORD=dev npm start
```

## Reference materials

| File | What it is |
| --- | --- |
| [`docs/cookies-cards-ad-v2.mp4`](docs/cookies-cards-ad-v2.mp4) | The 30-second intro video, original quality (1080×1920). The app plays a smaller copy of it, `public/intro.mp4`, on the landing page. |
| [`docs/cookie-card-print.pdf`](docs/cookie-card-print.pdf) | The printable two-sided card that carries the NFC sticker (about 100 × 200 mm). |

| Front | Back |
| --- | --- |
| ![Front of the printed card](docs/cookie-card-print-1.png) | ![Back of the printed card](docs/cookie-card-print-2.png) |

**Printed card.** The front marks where the NFC sticker goes ("Tap your phone here"). The back explains the three steps, the two card types, and has a 64-box checklist for Series 1. The footer prints the app's address for phones without NFC, so reprint the card if the domain ever changes.

**Replacing the intro video.** Put the new original in `docs/`, then make the web copy and its poster frame:

```
ffmpeg -i docs/NEW.mp4 -vf scale=720:-2 -c:v libx264 -crf 25 -preset slow -pix_fmt yuv420p -c:a aac -b:a 112k -movflags +faststart public/intro.mp4
ffmpeg -ss 9 -i public/intro.mp4 -frames:v 1 -q:v 4 public/intro.jpg
```
