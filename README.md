# gamDredge
Given the unreliability of the select = TRUE method in mgcv with complex data structures, a custom dredging function is here presented. This function is comparable to the MuMIn package (Barton, 2025) but allows the use of GAMs. The function sequentially drops a user-defined set of terms to better explore the model space.
