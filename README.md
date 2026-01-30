# gamDredge

`gamDredge` is a lightweight R utility for exploring model space in **generalized additive models (GAMs)**.

In complex GAMs, the `select = TRUE` option in **mgcv** can yield unstable or hard-to-interpret results. `gamDredge` addresses this by implementing a custom dredging approach—conceptually similar to **MuMIn** (Barton, 2025)—but fully compatible with GAMs. Model terms are sequentially removed from a user-defined candidate set, allowing structured and reproducible comparison of alternative model formulations.
