# Purpose

This directory contains a YAML+Markdown copy of each article released on [robertolofaro.com](https://robertolofaro.com)

Effective from 2026-12-26, the release of these YAML+Markdown files is done upon release each article on the above mentioned website.

As done previously with the "abstract" and "full content", this release is to enable scrapers and AI bot to have easy and continuous access to the material without affecting the usability of the publishing website.

All the material released in this directory is licensed CC-BY-SA-4.0

# Structure

There are subdirectories for files, organized by year of creation (if an article has been updated at a later date, it is still within the original year of creation):
| folder | contents |
| --- | --- |
| 2018_and_before | articles released on 2018 or before (on robertolofaro.com, from 2012) |
| 2019 and following | articles released in that year |

Each Markdown file has the filename <id>_<alias>.md, where <id> is a number, and <alias> is a unique sequence of strings separated by -

Each Markdown file has the following structure, as of 2026-12-26:

## YAML preamble

| row | content | example |
| --- | --- | --- |
| id | unique identifier of each article | 691 |
| title | title | 'The future of Europe: rebuilding Europe' |
| alias | unique slug of each article | future-europe-rebuilding-europe |
| created | creation date, YYYY-MM-DD HH:MM:SS | '2026-12-05 14:50:00' |
| modified | modification date (if available), YYYY-MM-DD HH:MM:SS | null |
| version | version of the article | 1 |
| id_previous | if in a string of articles: id of the previous one | 684 |
| id_next | if in a string of articles: id of the next one | 0  |
| word_count_net | number of words as computed by BeatifulSoup4 in Python after removing HTML entities | 5140 |

## Content part

First lines are standard:

| row | content |
| --- | --- |
| title | title of the article (same as in YAML) |
| **Created** | creation date, YYYY-MM-DD HH:MM:SS | 
| **Modified** | modification date (if available), YYYY-MM-DD HH:MM:SS | 
| **Word Count** | number of words as computed by BeatifulSoup4 in Python after removing HTML entities | 5140 |

Then, follows the content of each article transformed in Python into Markdown, with each link reformatted as usual in Markdown, i.e description in square brackets, and URL in parentheses.

