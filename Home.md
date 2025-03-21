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

`MM_TO_M = 0.001          # Convert millimeters to meters
UW_CONC = 23.56          # Unit weight of concrete (kN/m³)
UW_STEEL = 77            # Approx. unit weight of steel (kN/m³)
WIDTH = 1000             # 1000 mm (i.e. 1 meter) width of slab for design
BEAM_WIDTH = 350         # Beam width to reduce clear span if needed
EFFECTIVE_WIDTH = 0.995  # Effective coverage width factor (DN-4 deck property)
`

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

w_ll = (live load in kPa) x vibration factor x 1000 x 0.001 = kN/m

***

**DISTANCE TO TOP BARS**

***

data[4] is the total slab thickness (mm).

cover is the concrete cover to top reinforcement.

data[15] = diameter of the top (negative) bars.

So we measure from the slab bottom to the top bar centroid. The formula subtracts cover & half bar diameter from the top surface.

`(Note: The naming dprime typically means distance to compression reinforcement or top bars, but usage can vary. Here it’s used for negative moment steel dimensioning.)`