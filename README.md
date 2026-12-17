# Used Book Sale Estimator

Dec 17, 2026 · @DanielBWeber

## Summary

The Used Book Sale Estimator predicts whether a second-hand book is worth listing online and what price to ask. It learns from earlier listings of similar books. 

## Background

Many people and small sellers own shelves of used books. Deciding what to do with each one takes time:

- Some books sell quickly at a good price.
- Many never sell, or earn less than the effort of listing and shipping them.
- Checking comparable offers by hand is slow.

A quick estimate saves work and helps keep usable books in circulation instead of throwing them away.

## How is it used?

1. The seller scans the ISBN barcode or types the number.
2. The seller selects the condition of the book.
3. The estimator shows the chance of a sale within 90 days, a suggested price and a recommendation: list it, bundle it or give it away.

The users are private sellers, second-hand bookshops and charity shops. The seller always makes the final decision.

## Data sources and AI methods

The data would come from the seller’s own sales history, book metadata from open catalogues such as [Open Library](https://openlibrary.org), and current marketplace offers where the terms of use allow it.

| Input | Example |
| --- | --- |
| Book | subject, language, publication year, binding |
| Condition | like new, good, acceptable |
| Market | number of competing offers, lowest price |
| Outcome to learn | sold within 90 days, final price |

- **Nearest neighbours:** find similar books and see how they sold. This is a simple first version.
- **Logistic regression:** estimate the probability of a sale.
- **Linear regression:** estimate the price.

## Challenges

- Rare books have few comparable sales, so estimates for them are unreliable.
- Asking prices are not the same as selling prices.
- Demand changes, for example after a film adaptation or a new edition.
- Sellers judge condition differently.
- The estimator cannot tell how much a book means to its owner or to readers.

## What next?

A first test could use a spreadsheet of a few hundred past listings and compare the predictions with what actually sold. Later steps could be a phone app with barcode scanning and automatic bundle suggestions. This needs some programming skills and, above all, more sales data. The text was drafted with help from Claude, an AI assistant by Anthropic.

## Acknowledgments

The project idea was developed for the [Building AI](https://buildingai.elementsofai.com) course by Reaktor and the University of Helsinki. 

