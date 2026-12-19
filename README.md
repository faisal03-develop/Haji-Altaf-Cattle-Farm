# Haji Altaf Cattle Farm website

A static website (plain HTML, no build step) for Haji Altaf Cattle Farm, Vehari.

## Pages
- `index.html`: home page
- `privacy.html`: Privacy Policy (served at `/privacy`)
- `terms.html`: Terms of Service (served at `/terms`)
- `img/`: photos and logo
- `vercel.json`: turns on clean URLs, so `/privacy.html` is served as `/privacy`

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Leave Framework Preset as **Other**, with no build command and no output directory. Click **Deploy**.

## Google OAuth consent screen
- Application home page: `https://<your-domain>/`
- Privacy policy: `https://<your-domain>/privacy`
- Terms of service: `https://<your-domain>/terms`
- Add your Vercel domain under **Authorised domains**.

## Still to fill in
Search the HTML files for `[` to find these:
- `[STREET / VILLAGE]`: farm address (index.html, 2 places)
- `[PHONE NUMBER]` and `tel:[PHONE]`: phone number (index.html, terms.html)
- `[FOUNDER NAME]`: in the "Our story" section
- `[000]` goats on farm and `[00]` acres of land: the stats in "Our story"
- The WhatsApp buttons link to `#contact`. Change them to `https://wa.me/92XXXXXXXXXX` once the number is set.
