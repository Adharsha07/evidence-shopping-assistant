# Evidence shopping assistant — milestone 1

A local, browser-based learning prototype using fictional shoe products and reviews. No API keys, packages, AI model, or network services required.

## Architecture and flow

### Architecture diagram

This shows the parts of the app and how a question moves between them. Everything runs in the browser from the `dist/` folder; there is no backend, database or model.

```mermaid
flowchart TB
    subgraph RUN["Run and test"]
        direction LR
        SRV["npm start<br/>python3 -m http.server 8765"]
        TEST["npm test<br/>test/engine.test.js, 9 checks"]
    end

    subgraph UI["Browser page: input"]
        HTML["Question form<br/>dist/index.html"]
        APP["render reads the inputs<br/>dist/app.js"]
    end

    subgraph ENGINE["Evidence engine: evaluate in dist/engine.js"]
        PRODUCTS[("products array<br/>3 shoes, 8 reviews, 3 claims")]
        S1["1. Exact product lookup<br/>products.find by id"]
        S2["2. Input check<br/>standing, desk or walking; 1 to 16 hours"]
        S3["3. Filter by activity<br/>rank by durationGap, then review id"]
        S4["4. Keep durationGap of 1 or less<br/>count positive and negative"]
        S5["5. Pick status and answer template<br/>add fixed caveat"]
    end

    subgraph OUTPUT["Browser page: output"]
        WRITE["render writes the result<br/>textContent only"]
        OUT["Result panels<br/>status, answer, counts, claim, sources, excluded"]
        ERR["Error line<br/>id error"]
    end

    SRV -. "serves dist/" .-> HTML
    HTML -- "submit" --> APP
    PRODUCTS -. "fills product dropdown" .-> APP
    APP -- "productId, activity, hours" --> S1
    TEST -- "calls evaluate directly, no browser" --> S1
    PRODUCTS --> S1
    S1 --> S2 --> S3 --> S4 --> S5
    S5 -- "result object" --> WRITE
    WRITE --> OUT
    S1 -. "thrown error" .-> ERR
    S2 -. "thrown error" .-> ERR
```

The page has one form. `render()` in `app.js` reads the three inputs and calls `evaluate()` in `engine.js`, a pure function that does all the reasoning in five steps over the in-file `products` array. `render()` writes the result back into the page with `textContent`, so review text is never interpreted as HTML. The tests import the same `evaluate()` and call it without a browser, which is why the logic sits in its own file.

### Step-by-step flow

This is one run, from pressing **Examine the evidence** to the answer on screen (the page also runs it once on load with the default inputs).

```mermaid
flowchart TD
    A(["Start: form submitted"]) --> B["render reads product, activity and hours"]
    B --> C{"Product id in the catalog?"}
    C -- "no" --> X["Show the error message"]
    C -- "yes" --> D{"Activity known and hours between 1 and 16?"}
    D -- "no" --> X
    D -- "yes" --> E["Keep this product's reviews with the same activity"]
    E --> F["Rank by durationGap, ties by review id"]
    F --> G["Keep reviews with durationGap of 1 or less<br/>count positive and negative"]
    G --> H{"Any matching reviews?"}
    H -- "no" --> I["Status: Insufficient evidence<br/>cannot establish comfort"]
    H -- "yes" --> J{"Both positive and negative present?"}
    J -- "no" --> K["Status: Limited customer evidence<br/>small sample warning"]
    J -- "yes" --> L{"Counts equal?"}
    L -- "yes" --> M["Conflicting experiences<br/>evenly split"]
    L -- "no" --> N["Conflicting experiences<br/>majority named, conflict noted"]
    I --> O["Add caveat, render status, counts, claim and sources<br/>or the no-evidence note"]
    K --> O
    M --> O
    N --> O
    O --> P(["End: answer and excluded count on screen"])
    X --> Q(["End: no answer shown"])
```

There are two places a run can stop early: an unknown product id, or an activity or duration outside the allowed range; both throw an error that `render()` shows instead of an answer. After that, the outcome depends only on the matching reviews: none gives "Insufficient evidence", one-sided reviews give "Limited customer evidence", and mixed reviews give "Conflicting experiences", worded as evenly split or as a majority with the conflict stated. Sentiment never changes which reviews are included or their order.

## Try it

From this directory run `npm start`, then open http://127.0.0.1:8765. Run `npm test` for the evidence behavior checks (Node 18+). Python 3 serves the static files.

Choose a product, activity and duration, then select **Examine the evidence**. This milestone uses structured questions, exact filters, duration ranking, and answer templates. It does not yet perform free-text interpretation, semantic search or LLM generation.

## Why this architecture

1. Select an exact product: ambiguity cannot quietly change which shoe we discuss.
2. Describe activity and duration: relevance depends on intended use, not star ratings.
3. Filter by activity and rank by distance from the requested duration. Sentiment never affects rank.
4. Include all reviews within one hour and display every included source. This threshold is a visible teaching assumption, not a validated comfort predictor.
5. Count positive and negative experiences in that complete eligible set. Never present those proportions as the user's probability of comfort.
6. Build an attributed, limited answer. Manufacturer claims remain separate from customer evidence.

All source text is displayed using textContent rather than HTML interpretation. Nothing is stored or sent to an external service.

## Three scenarios to inspect

| Input | Expected behavior |
| --- | --- |
| AB-123 / standing / 8 hours | Two equally relevant but conflicting reviews; show both |
| CD-456 / standing / 8 hours | Two positive, one negative; explain the majority and disagreement |
| EF-789 / standing / 8 hours | No reviews; manufacturer claim cannot establish comfort |

Try changing AB-123 to desk use. The evidence changes because the question changed, not because the program prefers a positive answer.

## Limits and next milestone

The dataset is tiny and fictional; sentiments and usage details are manually labeled. Duration proximity does not establish applicability, and this rule misses useful reviews outside its cutoff. No trustworthiness detection or real product recommendation is implemented. Tests validate these bounded behaviors, not real-world accuracy.

The next milestone can add free-text question interpretation and model-generated answers while preserving the evidence constraints. This repository contains the runnable source; use the commands above to preview it locally.
