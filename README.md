# mom2026-redirect

`https://mom2026.thebakers.live` (the QR code on the plaque) sends people to the birthday video.

## Change the video link

1. Open `index.html`.
2. Find the line that starts with `<meta http-equiv="refresh"`.
3. Replace the URL after `url=` with the new link, keep the closing `">`.
4. Commit and push. GitHub Pages updates in about a minute.

That is the only place the link lives. `404.html` just sends any other path to the main page.
