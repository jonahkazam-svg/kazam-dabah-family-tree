# Kazam–Dabah family tree

A record of Jonah Kazam's family: an interactive tree, a GEDCOM export, and research notes with
sources and the parts that are still unproven. This repository is public and GitHub Pages serves the
tree; see Privacy at the end for what that means. **Additions made on the Pages copy are saved in
that one browser and reach nobody** — see Adding people.

## What is here

| File | What it is |
| --- | --- |
| `index.html` | The interactive tree. One self-contained page, no build step: open it in a browser. 735 people. |
| `kazam-dabah.ged` | GEDCOM 5.5.1 export: 735 individuals, 518 families. Imports into Ancestry, MyHeritage, Geni or any desktop program. People marked uncertain or proposed are left out. |
| `cousins-abroad.md` | The research report on possible relatives outside the United States and Israel, with sources, routes and what each record does and does not show. |

## What is established and what is not

Only the generations the family itself can vouch for are established. Everything older is a **route
the records suggest and nothing yet proves**, and relationships along it are labelled *Proposed* in
the tree, naming the link they depend on.

On the Kazam side the line reaches Khedoori, his wife Daisy, his mother Toba and Daisy's mother
Georgette. All four come from family memory, none from a record, and no father is known for either
Khedoori or Daisy. A death index entry and a cemetery entry for a man of the same name suggest a
birth around 1905 and an Iraqi burial society; neither has been shown to be him, so no birth year
and no country of origin is established.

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

Search for your own name, open your card, and the first thing on it is **Add spouse**, **Add child**,
**Add sibling** and, where they are missing, **Add father** and **Add mother**. The same buttons sit at
the top of everyone's card, so an aunt can fill in her own children, a cousin can add a husband, and
anyone can correct a detail with **Suggest a correction**. The form requires the new person's details, **how you know this** and **your name**.
Proposals appear in the tree straight away, dashed and labelled *proposed*, and in the
**Additions from the family** section at the bottom, which is the permanent record: who sent each
one in, when, on what evidence, and whether it was approved or declined and why. Nothing proposed
reaches the GEDCOM until it is approved.

**Where the proposals go depends on where the page is running.**

| | Shared copy (the Claude artifact) | This repository, opened from GitHub Pages or as a local file |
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

GitHub Pages serves this page to anyone, but Pages is static hosting: there is no server to receive a
submission, so the page on Pages still cannot share anything between visitors. Making the repository
public changed who can read the tree, not where additions go. For additions that reach other people,
one of:

1. **Use the shared copy** and give each relative Contributor access to that one page. Nothing new to
   run. Limits: everyone needs a Claude account, and the page is still private to Jonah, so nobody can
   submit until he shares it.
2. **GitHub itself, by hand** — now that the repository is public, any relative with a GitHub account
   can open an issue describing the person they want added, and Jonah enters approved ones. The
   review trail is the issue thread. No new service, no new access, and no code change; the cost is
   that Jonah does the typing.
3. **A backend of your own** — a small API with a database that the page posts proposals to, plus a
   write key and spam control. This is the only option that makes the Pages copy genuinely shared,
   and it means running a service.

Nothing in this repository enables any of these by itself.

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

**This repository is public, and GitHub Pages serves the tree at a public address.** It names several
hundred living people: Jonah's immediate family, and relatives carried over from farhi.org, which
publishes those names too but does not tie them to this family or offer them as one downloadable
file. `kazam-dabah.ged` is that single file, and anyone can take it.

Living people here carry names and relationships. Jonah's sisters have no dates or details. Most
dates belong to people who have died.

If that is not what was intended, the repository can be made private again in Settings, which also
turns Pages off. Note that making it private later does not undo any copy already taken. The
alternative, if the page should stay public, is to publish a version with living people reduced to
initials or left out, and keep the full tree in the shared Claude copy.
