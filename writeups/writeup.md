# The Second Burst: Measuring How Wide Receivers Come Out of Their Cuts

*Combine tracking can't measure a receiver's burst out of a cut from one rep, but NFL games can. We measure it on the field and ask which Combine traits predict it.*

<!--
WRITE-UP RULES: 2,000 words max (all sections combined), fewer than 10 figures + tables (the GIF counts).
Run `git pull` before editing. Figures are made by notebooks/06_figures.ipynb (Figure 1 by 05_intro_animation.ipynb).
-->

## I. Introduction

A wide receiver rarely wins in a straight line. He wins at the break: he slows down, plants, changes direction, and accelerates away before the defender can react. We call the speed he regains in the half-second after the cut the **Second Burst**.

![The Second Burst](../outputs/intro_second_burst.gif)

*Figure 1. Luke McCaffrey's OUT route (left) with his speed and acceleration drawn live (right). The red line marks the cut; the green band is the half-second Second Burst window.*

The Scouting Combine reduces movement to stopwatch times: the 40-yard dash for speed, and the 3-cone and short shuttle for change of direction. Since 2023, it has also tracked every prospect 10 times per second, including in receiver route drills. **Can that tracking data reveal how a receiver will come out of his cuts in the NFL, in ways the stopwatch cannot?**

We study the 106 wide receivers from the 2023–2025 draft classes and ask:

1. Can the Second Burst be measured **reliably**?
2. Which Combine measures **predict** a receiver's NFL Second Burst, and does tracking data add anything beyond traditional Combine results?
3. Does the Second Burst relate to the **draft** and to **production**?

The first question reshaped the project. From a single Combine rep, early acceleration is not reproducible: a receiver's two 40-yard dashes disagree completely (r ≈ 0), even though his top speed is consistent (r = 0.89). Averaged over dozens of NFL cuts, however, the Second Burst is a stable player trait (reliability 0.72). So we measure the Second Burst where it can be measured, **on the field**, and ask which Combine traits predict it.

## II. Data and Methods

**Data.** We use all 106 receivers (76 drafted, 30 undrafted): their Combine results, their 10 Hz Combine tracking (40-yard dash and seven route drills), and their regular-season NFL tracking and play data from 2023–2025. NFL tracking covers only the rookies in the dataset, not defenders or the ball, so separation comes from the provided separation when the pass is thrown.

**Finding the cut.** We study IN and OUT routes, the two routes built around a single hard break (6,348 plays with a throw). We define the cut as the moment of the **biggest change in direction of travel**, comparing where the receiver was heading over the 0.8 seconds before each moment with the 0.8 seconds after, between the snap and half a second after the throw. A turn must reach 45°. Detecting cuts by direction rather than by a drop in speed matters: a speed-based rule throws out exactly the receivers who cut *without* slowing down. The finder located a cut on 90% of plays (5,702 cuts), and the turn went the expected way (IN toward the middle, OUT toward the sideline) on 94% of them.

**Measures.** Around each cut we measure *entry speed*, *speed kept* (slowest speed ÷ entry speed), and the speed regained in the next 0.5 seconds. Raw regained speed mostly reflects how sharply the receiver cut, because a deeper slowdown leaves more room to accelerate. Our **Second Burst** therefore adjusts it for entry speed and slowest speed, leaving how hard the receiver re-accelerates compared with others who cut the same way. Each receiver's measures are averaged over his cuts, adjusted for his mix of IN and OUT routes. Sixty-one receivers have at least 20 cuts.

**Reliability.** A useful metric must describe the player, not the luck of a rep. We split each receiver's NFL cuts into two alternating halves and correlate the halves (Spearman-Brown corrected). For the Combine, we compare each receiver's two 40-yard dashes and two sets of route drills.

![Two 40-yard dashes](../outputs/fig2_forty_test_retest.png)

*Figure 2. The same receiver's two 40-yard dashes. Top speed agrees (left); speed one second after starting does not (right).*

![Reliability](../outputs/fig3_reliability.png)

*Figure 3. Reliability of each measure: one Combine rep (grey), the average of Combine route drills (light blue), and NFL games (dark blue, 45 receivers with 40+ cuts).*

## III. Results

**Only NFL games measure the Second Burst reliably.** At 10 frames per second, the first-second burst spans about five frames, too coarse to separate NFL-caliber athletes in one rep (Figure 2). Averaging the Combine route drills does not help: Combine Second Burst reliability is −0.16. Over many NFL cuts the noise cancels out, and the Second Burst reaches 0.72 and speed kept 0.77 (Figure 3).

**The Combine tests a different cut.** The Combine's hard-cut drills (comeback, curl, slot strike) are near-stops: receivers keep a median of 25% of their speed, and 85% of those cuts fall below 40%. In NFL games, receivers round their IN and OUT breaks, keeping a median of 78%; only one cut in six is a near-stop (Figure 4).

![Speed kept](../outputs/fig4_speed_kept_combine_vs_nfl.png)

*Figure 4. Speed kept through the cut in Combine hard-cut drills, Combine rounded drills, and NFL IN/OUT routes.*

**Speed through the cut and burst out of it are separate abilities.** Across receivers, the two are only weakly related (r = −0.21), so a receiver can be strong at one and average at the other (Figure 5).

![Player map](../outputs/fig5_player_map.png)

*Figure 5. Each receiver's speed kept (x) and Second Burst (y) on NFL IN/OUT routes.*

**The Combine can't see the Second Burst.** None of the 14 Combine measures, traditional or tracking-based, is related to the NFL Second Burst (all |r| ≤ 0.23, none surviving a multiple-comparison adjustment; Figure 6). Prediction confirms it: in leave-one-out tests, models using traditional results, tracking measures, or both predict the Second Burst *worse* than guessing the average (R² = −0.05, −0.11, −0.05; Figure 7). Only two relationships survive the adjustment. Heavier receivers create less separation at the throw (r = −0.49), likely reflecting role, since bigger receivers often play outside on contested routes. Receivers with slower 10-yard splits keep more of their speed through NFL cuts (r = +0.41), perhaps because faster receivers reach the break with more speed to shed.

![Heatmap](../outputs/fig6_combine_vs_nfl_heatmap.png)

*Figure 6. Correlation of every Combine measure with every NFL cut measure. \* = survives the multiple-comparison adjustment.*

![Prediction test](../outputs/fig7_prediction_test.png)

*Figure 7. Leave-one-out prediction accuracy of NFL cut measures from Combine data. Below zero is worse than guessing the average.*

## IV. Scouting Applications

**The draft didn't reward the Second Burst either.** Its relationship with draft position is weak (r = 0.23 among drafted receivers), and the highest Second Bursts belong to mid-to-late picks and an undrafted receiver: Luke McCaffrey, Isaac TeSlaa, Jaylin Noel, Chimere Dike, Tez Johnson, and Malik Heath. Several first-round picks, including Jaxon Smith-Njigba, Brian Thomas Jr., and Rome Odunze, sit below the median (Figure 8).

![Draft position](../outputs/fig8_draft_vs_second_burst.png)

*Figure 8. Draft position and NFL Second Burst. Undrafted receivers are shown on the right.*

**But a high Second Burst is not the same as production.** It is unrelated to yards per route run (r = −0.09): some of the most productive rookies have below-average Second Bursts. The Second Burst describes *how* a receiver wins, not *how much*. For teams, that suggests three uses:

1. **Trust the right Combine numbers.** Top speed from one tracked rep is reliable; short bursts are not, and should not be read from single reps.
2. **Evaluate cutting from many game reps.** The Combine's hard-cut drills don't resemble the rounded breaks receivers run on Sundays. A receiver's Second Burst and speed kept can be measured from college or NFL tracking over dozens of cuts.
3. **Use the Second Burst for role fit.** A receiver who re-accelerates hard may suit routes that need a burst after the break; one who keeps his speed may suit routes that reward a smooth, rounded break.

## V. Limitations and Conclusion

Our sample is limited to 61 rookies with at least 20 NFL cuts, and the 2025 class has only one season. Without defender or ball tracking, we cannot measure separation at the moment of the cut, only when the pass is thrown. We study IN and OUT routes only, and a receiver's Second Burst may partly reflect his role and scheme. Finally, we compare receivers' averages; a play-level analysis could test whether a stronger burst on a given play wins that play.

The Second Burst is real: a stable, measurable trait that separates receivers in NFL games. But neither the Combine's stopwatch nor its tracking can see it, because single reps are too noisy and its drills ask for a different kind of cut. To know how a receiver comes out of his breaks, teams have to watch him do it, many times, on the field.

---
*Code: [public Kaggle notebook link, to be added]*
