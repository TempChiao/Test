# tianxiao.uk starter site

This folder contains a simple static website starter:

- `index.html`: the page content
- `styles.css`: the design and layout

## Easiest way to publish for free

Use GitHub Pages.

1. Create a public GitHub repository.
2. Upload `index.html` and `styles.css`.
3. In the repository settings, turn on `Pages`.
4. Add your custom domain in GitHub Pages settings:
   `tianxiao.uk`
5. In IONOS DNS, add these records for the root domain:

- Type `A`, host `@`, value `185.199.108.153`
- Type `A`, host `@`, value `185.199.109.153`
- Type `A`, host `@`, value `185.199.110.153`
- Type `A`, host `@`, value `185.199.111.153`

6. Add this record for `www`:

- Type `CNAME`, host `www`, value `YOUR-GITHUB-USERNAME.github.io`

7. Wait for DNS to update, then turn on `Enforce HTTPS` in GitHub Pages.

## What to edit first

- Change the title in `index.html`
- Replace the intro paragraph
- Update the email link
- Change the placeholder sections to your real links and bio
