This script computes and checks the major design requirements of a composite metal deck slab:

1. **Effective Span** for single or multiple supports (props).

2. **Cracked vs. Uncracked Moment of Inertia** for deflection checks.

3. **Deck / Concrete / Bar Stresses** under factored bending moment.

4. **Deflection** vs. code-limits.

5. **Negative & Temperature Steel** requirements.

***

**INTRODUCTION**

Everything is integrated into a single function that returns a dictionary of relevant results, ensuring a thorough design evaluation per recognized US design codes and the DN-4 deck manufacturer’s section properties.

The compute_metaldecking function provides a comprehensive, step-by-step design procedure for composite metal deck slabs, which are formed by pouring concrete over a cold-formed steel deck. These slabs are commonly used in multi-story buildings for floors and roofs because they offer efficient construction (the steel deck acts as both a working platform and permanent form) and reliable structural performance.

In this script, the composite system is analyzed according to guidelines derived from ACI 318 (for reinforced concrete design), ASCE 7 (for load combinations and serviceability requirements), and ANSI/SDI C-2017 (for composite steel deck-slab design). The steps involve:

Determining slab clear spans and adjusting for beam widths or continuous spans.
Calculating unit loads (dead, superimposed, and live loads) on a 1-meter wide strip.
Computing steel deck and concrete section properties (moment of inertia, modular ratio, etc.).

Checking cracked vs. uncracked behavior of the slab and calculating deflections.
Evaluating the stresses in concrete, the steel deck, and reinforcing bars.
Ensuring code compliance for deflection limits and negative reinforcement requirements.
All these checks and resulting values (stress utilization, deflection ratio, required rebar spacing, etc.) are collated into a Python dictionary for easy interpretation or further processing. This makes the function a useful tool for verifying composite metal deck slab designs efficiently.