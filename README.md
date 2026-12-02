# The Album Was the Business: What US Music Sales Data Reveals About Bundling

December 2, 2026

## Summary

US recorded music revenue fell from $27.5B in 1999 to $8.9B in 2014 (2024 dollars), but people did not stop buying music. In 2012 they bought 51% more singles and albums than in 1999. What collapsed was the size of each purchase.

The CD era was built on the album bundle. Labels let the cheap single nearly disappear: singles fell to 1% of units by 2002, so a fan who wanted one song paid for twelve. When downloads made every song available on its own, buyers took the two or three they valued most and left the rest.

The shift from albums to singles accounts for $17.0B of the $19.2B drop in single and album revenue between 1999 and 2012. The industry did not lose its listeners, but instead lost the money it had been earning on songs people liked, but not enough to buy alone.

## The album was the business

In the 1970s, about a third of all records sold were singles. Through the CD era that share fell steadily, and by 2002 the single was almost gone.

![Singles share of units](Figures/1_singles_share.png)

*Source: RIAA U.S. Sales Database, units by format · 1973–2024*

This wasn't because fans stopped wanting individual songs. Cassette singles peaked in 1992 and CD singles in 1997, then both disappeared within a few years. Industry accounts from the late 1990s describe labels promoting songs to radio without releasing them as singles, so the only way to own the hit was to buy the album. (To verify before circulating.)

The result was a market where nearly every purchase was a full album. In 1999 a CD brought in about $26 per unit in today's dollars, and CDs were 88% of all revenue.

## People kept buying; each purchase was worth less

If music had become less popular, units and revenue would have fallen together. Until 2003 they did. After that they split apart.

![Units vs revenue](Figures/2_units_vs_revenue.png)

*Source: RIAA U.S. Sales Database, revenue and units by format · 1990–2015*

Between 2003 and 2012, unit sales more than doubled as downloads took off. Over the same years, revenue from those sales kept falling. Average adjusted  revenue per single or album unit dropped from about $23 in 1999 to about $4 in 2012.

That gap is the core of the story. People were buying more often than ever, but each purchase was smaller: one song instead of a whole album.

## Where the money went

Single and album revenue fell from $26.8B in 1999 to $7.5B in 2012. Three things moved it: how many units were sold, whether they were singles or albums, and what each format earned per unit.

![Revenue decomposition](Figures/3_decomposition.png)

*Source: RIAA U.S. Sales Database, revenue and units by format · 1999 and 2012 · decomposition method under Data and method*

Selling more units added $8.0B. Lower revenue per unit within each format, such as cheaper CDs and discounted downloads, took away $10.2B. Those two roughly cancel. The shift from albums to singles took away $17.0B on its own, which makes it the largest driver by far.

In other words, if buyers had kept the 1999 mix of albums and singles, most of the decline would not have happened.

## Buyers paid for the songs they valued most and skipped the rest

The download store is a clean test, because singles and albums were sold side by side. Buyers could get a whole album or just the songs they wanted, and they chose singles every year.

![Album vs single price per song](Figures/4_price_per_song.png)

*Source: RIAA U.S. Sales Database, download album and download single revenue and units · 2004–2024*

Until about 2008, an album was priced at almost exactly ten singles, so buying singles saved no money per song. It saved money by not paying for the rest of the album. From 2009 on, albums became the cheaper way to buy each song, and by 2024 an album worked out to $0.82–0.99 per song against $1.33 for a single. Buyers still chose singles seven to one.

The pattern suggests buyers weren't just skipping songs they disliked. They also skipped songs they liked, but not enough to pay for one at a time. Once they had their two or three favorites, another song wasn't worth the price. Inside an album, those songs had been paid for automatically.

## What it means

The album was never just a product. It was a pricing device that charged buyers for songs they liked but would not have bought alone. When that bundle broke apart, so did the revenue built on it.

![Revenue by items vs streaming](Figures/5_streaming_recovery.png)

*Source: RIAA U.S. Sales Database, revenue by format · 1973–2024 · items = formats sold as units*

The recovery supports the same reading from the other side. Revenue bottomed out in 2014 and climbed back to $17.7B by 2024. Nearly all of that growth came from streaming and subscriptions. A subscription puts every song back into one price, so the songs a listener likes a little are paid for again.

For any business that sells in bundles, the lesson is the same. When customers can buy the parts separately, they keep the parts they value most and drop the rest. Total demand can grow while revenue shrinks, unless a new bundle captures the value the old one did.

## What the data can't tell us

- **Why buyers chose what they chose.** The data records purchases, not motives. "People stopped paying for songs they liked only a little" is the explanation that best fits the buying pattern, not a measured fact.
- **Which songs were bought.** There is no track-level data, so we cannot confirm that download singles were the hits from albums people used to buy whole.
- **A unit is not a song.** One CD and one download single each count as one unit. Songs bought, estimated at about 10 per album, fell from roughly 10.7B in 1999 to 4.6B in 2012.
- **The early-2000s drop.** Revenue fell about $5B between 1999 and 2002, before download singles existed. Bundling does not explain that dip.
- **Streaming has no units.** The unit-based analysis stops around 2015. After that, only revenue can be compared.

## Data and method

- **Source:** the [RIAA U.S. Sales Database](https://www.riaa.com/u-s-sales-database/), 1973–2024. Two Tableau Public exports were used: revenue by format (inflation-adjusted to 2024 dollars) and units by format. They were joined on year and format.
- **Revenue** is the RIAA's reported value, which it describes as wholesale. "Revenue per unit" is revenue divided by units, not the shelf price a shopper paid.
- **Singles** are vinyl, cassette, CD and download singles. **Albums** are LP/EP, 8-track and other tapes, cassette, CD, SACD, DVD Audio and download albums. Ringtones and music videos are excluded.
- **Decomposition:** revenue = units × (singles share × single revenue per unit + album share × album revenue per unit). Each effect is averaged over every order of applying the three changes, so the result doesn't depend on calculation order.
- **Per-song figures** assume 10–12 songs per album. Track counts are not in the data.

---

Analysis code: [`Notebooks/EDA.ipynb`](Notebooks/EDA.ipynb).
