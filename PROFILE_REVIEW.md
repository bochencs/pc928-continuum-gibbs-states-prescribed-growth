# Independent review of the PC-928 growth-profile proof

Reviewed 21 December 2026. The manuscript is *Continuum Gibbs states with prescribed growth at infinity*, source file profiles.tex. The version checked includes the superstable bound, the removal of the logarithm and the explicit cutoff 65. Its SHA-256 is 56dc38e9080a9906fdaa9b15f8b09ae5aa75e8391340e66dfeb92d38639c8bc0.

**Assessment.** I found no unresolved mathematical obstruction to the stated existence result on locally finite configurations. In particular the two explicit laws have the same scalar interaction, dimension, activity and temperature. They are separated by the almost sure limits of measurable observations on one configuration. Their lack of temperedness is essential to the interpretation of the result.

## Problem and quantifiers

I used the public PC-000928 record in the local source snapshot and the previously inspected Challenge.lean at revision dae5be249ad02623ba54ac2201d97532e498ae38, SHA-256 4f5f235a412614b9864d202aae2a87977b7ffee6b9451fd69e0b79735f0f5b1c. The theorem there asks for two distinct probability measures satisfying the nonreduced GNZ identity. The public question permits either GNZ or DLR. Neither formulation imposes a uniform density bound, translation invariance of the laws, or temperedness.

| Requirement | Witness and check |
|---|---|
| Dimension and parameters | $d=2$, positive constant activity $1$, inverse temperature $1$. Absorbing the latter into the potential has no effect. |
| One real radial pair potential | The scalar function $r\mapsto\phi(r e_1)$ is continuous and finite on the whole real line. Rotation averaging and sphere convolution preserve radiality. The auxiliary density used to choose a finite-volume boundary does not occur in the limiting specifications. |
| Finite cutoff | $q_1=1$, $b=3/4$, $\ell=1/3500$, $\alpha=7/8$. The cap of half-angle $\pi/8$ lies inside the required cap since $\cos(\pi/8)>7/8$. Its fraction is $1/8$. Thus $L=64$ works by $8e^{-8}<1/100$. The support radius is at most $64+\sqrt2/3500<65$, also valid for a closed cutoff ball. |
| Stability for every finite injective list | The self term subtracted from the positive Fourier integral is exactly $n\phi(0)/2$. The stronger quadratic count bound is checked below. |
| Locally finite simple configurations and count sigma field | Tightness is on integer-valued Radon measures. Conditional densities give simplicity. Count measurability agrees with the vague Borel field by the two approximation arguments in §7. |
| Nonreduced GNZ for every nonnegative measurable test | Conditional finite-volume insertion applies on a countable exhaustion. Monotone convergence permits infinite values. Addition of an atom agrees with union off the configuration, a countable Lebesgue-null set for every sample. |
| Distinct probability measures at the same parameters | With uniform sphere probability and twice that probability the observed limiting masses are one and two. These are disjoint tail events. Either law can be chosen invariant under rotations about the origin. |

## Checks by section

### 1. Model and measurement

The nonreduced convention evaluates the test on the post-insertion configuration and the rate on the pre-insertion configuration. The definition of the observation uses surface area, while the averaging steps in the potential and the energy use probability. These distinct normalizations give the required limiting masses. For the general theorem one fixes the finite list of rates before choosing the potential. That potential then works for all the profile measures and all positive activities and temperatures. No universal potential for all possible lists is needed.

### 2. Potential and stability

The complex quotient for $G$ has a removable value. On the indicated strip a relative perturbation of at most $5|y|$ follows by bounding numerator and denominator separately. There are $2d$ factors and the averaged real integrand is positive. Hence the relative error survives angular averaging. The product of the added $k$ sphere factors differs from one by at most $e^{.01}-1$ there. Combined relative error is at most $e^{.02}-1$. Each prescribed imaginary zero lies outside the positivity strip. Fourier inversion is justified by integrability of the product of inverse quadratic factors after rotation and boundedness of the additional factors on a fixed translate.

For superstability, the Fourier integral with prefactor $1/(2(2\pi)^d)$ is at least one fourth of the full ordered sum of $\psi$ including its diagonal. Dropping between-cell terms is legitimate because $\psi\ge0$. The same-cell bound $\psi(0)/2$ leaves exactly $\psi(0)\sum_Q N(Q)^2/8$ before diagonal subtraction. The actual potential can take negative values. A point can have arbitrarily many attractive neighbors, so an insertion lower bound uniform over all configurations does not follow from stability.

### 3. Weighted positive form

An arbitrary one-sided weight need not preserve positivity. Here the factorization of $(w_y(x)+w_y(z))/2$ follows exactly by expanding the hyperbolic cosine and using $a=2b$. The two complex translates of the transform are conjugates for real even $\phi$. The real-part lower bound applies on each direction before averaging. Finite signed compactly supported measures are admissible because $2d>d$. The compact reciprocal multipliers have bounded derivatives through order $d$ uniformly in the direction after translation, sufficient for both norm and scalar estimates.

### 4. Finite-volume control

For each fixed box the boundary field is bounded, even if it grows rapidly with box size. Stability gives a summable grand series with every exponential count moment. The vacuum gives a positive normalization. The density $h$ is annihilated on the whole space. Thus the boundary contribution to insertion inside the box is exactly the negative interior convolution with $h$.

The term $\phi(0)$ occurs once, from evaluating the test after insertion. For $V<-2\phi(0)$ positivity of the scalar upper bound requires $h>\lambda e^{-\beta V}/2$, which gives the logarithmic estimate. For $h(y)\ge1$, the decreasing insertion rate makes $(V-z)(D-h)\le0$. The second GNZ application uses a deterministic test and introduces no additional self term. Derivatives of $\log h$ are bounded uniformly in the list of amplitudes since $|\partial^\alpha h|\le q_1^{|\alpha|} h$. The reciprocal angular average with exponent $b$ supplies exponential decay. Cauchy–Schwarz absorbs half the energy. The remainder is bounded by a constant times $1+h(y)$ because $\log^2 h(y)=O(h(y))$ on this range. The case of zero profile requires no logarithm of zero.

### 5. Infinite volume and Gibbs equations

The uniform local moment estimate is applied to a fixed compact only after the expanding box contains that compact. Any finitely many earlier volumes on the chosen increasing sequence have finite moments. The space allowing collisions is used until the DLR condition establishes simplicity. Lower semicontinuity of the localized norm requires only smooth tests, by Sobolev duality and density.

The direct expectation of an unbounded insertion rate might fail to pass under weak convergence. The proof instead passes bounded conditional kernels on balls with almost surely empty boundary. Vague convergence with this boundary condition implies vague convergence of exterior restrictions. Uniform continuity on a compact interaction neighborhood and bounded local counts give uniform convergence of exterior fields. Stability supplies a fixed summable bound for all conditional grand series along each convergent sequence. Conditioning again gives the law on arbitrary bounded Borel subsets by splitting the finite product density. This implies the full measurable GNZ identity without any assumption of uniform exponential integrability in the volume limit.

For the converse identity the use of ordered inside configurations is important. The marked point is first in the ordering. Summing over all orderings of the remaining $n$ points counts each ordered $(n+1)$-tuple exactly once. The conditional measures at fixed population have finite mass bounded by the corresponding factorial. A countable family of determining rectangles justifies the recursion outside a common null set. Dividing their masses by factorials to normalize gives exactly the conditional specification.

### 6. Recovery, singularity and growth

In the cap parametrization the Jacobian tends to one after scaling. The exponent is bounded above by $-|v|^2/2$ and the cap Jacobian is bounded on a fixed small cap. The area normalization therefore gives a probability approximate identity. An atom in the target is compatible with weak convergence. Total variation convergence of the smoothed angular signal to an atom would fail. The proof uses variation convergence only for the centered random error.

Subtracting a previously recovered full density removes all of its finite-radius corrections. The summability exponent is strictly positive by $q_k>q_1/2$. This proves simultaneous recovery along integer radii. Distinct lists have identical subtractions until their first discrepancy, so their almost sure events cannot overlap. The upper growth bound uses the fastest actually present rate, which can be below $q_1$. The lower bound follows from the positive limiting mass even if the bump supports at successive radii leave gaps. Monotonicity of ball counts suffices for real radii.

For the zero profile the uniform second moments give tightness of averages of translates. The same conditional continuity proof applies to these averages. The normalized symmetric difference of large averaging balls and fixed translates tends to zero, giving stationarity.

### 7. Extremal components and interpretation

A regular conditional distribution of a standard Borel random configuration given the tail suffices. Only countably many generating events and windows enter the simultaneous identities. For almost every component each of the countably many reverse martingale limits is constant. Every positive-weight Gibbs component of that component is absolutely continuous with respect to it, hence has the same limits. Equality on the generating algebra proves extremality. A full-probability fixed-profile event passes to almost every component. Uniform constants in the original moment bound need not pass to every component. The theorem does not require them there. Orthogonal symmetry and extremality are offered as separate choices.

## Limits of this assessment

Nonzero profiles have exponential ball-count growth. By Cauchy–Schwarz their sums of squared cube counts violate the classical tempered bound. The result leaves homogeneous liquid–vapour coexistence, coexistence of distinct tempered states and any hard-core example open. The earlier community work in issues 2258 and 2465 concerns a different hard-core model. The present argument can use arbitrarily many distinct particles in a small region.

I checked the written proof and its correspondence with the statement. I did not formalize the argument in Lean, run the official checker, establish exhaustive priority or obtain a grade. The independent classification, uniqueness and fluctuation supplements are unnecessary for this existence result.
