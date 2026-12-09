# Carries Over, Doesn't Win: What Combine Tracking Can and Can't See in NFL Receivers

*Combine tracking captures traits that carry into NFL games, such as speed and size. But those aren't what win routes, and the movement skills we tested don't carry over.*

## I. Introduction

For the Combine to be useful in predicting NFL success, two things need to happen. First, the movements these receivers demonstrate at the Combine must translate to how they move during actual NFL games. Second, those movements must help receivers win their routes.

![The Combine star vs the NFL star](../outputs/intro_combine_vs_nfl_star.gif)

*Figure 1. Two 2023 rookies with about 700 NFL routes each. Jalin Hyatt was the third-fastest receiver at the Combine and stayed faster on NFL GO routes, but Rashee Rice gained almost four times as many yards per route.*

For the Big Data Bowl, we were provided with NFL Combine tracking data, which allowed us to examine the movements of wide receiver prospects during Combine drills. We narrowed the dataset to wide receivers from the 2023 to 2025 draft classes, giving us a total sample of 106 players. Using this sample, we test two links:

1. **Carry-over:** Which Combine measures, from stopwatch or tracking data, match the same receiver's movement in NFL games?
2. **Winning:** Which movements in games actually create separation?

Our answer is a mismatch. **The Combine captures what a receiver *is* (fast, big), and those traits carry over, but they don't win routes. The movement skills we tested don't carry over from the Combine.** For breaks, part of the reason is volume: one Combine rep tells us about as much as one NFL cut, but a receiver runs about six Combine route reps compared with about 45 NFL cuts. In our data, the defender's alignment explains separation better than anything the receiver does on his own.

## II. Data and Methods

**Data.** We use Combine results, Combine tracking (two 40-yard dashes and seven scripted route drills), regular-season NFL tracking, and play data from 2023 to 2025. NFL tracking covers only the rookie receivers, not defenders or the ball, so "winning" is measured with the provided **separation when the pass is thrown**.

**Measures.** From tracking, we build one Combine and one NFL version of each movement:

- **Top speed:** fastest speed in the 40 (Combine) and on GO routes, snap to pass arrival (NFL).
- **Get-off:** yards covered in the first 1.5 s after starting.
- **Break:** on IN and OUT routes, the cut is the biggest change in travel direction. We measure speed kept through it, yards covered in the second after it, and the **Second Burst**, the speed regained in the next half-second, adjusted for entry and slowest speed. At the Combine, the same cut finder is applied to all seven route drills: three near-stop drills (comeback, curl, slot strike) and four rounded-break drills (dagger, slot sail, speed out, post-corner).
- **Route precision:** each route is redrawn from its start, rotated and mirrored so the middle of the field is on one side, and compared with the average path for that route.

**Reliability.** A measure must describe the player, not the luck of a rep. We correlate each receiver's two Combine 40s and two halves of his reps, Spearman-Brown corrected. For break measures, we also fit a mixed-effects model to every individual rep. The model treats each rep as the sum of three parts: the conditions it was run under (drill and Combine year, or route and season), the player's own level, and random noise. The share of variation that belongs to the player tells us how reliable a single rep is, how reliable a typical receiver's average is, and how many reps it would take to reach a reliability of 0.7. This gives us one consistent method for both the Combine and NFL games.

**Two tests, rules set in advance.** Before looking at any result, we set pass/fail rules:

- **Carry-over:** the Combine measure is reliable (≥ 0.5) and matches the NFL measure (r ≥ 0.25, p < 0.05).
- **Winning:** we compare each receiver **with himself on the same route**. On plays where he moved faster or cleaner than his own usual, was he more open? This removes his size, quarterback and role. We hold **cushion and man/zone coverage** fixed, and a measure must be positive with p < 0.01. As a second check, the same mixed-effects model also asks the between-player question: are receivers who usually move this way more open than receivers who don't?

## III. Link 1: What Carries Over

**Single Combine reps measure speed, not bursts.** A receiver's two 40s agree on top speed (r = 0.89) but not on early acceleration (r ≈ 0; Figure 2). At 10 Hz, the first second of a sprint spans only a few frames, too coarse to separate NFL-caliber athletes in one rep. Averaged over many NFL reps, the same skills become stable traits (Figure 3).

![Two 40-yard dashes](../outputs/fig2_forty_test_retest.png)

*Figure 2. The same receiver's two 40-yard dashes. Top speed agrees (left); speed one second after starting does not (right).*

![Reliability](../outputs/fig3_reliability.png)

*Figure 3. Reliability of each measure: one Combine rep, the average of Combine route drills, and NFL games. Break measures are estimated with the mixed-effects model, which removes drill, year, route and season effects.*

**Speed carries over.** Receivers who recorded higher top speeds at the Combine also tended to reach higher speeds on NFL GO routes (r = 0.42). This relationship was even stronger when looking across all route types (r = 0.50; Figure 4). NFL game speed was also consistent across a receiver's plays (0.88), suggesting that it is a stable player trait. More importantly, Combine tracking top speed predicted NFL game speed even after accounting for the stopwatch 40-yard dash (partial r = 0.31, p = 0.017).

![Combine vs game speed](../outputs/fig_combine_vs_game_speed.png)

*Figure 4. Combine top speed (40-yard dash, tracking) and NFL top speed on GO routes.*

**Size carries over as less separation.** In our initial analysis, heavier receivers tended to have less separation (r = −0.49). We wanted to determine whether this relationship was simply due to the roles they played. To account for this, we used all thrown plays to calculate expected separation based on route, alignment, coverage, cushion, motion, formation, and down and distance. These factors explained 25% of the variation in separation. We then measured each receiver's average separation over expected, which was a stable trait (0.72). Even after accounting for the play situation, weight remained negatively related to separation over expected (r = −0.52, n = 68). Height showed a similar relationship (r = −0.43), and both results remained significant after a multiple-comparison adjustment. Weight also remained related to separation after accounting for the 40-yard dash (partial r = −0.49). Finally, heavier receivers were not more likely to run GO routes (r = −0.10). This suggests the relationship is tied to size rather than route role or speed (Figure 5).

![Weight vs separation over expected](../outputs/fig_weight_vs_soe.png)

*Figure 5. Combine weight and separation, before and after adjusting for the play situation.*

**Movement skills don't carry over.** Every movement measure failed to meet the carry-over test (Table 1). For get-off, the Combine measure becomes reliable when roughly ten starts are averaged (0.60), and the NFL measure is also highly stable (0.94). However, the two measures do not match (r = −0.18). This suggests they are measuring two reliable but different skills: starting from a stance with no defender in front is not the same as releasing against a defender. The same difference appears in cutting. During the Combine's hard-cut drills, receivers come close to stopping, retaining only 25% of their speed. In NFL games, receivers tend to round their breaks, retaining 78% of their speed (Figure 6).

![Combine cut vs game cut](../outputs/combine_vs_game_route.gif)

*Figure 6. Jalin Hyatt's Combine curl drill and an NFL IN route, each the rep closest to the typical speed kept: 24% at the Combine (typical 25%) and 78% in the game (typical 78%).*

**The Combine doesn't run enough reps to measure breaks.** A single Combine rep turned out to be about as informative as a single NFL cut. In the mixed-effects model, the player accounted for only 5% of the variation in speed kept on one Combine cut and 4% on one NFL cut (Table 2). The difference is how many reps each setting provides. In NFL games, the typical receiver averages about 45 cuts, which is enough for speed kept to become a stable trait (0.66). At the Combine, he runs about six route drills, so his average remains noisy (0.26). Reaching a reliability of 0.7 would take roughly 40 Combine reps.

**The type of drill also matters.** On the three near-stop drills, the player effect was zero for every break measure, meaning a receiver's comeback told us nothing about his curl. Only the four rounded-break drills, which look more like NFL breaks, showed consistent differences between receivers (speed kept 0.13 per rep). These drills would reach a reliability of 0.7 in about 15 reps.

**Table 2. How much one rep tells you (mixed-effects model).**

| Break measure | Combine: one rep | Combine: average of ~6 reps | Combine reps for 0.7 | NFL: one cut | NFL: average of ~45 cuts |
|---|---|---|---|---|---|
| Speed kept | 0.05 | 0.26 | 41 | 0.04 | 0.66 |
| Second Burst | 0.00 | 0.03 | 400+ | 0.05 | 0.70 |

*Combine values use all seven route drills, with drill and Combine-year effects removed. NFL values use IN and OUT cuts, with route and season effects removed.*

## IV. Link 2: What Wins Routes

We compared each receiver's plays to his own usual performance to see whether he gained more separation when he moved better than normal on a route. Initially, several movements appeared to improve separation. For example, getting off the line faster than usual was associated with an additional 0.18 yards of separation per standard deviation (p < 0.0001). Cleaner routes also appeared to help receivers get more open.

**The defender's alignment explains those wins.** When a defender plays off, the receiver has more room to release (get-off vs. cushion, r = 0.29) and starts the route with more space. Each additional yard of cushion adds about 0.10 yards of separation at the throw. Once cushion and coverage are held fixed, **no receiver movement measure passes the winning test** (Table 1; Figure 7). The get-off effect drops to −0.02 (p = 0.30), while route precision changes direction (+0.03, p = 0.06). Top speed remains positive at +0.05 (p = 0.02), but still falls short of our significance threshold. The Second Burst was not associated with winning plays even before accounting for cushion and coverage (r = −0.04). Keeping more speed through the break than usual added only 0.02 yards of separation per standard deviation (p = 0.45).

**Habits don't win either.** Even if a single better-than-usual cut doesn't help, a receiver who consistently cuts well might still get more open. That was not the case. In the same mixed-effects model, receivers who usually keep more speed through their breaks were no more open than receivers who don't (−0.01 yards per standard deviation, p = 0.85). The same was true for entry speed and Second Burst (all p > 0.5), with cushion and coverage held fixed.

![Cushion explains the wins](../outputs/fig_cushion_controls.png)

*Figure 7. Effect of moving better than one's own usual on separation, before and after holding cushion and coverage fixed.*

**Table 1. Every measure, both links.**

| Measure | Combine reliability | Combine → NFL | Wins routes? (same WR, same route, cushion & coverage fixed) |
|---|---|---|---|
| Top speed | 0.89 | ✅ r = 0.42 | ❌ +0.05 yd/SD (p = 0.02) |
| Weight | measured | ✅ r = −0.52 (sep. over expected) | — (trait, not a play) |
| Get-off | 0.60 | ❌ r = −0.18 | ❌ −0.02 yd/SD (p = 0.30) |
| Yards after the break | 0.50 | ❌ r = −0.06 | ❌ −0.06 yd/SD (p = 0.58)* |
| Speed kept | 0.26 | ❌ r = +0.15 (near-stop drills), −0.15 (rounded) | ❌ +0.02 yd/SD (p = 0.45)† |
| Second Burst | ≈ 0 single rep; 0.03 averaged | ❌ \|r\| ≤ 0.23 | ❌ −0.04 yd/SD (p = 0.20)† |
| Route precision | 0.16 | ❌ r = −0.04 | ❌ +0.03 yd/SD (p = 0.06) |

*\*Only 619 plays met the strict timing rule.*
*†Mixed-effects model on all IN/OUT cuts that happened before the throw, with cushion, coverage, route and season held fixed.*

**Separation isn't production either.** Across receivers, separation over expected is unrelated to yards per route run (r = 0.00). Big receivers separate less yet produce the same yards per route (r = 0.01). They don't make it up with contested catches: on throws with under a yard of separation, heavier receivers caught 25% versus 32% for lighter ones. How they produce remains open.

**Lead:** Across receivers, those whose routes differ *more* from the league-average path get more separation (r = 0.34) and more yards per route (r = 0.33). It is the only receiver movement measure tied to production. It likely mixes skill (adjusting routes, sharper breaks) with role (top receivers get option routes and varied depths), and separating the two needs defender tracking.

## V. Scouting Applications

1. **Trust what carries over, but know what it is.** Tracking top speed and size reliably describe how a receiver will move in games, and tracking speed adds information beyond the 40. Neither predicts who wins routes or who produces, so neither deserves a premium on its own.
2. **Don't read bursts from one rep.** Early acceleration and route precision from a single Combine rep are noise. Any Combine movement measure should average many reps; about ten starts made get-off reliable. Break measures need even more, roughly 40 reps across the current drills.
3. **Test receivers against a defender.** Even reliable Combine movements don't match their game versions, and in games the defender's alignment drives separation. Drills with a press defender, and breaks run at game speed against coverage, would measure the battle that decides routes. If near-stop drills remain, scouts should read nothing into them, since they showed no consistent differences between receivers. Rounded-break drills did, and would become reliable in about 15 reps.
4. **Judge rookies with defensive context.** A receiver who "gets open" against soft cushions may not be winning. Separation should be judged against the coverage he faced, as our separation-over-expected does.

## VI. Limitations and Conclusion

Our sample is 106 rookies, with 61 to 69 having enough NFL reps for player-level tests, and the 2025 class has only had one season. Without defender or ball tracking, we cannot see the receiver-defender battle directly; cushion is only its pre-snap snapshot. Separation is measured only at the throw. Route templates mix routes called at different depths. The reliability model treats each rep as independent once the player and the drill or route are accounted for; reps from the same game or Combine session may share conditions we cannot see.

The Combine measures what carries over, speed and size, but not what wins. The movement skills we tested don't carry over from the Combine to games, partly because the Combine runs too few reps to measure them, and in games the defender's alignment explains separation better than anything the receiver does alone. To scout what wins routes, the Combine has to put a defender across from the receiver.
