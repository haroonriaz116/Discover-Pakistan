# Discover-Pakistan

https://haroonriaz116.github.io/Discover-Pakistan/

Discover-Pakistan is a travel website built with HTML/CSS, showcasing the country's natural wonders, cultural heritage, and historic landmarks. It features descriptive content on mountains, deserts, Mughal architecture, and festivals, paired with curated photography, a consistent sidebar layout, and a custom 404 page across five linked pages.

## Pages

* Home (index.html) — Introduces Pakistan, covering its geography, major cities, cuisine, and hospitality, while highlighting the country's rising tourism industry and UNESCO World Heritage sites.
* Natural Wonders (pageone.html) — Explores Pakistan's mountains, deserts, rivers, forests, and coastlines, from the peaks of the Karakoram Range to the beaches of Balochistan.
* Cultural Heritage (pagetwo.html) — Covers the historical influences, architecture, languages, music, festivals, and artisan traditions that shape Pakistani identity.
* Works Cited (pagethree.html) — Lists the sources and images referenced throughout the site.
* 404 (404.html) — A custom error page that guides visitors back to the homepage if a link is broken or mistyped.

All pages share a consistent sidebar navigation bar with a flag and map of Pakistan, so visitors can move between them freely.

## Tech stack

No build step, framework, or backend is required. The site is built entirely with semantic HTML and a single shared stylesheet, with fonts loaded from Google Fonts (Montserrat and Roboto Slab).

## Project structure

```
docs/
├── index.html
├── pageone.html
├── pagetwo.html
├── pagethree.html
├── 404.html
├── webstyle.css
└── images/
    ├── banner.jpg
    ├── flag.png
    ├── map.png
    ├── islamabad.jpg
    ├── mohenjo-daro.jpg
    ├── mountain.jpg
    ├── hunza.jpg
    ├── lake.jpeg
    ├── mosque.jpg
    ├── garden.jpg
    ├── truck.jpg
    ├── monument.png
    ├── desert.jpg
    └── lost.jpg
```

## Running it locally

No installation or server is required. Clone the repository and open Home.html directly in a browser:

```
git clone https://github.com/haroonriaz116/Discover-Pakistan.git
cd Discover-Pakistan
open index.html      # or just double-click the file
```

For a closer-to-production experience, you can also serve the folder with any static file server, for example:

```
python3 -m http.server 8000
```

and then visit http://localhost:8000/index.html.

## Design notes

The site uses a green and gold palette throughout, built around a deep green (#1A3C34) paired with warm gold accents (#F9E4B7) and orange highlights (#F4A261), evoking the colors of the Pakistani flag. Content cards, rounded corners, and soft shadows keep the interface warm and inviting, and a fixed sidebar with the flag and map ties all pages together.

## Contact

Haroon Riaz — haroonriaz116@gmail.com
