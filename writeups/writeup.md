# Carries Over, Doesn't Win: What Combine Tracking Can and Can't See in NFL Receivers

*Combine tracking captures traits that carry into NFL games, such as speed and size. But those aren't what win routes, and the movement skills we tested don't carry over.*

## I. Introduction

For the Combine to predict NFL success, two links must hold. First, what a receiver shows in Indianapolis has to **carry over** to how he moves in games. Second, what carries over has to **win routes**. A trait can fail at either link.

![The Combine star vs the NFL star](../outputs/intro_combine_vs_nfl_star.gif)

*Figure 1. Two 2023 rookies with about 700 NFL routes each. Jalin Hyatt was the third-fastest receiver at the Combine and stayed faster on NFL GO routes, but Rashee Rice gained almost four times as many yards per route.*

Since 2023, the Combine has tracked every prospect at 10 Hz, including in receiver route drills. We study the 106 wide receivers from the 2023–2025 draft classes and test each link in turn:

1. **Carry-over:** which Combine measures, from stopwatch or tracking, match the same receiver's movement in NFL games?
2. **Winning:** which movements in games actually create separation?

Our answer is a mismatch. **The Combine captures what a receiver *is* (fast, big), and those traits carry over, but they don't win routes. The movement skills we tested don't carry over from the Combine.** In our data, the defender's alignment explains separation better than anything the receiver does on his own.

## II. Data and Methods

**Data.** We use Combine results, Combine tracking (two 40-yard dashes and seven scripted route drills), and regular-season NFL tracking and play data from 2023–2025. NFL tracking covers only the rookie receivers, not defenders or the ball, so "winning" is measured with the provided **separation when the pass is thrown**.

**Measures.** From tracking, we build one Combine and one NFL version of each movement:

- **Top speed:** fastest speed in the 40 (Combine) and on GO routes, snap to pass arrival (NFL).
- **Get-off:** yards covered in the first 1.5 s after starting.
- **Break:** on IN and OUT routes, the cut is the biggest change in travel direction. We measure speed kept through it, yards covered in the second after it, and the **Second Burst**, the speed regained in the next half-second, adjusted for entry and slowest speed.
- **Route precision:** each route is redrawn from its start, rotated and mirrored so the middle of the field is on one side, and compared with the average path for that route.

**Reliability.** A measure must describe the player, not the luck of a rep. We correlate each receiver's two Combine 40s and two halves of his reps, Spearman-Brown corrected.

**Two tests, rules set in advance.** Before looking at any result, we set pass/fail rules:

- **Carry-over:** the Combine measure is reliable (≥ 0.5) and matches the NFL measure (r ≥ 0.25, p < 0.05).
- **Winning:** we compare each receiver **with himself on the same route**. On plays where he moved faster or cleaner than his own usual, was he more open? This removes his size, quarterback and role. We hold **cushion and man/zone coverage** fixed, and a measure must be positive with p < 0.01.

## III. Link 1: What Carries Over

**Single Combine reps measure speed, not bursts.** A receiver's two 40s agree on top speed (r = 0.89) but not on early acceleration (r ≈ 0; Figure 2). At 10 Hz, the first second of a sprint spans only a few frames, too coarse to separate NFL-caliber athletes in one rep. Averaged over many NFL reps, the same skills become stable traits (Figure 3).

![Two 40-yard dashes](../outputs/fig2_forty_test_retest.png)

*Figure 2. The same receiver's two 40-yard dashes. Top speed agrees (left); speed one second after starting does not (right).*

![Reliability](../outputs/fig3_reliability.png)

*Figure 3. Reliability of each measure: one Combine rep, the average of Combine route drills, and NFL games.*

**Speed carries over, and tracking sees more than the stopwatch.** Receivers who were faster at the Combine are faster on NFL GO routes (r = 0.42; all routes r = 0.50; Figure 4). NFL game speed is itself a stable trait (0.88). Tracking top speed predicts game speed **beyond the stopwatch 40** (partial r = 0.31, p = 0.017), so it adds information the 40 time misses.

![Combine vs game speed](../outputs/fig_combine_vs_game_speed.png)

*Figure 4. Combine top speed (40-yard dash, tracking) and NFL top speed on GO routes.*

**Size carries over as less separation.** Heavier receivers get less separation (r = −0.49 in our first pass). We checked whether that reflects their role. Using all thrown plays, we built *expected separation* from route, alignment, coverage, cushion, motion, formation, and down and distance, which explain 25% of separation. Each receiver's average **separation over expected** is a stable trait (0.72). Weight still predicts it (r = −0.52, n = 68), and so does height (−0.43); both survive a multiple-comparison adjustment. Weight holds after accounting for the 40 (partial r = −0.49). Bigger receivers don't run more GO routes (r = −0.10). **It is size, not role or speed** (Figure 5).

![Weight vs separation over expected](../outputs/fig_weight_vs_soe.png)

*Figure 5. Combine weight and separation, before and after adjusting for the play situation.*

**Movement skills don't carry over.** Every movement measure failed the carry-over test (Table 1). For get-off, the Combine version is reliable when its roughly ten starts are averaged (0.60), and the NFL version is very stable (0.94), yet the two don't match (r = −0.18). These are two reliable measures of **different skills**: a start from a stance with nobody in front isn't a release against a defender. Cuts differ too. The Combine's hard-cut drills are near-stops, where receivers keep 25% of their speed, while NFL receivers round their breaks and keep 78% (Figure 6).

![Combine cut vs game cut](../outputs/combine_vs_game_route.gif)

*Figure 6. Jalin Hyatt's Combine curl drill and an NFL IN route, each the rep closest to the typical speed kept: 24% at the Combine (typical 25%) and 78% in the game (typical 78%).*

## IV. Link 2: What Wins Routes

We tested each NFL movement within-player: was a receiver more open when he moved better than his own usual on that route? Several looked like winners at first. Getting off the line faster than usual added 0.18 yards of separation per standard deviation (p < 0.0001), and cleaner routes also looked better.

**The defender's alignment explains those wins.** When the defender plays off, the receiver releases more freely (get-off vs cushion, r = 0.29) *and* starts with more space. Each yard of cushion adds about 0.10 yards of separation at the throw. Once cushion and coverage are held fixed, **no receiver movement measure passes** (Table 1; Figure 7). Get-off falls to −0.02 (p = 0.30). Route precision flips sign (+0.03, p = 0.06). Top speed is +0.05 (p = 0.02), short of our threshold. The Second Burst never won plays, even before controls (r = −0.04).

![Cushion explains the wins](../outputs/fig_cushion_controls.png)

*Figure 7. Effect of moving better than one's own usual on separation, before and after holding cushion and coverage fixed.*

**Table 1. Every measure, both links.**

| Measure | Combine reliability | Combine → NFL | Wins routes? (same WR, same route, cushion & coverage fixed) |
|---|---|---|---|
| Top speed | 0.89 | ✅ r = 0.42 | ❌ +0.05 yd/SD (p = 0.02) |
| Weight | measured | ✅ r = −0.52 (sep. over expected) | — (trait, not a play) |
| Get-off | 0.60 | ❌ r = −0.18 | ❌ −0.02 yd/SD (p = 0.30) |
| Yards after the break | 0.50 | ❌ r = −0.06 | ❌ −0.06 yd/SD (p = 0.58)* |
| Second Burst | ≈ 0 single rep | ❌ \|r\| ≤ 0.23 | ❌ r = −0.04 (before controls) |
| Route precision | 0.16 | ❌ r = −0.04 | ❌ +0.03 yd/SD (p = 0.06) |

*\*Only 619 plays met the strict timing rule; inconclusive.*

**Separation isn't production either.** Across receivers, separation over expected is unrelated to yards per route run (r = 0.00). Big receivers separate less yet produce the same yards per route (r = 0.01). They don't make it up with contested catches: on throws with under a yard of separation, heavier receivers caught 25% versus 32% for lighter ones. How they produce remains open.

**One lead.** Across receivers, those whose routes differ *more* from the league-average path get more separation (r = 0.34) and more yards per route (r = 0.33). It is the only receiver movement measure tied to production. It likely mixes skill (adjusting routes, sharper breaks) with role (top receivers get option routes and varied depths), and separating the two needs defender tracking.

## V. Scouting Applications

1. **Trust what carries over, but know what it is.** Tracking top speed and size reliably describe how a receiver will move in games, and tracking speed adds information beyond the 40. Neither predicts who wins routes or who produces, so neither deserves a premium on its own.
2. **Don't read bursts from one rep.** Early acceleration and route precision from a single Combine rep are noise. Any Combine movement measure should average many reps; about ten starts made get-off reliable.
3. **Test receivers against a defender.** Even reliable Combine movements don't match their game versions, and in games the defender's alignment drives separation. Drills with a press defender, and breaks run at game speed against coverage, would measure the battle that decides routes.
4. **Judge rookies with defensive context.** A receiver who "gets open" against soft cushions may not be winning. Separation should be judged against the coverage he faced, as our separation-over-expected does.

## VI. Limitations and Conclusion

Our sample is 106 rookies, with 61–69 having enough NFL reps for player-level tests, and the 2025 class has one season. Without defender or ball tracking, we cannot see the receiver-defender battle directly; cushion is only its pre-snap snapshot. Separation is measured only at the throw. Route templates mix routes called at different depths.

The Combine measures what carries over, speed and size, but not what wins. The movement skills we tested don't carry over from the Combine to games, and in games the defender's alignment explains separation better than anything the receiver does alone. To scout what wins routes, the Combine has to put a defender across from the receiver.