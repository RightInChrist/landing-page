# Right In Christ Ministry website

The website of Right In Christ Ministry, a Christian ministry. The home page, "Stand With Jesus", leads to pages on community, water projects, music, software and essays. It is plain HTML and CSS, with nothing to build or install.

## Which file is which

- `index.html`: the home page.
- `styles.css`: the colours and layout shared by every page.
- `community/`, `water-projects/`, `software/`: one page each, in the folder's own `index.html`. `water-projects/` also holds a 2024 project report (PDF).
- `music/`: the music page, cover pictures, and a folder for each release. `music/the-table/` has a page for each song. `artist-links.md` is a list of links and notes, not a page.
- `blog/`: the essays. `blog/draft/` holds a draft that no other page links to.
- `athletics/`, `education-projects/`, `fiction-writing/`, `food-projects/`, `healthcare-projects/`, `housing-projects/`, `non-fiction-writing/`, `software-games/`, `software-tools/`: pages the home page does not show yet. Their links are commented out in `index.html`.
- `banner_john_15-12_ocean.svg`: the banner at the top of every page. `banner_john_14-28_desert.svg` is a second banner that no page uses.
- `CNAME`: the site's address, `rightinchrist.com`.

## Look at it on your own computer

For a quick look, open `index.html` in your browser. The banner will be missing, and links to other pages may show a folder instead; open the `index.html` inside it.

To see everything working, run this in this folder, then visit <http://localhost:8000>:

    python3 -m http.server
