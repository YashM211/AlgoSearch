# AlgoSearch

A search engine for coding-practice problems, built with Node.js, Express and EJS. The current implementation ranks indexed problems from a natural-language query using a BM25-style term score combined with title similarity.

## How search works

1. Normalize the query, remove punctuation and stop words.
2. Expand terms using lemmatization, spelling suggestions and numeric conversions.
3. Look up terms in the precomputed corpus files.
4. Score matching problems using term frequency, inverse document frequency and document length.
5. Return up to ten ranked matches, with a route for viewing the selected problem and its source link.

```mermaid
flowchart LR
    Q[Search query] --> N[Text normalization]
    N --> I[Index lookup]
    I --> R[BM25-style ranking]
    R --> T[Title similarity]
    T --> O[Search results]
```

## Local setup

```sh
git clone https://github.com/YashM211/AlgoSearch.git
cd AlgoSearch
npm ci
npm start
```

Open http://localhost:5500 unless you configure the `PORT` environment variable.

## Repository layout

- [app.js](app.js): search and question routes.
- [TF.js](TF.js), [idf.js](idf.js), [length.js](length.js): index loading and document statistics.
- [Problems](Problems): indexed problem corpus.
- [views](views) and [public](public): rendered pages and static assets.

## Demo

The repository currently lists [a Vercel deployment](https://algo-search-nine.vercel.app). Availability has not been verified; use the local setup if unavailable.

## Limitations

The search corpus is a static snapshot, not a live crawl. Ranking parameters and corpus dimensions are currently hard-coded. Future improvements include tests for search quality, input validation, index rebuild automation and performance benchmarking.
