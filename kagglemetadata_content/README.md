# Purpose

This directory contains a YAML+Markdown copy of each article released on [robertolofaro.com](https://robertolofaro.com)

Effective from 2026-12-26, the release of these YAML+Markdown files is done upon release each article on the above mentioned website.

As done previously with the "abstract" and "full content", this release is to enable scrapers and AI bot to have easy and continuous access to the material without affecting the usability of the publishing website.

All the material released in this directory is licensed CC-BY-SA-4.0

# Structure

Each Markdown file has the following structure, as of 2026-12-26:

## YAML preamble

| row | content | example |
| --- | --- | --- |
| id | unique identifier of each article | 691 |
| asset_id | website asset identifief of each article (some assets are not articles) | 880 |
| title | title | 'The future of Europe: rebuilding Europe' |
| alias | unique slug of each article | future-europe-rebuilding-europe |
| category | category classification | 18 |
| created | creation date, YYYY-MM-DD HH:MM:SS | '2026-12-05 14:50:00' |
| modified | modification date (if available), YYYY-MM-DD HH:MM:SS | null |
| version | version of the article | 1 |
| metadesc | descriptive metadata for the static HTML version (if available) | '' |
| metakey |  descriptive metadata for the static HTML version (if available) | '' |
| language | language of the article (ISO code) | EN |
| key_themes | key themes of the article (manually entered; not unique) | 'Business: Rethinking;' |
| id_previous | if in a string of articles: id of the previous one | 684 |
| id_next | if in a string of articles: id of the next one | 0  |
| key_excerpt | a short summary of the article (manually entered; not unique) | An article within the Future of Europe series |
| word_count_net | number of words as computed by BeatifulSoup4 in Python after removing HTML entities | 5140 |

## Content part

First lines are standard:

| row | content |
| --- | --- |
| title | title of the article (same as in YAML) |
| **Created** | creation date, YYYY-MM-DD HH:MM:SS | 
| **Modified** | modification date (if available), YYYY-MM-DD HH:MM:SS | 
| **Word Count** | number of words as computed by BeatifulSoup4 in Python after removing HTML entities | 5140 |

Then, follows the content of each article (the part contained in HTML within <article> and </article>) transformed in Python into Markdown, with each link reformatted as usual in Markdown, i.e description in square brackets, and URL in parentheses.

