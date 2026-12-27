# Joseph to Jericho

An interactive Bible map. It follows Joseph into Egypt, then Israel through the Exodus and the wilderness to the Promised Land. Click a place to see what happened there, the verses that tell it, a rough BC date, and who says it was there.

## Files

| File | What it holds |
|---|---|
| `index.html` | The whole page: map, story, dates and sources |
| `verses.json` | The Bible text, loaded when the page opens |
| `modern.json` | Modern borders, cities and roads, loaded when Modern map is turned on |

It is a static site with nothing to build. To run it on your own computer, serve the folder (for example `python3 -m http.server`) and open the address it prints. Opening `index.html` straight from disk will not load the verses.

## Sources

- Bible text: Berean Standard Bible, public domain, from [scrollmapper/bible_databases](https://github.com/scrollmapper/bible_databases)
- Place studies: [OpenBible.info Bible Geocoding Data](https://github.com/openbibleinfo/Bible-Geocoding-Data), CC BY 4.0, adapted
- Coastline, borders, cities and roads: [Natural Earth](https://www.naturalearthdata.com/), public domain
- Ellen G. White, *Patriarchs and Prophets*, from [Project Gutenberg](https://www.gutenberg.org/ebooks/79498)

Many locations and all BC dates are approximate. The page marks which places are disputed and why.
