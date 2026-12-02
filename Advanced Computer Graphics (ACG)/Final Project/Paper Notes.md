For each sample taken, we evaluate different predefined samplers (probability distribution). We do the same for the BRDF diffuse, BRDF glossy and light, and depending on how noisy the results are, the final result is the combination of PDF's that give the least amount of noise with a certain **weight**.
- For each component, PDF is chosen
- For the sample, they're sampled by the appropiate weight according to the PDF they use

```ad-tldr
The paper does not combine PDFs simply because one produces less noise than another. Instead, it combines samples from multiple PDFs using weighting heuristics designed to produce an unbiased estimator with low variance.
```

**Choose multiple PDFs → Generate samples → Calculate their weights → Combine their contributions.**
- PDF's are taken from a user-defined set 
- PDF's are not discarded if they produce noise, rather, the algorithm checks if a better estimator is obtained when using light or glossy (if sample was taken from diffuse), then, adds more weight to them since they have a better result. **This is calculated through heuristics rather than simply checking if the result is less noisy or not**