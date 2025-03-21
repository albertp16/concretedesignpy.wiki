This script computes and checks the major design requirements of a composite metal deck slab:

1. **Effective Span** for single or multiple supports (props).

2. **Cracked vs. Uncracked Moment of Inertia** for deflection checks.

3. **Deck / Concrete / Bar Stresses** under factored bending moment.

4. **Deflection** vs. code-limits.

5. **Negative & Temperature Steel** requirements.

# **INTRODUCTION**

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

# **PYTHON SCRIPT FLOW**

**CONSTANTS AND DEFINITIONS**

**1. Unit Conversions**

* MM_TO_M helps convert mm to m. Needed when dealing with loads in kN/m or kN/m² vs. geometric input in mm.

**2. Unit Weights**

* UW_CONC ≈23.56 kN/m³ is for normal-weight concrete.

* UW_STEEL is ~77 kN/m³ (some references use 77.0–78.5 kN/m³).

**3. Design Width**

* WIDTH = 1000 mm: We’re designing a 1 m strip of slab (common practice). All calculations scale to that strip.

**4. Beam Width**

* BEAM_WIDTH = 350 mm: If the slab is resting on a beam, we subtract this from the total length to find clear span (if beam_type requires).

**5. Effective Deck Width**

* The DN-4 manufacturer might specify an effective coverage of ~995 mm. We store 0.995 for certain area transformations or to adjust nominal deck area.

***

**NOMINAL DECK WIDTH**

Ref: [DN-Steel Deck 4](https://atepsmr.tripod.com/dns-deck4.html)

| t (mm) | As (mm²/mm) |
|--------|-------------|
| 0.8    | 1.021       |
| 1      | 1.276       |
| 1.2    | 1.532       |
| 1.6    | 2.042       |

***

**DETERMINE IF BEAM WIDTH WILL BE TAKEN IN CONSIDERATION**

If beam_type = 1, we assume a concrete beam (width set to 0 means we’re not reducing slab span).

If beam_type = 2, we use the preset BEAM_WIDTH = VALUE mm to reduce the clear span.

***

**COMPUTE SLAB PERMANENT CLEAR SPAN**

data[9] = nspan (number of permanent continuous spans).
If nspan = 0, it’s effectively a single span.
If nspan > 1, we might approximate the clear span by dividing total length by nspan.

Depending on the beam type (data[2]), we either subtract widthbeam or not.
So span is the final design span in millimeters for the slab’s positive bending region.

***

**LIVE LOAD PER METER STRIP**

data[7] = live load (kN/m²).
data[11] = f_vibration, a factor that might amplify loads for dynamic/vibration service (or reduce it).
WIDTH = 1000 mm (design strip width).
MM_TO_M = 0.001 to convert mm → m, ensuring the final load is in kN/m.

w_l_l = (live load in kPa) x vibration factor x 1000 x 0.001 = kN/m

***

**DISTANCE TO TOP BARS**

data[4] is the total slab thickness (mm).

cover is the concrete cover to top reinforcement.

data[15] = diameter of the top (negative) bars.

So we measure from the slab bottom to the top bar centroid. The formula subtracts cover & half bar diameter from the top surface.

> (Note: The naming dprime typically means distance to compression reinforcement or top bars, but usage can vary. Here it’s used for negative moment steel dimensioning.)

***

**SECTION PROPERTIES SETUP**

asd: Steel Deck Area for the 1m strip. This presumably transforms the deck coverage difference if effective width < 1.0.

`asd = nominal_width * data[5] / EFFECTIVE_WIDTH`

abb: Bottom Bar Area

`abb = (data[13] / EFFECTIVE_WIDTH) * math.pi * math.pow(data[12], 2) / 4
`

aconc: Net concrete area in sq.mm for 1m width

`data[4] x 1000 - 18480`

18480 is a placeholder deduction for deck ribs or other geometric reason (a “TODO” to confirm).

es = 200000 MPa: Steel modulus, typical for reinforcement or deck steel.

ec = 4700 * sqrt(fc): Concrete modulus from ACI 318.

nmod = es / ec: Modular ratio; e.g. ~ (200,000 / 21,385) ≈ 9.35. This is used to transform steel into “equivalent concrete.”

data[4] = slab thickness

data[5] = steel deck thickness

data[12] = bottom bar diameter in mm

data[13] = number of bottom bars

***

**STEEL DECK MOMENT OF INERTIA**

Ref: [DN-Steel Deck 4](https://atepsmr.tripod.com/dns-deck4.html)

| t (mm) | isd (mm^4/mm) |
|--------|-------------|
| 0.8    | 518       |
| 1      | 648       |
| 1.2    | 777       |
| 1.6    | 1037       |

isd is the deck section moment of inertia per meter width (mm⁴).

Must match the deck’s tested or computed cross-sectional geometry.

`sn = isd / (50 - 18.333)`

`sp = isd / 18.333`

Possibly these are section moduli to the top & bottom fiber of the steel deck cross-section. (50 - 18.333) might represent the distance from deck top to centroid; 18.333 from deck bottom to centroid.

***

**WEIGHT COMPONENTS AND FACTORED LOADS**

wsd: Steel deck self-weight (kN/m).

Multiply deck area (mm²/m) by steel’s unit weight (kN/m³) and convert mm² to m² (÷1,000,000).

wconc: Concrete slab self-weight (kN/m) for the 1 m strip, similarly using aconc × UW_CONC / 1e6.

wsidl: Superimposed dead load in kN/m.

data[6] is sdl in kN/m² × 1 m → kN/m, plus “(data[3]/1000) * 23.56,” presumably an additional topping.

wcl: Possibly a construction load or additional load for forms

w1: Factored load for the construction stage, using something like 1.6 × wconc + 1.2 × wsd + 1.4 × wcl.

wp: Factored load for the service or final stage, i.e. 1.6 × wll + 1.2 × (wsidl + wconc + wsd).

***

**TEMPORARY PROPS AND FORMING STRESS**

data[10] = number of props used during pouring. More props => the effective span for the wet load is shorter. So we define spanprop = span / (nprops + 1).

fip1 and fip2 reflect approximate deck pre-stress or deck stress at midspan under wet concrete. They differ by the coefficient (0.125 vs 0.08) to account for different structural continuity assumptions.

0.95 factor might be a reduction factor or partial safety factor.

Dividing by sn transforms the moment to a fiber stress in the steel deck.

`if data[10] == 0:`

    `fipa = fip1`

`else:`

    `fipa = fip2`

`if fipa < 0.95 * data[8]:`

    `fip = fipa`

`else:`

    `fip = data[8]`

This ensures the deck’s “initial forming stress” doesn’t exceed 95% of deck yield. If it does, set it to data[8] (the deck yield).

Ultimately, fip is the pre-stress offset subtracted from deck’s allowable capacity.


***

**CRACKED AND UNCRACKED SECTION INERTIA (POSITIVE BENDING)**

ax, bx, cx: These appear to be coefficients for solving a quadratic that finds the neutral axis location (ac) in the cracked section. A typical approach is to assume a linear strain distribution, set the internal tension = internal compression, and solve for the neutral axis.

Once ac is found, the code computes ic = moment of inertia of the cracked section. The terms include:

* (1000/3/nmod) x ac^3: Possibly the compressed concrete block’s inertia.
isd: The steel deck’s own inertia.

* asd x (distance)^2 and abb x (distance)^2: Parallel axis shift of steel deck area & rebar to the new NA.

`sc = ic / (data[4] - ac): The section modulus from top or bottom (depending on sign convention).`

`b2 = 534`
`aux = (WIDTH - b2) / (2 * nmod)`
`bux = (asd + abb) + (b2 * data[4] / nmod)`
`cux = (`
    `asd * (data[4] - 22.149)`
    `+ abb * (data[4] - data[14])`
    `+ b2 * math.pow(data[4], 2) / (2 * nmod)`
`)`
`auc = (-bux + math.sqrt(bux**2 + 4 * aux * cux)) / (2 * aux)`

`iuc = (`
    `(1000 / 3 / nmod) * math.pow(auc,3)`
    `+ asd * math.pow(data[4] - auc - 22.149,2)`
    `+ abb * math.pow(data[4] - auc - data[14],2)`
    `+ (534 / 3 / nmod) * math.pow(data[4] - auc,3)`
`)`
`suc = iuc / 22.149`

Similar approach for the uncracked section. Possibly b2=534 mm is the rib base width (some geometry specific to this deck). The code solves another quadratic to find the neutral axis without tension cracks.

Then iuc is the uncracked moment of inertia.

Finally:

`iave = (iuc + ic) / 2`

The average of cracked & uncracked inertia, consistent with some design references (ACI, ANSI/SDI) for an approximate deflection calculation.

***

**FACTORED MOMENTS AT MIDSPAN/SUPPORT**

data[16] = coefficient for negative moment region at support, e.g. 0.1 for a certain continuous condition. The function multiplies by wp * L².

For midspan in a simple span: $M = w L^2 / 8 \Rightarrow 0.125,w,L^2$.

For two-span continuous: might use 0.08 as an approximate.

Dividing span by 1000 converts to meters for the load calculations in kN·m.

***

**CONCRETE STRESS CHECK**

fc_calc: Tension stress in concrete? Actually, it’s more typical to see compressive stress. This code uses moment × distance ($ac$) / $ic$ × $1/nmod$ to get an extreme fiber stress, scaled by 1,000,000 for unit conversion.

allowablefc = 0.85 × $f'_c$. That is a reduced compressive strength used in a working stress sense.

We compare $\sigma_\text{c} / (0.85, f'_c)$; if < 1, then OK.

**STEEL DECK STRESS CHECK**

fsd: Tension stress in the deck at the bottom fiber = $M \times (depth) / I$.
Factor 1,000,000 adjusts from kN·m to N·mm if needed.

allowablefsd = $0.85 , f_{y,\text{deck}} - f_{ip}$, i.e. the deck yield minus the “initial forming stress” portion.

* If the offset is > 0.85 x yield, that might make the net “allowable” negative, hence the check for < 0.

Compare fsd / allowablefsd; < 1 means pass, > 1 means fail.

***

**STEEL BAR STRESS CHECK**

Similar to deck stress, but for rebar:

* $\sigma_s = M \cdot \text{(depth to bars)} / I$.

Compare to $0.9, f_y$ as the working limit. If $\sigma_s \le 0.9, f_y$, we call it SAFE.

***

**DEFLECTION CHECK (LIVE LOAD AND TOTAL)**

These formulas are simplified from beam deflection equations. The 0.013 is a coefficient combining factors like $5/384$ plus unit conversions.

deflection_LL uses live load only (wll).

deflection uses live + dead (including deck + concrete + superimposed).

Compare each to the typical span/360 or span/240 limit from ACI/ASCE. If the ratio < 1, SAFE.

***

**NEGATIVE REINFORCEMENT AT SUPPORT**

This is solving a quadratic to find required area of steel $A_s$ for negative moment capacity at supports.

If nspan = 0, no negative moment region for a simply supported span, so no negative bars needed.

If continuous, it calculates $A_{s,\text{neg}}$ from a rearranged ACI flexural formula. Then divides by bar area $\pi (d_{\text{top bar}})^2/4$ to find number of bars.

Spacing:

`if nbar_neg == 0:`
    `sneg = 0`
`else:`
    `sneg = 1000 / nbar_neg`

This yields a bar spacing (in mm) for the top negative reinforcement. For example, if you need 3 bars in 1 m, spacing = ~333 mm.

***

**TEMPERATURE (SHRINKAGE) REINFORCEMENT**

A common code minimum for temperature/shrinkage steel is ~0.002 × cross-sectional area of concrete (or 0.18% by area).

If aww is that minimum steel area, we find how many bars of diameter data[17] (distribution steel) are required in 1 m, then compute spacing.

***

**RETURN RESULTS**

The calling script (if __name__ == "__main__":) iterates over various slab panels, calls compute_metaldecking, and prints out pass/fail notes for deck stress, concrete stress, steel bar stress, and deflections. It also prints the recommended negative reinforcement and temperature steel spacing.

# **REFERENCES**

1. **ANSI/SDI C-2017** – Standard for Composite Steel Floor Deck-Slabs. Steel Deck Institute.

2. **ACI 318-19** – Building Code Requirements for Structural Concrete, American Concrete Institute.

3. **ASCE 7-16** – Minimum Design Loads and Associated Criteria for Buildings and Other Structures, American Society of Civil Engineers.

4. **DN-4 Deck Catalog** – Manufacturer’s data for cross-sectional properties, moment of inertia, and coverage of DN-4 steel decking.

5. **Structure Magazine (Aug 2018)** – “Composite Steel Deck-Slabs with Supplemental Reinforcing Bars” by V. Degtyarev, highlights moment of inertia approximation and partial composite action.