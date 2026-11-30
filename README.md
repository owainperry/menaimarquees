# Menai Marquees

A single-page website for Menai Marquees, built with plain HTML and CSS and hosted on GitHub Pages at **https://menaimarquees.co.uk**.

## Files

| File | Purpose |
|------|---------|
| `index.html` | All page content |
| `styles.css` | All styling. Change `--accent` at the top to change the brand colour |
| `images/` | Logo icon, hero image and gallery photos |
| `CNAME` | Tells GitHub Pages which custom domain to use |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without running Jekyll |

## Editing content

Search `index.html` for `TODO`. Each one marks a placeholder that needs replacing:

- **Phone number:** in `tel:+447714867522` links and the text `07714 867522`.
- **WhatsApp number:** in `https://wa.me/447714867522`. Use the international format with no `+`, spaces or leading 0 (e.g. `447912345678`).
- **Email address:** `hello@menaimarquees.co.uk`.
- **Marquee sizes:** the table in the "Marquee sizes" section.
- **Service and about text.**
- **Business details:** the `LocalBusiness` block near the top of the file, which search engines read.

### Replacing the photos

1. Put your photos in `images/`, e.g. `gallery-1.jpg`. Landscape photos about 1200px wide work best.
2. In `index.html`, add an `<img>` line to the `gallery` section for each photo (copy an existing one), and update its `alt` text to describe what the photo shows. Resize large phone photos first – around 1400px wide keeps them under ~200KB.
3. For the large banner at the top, change `images/marquee-sunset.jpg` in `styles.css` (in the `.hero` rule) to another photo. Wide landscape photos work best.

## Previewing locally

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Deploying to GitHub Pages

1. Create a GitHub repository and push these files to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main`, and **Folder** to `/ (root)`.
4. Under **Custom domain**, enter `menaimarquees.co.uk` (the `CNAME` file should fill this in for you).
5. Once DNS is working (see below), tick **Enforce HTTPS**.

## DNS setup (at your domain registrar)

For the main domain `menaimarquees.co.uk`, add these four **A** records:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

You can also add these **AAAA** records for IPv6:

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

For `www`, add a **CNAME** record that points `www` to `<your-github-username>.github.io`.

DNS changes can take up to 24 hours to take effect. You can also verify the domain in your GitHub account settings under **Settings → Pages**, which stops anyone else claiming it for their own GitHub Pages site.
