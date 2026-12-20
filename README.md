# Daily dose of flowers

A responsive digital bouquet creator with a vintage botanical layout and photorealistic flower photography.

## Run locally
Open `index.html` in a modern browser. For best results, serve this folder with a local static server (for example, VS Code Live Server).

## Included
- Photographic flower choices: daisy, rose, tulip, sunflower, lily, and peony.
- Flower colour selection and three bouquet sizes.
- Wrapping paper, ribbon, and extra-detail choices.
- Personalized letter with recipient, message, sender, and paper style.
- Bouquet preview and shareable URL.
- Recipient view for a shared bouquet.
- Daily flower feature that rotates by calendar day.
- Responsive layout for phones and desktop.

## Notes and limitations
- Flower photos are loaded from Unsplash over the internet and require an internet connection.
- Sharing is currently stateless: bouquet details are encoded in the URL fragment. No account or database is required, but links can be long.
- Anyone with the link can view the bouquet and message. The content is not stored in a public gallery or server database.
- For production, add a database-backed short-link service, abuse reporting, rate limiting, a privacy notice, and a content-removal process.
- Deploy the folder to a static host such as Vercel or Netlify to make it publicly accessible.
