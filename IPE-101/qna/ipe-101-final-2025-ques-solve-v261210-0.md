# IPE 101 – Engineering Materials: Final Examination 2025 – Model Answers

**Bangladesh University of Textiles (BUTEX)**
B.Sc. in Textile Engineering (For Affiliated Colleges) · Level-1 Term-II · Final Examination 2025
**Subject:** Engineering Materials · **Code:** IPE 101 · **Time:** 3.0 hrs
**Total marks:** 72 (Part A: 3 × 12 = 36 and Part B: 3 × 12 = 36, "answer any three" in each part). See the note on interpretation below. This file solves **all eight** questions, every part.

> **How to use this file**
> Each sub-part restates the question and its marks in a quote block, followed by the model answer. In the exam, write only the "model answer" portion at the depth that matches the marks; the *Extra work* block after each question is for revision. Images are SVG files in `../../assets/`; the file names are case-sensitive. Values marked *approx.* are standard textbook values or ranges.

> **Note on interpretation (paper as printed)**
> The paper prints "Full Marks: 72" beside Part A, but three questions of 12 marks give 36 for Part A. The most probable reading is that 72 is the total for Parts A + B (36 + 36). Wherever a question is ambiguous, a separate *Note on interpretation* is given at that question.

## Table of Contents

- [Part A](#part-a)
  - [Question 1](#question-1)
  - [Question 2](#question-2)
  - [Question 3](#question-3)
  - [Question 4](#question-4)
- [Part B](#part-b)
  - [Question 5](#question-5)
  - [Question 6](#question-6)
  - [Question 7](#question-7)
  - [Question 8](#question-8)
- [Formula and key-fact sheet](#formula-and-key-fact-sheet)
- [Most important topics](#most-important-topics)
- [Assets used](#assets-used)

---

# Part A

*(Answer any three questions)*

## Question 1

### 1(a) Importance of mechanical properties

> **Q1(a)** Why the mechanical properties of materials are important? **[3 marks]**

**Definition.** Mechanical properties describe how a material responds to applied forces (tension, compression, shear, impact, fatigue, heat plus load). They are measured by standard tests (tensile, hardness, impact, fatigue, creep).

**Why they are important**

1. **Selection of material:** the engineer matches the property to the service load. Example: a crankshaft needs high strength and fatigue resistance, so medium-carbon alloy steel is chosen, not cast iron.
2. **Safe design:** allowable (design) stress = yield strength ÷ factor of safety, so a wrong value means failure. Example: a crane hook designed on the yield strength of mild steel (about 250 MPa, approx.).
3. **Predicting service life and failure mode:** ductile materials give warning by deforming; brittle ones fracture suddenly. Example: mild steel bridge girders deform visibly before collapse; glass shatters suddenly.
4. **Manufacturing suitability:** ductility and malleability decide whether a metal can be drawn, rolled or forged; hardness decides machinability and wear. Example: copper is drawn into wire because of high ductility.
5. **Economy and quality control:** tests on samples confirm batch quality and allow the cheapest adequate material to be used.

### 1(b) Stress–strain curve of mild steel

> **Q1(b)** Draw stress-strain curve of mild steel and label it properly. **[5 marks]**

![Engineering stress-strain curve of mild steel with points A to G, elastic and plastic regions](../../assets/ipe-101-q1b-mild-steel-stress-strain.svg)

*Figure 1: Engineering stress–strain curve of mild steel (schematic, not to scale).*

**Explanation of the labelled points**

| Point / region | Name | Meaning | Example (mild steel, approx.) |
| --- | --- | --- | --- |
| O–A | Proportional (linear elastic) region | σ = Eε (Hooke's law); slope = Young's modulus E | E ≈ 200 GPa |
| A | Proportional limit | Stress where linearity ends | about 200 MPa |
| B | Elastic limit | Maximum stress with full recovery on unloading | just above A |
| C | Upper yield point | Stress at which yielding starts (dislocations break free of carbon atmospheres) | about 250–300 MPa |
| D | Lower yield point | Stress drops to a steady lower value | about 230–250 MPa |
| D–E | Yield plateau | Strain increases at nearly constant stress (Lüders bands) | about 1–2 % strain |
| E–F | Strain-hardening region | Dislocation multiplication; stress rises again | – |
| F | Ultimate tensile strength (UTS) | Maximum engineering stress; necking starts | about 400–500 MPa |
| F–G | Necking | Local reduction of area; engineering stress falls | – |
| G | Fracture point | Specimen breaks (cup-and-cone fracture) | about 20–25 % elongation |

**Regions.** O to B is the **elastic region** (deformation recoverable); beyond B is the **plastic region** (permanent deformation). Hooke's law: $\sigma = E\varepsilon$, where $\sigma = F/A_0$ and $\varepsilon = \Delta L / L_0$.

### 1(c) Length of the sliding bearing

> **Q1(c)** A journal 25 mm in diameter supported in sliding bearings has a maximum end reaction of 2500 N and allowable bearing pressure of 5 N/mm², find the length of the sliding bearing. **[4 marks]**

![Journal in a sliding bearing with load, diameter and projected area](../../assets/ipe-101-q1c-sliding-bearing.svg)

*Figure 2: Sliding bearing – load W acts on the projected area d × l.*

**Given:** $d = 25$ mm, $W = 2500$ N (maximum end reaction = load carried by the bearing), $p = 5$ N/mm².

**Formula.** Bearing pressure is load per unit projected area:

$$p = \frac{W}{d \times l} \quad\Rightarrow\quad l = \frac{W}{p \times d}$$

**Substitution and calculation**

$$l = \frac{2500\ \text{N}}{5\ \text{N/mm}^2 \times 25\ \text{mm}} = \frac{2500}{125}\ \text{mm} = 20\ \text{mm}$$

**Final answer: l = 20 mm.**

**Sanity check.** $p = 2500 / (25 \times 20) = 2500/500 = 5$ N/mm² ✓ (equals the allowable pressure). Units: N ÷ (N/mm² · mm) = mm ✓. A ratio $l/d = 0.8$ is within the usual range for sliding bearings (about 0.5–2).

> **Note on interpretation.** The "maximum end reaction" is taken as the radial load W on that bearing, and the pressure is based on the projected area $d \times l$ (standard assumption). A longer bearing is always safer for pressure, so 20 mm is the *minimum* length.

### Extra work for Question 1

**Key points / quick revision**

- Mechanical properties = response to load; selection, design, failure prediction, processing.
- Proportional limit ≈ elastic limit < yield < UTS; fracture stress (engineering) is below UTS for ductile metals.
- Only mild/low-carbon steel shows a sharp yield point and yield plateau; others use 0.2 % offset yield.
- Bearing pressure $p = W/(dl)$; projected area, not curved area.

**Common mistakes**

- Using $\pi d l$ or $\pi d^2/4$ as the bearing area.
- Drawing the curve ending at UTS (forgetting necking) or labelling true stress.
- Forgetting units (N/mm² = MPa).

**Memory trick.** *"PEY-SUN-F"*: **P**roportional, **E**lastic, **Y**ield (upper/lower), **S**train hardening, **U**TS, **N**ecking, **F**racture.

**Likely follow-up questions**

1. Differentiate engineering stress–strain from true stress–strain.
2. What is the 0.2 % offset yield strength and when is it used?
3. Define toughness and resilience using the stress–strain curve (areas).

---

## Question 2

### 2(a) Alloy steel and purpose of alloying

> **Q2(a)** Define alloy steel. Mention the purpose of alloying steel. **[3 marks]**

**Definition.** An alloy steel is a steel to which one or more alloying elements (such as Cr, Ni, Mo, V, W, Mn above about 1.65 %, Si above about 0.6 %) are **deliberately added** in specified amounts, beyond the normal Mn, Si and residual S, P of plain carbon steel, to obtain special properties. Classification (approx.): low-alloy steel (total alloy < 5 %), medium (5–10 %), high-alloy (> 10 %).

**Purposes of alloying**

| Purpose | Main elements | Example steel |
| --- | --- | --- |
| Increase hardenability and strength | Cr, Mo, Ni, Mn | Cr–Mo steel (e.g. AISI 4130) for shafts and pressure parts |
| Improve toughness, esp. at low temperature | Ni | 3.5 % Ni steel for cryogenic tanks |
| Corrosion and oxidation resistance | Cr (above about 11 %), Ni | Stainless steel 18Cr–8Ni (AISI 304) |
| Retain hardness at high temperature (red hardness) | W, Mo, V, Co | High-speed tool steel (18W–4Cr–1V) |
| Wear resistance | Cr, Mn, V | Hadfield manganese steel (12–14 % Mn) for rail crossings |
| Grain refinement, strength with weldability | V, Nb, Ti | HSLA (microalloyed) steel for pipelines and bridges |
| Special physical properties | Si, Ni | Silicon steel for transformer cores; Invar (36 % Ni) for low expansion |

### 2(b) BCC versus FCC stability

> **Q2(b)** In between BCC and FCC structure, which is more stable and why? **[4 marks]**

> **Note on interpretation.** "More stable" is answered in two ways: (i) in terms of packing and bonding energy, FCC is the more stable (closer-packed) arrangement; (ii) for iron specifically, the stable form depends on temperature (BCC below 912 °C, FCC from 912 to 1394 °C, BCC again from 1394 °C to the melting point). Both are covered; the general answer is **FCC**.

![BCC and FCC unit cells with coordination number, atoms per cell and atomic packing factor](../../assets/ipe-101-q2b-bcc-fcc-unit-cells.svg)

*Figure 3: BCC and FCC unit cells (reduced-sphere drawing).*

| Property | BCC | FCC |
| --- | --- | --- |
| Atoms per unit cell | 2 | 4 |
| Coordination number | 8 | 12 |
| Atomic packing factor (APF) | 0.68 | 0.74 |
| Relation of a and r | $a = 4r/\sqrt{3}$ | $a = 2\sqrt{2}\,r$ |
| Close-packed planes | none (not close packed) | {111} (close packed) |
| Interstitial hole size | smaller (max. about 0.29 r) | larger (about 0.41 r octahedral) |
| Carbon solubility in iron | 0.022 % (α), at 727 °C | 2.14 % (γ), at 1147 °C |
| Examples | α-Fe, δ-Fe, Cr, W, Mo | γ-Fe, Cu, Al, Ni, Au |

**Why FCC is more stable (in general).** FCC has more nearest neighbours (12 against 8) and a higher packing density (74 % against 68 %). More bonds per atom and less free volume mean a lower enthalpy (lower internal energy), so the FCC (or HCP) arrangement is the more stable one at low-to-moderate temperature for most metals (Cu, Al, Ni, Au are FCC).

**The case of iron (temperature dependence).**

- Up to 912 °C: BCC α-iron is stable. This is explained mainly by the magnetic (ferromagnetic) energy contribution, which lowers the energy of the BCC structure.
- 912–1394 °C: FCC γ-iron (austenite) is stable, the denser arrangement.
- 1394–1538 °C: BCC δ-iron is stable again. At high temperature the more open BCC lattice has higher vibrational entropy, which lowers its free energy ($G = H - TS$).

**Conclusion.** FCC is the more closely packed and lower-energy structure, hence more stable in general; in iron the stable form changes with temperature (BCC → FCC → BCC).

**APF derivation (for full marks)**

$$\text{BCC: } APF = \frac{2\cdot\frac{4}{3}\pi r^3}{(4r/\sqrt{3})^3} = \frac{\pi\sqrt{3}}{8} = 0.68 \qquad \text{FCC: } APF = \frac{4\cdot\frac{4}{3}\pi r^3}{(2\sqrt{2}\,r)^3} = \frac{\pi}{3\sqrt{2}} = 0.74$$

### 2(c) Iron–iron carbide equilibrium diagram

> **Q2(c)** Draw the iron-iron carbide equilibrium diagram labeled with the common names for the structure. **[5 marks]**

![Iron-iron carbide equilibrium diagram with phase fields, eutectic, eutectoid and peritectic temperatures](../../assets/ipe-101-q2c-iron-iron-carbide-diagram.svg)

*Figure 4: Fe–Fe₃C equilibrium diagram (schematic; carbon from 0 to 6.67 wt %).*

**Common names of the phases and constituents**

| Name | Description |
| --- | --- |
| δ-ferrite | Interstitial solid solution of C in BCC iron, stable from about 1394 °C to the melting point; max. solubility about 0.09 % C at 1493 °C |
| α-ferrite | Solid solution of C in BCC iron; max. 0.022 % C at 727 °C; soft, ductile, magnetic below 768 °C |
| Austenite (γ) | Solid solution of C in FCC iron; max. 2.14 % C at 1147 °C; non-magnetic, soft, ductile |
| Cementite (Fe₃C) | Iron carbide, 6.67 % C; very hard and brittle |
| Pearlite | Eutectoid mixture of alternating lamellae of ferrite and cementite (0.76 % C) |
| Ledeburite | Eutectic mixture of austenite and cementite (4.3 % C); becomes pearlite + cementite below 727 °C |
| Liquid (L) | Molten Fe–C solution |

**Invariant reactions and critical lines (approx.)**

| Reaction | Temperature | Composition | Equation |
| --- | --- | --- | --- |
| Peritectic | about 1493 °C | about 0.16–0.18 % C | L (0.53 % C) + δ (0.09 % C) → γ (0.17 % C) |
| Eutectic | 1147 °C | 4.3 % C | L → γ (2.14 % C) + Fe₃C (ledeburite) |
| Eutectoid | 727 °C | 0.76–0.8 % C | γ (0.76 % C) → α (0.022 % C) + Fe₃C (pearlite) |

- **A₁** = 727 °C eutectoid line (lower critical temperature).
- **A₃** = line from 912 °C (pure iron) to 727 °C at 0.76 % C (γ → α begins on cooling).
- **Acm** = line from the eutectoid point to 2.14 % C at 1147 °C (cementite begins to precipitate from austenite).
- Maximum solubility of carbon: 0.022 % in ferrite, 2.14 % in austenite. Steels have less than 2.14 % C; cast irons have 2.14–6.67 % C.

**Microstructures of slowly cooled steels**

| Steel | Carbon | Structure at room temperature | Example |
| --- | --- | --- | --- |
| Hypo-eutectoid | 0.022–0.76 % | Proeutectoid (primary) ferrite + pearlite; more pearlite as C rises | 0.2 % C structural steel |
| Eutectoid | 0.76 % | 100 % pearlite | 0.8 % C rail/spring steel |
| Hyper-eutectoid | 0.76–2.14 % | Proeutectoid cementite along grain boundaries + pearlite | 1.2 % C tool steel |

**Lever-rule example (0.4 % C steel, just below 727 °C).** Fraction of pearlite $= (0.40 - 0.022)/(0.76 - 0.022) = 0.378/0.738 = 0.512$ (51.2 %); proeutectoid ferrite = 48.8 %.

### Extra work for Question 2

**Key points / quick revision**

- Alloy steel: deliberate additions; purposes = hardenability, strength, toughness, corrosion/heat/wear resistance.
- BCC: CN 8, APF 0.68, 2 atoms; FCC: CN 12, APF 0.74, 4 atoms.
- Iron: α (BCC) < 912 °C, γ (FCC) 912–1394 °C, δ (BCC) > 1394 °C.
- Fe–Fe₃C: peritectic 1493 °C, eutectic 4.3 % C at 1147 °C, eutectoid 0.76 % C at 727 °C, 6.67 % C = cementite.

**Common mistakes**

- Writing 1493 °C peritectic composition as 0.76 % C or confusing eutectic and eutectoid.
- Saying α-ferrite dissolves 2.14 % C (that is austenite).
- Drawing the diagram without axis labels or without the 6.67 % C limit.
- Claiming FCC is "always" the stable phase of iron.

**Memory trick.** *Peri-tectic* = **L + solid → solid** (top left); *eu-tectic* = **L → two solids** (4.3 %); *eutectoid* = **solid → two solids** (0.76 %). Numbers: 0.022, 0.76, 2.14, 4.3, 6.67 ("zero-two-two, seven-six, two-one-four, four-three, six-six-seven").

**Likely follow-up questions**

1. Explain the formation of pearlite and draw its microstructure.
2. Calculate the phase fractions of a 1.0 % C steel at room temperature.
3. Differentiate steel and cast iron on the basis of the Fe–Fe₃C diagram.

---

## Question 3

### 3(a) Creep failure

> **Q3(a)** What is Creep failure and when this failure occurs? **[3 marks]**

**Definition.** Creep is the slow, time-dependent, permanent (plastic) deformation of a material under a **constant stress** (usually below the yield strength) at **high temperature**. **Creep failure** is the fracture (rupture) or excessive deformation that results after long exposure.

**When it occurs**

1. Temperature above about **0.4 $T_m$** ($T_m$ = absolute melting temperature, in K); for steels this is roughly above 350–400 °C. Lead and tin creep at room temperature.
2. Under a constant (often moderate) stress that is sustained for a long time (hours to years).
3. Higher stress or higher temperature shortens the time to failure.

![Creep curve showing instantaneous strain, primary, secondary and tertiary creep and rupture](../../assets/ipe-101-q3a-creep-curve.svg)

*Figure 5: Typical creep curve at constant stress and temperature.*

**Stages**

| Stage | Name | Creep rate | Cause |
| --- | --- | --- | --- |
| I | Primary | Decreasing | Strain hardening (dislocation pile-up) |
| II | Secondary (steady state) | Constant, minimum | Balance of hardening and recovery (dislocation climb) |
| III | Tertiary | Increasing | Necking, grain-boundary voids and cracks → rupture |

**Examples:** gas-turbine blades, steam boiler tubes and super-heater pipes, furnace parts, nuclear fuel cladding, lead cable sheathing.

**Mechanisms (extra).** Dislocation climb and glide, vacancy diffusion (Nabarro–Herring, Coble creep) and grain-boundary sliding. **Resistance:** high melting point, coarse grains or single crystals (turbine blades), solid-solution and precipitate strengthening (Ni superalloys).

### 3(b) Atomic packing factor and the seven crystal systems

> **Q3(b)** What is atomic packing factor? With figure discuss seven basic crystal systems. **[5 marks]**

**Atomic packing factor (APF).** It is the fraction of the unit-cell volume occupied by atoms, assuming hard touching spheres:

$$APF = \frac{\text{number of atoms per cell} \times \text{volume of one atom}}{\text{volume of the unit cell}} = \frac{n\cdot\frac{4}{3}\pi r^3}{V_c}$$

![Hard-sphere geometry of SC, FCC and BCC unit cells used for the APF calculation](../../assets/ipe-101-q3b-apf-geometry.svg)

*Figure 6: Close-packed direction in SC, FCC and BCC cells.*

| Structure | Atoms/cell | Relation | APF | Coordination no. | Example |
| --- | --- | --- | --- | --- | --- |
| Simple cubic (SC) | 1 | $a = 2r$ | $\pi/6 = 0.52$ | 6 | Polonium (α-Po) |
| BCC | 2 | $a = 4r/\sqrt{3}$ | $\pi\sqrt{3}/8 = 0.68$ | 8 | α-Fe, Cr, W |
| FCC | 4 | $a = 2\sqrt{2}\,r$ | $\pi/(3\sqrt{2}) = 0.74$ | 12 | Cu, Al, γ-Fe |
| HCP (ideal c/a = 1.633) | 6 | $a = 2r$ | $\pi/(3\sqrt{2}) = 0.74$ | 12 | Zn, Mg, Ti |

Worked check for SC: $APF = \dfrac{1\cdot\frac{4}{3}\pi r^3}{(2r)^3} = \dfrac{4\pi/3}{8} = \dfrac{\pi}{6} = 0.5236$.

**Seven crystal systems.** A unit cell is defined by the edge lengths a, b, c and the angles α (between b and c), β (between a and c), γ (between a and b). All crystals fit into seven systems.

![Unit cell drawings of the seven crystal systems: cubic, tetragonal, orthorhombic, rhombohedral, monoclinic, hexagonal and triclinic](../../assets/ipe-101-q3b-seven-crystal-systems.svg)

*Figure 7: The seven crystal systems (dashed lines are hidden edges).*

| System | Axial lengths | Axial angles | Example |
| --- | --- | --- | --- |
| Cubic | a = b = c | α = β = γ = 90° | NaCl, Cu, α-Fe |
| Tetragonal | a = b ≠ c | α = β = γ = 90° | White tin (β-Sn), TiO₂ (rutile) |
| Orthorhombic | a ≠ b ≠ c | α = β = γ = 90° | α-Sulphur, BaSO₄ |
| Rhombohedral (trigonal) | a = b = c | α = β = γ ≠ 90° | Calcite (CaCO₃), Bi |
| Hexagonal | a = b ≠ c | α = β = 90°, γ = 120° | Zn, Mg, graphite |
| Monoclinic | a ≠ b ≠ c | α = γ = 90° ≠ β | Gypsum, monoclinic sulphur |
| Triclinic | a ≠ b ≠ c | α ≠ β ≠ γ ≠ 90° | CuSO₄·5H₂O, microcline feldspar |

The seven systems give **14 Bravais lattices** when lattice points at the body, face or base centres are included (e.g. cubic has SC, BCC and FCC).

### 3(c) Effect of carbon on plain carbon steel

> **Q3(c)** How does the carbon percentage influence the mechanical properties of plain carbon steel? **[4 marks]**

![Schematic variation of tensile strength, hardness, ductility and toughness with carbon content](../../assets/ipe-101-q3c-carbon-effect-properties.svg)

*Figure 8: Effect of carbon on the properties of slowly cooled plain carbon steel (schematic).*

**Reason.** Increasing carbon increases the amount of hard cementite (Fe₃C) in the pearlite and the volume of pearlite (0 % at 0.022 % C to 100 % at 0.76 % C). Hard cementite lamellae obstruct dislocation movement, hence strength and hardness rise and ductility falls.

| Property | Effect as C increases (up to about 0.8–1 %) |
| --- | --- |
| Tensile strength, yield strength | Increases (levels off, then may fall above about 0.9 % because a brittle cementite network forms) |
| Hardness | Increases steadily |
| Ductility (% elongation, % reduction of area) | Decreases |
| Toughness (impact energy) | Decreases; ductile–brittle transition temperature rises |
| Weldability, machinability (cold forming) | Decrease (hardening and cracking in the heat-affected zone) |
| Hardenability (response to quenching) | Increases |
| Density, melting point, electrical conductivity | Slight decrease |

| Class | Carbon (approx.) | Typical properties (approx.) | Uses |
| --- | --- | --- | --- |
| Low-carbon (mild) steel | up to 0.3 % | UTS 350–500 MPa, elongation 25–35 %, ductile, weldable, cannot be hardened by quenching | Sheets, wire, nails, rivets, car bodies, structural sections, machine parts |
| Medium-carbon steel | 0.3–0.6 % | UTS 500–800 MPa, elongation 15–25 %, can be heat treated | Shafts, axles, gears, connecting rods, rails |
| High-carbon steel | 0.6–1.4 % | UTS 700–1000+ MPa, hard, wear resistant, brittle, low ductility | Springs, knives, chisels, drills, cutting tools, dies, wire rope |

### Extra work for Question 3

**Key points / quick revision**

- Creep: time-dependent strain, constant σ, T > 0.4 $T_m$; three stages; rupture.
- APF: SC 0.52, BCC 0.68, FCC 0.74, HCP 0.74.
- Seven systems; 14 Bravais lattices; cubic a = b = c, 90°.
- Carbon ↑ → strength, hardness ↑; ductility, toughness, weldability ↓.

**Common mistakes**

- Using °C instead of kelvin for the 0.4 $T_m$ rule.
- Writing "rhombohedral: a = b ≠ c" or giving hexagonal γ = 90°.
- Saying that strength always rises with carbon (it saturates above eutectoid).
- Forgetting the instantaneous (elastic) strain at the start of the creep curve.

**Memory trick.** Crystal systems: **"C-T-O-R-H-M-T"** = Cubic, Tetragonal, Orthorhombic, Rhombohedral, Hexagonal, Monoclinic, Triclinic ("Cats Take Over Real Houses, Making Trouble"). Angles: all 90° for the first three; the number of equal edges falls from 3 to 0 down the list.

**Likely follow-up questions**

1. Derive the APF of FCC and HCP.
2. Explain the factors that affect creep and how to resist it.
3. Classify plain carbon steels and state the applications of each class.

---

## Question 4

### 4(a) Corrosion and its prevention

> **Q4(a)** Define corrosion. How many methods can be applied to prevent corrosion? **[4 marks]**

**Definition.** Corrosion is the gradual, destructive, unwanted chemical or electrochemical attack of a metal by its environment, converting it into oxide, hydroxide, sulphide or salt. Example: rusting of iron, $\text{Fe} \to \text{Fe}^{2+} + 2e^-$.

![Electrochemical corrosion cell with anode, cathode, electrolyte and electron flow](../../assets/ipe-101-q4a-corrosion-cell.svg)

*Figure 9: Electrochemical corrosion cell (rusting of iron).*

**Mechanism (wet / electrochemical corrosion).** Four elements are needed: **anode** (corrodes), **cathode** (protected), **electrolyte** (moisture with dissolved salts or acid) and a **metallic path** for electrons.

- Anode (oxidation): $\text{Fe} \to \text{Fe}^{2+} + 2e^-$
- Cathode (neutral or alkaline water, oxygen present): $\text{O}_2 + 2\text{H}_2\text{O} + 4e^- \to 4\text{OH}^-$
- Cathode (acid, no oxygen): $2\text{H}^+ + 2e^- \to \text{H}_2$
- Rust: $\text{Fe}^{2+} + 2\text{OH}^- \to \text{Fe(OH)}_2$, then oxidised to $\text{Fe(OH)}_3$ / $\text{Fe}_2\text{O}_3 \cdot x\text{H}_2\text{O}$.

> **Note on interpretation.** "How many methods?" has no single fixed number in textbooks (lists of 5 to 8 occur). Here the methods are grouped into **seven** main methods, stated clearly so that the count is unambiguous.

```mermaid
flowchart TD
    A["Corrosion prevention: 7 methods"] --> B["1. Proper material selection"]
    A --> C["2. Alloying"]
    A --> D["3. Protective coatings"]
    A --> E["4. Cathodic protection"]
    A --> F["5. Corrosion inhibitors"]
    A --> G["6. Environment control"]
    A --> H["7. Proper design"]
```

| No. | Method | Principle | Example |
| --- | --- | --- | --- |
| 1 | Material selection | Use a metal that is naturally resistant in that environment | Copper–nickel tubes for sea water; titanium for chemical plant |
| 2 | Alloying | Add elements that form a stable passive film | Stainless steel (Fe + 18 % Cr + 8 % Ni) |
| 3 | Protective coatings | Separate the metal from the environment: metallic (galvanizing, tinning, electroplating with Cr/Ni), organic (paint, enamel, plastic), inorganic (anodizing, phosphating, ceramic enamel) | Zinc-galvanized roofing sheets; anodized aluminium |
| 4 | Cathodic protection | Make the structure the cathode: *sacrificial anode* (Zn, Mg, Al) or *impressed current* (external DC, inert anodes) | Zn blocks on ship hulls; Mg anodes on buried pipelines |
| 5 | Inhibitors | Chemicals in small amounts form a film or slow the reactions | Chromates and nitrites in cooling water; amines in boilers |
| 6 | Environment control | Remove oxygen, moisture, chlorides; control pH | Deaeration of boiler water; silica gel in packaging |
| 7 | Proper design | Avoid crevices, sharp corners, water traps, and dissimilar-metal contact; provide drainage | Insulating washer between steel and brass joint |

### 4(b) Plain carbon steel and mechanical properties

> **Q4(b)** Define plain carbon steel. Mention the mechanical properties of materials. **[4 marks]**

**Definition.** Plain carbon steel is an alloy of iron and carbon (carbon up to about 2.1 %, practically 0.05–1.5 %) containing only small amounts of Mn (up to about 1.65 %), Si (up to about 0.6 %) and residual impurities (S, P), with **no deliberately added alloying element**. Its properties are controlled mainly by carbon content. Example: 0.2 % C mild steel for bolts.

```mermaid
flowchart LR
    P["Plain carbon steel"] --> L["Low carbon: up to 0.3 % C"]
    P --> M["Medium carbon: 0.3 to 0.6 % C"]
    P --> H["High carbon: 0.6 to 1.4 % C"]
```

**Mechanical properties of materials**

| Property | Definition | Example |
| --- | --- | --- |
| Strength | Ability to resist applied load without failure (yield, tensile, compressive, shear) | High-strength steel in bridge cables |
| Hardness | Resistance to indentation, scratching and wear | Hardened steel file; diamond |
| Ductility | Ability to be drawn into wire (large plastic strain in tension) | Copper, gold wire |
| Malleability | Ability to be hammered or rolled into sheets (plastic strain in compression) | Aluminium foil, lead sheet |
| Toughness | Energy absorbed up to fracture | Low-carbon steel in car bumpers |
| Elasticity | Ability to return to original shape after unloading | Spring steel |
| Plasticity | Ability to deform permanently without fracture | Clay, hot steel in forging |
| Brittleness | Fracture with little or no plastic deformation | Cast iron, glass |
| Fatigue strength | Resistance to failure under repeated (cyclic) loading | Axles, aircraft wings |
| Creep resistance | Resistance to slow deformation under constant stress at high temperature | Turbine blades |
| Resilience | Energy stored and recovered in the elastic range (modulus of resilience $= \sigma_y^2/2E$) | Springs |

### 4(c) Oxidation versus corrosion

> **Q4(c)** Differentiate between oxidation and corrosion. **[4 marks]**

| Basis | Oxidation | Corrosion |
| --- | --- | --- |
| Meaning | Loss of electrons (or reaction with oxygen) forming an oxide | Destruction of a metal by chemical or electrochemical reaction with its environment |
| Scope | A general chemical reaction (any substance); for metals, usually a direct gas–metal reaction | Applies to metals (and alloys) only |
| Medium | Dry; oxygen or hot gas (no electrolyte needed) | Usually wet; needs moisture or an electrolyte (also dry corrosion exists) |
| Mechanism | Direct chemical reaction | Mostly electrochemical (anode, cathode, electrolyte) |
| Product | Oxide layer (e.g. Al₂O₃, Fe₂O₃ scale) | Oxide, hydroxide, sulphide or salt; rust Fe₂O₃·xH₂O |
| Protective effect | Oxide film may be adherent and protective (Al, Cr, stainless steel) | Product (rust) is porous and non-protective on iron, so attack continues |
| Temperature | Prominent at high temperature (scaling) | Occurs at ordinary temperatures too |
| Example | Scale on steel heated in a furnace; tarnishing of silver | Rusting of iron in moist air; pitting of steel in sea water |

**Conclusion.** Oxidation is one possible reaction (and one form of dry corrosion); corrosion is the broader degradation of a metal by its environment, usually electrochemical in a wet medium.

### Extra work for Question 4

**Key points / quick revision**

- Corrosion = electrochemical attack: anode (oxidation, metal loss), cathode (reduction), electrolyte, metallic path.
- Seven prevention methods: selection, alloying, coatings, cathodic protection, inhibitors, environment control, design.
- Plain carbon steel: Fe–C with small Mn, Si; no deliberate alloying.
- Oxidation (reaction with O₂, dry, general) is narrower than corrosion (metal, wet, electrochemical).

**Common mistakes**

- Putting corrosion at the cathode; the **anode corrodes**.
- Saying zinc coating protects only as a barrier (it also protects sacrificially if scratched).
- Mixing ductility with malleability, or toughness with hardness.
- Writing rust as only FeO.

**Memory trick.** **"AN OX, RED CAT"**: **An**ode = **ox**idation, **red**uction = **cat**hode.

**Likely follow-up questions**

1. Explain galvanic corrosion and the galvanic series with an example.
2. Describe sacrificial-anode and impressed-current cathodic protection.
3. What are pitting, crevice, intergranular and stress-corrosion cracking?

---

# Part B

*(Answer any three questions)*

## Question 5

### 5(a) Heat treatment and its purpose

> **Q5(a)** What is meant by heat treatment process? Write the purpose of heat treatment. **[4 marks]**

**Definition.** Heat treatment is the controlled heating of a solid metal to a definite temperature, holding (soaking) it for a definite time and then cooling it at a definite rate, in order to change its microstructure and hence its properties, without changing its shape or composition. Example: quench-hardening a 0.8 % C steel chisel.

**Purposes**

1. Soften the metal to improve machinability and formability (annealing).
2. Increase hardness, strength and wear resistance (hardening).
3. Improve toughness and relieve brittleness (tempering).
4. Relieve internal (residual) stresses from casting, welding, cold work.
5. Refine grain size and make the structure uniform (normalizing).
6. Improve magnetic, electrical or machining properties; develop a hard surface with a tough core (case hardening).

![Temperature-time cycles for annealing, normalizing, hardening and tempering](../../assets/ipe-101-q5a-heat-treatment-cycles.svg)

*Figure 10: Temperature–time cycles of the main heat-treatment processes.*

![Temperature ranges of annealing, normalizing, hardening and tempering on the Fe-Fe3C diagram](../../assets/ipe-101-q5a-heat-treatment-temperature-ranges.svg)

*Figure 11: Heat-treatment temperature ranges on the Fe–Fe₃C diagram.*

```mermaid
flowchart TD
    HT["Heat treatment of steel"] --> AN["Annealing: slow furnace cooling"]
    HT --> NO["Normalizing: air cooling"]
    HT --> HA["Hardening: rapid quenching"]
    HT --> TE["Tempering: reheating below A1"]
    HA --> TE
```

| Process | Heating temperature (approx.) | Cooling | Structure obtained | Result and use |
| --- | --- | --- | --- | --- |
| Full annealing | Hypo-eutectoid: A₃ + 30–50 °C | Slowly in the furnace | Coarse pearlite + ferrite | Softest, most ductile; relieves stress, improves machinability (castings, forgings) |
| Spheroidizing (hyper-eutectoid) | Just around or below A₁ (about 700–750 °C), long hold | Slowly | Spheroidized cementite in ferrite | Machinable high-carbon tool steel |
| Normalizing | Hypo: A₃ + 30–50 °C; hyper: Acm + 30–50 °C | Still air | Fine pearlite | Refined grain, uniform and stronger than annealed; structural steel |
| Hardening | Hypo: A₃ + 30–50 °C; hyper: A₁ + 30–50 °C | Quench (water, oil, brine) faster than the critical cooling rate | Martensite | Very hard and brittle; cutting tools |
| Tempering | Below A₁: about 150–650 °C | Air or any rate | Tempered martensite | Reduces brittleness and stress, gives toughness (springs, shafts, chisels) |

**Tempering ranges (approx.):** 150–250 °C keeps high hardness (tools); 350–450 °C gives spring properties; 500–650 °C gives maximum toughness (shafts, gears).

### 5(b) Quenching and quenching media

> **Q5(b)** What is quenching? Mention the different types of quenching media. **[4 marks]**

**Definition.** Quenching is the rapid cooling of steel from the austenitizing temperature (above A₃ or A₁) by immersion in a liquid or gas, so that the cooling rate exceeds the critical cooling rate and austenite transforms to hard martensite instead of pearlite. Example: a 0.8 % C chisel quenched in oil, then tempered.

![Cooling curve of a part during quenching showing vapour blanket, boiling and convection stages](../../assets/ipe-101-q5b-quenching-stages.svg)

*Figure 12: Three stages of liquid quenching.*

**Quenching media (in decreasing severity, approx.)**

| Medium | Severity (Grossmann H, approx.) | Features and example |
| --- | --- | --- |
| Brine (5–10 % NaCl in water) | about 2 | Fastest; breaks the vapour blanket quickly; risk of distortion and cracks; plain carbon steel parts of simple shape |
| Water | about 1 (0.9–1.0) | Cheap, fast; used for low and medium carbon steels; may crack complex shapes |
| Aqueous polymer solutions (e.g. PAG) | between water and oil, adjustable by concentration | Less cracking than water, non-flammable; induction-hardened shafts |
| Oil (mineral, quenching oil) | about 0.25–0.3 | Slower, gentler; alloy steels and tool steels; fire hazard and smoke |
| Molten salt or metal bath (150–400 °C) | about the same as oil, uniform | Martempering and austempering, minimum distortion; springs, gears |
| Air (still or forced) / gas | about 0.02 | Very slow; air-hardening high-alloy and high-speed tool steels (e.g. A2, HSS) |

![Bar chart of approximate quench severity for air, oil, water and brine](../../assets/ipe-101-q5b-quench-severity.svg)

*Figure 13: Approximate quench severity (unagitated, Grossmann H-value).*

**Choice of medium.** Faster quench gives higher hardness but a greater risk of quench cracks and distortion. Low-hardenability (plain carbon) steels need water or brine; high-hardenability alloy steels are quenched in oil or air. Agitation raises severity.

### 5(c) Manufacture of cast iron

> **Q5(c)** Describe the manufacturing process of cast iron. **[4 marks]**

Cast iron (2.14–6.67 % C, usually 2.5–4 % C with 1–3 % Si) is made in two stages: (i) iron ore is smelted in a **blast furnace** to give **pig iron**; (ii) pig iron (with scrap and coke) is remelted in a **cupola** and cast into moulds.

```mermaid
flowchart LR
    A["Iron ore + coke + limestone"] --> B["Blast furnace"]
    B --> C["Pig iron + slag + top gas"]
    C --> D["Cupola: pig iron + scrap + coke + flux"]
    D --> E["Molten cast iron"]
    E --> F["Casting in moulds"]
```

**Stage 1: Blast furnace**

*Raw materials:* iron ore (haematite Fe₂O₃, magnetite Fe₃O₄), coke (fuel and reducing agent), limestone (flux, CaCO₃), hot air blast (about 1000–1200 °C).

![Labelled blast furnace with temperature zones and reactions](../../assets/ipe-101-q5c-blast-furnace.svg)

*Figure 14: Blast furnace with zones and reactions.*

The charge is fed from the top in alternate layers; hot air is blown through the tuyeres near the bottom. The rising hot gas and the descending charge meet in counter-current.

| Zone | Temperature (approx.) | Reactions |
| --- | --- | --- |
| Combustion (near tuyeres) | 1500–2000 °C | $\text{C} + \text{O}_2 \to \text{CO}_2$, then $\text{CO}_2 + \text{C} \to 2\text{CO}$ |
| Reduction (indirect, by CO) | 400–900 °C | $3\text{Fe}_2\text{O}_3 + \text{CO} \to 2\text{Fe}_3\text{O}_4 + \text{CO}_2$; $\text{Fe}_3\text{O}_4 + \text{CO} \to 3\text{FeO} + \text{CO}_2$; $\text{FeO} + \text{CO} \to \text{Fe} + \text{CO}_2$ (overall $\text{Fe}_2\text{O}_3 + 3\text{CO} \to 2\text{Fe} + 3\text{CO}_2$) |
| Direct reduction (lower, hotter) | above about 900 °C | $\text{FeO} + \text{C} \to \text{Fe} + \text{CO}$ |
| Flux decomposition | 800–1000 °C | $\text{CaCO}_3 \to \text{CaO} + \text{CO}_2$ |
| Slag formation | 1200–1400 °C | $\text{CaO} + \text{SiO}_2 \to \text{CaSiO}_3$ (slag floats on iron) |
| Hearth | about 1500 °C | Molten iron absorbs C (about 4 %), Si, Mn, P, S; tapped as **pig iron**; slag tapped separately |

**Products:** pig iron (about 3.5–4.5 % C, with Si, Mn, S, P), slag (used in cement and road making), top gas (CO, CO₂, N₂; burned in stoves to preheat the blast).

**Stage 2: Remelting in a cupola**

![Labelled cupola furnace with charge, tuyeres, tap hole and slag hole](../../assets/ipe-101-q5c-cupola.svg)

*Figure 15: Cupola furnace.*

Pig iron, scrap and foundry returns, coke (about 10–15 % of the metal charge, approx.) and limestone flux are charged in layers through the charging door. Air blast through tuyeres burns the coke, melts the metal in the melting zone, and the molten iron collects in the well and is tapped into ladles and moulds. Composition is adjusted by the pig iron/scrap ratio and by adding ferro-alloys.

**Types of cast iron**

| Type | Form of carbon | Properties | Uses |
| --- | --- | --- | --- |
| Grey cast iron | Graphite flakes | Good castability, damping, machinability; brittle in tension | Engine blocks, machine beds, pipes |
| White cast iron | Cementite (Fe₃C) | Very hard, brittle, wear resistant | Grinding balls, rolls, liners |
| Malleable cast iron | Temper-carbon nodules (annealed white iron) | Fair ductility and toughness | Pipe fittings, brackets, chain links |
| Ductile (nodular) cast iron | Graphite spheres (Mg or Ce treatment) | High strength and ductility | Crankshafts, gears, water pipes |

### Extra work for Question 5

**Key points / quick revision**

- Heat treatment: heat → soak → cool at a controlled rate; annealing (furnace), normalizing (air), hardening (quench), tempering (below A₁).
- Quenching: cooling faster than critical rate → martensite; severity brine > water > polymer > oil > air.
- Cast iron: ore + coke + limestone → blast furnace → pig iron → cupola → casting.
- Four types: grey, white, malleable, ductile.

**Common mistakes**

- Tempering above A₁ (it is always below A₁).
- Writing that quenching is done at room temperature "in air" for carbon steel.
- Forgetting the slag reaction or the role of limestone.
- Saying that pig iron is the final product ready for use (it is brittle, impure).

**Memory trick.** *Anneal = Ambulance slow (furnace), Normalize = Natural air, Harden = Hit with water, Temper = Take it easy (soften).* Blast furnace gas: **CO is the reducer** ("coke makes CO, CO makes iron").

**Likely follow-up questions**

1. Differentiate between annealing and normalizing.
2. Explain martempering and austempering.
3. Describe case hardening (carburizing, nitriding) and give uses.

---

## Question 6

### 6(a) Glass and its general properties

> **Q6(a)** What is glass? Explain the general properties of glass. **[4 marks]**

**Definition.** Glass is a hard, brittle, usually transparent, **amorphous** (non-crystalline) inorganic solid obtained by cooling a molten mixture of oxides fast enough to avoid crystallization. It has no sharp melting point; it softens gradually over a range (glass transition). Example: window glass (soda-lime glass).

**Structure and composition.** The structure is a random network of SiO₄ tetrahedra (long-range disorder). *Network formers:* SiO₂, B₂O₃, P₂O₅. *Modifiers (fluxes):* Na₂O, K₂O, CaO, MgO (break the network and lower softening temperature). *Intermediates:* Al₂O₃, PbO. Typical soda-lime glass (approx.): about 70–74 % SiO₂, 13–16 % Na₂O, 7–10 % CaO.

**Types (examples).** Soda-lime (windows, bottles); borosilicate (laboratory glass, Pyrex); lead glass (crystal, X-ray shielding); fused silica (optics, furnace tubes); glass fibre; toughened and laminated glass (cars).

**General properties**

| Property | Description | Example |
| --- | --- | --- |
| Optical | Transparent to visible light; can be coloured with metal oxides | Windows, lenses, Co oxide gives blue glass |
| Brittleness | Fractures without plastic deformation (low toughness) | Shatters under impact |
| Strength | Strong in compression, weak in tension (theoretical strength is high, practical tensile strength is about 30–100 MPa because of surface flaws) | Strengthened by toughening |
| Hardness | Hard (about 5–6 on Mohs scale) | Resists scratching by steel |
| Density | About 2.5 g/cm³ | – |
| Thermal | Low thermal conductivity (about 1 W/m·K); low thermal shock resistance, except borosilicate (low expansion) | Laboratory glassware |
| Electrical | Good insulator at room temperature | Insulators, bulbs |
| Chemical | Very resistant to water and most acids except HF (and hot alkalis) | Chemical storage |
| Workability | Softens on heating (softening about 700 °C for soda-lime, approx.), can be shaped by blowing, pressing and drawing | Bottles |
| Recyclability | Can be remelted repeatedly | Cullet in glass making |

### 6(b) Rockwell hardness test

> **Q6(b)** Describe Rockwell hardness test measuring procedure. **[4 marks]**

**Principle.** The Rockwell test measures hardness from the **depth of permanent penetration** of an indenter under a fixed major load, measured from a datum set by a minor load. A smaller depth means a harder material. The result is read directly from a dial or display.

![Three steps of the Rockwell test: minor load, major load, and measuring residual depth](../../assets/ipe-101-q6b-rockwell-procedure.svg)

*Figure 16: Rockwell hardness test procedure (depth method).*

**Common scales**

| Scale | Indenter | Minor load | Major load (total) | Typical materials |
| --- | --- | --- | --- | --- |
| A | Diamond cone (120°) | 10 kgf | 60 kgf | Cemented carbides, thin hard steel |
| B | Steel ball 1/16 in (1.588 mm) | 10 kgf | 100 kgf | Soft steel, brass, aluminium alloys |
| C | Diamond cone (120°) | 10 kgf | 150 kgf | Hardened steel (above about HRB 100) |

**Procedure**

1. Select the scale (indenter and major load) for the expected hardness. Prepare a clean, flat, smooth specimen; support it firmly on the anvil.
2. Raise the specimen until the indenter touches it and apply the **minor load (10 kgf)** to seat the indenter and remove surface effects. Set the dial to zero (datum).
3. Apply the **major load** smoothly (total 60, 100 or 150 kgf) and hold for the dwell time (a few seconds) so the indenter penetrates further.
4. **Remove the major load**, keeping the minor load. Elastic recovery occurs; the remaining depth increase $e$ above the datum is the permanent depth.
5. Read the Rockwell number directly from the dial. Take at least three readings (spacing at least 3 indent diameters apart) and average.

**Hardness number**

$$HR = N - \frac{e}{0.002\ \text{mm}}$$

where $N = 100$ for diamond-cone scales (A, C) and $N = 130$ for ball scales (B), and $e$ is the permanent depth in mm (one Rockwell unit = 0.002 mm).

*Example:* hardened steel with $e = 0.070$ mm: $HRC = 100 - 0.070/0.002 = 100 - 35 = 65$ HRC. Soft steel with $e = 0.080$ mm on the B scale: $HRB = 130 - 40 = 90$ HRB.

**Advantages:** fast, direct reading, small indent, little skill. **Precautions:** specimen thickness at least 10 × the depth e; indent away from edges; no vibration.

### 6(c) Glass forming methods

> **Q6(c)** Discuss glass forming methods with necessary sketches. **[4 marks]**

Forming starts with the viscous glass (about 1000–1200 °C for gob forming) shaped before it solidifies. The main methods are as follows (examples after each).

**1. Blowing.** A gob of molten glass is gathered on a blow pipe (hand-blowing) or fed into a parison mould (machine); compressed air inflates it against the finished split mould. Types: blow-and-blow and press-and-blow. *Examples:* bottles, jars, light bulbs.

![Blowing of glass into a split mould using compressed air](../../assets/ipe-101-q6c-glass-blowing.svg)

*Figure 17: Glass blowing in a split mould.*

**2. Pressing.** A gob is dropped into a mould and a plunger presses it to the shape of the cavity; the ring guide controls the rim. *Examples:* dishes, tumblers, lenses, insulators, glass blocks.

![Pressing of glass with a plunger in a mould](../../assets/ipe-101-q6c-glass-pressing.svg)

*Figure 18: Glass pressing.*

**3. Drawing.** Glass is drawn out continuously through a slot or die: *sheet drawing* (Fourcault process, vertical sheet drawn between rolls), *tube and rod drawing* (Danner process over a rotating hollow mandrel). *Examples:* window glass (older process), tubes for laboratories and fluorescent lamps.

![Vertical sheet drawing of glass with drawing rolls](../../assets/ipe-101-q6c-glass-sheet-drawing.svg)

*Figure 19: Sheet drawing of glass.*

**4. Rolling.** Molten glass flows between two water-cooled rolls to give a sheet of uniform thickness; patterned rolls give figured glass, and wire mesh fed in makes wired glass. The sheet then goes to the annealing lehr and is ground/polished for plate glass. *Examples:* rolled patterned glass, wired glass for skylights.

![Rolling of glass between two rolls](../../assets/ipe-101-q6c-glass-rolling.svg)

*Figure 20: Rolling of glass.*

**5. Float process.** A continuous ribbon of glass flows from the furnace onto a bath of molten tin in a protective N₂/H₂ atmosphere, spreads and becomes flat with fire-polished surfaces, and then passes through the annealing lehr to cutting. *Examples:* almost all modern flat window and mirror glass.

![Float glass process through furnace, tin bath, lehr and cutting](../../assets/ipe-101-q6c-float-glass-process.svg)

*Figure 21: Float-glass process.*

**6. Fibre drawing.** Molten glass flows through hundreds of tiny nozzles of a platinum bushing; the filaments (about 5–25 µm) are drawn at high speed, coated with size and wound on a drum. *Examples:* glass-fibre yarn and mats for GFRP, insulation wool.

![Glass fibre drawing from a platinum bushing to a winder](../../assets/ipe-101-q6c-glass-fibre-drawing.svg)

*Figure 22: Glass-fibre drawing.*

After forming, glass is **annealed** (reheated and slowly cooled) to remove thermal stresses; toughened glass is quenched with air jets for surface compression.

### Extra work for Question 6

**Key points / quick revision**

- Glass: amorphous, SiO₂ network, no sharp melting point; brittle, transparent, insulating, chemically inert.
- Rockwell: depth measured; minor 10 kgf then major 60/100/150; $HR = N - e/0.002$.
- Forming: blowing, pressing, drawing, rolling, float, fibre drawing; always anneal afterwards.

**Common mistakes**

- Saying that glass is crystalline or a "slow-flowing liquid".
- Mixing up Rockwell with Brinell (Brinell measures the indent diameter).
- Using B scale (ball) for hardened steel (C scale needed).
- Omitting annealing after forming.

**Memory trick.** Rockwell scales "**A-60, B-100, C-150**" (major load in kgf); "**B = Ball, C and A = Cone**". Forming: **"B-P-D-R-F-F"**: Blow, Press, Draw, Roll, Float, Fibre.

**Likely follow-up questions**

1. Differentiate between Brinell, Vickers and Rockwell tests.
2. Why is glass annealed, and how is toughened glass made?
3. Explain the float process and its advantages.

---

## Question 7

### 7(a) Thermoplastics versus thermosetting plastics

> **Q7(a)** Differentiate between thermoplastics and thermosetting plastics. **[3 marks]**

| Basis | Thermoplastics | Thermosetting plastics (thermosets) |
| --- | --- | --- |
| Behaviour on heating | Soften on heating and harden on cooling; reversible | Set (cure) permanently on first heating; cannot be softened again |
| Molecular structure | Linear or branched chains, held by weak secondary (van der Waals) bonds | Three-dimensional cross-linked network of strong covalent bonds |
| Recycling and reshaping | Can be remelted and reshaped; recyclable | Cannot be remelted; hard to recycle (burn or degrade) |
| Strength and rigidity | Lower, more flexible; tough | Harder, more rigid, brittle |
| Heat and chemical resistance | Lower | Higher; good dimensional stability |
| Moulding | Injection, extrusion, blow moulding (no chemical change) | Compression, transfer moulding, casting (chemical curing in the mould) |
| Scrap | Reused | Not reusable |
| Examples | Polyethylene, PVC, polypropylene, polystyrene, nylon, PET | Bakelite (phenol-formaldehyde), epoxy, melamine-formaldehyde, polyester resin, vulcanized rubber |
| Uses | Bottles, pipes, films, fibres, toys | Electrical switch boards, handles, adhesives, laminates, circuit boards |

**Conclusion.** Thermoplastics are linear, reprocessable and flexible; thermosets are cross-linked, permanently rigid and heat resistant.

### 7(b) Extrusion moulding

> **Q7(b)** Discuss the process of extruding molding. **[4 marks]**

**Principle.** Extrusion is a **continuous** process in which softened thermoplastic is forced by a rotating screw through a shaped die to give a product of constant cross-section (rod, pipe, sheet, film, profile, wire coating).

![Labelled screw extruder with hopper, heated barrel, screw, breaker plate, die and cooling](../../assets/ipe-101-q7b-extrusion-moulding.svg)

*Figure 23: Extrusion moulding machine.*

**Main parts:** hopper, barrel with electric heater bands, rotating screw driven by a motor and gear box (with thrust bearing), breaker plate and screen pack, die, cooling trough (water bath or air), puller (haul-off) and cutter or winder.

**Steps**

1. Granules or pellets (with additives, pigments, stabilizers) fall from the **hopper** into the barrel.
2. In the **feed zone**, the screw conveys the solid pellets forward.
3. In the **compression zone**, the root of the screw becomes shallower, and heat from the heater bands plus shear friction melts the polymer and removes entrapped air.
4. In the **metering zone**, the melt is homogenized and pumped at constant pressure through the **breaker plate and screen** (removes lumps and contaminants, builds back-pressure).
5. The melt is shaped as it flows through the **die**; its shape decides the section (annular die gives pipe, flat die gives sheet, blown-film die gives film).
6. The extrudate is **cooled** (water bath, air) to solidify, **hauled off** at a controlled speed, and cut or wound.

**Examples:** PVC water pipes, polyethylene films and bags, wire and cable insulation, window-frame profiles, nylon filaments. **Advantages:** continuous, high output, low tooling cost, wide range of sections. **Limitations:** only constant cross-section; die swell and dimensional control needed.

### 7(c) Injection moulding of thermoplastics

> **Q7(c)** Describe the injection molding process of thermoplastic materials. **[5 marks]**

**Principle.** Plastic granules are melted in a heated barrel and the melt is **injected under high pressure** into a closed, cooled metal mould; the plastic solidifies in the cavity and the part is ejected. It is a **cyclic** process, the most widely used for thermoplastics.

![Injection moulding machine with hopper, reciprocating screw barrel, nozzle, mould and clamping unit](../../assets/ipe-101-q7c-injection-moulding.svg)

*Figure 24: Injection moulding machine (reciprocating-screw type).*

**Main parts:** hopper, heated barrel with reciprocating screw (injection unit), nozzle, two-part mould (cavity and core, sprue, runner, gate, cooling channels, ejector pins), clamping unit (platens, tie bars, hydraulic or toggle clamp), hydraulic system and controls.

```mermaid
flowchart LR
    A["1. Mould closes and clamps"] --> B["2. Screw injects melt"]
    B --> C["3. Holding (packing) pressure"]
    C --> D["4. Cooling and screw recovery"]
    D --> E["5. Mould opens"]
    E --> F["6. Part ejected"]
    F --> A
```

**Cycle**

1. **Clamping:** the moving half of the mould closes and is locked by the clamping unit against the injection pressure.
2. **Injection:** the screw moves forward like a ram and forces the melt through the nozzle, sprue, runner and gate into the cavity.
3. **Holding (packing):** pressure is held while the melt shrinks, so that more melt fills the cavity (avoids sink marks) until the gate freezes.
4. **Cooling and plasticizing:** the part cools in the mould (cooling channels); meanwhile the screw rotates and moves back, melting and accumulating the next shot.
5. **Mould opening** and 6. **Ejection:** ejector pins push the part out; the mould closes and the cycle repeats (cycle time from a few seconds to a minute or so).

**Typical variables:** barrel temperature (above the melting or softening point of the polymer), injection pressure (high), mould temperature, holding time, cooling time.

**Examples:** bottle caps, buckets, toys, battery cases, gears, computer and phone housings (PP, PS, ABS, nylon, PC). **Advantages:** high production rate, complex shapes, close tolerances, little finishing, scrap reused. **Limitations:** high cost of mould and machine; defects such as flash, sink marks, short shots, weld lines and warpage if parameters are wrong.

### Extra work for Question 7

**Key points / quick revision**

- Thermoplastic: linear, remeltable; thermoset: cross-linked, permanent.
- Extrusion: continuous; feed → compression → metering zones; die decides section.
- Injection moulding: cyclic; clamp, inject, hold, cool, open, eject.

**Common mistakes**

- Stating that thermosets can be recycled by remelting.
- Describing injection moulding as continuous.
- Omitting the die (extrusion) or the clamping unit (injection).
- Not naming the screw zones.

**Memory trick.** **"TP = Takes Plenty of reheating, TS = Takes Single heating."** Injection cycle: **C-I-H-C-O-E** ("Clamp, Inject, Hold, Cool, Open, Eject"). Screw zones: **F-C-M** = Feed, Compress, Meter.

**Likely follow-up questions**

1. Explain compression and transfer moulding of thermosets.
2. Describe blow moulding of bottles.
3. What are the common defects of injection-moulded parts and their causes?

---

## Question 8

### 8(a) Influence of fibre length on fibre-reinforced composites

> **Q8(a)** Explain the influence of fiber length on the properties of fiber-reinforced composites. **[3 marks]**

In a loaded composite the matrix transmits the load to the fibres by **shear at the fibre–matrix interface**. Near each fibre end the matrix does not transfer the load, so the fibre carries less stress there. The effectiveness of reinforcement therefore depends on fibre length $l$ compared with the **critical length** $l_c$:

$$l_c = \frac{\sigma_f^{*}\, d}{2\,\tau_c}$$

where $\sigma_f^{*}$ = fibre tensile strength, $d$ = fibre diameter, $\tau_c$ = smaller of the fibre–matrix bond strength and the matrix shear yield strength.

![Stress profiles along fibres shorter than, equal to and much longer than the critical length](../../assets/ipe-101-q8a-stress-transfer.svg)

*Figure 25: Stress transfer from matrix to fibre for $l < l_c$, $l = l_c$ and $l \gg l_c$.*

| Fibre length | Effect on properties |
| --- | --- |
| $l < l_c$ | Fibre never reaches its strength; matrix deforms around it; **little reinforcement** (behaves like filler) |
| $l = l_c$ | Maximum stress reaches $\sigma_f^{*}$ only at the mid-point of the fibre; the least length that reinforces |
| $l \gg l_c$ (typically $l > 15\,l_c$) | Fibre carries $\sigma_f^{*}$ over most of its length: **continuous fibre** behaviour, highest strength and stiffness |
| $l_c < l < 15\,l_c$ | Discontinuous fibre; strength rises with $l$; $\sigma_{cd}^{*} = \sigma_f^{*}V_f\left(1 - \dfrac{l_c}{2l}\right) + \sigma_m'(1 - V_f)$ |

*Illustrative number (assumed data):* $\sigma_f^{*} = 3500$ MPa, $d = 0.010$ mm, $\tau_c = 50$ MPa gives $l_c = 3500 \times 0.010 / (2 \times 50) = 0.35$ mm, so $15\,l_c = 5.25$ mm.

![Continuous aligned, discontinuous aligned and discontinuous random fibre composites](../../assets/ipe-101-q8a-fibre-types.svg)

*Figure 26: Fibre arrangements.*

| Arrangement | Property |
| --- | --- |
| Continuous, aligned | Highest strength and modulus along fibres ($E_{cl} = E_mV_m + E_fV_f$), very **anisotropic**; e.g. CFRP aircraft parts |
| Discontinuous, aligned | Good strength along fibres if $l \gg l_c$; easier to process; e.g. chopped-fibre moulding compounds |
| Discontinuous, random | Nearly **isotropic** but lower efficiency (about 3/8 for 2-D random, 1/5 for 3-D random, Krenchel factors, approx.); e.g. chopped-strand-mat GFRP for boat hulls |

### 8(b) Construction of structural composites

> **Q8(b)** Discuss the construction of structural composites with figure. **[5 marks]**

**Definition.** Structural composites are made from **both homogeneous materials and composite materials**; their properties depend not only on the constituents but also on the **geometrical design** of the structural elements. The two common types are **laminar composites** and **sandwich panels**.

![Laminar composite with plies at different fibre angles and sandwich panel with face sheets and honeycomb core](../../assets/ipe-101-q8b-structural-composites.svg)

*Figure 27: Laminar composite (a) and sandwich panel (b).*

**1. Laminar composites (laminates)**

- Made of two-dimensional **sheets (plies or laminae)** stacked and bonded with resin under heat and pressure.
- Each ply has a **preferred high-strength direction** (aligned fibres or wood grain); successive plies are rotated (for example 0°, +45°, 90°, −45°) so the laminate is strong in several directions. Written as a layup such as $[0/{+45}/90/{-45}]_s$ (symmetric layup avoids warping).
- Construction: cut plies, stack in the chosen sequence, impregnate with resin (prepreg or wet lay-up), cure in an autoclave or press.
- *Examples:* plywood (grain of adjacent veneers at 90°), CFRP/GFRP laminates (aircraft skin), laminated safety glass, bimetallic strips, Formica.

**2. Sandwich panels**

- Two strong, stiff, thin **face sheets (skins)** of aluminium, steel, FRP or plywood are bonded with adhesive to a thick, light **core**.
- The core is low-density: **honeycomb** (aluminium or Nomex paper), **foam** (polyurethane, PVC), balsa wood, or corrugated sheet.
- Function: the face sheets carry the tensile and compressive (bending) stresses; the core resists shear, keeps the faces apart (large moment of inertia) and gives stiffness at very low weight.
- Construction: prepare the core, apply adhesive film to the faces, press and cure (autoclave) so that the faces bond to the core cell edges.
- *Examples:* aircraft floors, wings and radomes, wind-turbine blades, rail and ship panels, roofs and cladding of buildings.

### 8(c) Elastic modulus limits of a particle-reinforced composite

> **Q8(c)** For a particle reinforced composite volume fraction of matrix is 70%. Elastic modulus of matrix and dispersed phase of the composite is 60 MPa and 25 MPa respectively. Calculate the upper limit and lower limit of elastic modulus of the composite. **[4 marks]**

**Given:** $V_m = 0.70$, hence $V_d = 1 - V_m = 0.30$; $E_m = 60$ MPa; $E_d = 25$ MPa.

**Formulae (rule-of-mixtures bounds for particle composites)**

$$E_c(u) = E_m V_m + E_d V_d \qquad\qquad E_c(l) = \frac{E_m E_d}{V_m E_d + V_d E_m}$$

**Upper limit (iso-strain, parallel model)**

$$E_c(u) = (60)(0.70) + (25)(0.30) = 42 + 7.5 = 49.5\ \text{MPa}$$

**Lower limit (iso-stress, series model)**

$$E_c(l) = \frac{(60)(25)}{(0.70)(25) + (0.30)(60)} = \frac{1500}{17.5 + 18} = \frac{1500}{35.5} = 42.25\ \text{MPa}$$

**Second check of the lower limit (reciprocal form):** $\dfrac{1}{E_c(l)} = \dfrac{0.70}{60} + \dfrac{0.30}{25} = 0.011667 + 0.012 = 0.023667\ \text{MPa}^{-1}$, so $E_c(l) = 42.25$ MPa ✓.

**Answer: upper limit = 49.5 MPa; lower limit ≈ 42.25 MPa.**

**Sanity check.** $25 < 42.25 < 49.5 < 60$ MPa, so both bounds lie between the moduli of the two phases, and the lower bound is below the upper bound ✓. The actual modulus lies between 42.25 and 49.5 MPa.

![Upper and lower bound curves of elastic modulus against dispersed-phase volume fraction](../../assets/ipe-101-q8c-modulus-bounds.svg)

*Figure 28: Bounds of $E_c$ versus $V_d$ (the point at $V_d = 0.30$ gives the answers above).*

> **Note on interpretation.** "Volume fraction of matrix is 70 %" gives $V_d = 0.30$, and the moduli are assigned in the order given (matrix 60, dispersed 25). The values are in MPa as printed (real polymer-matrix composites would be in GPa); the method and the ratio are unchanged.

### Extra work for Question 8

**Key points / quick revision**

- $l_c = \sigma_f^{*} d/(2\tau_c)$; $l \gg l_c$ (above about 15 $l_c$) = continuous behaviour.
- Structural composites: laminates (plies at angles) and sandwich panels (faces + light core).
- Particle composites: upper bound = parallel (isostrain), lower bound = series (isostress).

**Common mistakes**

- Using $V_m = 0.3$ (confusing matrix with dispersed phase) in the formulae.
- Swapping the upper and lower bound formulae.
- Forgetting to convert 70 % into 0.70.
- Drawing a sandwich panel without adhesive layers or without naming the core.

**Memory trick.** **"Upper = Plain average, Lower = Inverse average"**; parallel springs add stiffness (upper), springs in series add flexibility (lower). Sandwich: **"strong skin, light heart"**.

**Likely follow-up questions**

1. Classify composites (particle, fibre, structural) with examples.
2. Derive the rule of mixtures for the longitudinal modulus of a continuous aligned fibre composite.
3. Why are fibres much stronger than the same bulk material?

---

## Formula and key-fact sheet

**Mechanical properties and design**

| Item | Formula or fact |
| --- | --- |
| Engineering stress and strain | $\sigma = F/A_0$; $\varepsilon = \Delta L/L_0$ |
| Hooke's law | $\sigma = E\varepsilon$ (E for mild steel about 200 GPa) |
| Bearing pressure | $p = W/(d\,l)$, so $l = W/(p\,d)$; Q1(c): 2500/(5 × 25) = 20 mm |
| Modulus of resilience | $\sigma_y^2 / 2E$ |
| Creep | T > 0.4 $T_m$ (kelvin); stages I primary, II steady state, III tertiary |

**Crystal structures**

| Structure | Atoms/cell | a–r | CN | APF |
| --- | --- | --- | --- | --- |
| SC | 1 | $a = 2r$ | 6 | 0.52 |
| BCC | 2 | $a = 4r/\sqrt{3}$ | 8 | 0.68 |
| FCC | 4 | $a = 2\sqrt{2}\,r$ | 12 | 0.74 |
| HCP | 6 | $a = 2r$ | 12 | 0.74 |

Iron allotropes: α-BCC < 912 °C; γ-FCC 912–1394 °C; δ-BCC 1394–1538 °C.

**Fe–Fe₃C key data**

| Item | Value |
| --- | --- |
| Peritectic | about 1493 °C, about 0.16–0.18 % C |
| Eutectic | 1147 °C, 4.3 % C (ledeburite) |
| Eutectoid | 727 °C, 0.76–0.8 % C (pearlite) |
| Cementite | 6.67 % C |
| Max. C solubility | 0.022 % (α), 2.14 % (γ) |
| Lines | A₁ = 727 °C, A₃ (912 → 727 °C), Acm |
| Lever rule | fraction of pearlite in hypo-eutectoid steel $= (C_0 - 0.022)/(0.76 - 0.022)$ |

**Heat treatment**

| Process | Heat to | Cool |
| --- | --- | --- |
| Full anneal | A₃ + 30–50 °C (hypo) | Furnace |
| Normalize | A₃ or Acm + 30–50 °C | Air |
| Harden | A₃ (hypo) or A₁ (hyper) + 30–50 °C | Quench |
| Temper | below A₁ (150–650 °C) | Air |

Quench severity: brine > water > polymer > oil > air.

**Rockwell:** $HR = N - e/0.002$ mm; N = 100 (cone), 130 (ball); A 60 kgf cone, B 100 kgf 1/16 in ball, C 150 kgf cone; minor load 10 kgf.

**Blast furnace:** $\text{Fe}_2\text{O}_3 + 3\text{CO} \to 2\text{Fe} + 3\text{CO}_2$; $\text{CaCO}_3 \to \text{CaO} + \text{CO}_2$; $\text{CaO} + \text{SiO}_2 \to \text{CaSiO}_3$.

**Composites**

| Item | Formula |
| --- | --- |
| Critical fibre length | $l_c = \sigma_f^{*} d/(2\tau_c)$ |
| Upper bound (particle) | $E_c(u) = E_mV_m + E_dV_d$ (Q8(c): 49.5 MPa) |
| Lower bound (particle) | $E_c(l) = E_mE_d/(V_mE_d + V_dE_m)$ (Q8(c): 42.25 MPa) |
| Continuous aligned fibres | longitudinal $E_{cl} = E_mV_m + E_fV_f$; transverse $E_{ct} = E_mE_f/(V_mE_f + V_fE_m)$ |

## Most important topics

1. Stress–strain curve of mild steel (all labelled points) and the definitions of mechanical properties.
2. Fe–Fe₃C diagram: reactions, temperatures, compositions, microstructures, lever rule.
3. Crystal structures: BCC/FCC/HCP, APF derivation, seven crystal systems.
4. Plain carbon steel classification and effect of carbon content.
5. Heat treatment (annealing, normalizing, hardening, tempering) and quenching media.
6. Corrosion: mechanism, prevention methods, oxidation versus corrosion.
7. Blast furnace and cupola, types of cast iron.
8. Glass: properties and forming methods (float process especially).
9. Hardness tests (Rockwell procedure and formula).
10. Thermoplastics versus thermosets; extrusion and injection moulding.
11. Composites: critical fibre length, laminar and sandwich composites, upper/lower bound moduli (numerical).
12. Creep and its stages.

## Assets used

All files are in `../../assets/` relative to this `.md` file (file names are lowercase and case-sensitive).

| File name | Question | What it shows |
| --- | --- | --- |
| `ipe-101-q1b-mild-steel-stress-strain.svg` | 1(b) | Stress–strain curve of mild steel with labelled points and regions |
| `ipe-101-q1c-sliding-bearing.svg` | 1(c) | Sliding bearing, load and projected area |
| `ipe-101-q2b-bcc-fcc-unit-cells.svg` | 2(b) | BCC and FCC unit cells with CN, atoms per cell, APF |
| `ipe-101-q2c-iron-iron-carbide-diagram.svg` | 2(c) | Fe–Fe₃C equilibrium diagram |
| `ipe-101-q3a-creep-curve.svg` | 3(a) | Creep curve with three stages |
| `ipe-101-q3b-apf-geometry.svg` | 3(b) | Hard-sphere geometry of SC, FCC, BCC |
| `ipe-101-q3b-seven-crystal-systems.svg` | 3(b) | Unit cells of the seven crystal systems |
| `ipe-101-q3c-carbon-effect-properties.svg` | 3(c) | Property trends against carbon content |
| `ipe-101-q4a-corrosion-cell.svg` | 4(a) | Electrochemical corrosion cell |
| `ipe-101-q5a-heat-treatment-cycles.svg` | 5(a) | Temperature–time cycles of heat treatments |
| `ipe-101-q5a-heat-treatment-temperature-ranges.svg` | 5(a) | Temperature ranges on the Fe–Fe₃C diagram |
| `ipe-101-q5b-quenching-stages.svg` | 5(b) | Three stages of quenching |
| `ipe-101-q5b-quench-severity.svg` | 5(b) | Quench severity of media |
| `ipe-101-q5c-blast-furnace.svg` | 5(c) | Blast furnace with zones and reactions |
| `ipe-101-q5c-cupola.svg` | 5(c) | Cupola furnace |
| `ipe-101-q6b-rockwell-procedure.svg` | 6(b) | Three steps of the Rockwell test |
| `ipe-101-q6c-glass-blowing.svg` | 6(c) | Glass blowing |
| `ipe-101-q6c-glass-pressing.svg` | 6(c) | Glass pressing |
| `ipe-101-q6c-glass-sheet-drawing.svg` | 6(c) | Sheet drawing of glass |
| `ipe-101-q6c-glass-rolling.svg` | 6(c) | Rolling of glass |
| `ipe-101-q6c-float-glass-process.svg` | 6(c) | Float-glass process |
| `ipe-101-q6c-glass-fibre-drawing.svg` | 6(c) | Glass-fibre drawing |
| `ipe-101-q7b-extrusion-moulding.svg` | 7(b) | Screw extruder |
| `ipe-101-q7c-injection-moulding.svg` | 7(c) | Injection moulding machine |
| `ipe-101-q8a-fibre-types.svg` | 8(a) | Fibre arrangements in composites |
| `ipe-101-q8a-stress-transfer.svg` | 8(a) | Stress profiles for $l < l_c$, $l = l_c$, $l \gg l_c$ |
| `ipe-101-q8b-structural-composites.svg` | 8(b) | Laminar composite and sandwich panel |
| `ipe-101-q8c-modulus-bounds.svg` | 8(c) | Upper and lower bounds of $E_c$ against $V_d$ |
