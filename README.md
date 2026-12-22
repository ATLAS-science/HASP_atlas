# HASP Authors Atlas

**Open the atlas: https://atlas-science.github.io/HASP_atlas/**

A map of the people of **HASP, the Workshop on Hardware and Architectural Support for Security and Privacy**: a workshop on hardware that protects secrets: how a chip can keep a program safe even from a broken operating system.

- Every circle is a person who took part in HASP.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at HASP.
Type a name or a word of a title in the search box.

## A workshop with several hosts

HASP has its own organizers. It met with MICRO in 2012, with ISCA (the International Symposium on Computer Architecture) from 2013 to 2019, and with MICRO again since 2020.

| Host | Conference | Years in this atlas |
|---|---|---|
| MICRO | The IEEE/ACM International Symposium on Microarchitecture | 2012, 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| ISCA | The International Symposium on Computer Architecture | 2013, 2014, 2015, 2016, 2017, 2018, 2019 |

## Where the data come from

- The papers come from dblp (https://dblp.org/db/conf/hasp/), the organizers and keynotes from the pages of the workshop (https://www.haspworkshop.org/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
