The compute_metaldecking function provides a comprehensive, step-by-step design procedure for composite metal deck slabs, which are formed by pouring concrete over a cold-formed steel deck. These slabs are commonly used in multi-story buildings for floors and roofs because they offer efficient construction (the steel deck acts as both a working platform and permanent form) and reliable structural performance.

In this script, the composite system is analyzed according to guidelines derived from ACI 318 (for reinforced concrete design), ASCE 7 (for load combinations and serviceability requirements), and ANSI/SDI C-2017 (for composite steel deck-slab design). The steps involve:

Determining slab clear spans and adjusting for beam widths or continuous spans.
Calculating unit loads (dead, superimposed, and live loads) on a 1-meter wide strip.
Computing steel deck and concrete section properties (moment of inertia, modular ratio, etc.).

Checking cracked vs. uncracked behavior of the slab and calculating deflections.
Evaluating the stresses in concrete, the steel deck, and reinforcing bars.
Ensuring code compliance for deflection limits and negative reinforcement requirements.
All these checks and resulting values (stress utilization, deflection ratio, required rebar spacing, etc.) are collated into a Python dictionary for easy interpretation or further processing. This makes the function a useful tool for verifying composite metal deck slab designs efficiently.

***

**CONSTANTS AND DEFINITIONS**

**1. Unit Conversions**

* MM_TO_M helps convert mm to m. Needed when dealing with loads in kN/m or kN/m² vs. geometric input in mm.

**2. Unit Weights**

* UW_CONC (≈24 kN/m³) is for normal-weight concrete, here taken as 23.56 kN/m³, consistent with local/producer data.

* UW_STEEL is ~77 kN/m³ (some references use 77.0–78.5 kN/m³).

**3. Design Width**

* WIDTH = 1000 mm: We’re designing a 1 m strip of slab (common practice). All calculations scale to that strip.

**4. Beam Width**

* BEAM_WIDTH = 350 mm: If the slab is resting on a beam, we subtract this from the total length to find clear span (if beam_type requires).

**5. Effective Deck Width**

* The DN-4 manufacturer might specify an effective coverage of ~995 mm. We store 0.995 for certain area transformations or to adjust nominal deck area.

**NOMINAL DECK WIDTH**

Ref: [DN-Steel Deck 4](https://atepsmr.tripod.com/dns-deck4.html)

| t (mm) | As (mm²/mm) |
|--------|-------------|
| 0.8    | 1.021       |
| 1      | 1.276       |
| 1.2    | 1.532       |
| 1.6    | 2.042       |
