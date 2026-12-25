# Kazam–Dabah family tree

A private record of Jonah Kazam's family: an interactive tree, a GEDCOM export, and research notes
with sources and the parts that are still unproven.

## What is here

| File | What it is |
| --- | --- |
| `index.html` | The interactive tree. One self-contained page, no build step: open it in a browser. 733 people. |
| `kazam-dabah.ged` | GEDCOM 5.5.1 export: 733 individuals, 516 families. Imports into Ancestry, MyHeritage, Geni or any desktop program. People marked uncertain or proposed are left out. |
| `cousins-abroad.md` | The research report on possible relatives outside the United States and Israel, with sources, routes and what each record does and does not show. |

## What is established and what is not

Only the last four generations are established from the family itself. Everything older is a **route
the records suggest and nothing yet proves.**

The pivot is this: farhi.org records a Moshe Haim Dabah, son of Gilsom Labaton and Haim Rahamim
Dabah. **If** that Moshe Haim is Jonah's great-grandfather, then Gilsom would be a proposed
great-great-grandmother and the Labaton, Dayan and overseas branches follow from her. The site makes
no claim about Jonah; the match comes from the family. Farhi's own card for Gilsom cites a GEDCOM
submitted by Sarina Roffé in 2023 and Ancestry member-submitted trees, with no primary record shown.

Every relationship reached through an unproved link is labelled **Proposed** in the tree and names
the link it depends on. The people in Mexico, Argentina, Brazil, Italy, Belgium, England and Panama
are possible relatives on that route, not established cousins. The places are where records were
made, often a century ago, and say nothing about where anyone is now.

Each person carries a basis: **From Jonah** (family knowledge), **On record** (a document or site
entry), **Likely** (single source or close match), **Uncertain** (tradition or unproven link, dotted,
excluded from the GEDCOM), **Proposed** (sent in by the family, awaiting review), **Added by the
family** (sent in and approved).

## Adding people

Anyone can open the form on any person's card and propose a father, mother, sibling, spouse or child,
or a correction. The form requires the new person's details, **how you know this** and **your name**.
Proposals appear in the tree straight away, dashed and labelled *proposed*, and in the
**Additions from the family** section at the bottom, which is the permanent record: who sent each
one in, when, on what evidence, and whether it was approved or declined and why. Nothing proposed
reaches the GEDCOM until it is approved.

**Where the proposals go depends on where the page is running.**

| | Shared copy (the Claude artifact) | This repository, opened as a file or from a web host |
| --- | --- | --- |
| Where a proposal is stored | Shared database behind the page | That one browser only (localStorage) |
| Who else can see it | Everyone who can open the page | Nobody |
| Who can submit | People Jonah has given **Contributor** access or above | Anyone using that browser, for themselves alone |
| Who can approve | Jonah, and Editors | Nobody; approval needs the shared copy |
| Survives clearing the browser | Yes | No |

The standalone copy therefore has **no shared contributions**. It keeps a personal queue and offers
*Download these additions*, which writes a JSON file to send to Jonah; he uses *Import additions* on
the shared copy. That is a workable round trip, not shared persistence, and the page says so on screen.

### What real multi-person contribution would need here

One of:

1. **Use the shared copy** and give each relative Contributor access to that one page. No new
   infrastructure. Limit: everyone needs a Claude account, and sharing is a visibility decision Jonah
   has not made. Nobody can submit today, because the page is private to him.
2. **A backend of your own** — a small API with a database (for example a Cloudflare Worker with D1,
   or Supabase) that the page posts proposals to, plus a write key and some spam control. This repo
   can stay private; the page would be hosted separately.
3. **GitHub as the backend** — proposals submitted as issues or pull requests through a form. This
   needs GitHub Pages, and **Pages on a private repository requires a paid plan**; on a free account
   the repository would have to be public, which would publish living relatives' names. Not
   recommended for this.

No option is enabled by anything in this repository on its own.

## Sources independent of the compiled trees

- **New Montefiore Cemetery** interment index — a Khedoori Kazam (d. 3 Oct 1971, Iraq American
  Society section), a Daisy Kazam (d. 6 Jan 2020) and an Elias Kazam (d. 15 Jul 2020). Matching
  names and dates; none names a relative.
- **CDEC Digital Library, Milan** — a 2014 interview with Joseph Djemal and cards for his family.
- **São Paulo Chevra Kadisha** — Youssef Soued and Linda Soued at Butantã, with parents' names.
- **England and Wales marriage index** — Abraham Labaton and Bahie Shalom, Prestwich, Q1 1920, vol. 8d p. 690.
- Obituaries in the Star-Ledger, Long Island Press, Philadelphia Inquirer and Dignity Memorial; SEC
  filings; JewishGen's Labaton article by Sarina Roffé.

farhi.org, Roffé's book and Alberto Diwan's history draw on one another and are not independent.

## Next steps

1. Roffé, *Branching Out from Sepharad* — a copy is in the University of Pennsylvania library.
2. Order the 1920 Prestwich marriage certificate; it names both fathers.
3. New York State sells uncertified genealogy copies of death certificates at least 50 years old,
   $22 for a three-year search, eight months or more, New York City deaths excluded. A West Babylon
   burial does not establish where he died, so the municipality has to be found first.
4. JewishGen's Syria collection (Aleppo marriages, britot, eulogies) is a possible follow-up; its
   results need a login and none has been inspected.
5. For the Kazam line, which stops at Khedoori: a United States naturalisation file, ship manifest or
   draft card would name his parents. All 83 Khazzam entries on farhi.org were looked at and none
   shows Khedoori as a given name, but that list hides suffixes and aliases, so it does not close the
   question. Its one Eliahou Khazzam who also went by Kazam (b. 25 June 1919 Baghdad, death given
   only as before 2006) remains an open candidate for the brother Jonah's father tentatively
   remembers drowning in the Tigris in the 1950s: an upper bound of 2006 does not rule that out. A
   precise death date, place or cause for him would settle it.
6. Report the errors found to farhi.org: the 1954 Dabah marriage, Luis Eliezer Labaton's 1971–1887
   dates, Rabbi Isaac Labaton's 1912–1911 dates.

## Privacy

This repository is private and names living relatives. Please keep it private: making it public, or
enabling Pages on a free plan, would publish those names.
