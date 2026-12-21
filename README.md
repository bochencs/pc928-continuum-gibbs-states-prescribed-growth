# PC-928  ·  Continuum Gibbs states with prescribed growth at infinity

This is a local analytical solution candidate for the unrestricted existence question. The eight-page [manuscript](output/pdf/PC928-profiles.pdf) is self-contained apart from standard analysis and probability. The [review](PROFILE_REVIEW.md) checks the quantifiers and each proof step against the mathematical question. This package contains no Lean proof or checker result.

## Scope

For PC-928, take dimension two, activity one and inverse temperature one. Section 7 specifies one continuous radial pair potential with cutoff 65 and two distinct laws. Their limiting angular masses are one and two. The witnesses use precisely the same potential and parameters. The construction works in every dimension at least two. Section 1 states the more general finite list of prescribed directional profiles.

The nonzero profiles have exponential count growth. The result addresses locally finite configurations with the Gibbs identities. It does not give two different tempered phases or solve liquid–vapour coexistence. The finite-volume exterior density in Section 4 is a boundary device. The limiting specifications in Section 5 use only the homogeneous activity and the pair potential.

The separate small-temperature-parameter estimates, classification and fluctuation results in the working directory are outside this manuscript. They are unnecessary for the existence proof.

## Rebuild

Use a TeX Live installation with latexmk, pdfLaTeX, newtx, microtype and the other packages listed in [profiles.tex](profiles.tex). From this directory run

```sh
shasum -a 256 -c SHA256SUMS
mkdir -p build
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build profiles.tex
pdftotext -layout build/profiles.pdf build/recompiled.txt
pdftotext -layout output/pdf/PC928-profiles.pdf build/supplied.txt
cmp build/recompiled.txt build/supplied.txt
```

PDF metadata can vary with the build environment. The comparison checks the extracted text. It does not validate the mathematics.

## Sources

- [Physics Commons, PC-000928](https://openrsi.foundation/openrsi-physics/#commons/p/PC-000928).
- [Formal question, public dataset revision dae5be2](https://huggingface.co/datasets/OpenPhysics-Bench/physics-commons-tasks/blob/dae5be249ad02623ba54ac2201d97532e498ae38/tasks/PC-000928/environment/task/files/lean/Challenge.lean). The challenge is referenced for definitions only.
- [D. Ruelle, Superstable interactions in classical statistical mechanics (1970)](https://doi.org/10.1007/BF01646091), Section 5. This reference gives context for the distinction between local finiteness and temperedness.

