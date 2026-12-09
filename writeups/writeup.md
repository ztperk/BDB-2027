# The Second Burst: Measuring How Wide Receivers Come Out of Their Cuts

*Subtitle (for the Kaggle subtitle field): Combine tracking can't measure a receiver's burst out of a cut from one rep, but NFL games can. We measure it on the field and ask which Combine traits predict it.*

<!--
WRITE-UP RULES: 2,000 words max (all sections combined), fewer than 10 figures + tables (the GIF counts).
Each section shows its word budget. Run `git pull` before editing. Delete the *(To be written...)* notes as sections are finished.
Figures go in outputs/ and are embedded with: ![caption](../outputs/figure_name.png)
-->

## I. Introduction

A wide receiver rarely wins in a straight line. He wins at the break: he slows down, plants, changes direction, and accelerates away before the defender can react. We call the speed he regains in the half-second after the cut the **Second Burst**.

![The Second Burst](../outputs/intro_second_burst.gif)

*Figure 1. Figure 1. Luke Mccafreys's OUT route (left) with his speed and acceleration drawn live (right). The red line marks the cut; the green band is the half-second Second Burst window.*

The Scouting Combine reduces movement to stopwatch times: the 40-yard dash for speed, and the 3-cone and short shuttle for change of direction. Since 2023, it has also tracked every prospect 10 times per second, including in receiver route drills. **Can that tracking data reveal how a receiver will come out of his cuts in the NFL, in ways the stopwatch cannot?**

We study the 106 wide receivers from the 2023–2025 draft classes and ask:

1. Can the Second Burst be measured **reliably**?
2. Which Combine measures **predict** a receiver's NFL Second Burst, and does tracking data add anything beyond traditional Combine results?
3. Does the Second Burst relate to **separation**, and can it identify **undervalued** receivers?

The first question reshaped the project. From a single Combine rep, early acceleration is not reproducible: a receiver's two 40-yard dashes disagree almost completely (r ≈ 0), even though his top speed is consistent (r = 0.89). Averaged over dozens of NFL cuts, however, the Second Burst is a stable player trait (reliability 0.69–0.82). So we measure the Second Burst where it can be measured, **on the field**, and ask which Combine traits predict it.

## II. Data and Methods

*(To be written, ~450 words, 1–2 figures. Source: notebooks 02 and 03.)*
- *Data: 106 WRs; Combine tracking (10 Hz) and traditional results; NFL regular-season tracking and play data, 2023–2025.*
- *Cut detection: biggest change in direction of travel (≥ 45°) between the snap and 0.5 s after the throw, on IN and OUT routes. Why direction, not a speed dip.*
- *Measures: entry speed, speed kept, 0.5 s burst, adjusted burst (primary Second Burst), turn sharpness.*
- *Reliability method: split-half with Spearman-Brown correction; Combine 40-yard test-retest.*
- *Possible figure: reliability comparison, single Combine rep vs. NFL Second Burst.*

## III. Results

*(To be written, ~650 words, 3–4 figures. Source: notebooks 03 and 04.)*
- *Reliability: Combine single rep (r ≈ 0) vs. NFL measures (0.69–0.82).*
- *NFL receivers round IN/OUT breaks (keep 75–82% of speed); Combine drills ask for near-stops.*
- *Raw burst mostly reflects turn sharpness (r = 0.80); adjusted burst is a separate ability.*
- *Combine → NFL: which Combine measures predict the NFL Second Burst; traditional vs. tracking (leave-one-out R²).*
- *Separation: relationship with the Second Burst (interpret carefully, possible role confounding).*

## IV. Scouting Applications

*(To be written, ~300 words, 1 figure. Source: notebooks 03 and 04.)*
- *Undervalued receivers: NFL Second Burst vs. draft position (role caveat: slot vs. outside).*
- *What scouts and coaches can do with this: what the Combine can and can't tell them about cutting.*

## V. Limitations and Conclusion

*(To be written, ~200 words, no figures.)*
- *Rookies only; 2025 class has one season; ~60 WRs with enough cuts.*
- *No defender or ball tracking, so separation comes from `separation_at_pass_forward`.*
- *10 Hz tracking limits short-burst measurement from single reps.*
- *Takeaway in two or three sentences.*

---
*Code: [public Kaggle notebook link, to be added]*
