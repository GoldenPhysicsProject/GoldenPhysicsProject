# Daniel Toupin

I am an independent researcher in mathematical physics in Ontario, Canada, and I am the founder of the Golden Physics Project. The Golden Physics Project is the research initiative. GP² is the company that backs it, and GP³, the Golden Physics Project Press, is its publishing arm. My work asks what the basic structures of physics and number theory actually are, and it answers that question by building the structures whole and checking them in Lean.

## GPPVerify

[GPPVerify](https://github.com/GoldenPhysicsProject/GPPVerify) is the Lean 4 and Mathlib formalization of the programme. It contains **1,947 modules and 15,607 kernel-checked theorems, with 0 sorries and 0 custom axioms**. The only axioms in the tree are Lean's three standard ones, propext, Classical.choice, and Quot.sound. Every merge to the main branch is gated on the full `lake build`, and steps that are still being built are named `open_` stubs in the tree, so the boundary of what is proved is itself part of the record. Alpöge's Lean proof of the Riemann Hypothesis, imported and used in the library, was independently kernel-checked at the University of Waterloo in November 2026, including an independent-kernel replay of 1,484,729 declarations of that release.

If this work is useful to you, please star GPPVerify. A star helps other researchers find the library.

The plain-language overview and live counts are at [lean.goldenphysics.org](https://lean.goldenphysics.org).

## s = Δ

Celestial holography labels scattering states by conformal dimensions Δ, and its shadow symmetry sends Δ to d − Δ. The fixed line of that involution is Re(Δ) = d/2. Riemann's variable s is the case d = 1, so s is itself a conformal dimension, the functional equation s ↦ 1 − s is the shadow involution at d = 1, and the critical line Re(s) = 1/2 is its fixed locus. That identification, s = Δ, is the centre of the programme. The zeros of ζ are read as conformal dimensions of a one-dimensional theory, and the principal series of that theory is the critical line.

s = Δ is known, and the Riemann Hypothesis is true: Alpöge proved it in Lean and the proof is machine-checked. The work of the programme is the reason the zeros lie on the line, proved from inside the d = 1 theory itself. GPPVerify contains the packet Plancherel theorem, the celestial state space with its unitary dilation action, the intertwining Φ C_p = U_p Φ for every prime at once, and the closing composition that a shadow isomorphism with reflection positivity implies Mathlib's `RiemannHypothesis`, proved as a theorem of the library. The equality called e_corr, the celestial pairing equals the arithmetic pairing in operator-weight form, is the named statement whose prime-sewn proof closes that argument without Alpöge's proof as an input, including certified obstructions that have closed the constant-weight versions of the statement. Routes that fail are kept in the library as no-go theorems, marked for what they are, so that nobody has to rediscover them.

The paper is *s = Δ*, at [doi:10.5281/zenodo.24673943](https://doi.org/10.5281/zenodo.24673943).

## Which Way Is Forward

*Which Way Is Forward* asks what the arrow of time is inside CPT. Every state carries three labels, q for charge, t for time direction, and h for handedness, which is parity. A CPT flip negates all three labels at once. The observable combination is χ = qt, and in that combination the charge flip and the time flip cancel. What does not cancel is parity. The residue of the flip that remains visible in the observables is h changing sign, and that parity residue is the exposed difference between the two images of the world.

There are two of everything, and the only difference between the two is their parity. A left-handed helicity going backwards in time is right-handed. Every electron is a positron read from the other image, and there is no imbalance to explain away. The two images are each complete in their own reading, and the apparent asymmetry between matter and antimatter, and between past and future, is the parity residue of one fold seen from one side.

The paper is *Which Way Is Forward?*, at [doi:10.5281/zenodo.24673853](https://doi.org/10.5281/zenodo.24673853).

## Holographic layers

The d = 2 celestial sphere and the d = 1 theory under it are two layers of one structure. Read at d = 2, a scaling mode has dimension Δ with principal series Re(Δ) = 1. Read at d = 1, the same mode is s = Δ, with principal series Re(s) = 1/2. The dimension halves and the involution is the same, because Δ = d·s in every dimension and the shadow Δ ↦ d − Δ is always the reflection s ↦ 1 − s̄. 1 is the space under infinity. Infinity is the anti-origin on the other side of the unit circle, and the critical strip folded along its centre line has its back and its front coinciding.

Physics is a layercake of holograms. Each layer is a Mellin or Pontryagin duality, so each dictionary between a boundary and its bulk is exact rather than an analogy, and the layers nest. Prime number theory is quantum gravity, because the zeros are the way gravitons scale, and the arithmetic layer and the gravitational layer are readings of the same scaling structure at different dimensions. The formalization carries this layer by layer, from the Tate layer for ℚ through the celestial state space to the Standard Model and quantum gravity sectors, with the physics proved as mathematics, because it is mathematics.

## Writing and elsewhere

The source text for the programme is *On the Nature of Nature*, and the project's home is [goldenphysics.org](https://goldenphysics.org). The formalization, with its live counts and technical blueprint, is at [lean.goldenphysics.org](https://lean.goldenphysics.org). I am on [LinkedIn](https://www.linkedin.com/in/toupin), and my ORCID is [0009-0003-7682-9579](https://orcid.org/0009-0003-7682-9579).

The formalization is built with a team of AI research seats working under my direction, on models from several different labs, because models from different places make different mistakes and catch each other's errors. Everything they produce answers to GPPVerify. A claim has to survive being challenged by the rest of the team, and then it has to survive Lean.

Open to research collaboration and expert consulting.
