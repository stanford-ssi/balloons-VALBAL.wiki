Welcome to the Balloons VALBAL wiki! Below is a collection of questions we had and concepts we initially overlooked while going through the VALBAL code.

## Avionics
**What is manual mode and when is it used?**

When VALBAL is in manual mode, it maintains normal operation *except* it skips over the actuation of the valve and ballast. This way, if VALBAL is acting oddly during a mission (like venting or ballasting a lot), we can enable manual mode, see what the controller is thinking without actually letting it act, and debug over RockBLOCK. In manual mode, it's ok for both the valve and ballast incentives to be >= 1 at the same time; in fact we want to see that to help our debugging.

Manual mode is on by default so that VALBAL doesn't attempt to vent or drop while we're setting it up for launch (and presumably jiggling it around quite a bit). We then switch into "control" mode via RockBLOCK command right before launch.

**What are the criteria for a vent/drop to be triggered?**

1. We ask for a force vent/drop via RockBLOCK (`data.FORCE_VALVE`).
2. The respective incentive exceeds `1 + data.INCENTIVE_NOISE` *and* the respective queue is almost empty. We perform that second check so that we don't continuously add 20 seconds to the queue while the system is still reacting to previous actions.

**What is `data.INCENTIVE_NOISE`?**

`data.INCENTIVE_NOISE` is the number of BMP sensors that the system no longer trusts. It is added to the default incentive threshold of `1`. 

Fewer sensors means greater error in VALBAL's knowledge of its altitude. The fewer the trustworthy sensors, the greater `INCENTIVE_NOISE` and the incentive thresholds will be, and the harder it is for an action (vent or drop) to be triggered.

## Controller
**What are `RE_ARM_CONSTANT` and the corrected altitude since last vent/drop?**

**What is `firstBallastDropped`?**

This is related to with `altitudeSinceLastDropCorrected` (which is touched on in the previous question). 

## Power States
**Why do we need to keep track of the power states for RockBLOCK, GPS, and heaters?**
