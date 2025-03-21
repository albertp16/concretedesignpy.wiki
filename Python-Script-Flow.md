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

***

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

`if data[5] == 0.8:`

    `isd = 304581.947`

`elif data[5] == 1.0:`

    `isd = 373367.871`

`elif data[5] == 1.2:`

    `isd = 442153.796`

`elif data[5] == 1.6:`

    `isd = 579725.646`

`else:`

    `raise ValueError("Invalid steel deck thickness")`

isd is the deck section moment of inertia per meter width (mm⁴).

Must match the deck’s tested or computed cross-sectional geometry.