# Mulligan ⛳

**Your swing. Your body. Your best game.**

Mulligan is a concept for an AI-powered golf coaching app that combines camera-based swing analysis, physics-informed feedback, and personalized practice to help golfers build repeatable technique across clubs and on-course situations.

Rather than forcing every player into one textbook swing, Mulligan aims to find efficient, consistent mechanics suited to each golfer's movement, experience, and goals. The idea is simple: **see what your swing is doing, understand what to improve, and practice the right motion until it becomes familiar.**

> **Project status:** Product vision / planned features. The capabilities below describe the intended app, not verified working functionality.

## The Vision

Great golf is built through feedback and repetition. Mulligan brings a coaching loop to every practice session:

**Record → Analyze → Learn → Repeat → Track progress**

Using phone cameras and motion analysis, the app will help players identify patterns, understand the physics behind ball flight, and practice focused adjustments. The goal is durable skill and muscle memory, not a one-time perfect-looking swing.

## Planned Features

### 📷 Camera-Based Swing Analysis
- Record swings using a phone camera, with optional face-on and down-the-line views.
- Estimate body and club movement through key phases: address, takeaway, backswing, transition, impact, and follow-through.
- Overlay visual guides and compare swings over time.
- Highlight changes in posture, balance, tempo, sequencing, and swing path.

### ⚙️ Physics-Informed Coaching
- Model how club motion, impact conditions, and launch characteristics influence a shot.
- Explain concepts such as clubhead speed, swing plane, face-to-path relationship, launch angle, and spin.
- Offer scenario-based estimates with uncertainty clearly identified.
- Distinguish measurements available from video from values that require calibrated cameras, sensors, or launch-monitor data. **A standard phone video alone cannot reliably measure every ball-flight parameter.**

### 🧍 Personalized Form
- Adapt coaching suggestions to a player's mobility, proportions, handedness, skill level, and objectives.
- Prioritize repeatable, comfortable mechanics instead of copying a professional golfer's exact positions.
- Identify one or two actionable changes per practice session to avoid overwhelming the player.
- Encourage safe movement and avoid treating camera-based feedback as a medical or biomechanical diagnosis.

### 🏌️ Club-Specific Training
Different clubs call for different setups, swing intentions, and impact conditions.

| Club category | Coaching focus |
| --- | --- |
| Driver | Tee setup, upward/downward attack tendencies, speed, and launch |
| Fairway woods and hybrids | Contact consistency and launch from varied lies |
| Long and mid irons | Low-point control, sequencing, and distance consistency |
| Short irons and wedges | Trajectory, distance control, and precision |
| Putter | Alignment, face control, start line, and tempo |

### 🌦️ Course Scenario Practice
Practice decisions and mechanics for situations such as:
- Uphill, downhill, and sidehill lies
- Fairway, rough, bunker, and recovery shots
- Wind, elevation, and varying turf conditions
- Tee shots, approaches, chips, pitches, and putts
- Carry distance, hazards, and target selection

Where real-world data is unavailable, the app should label scenario outputs as **estimates or simulations**, not measured outcomes.

### 🔁 Repetition and Skill Building
- Create drills based on a player's most important swing patterns.
- Use short practice sets with immediate, understandable feedback.
- Track consistency across repetitions, not just the single best swing.
- Revisit skills through spaced practice and varied club/course scenarios.
- Show improvement trends so users can see whether changes transfer to actual play.

### 📈 Progress Dashboard
Potential metrics include:
- Practice sessions and completed repetitions
- Tempo and movement consistency
- Club-by-club swing trends
- Drill completion and skill milestones
- Shot dispersion and outcomes when supported by entered or connected shot data

## How Mulligan Would Work

1. **Create a golfer profile.** Enter handedness, experience level, goals, and relevant movement preferences.
2. **Choose a club and scenario.** Select a driver at the tee, a wedge from the rough, a putt, or another practice context.
3. **Record a swing.** Capture a clear video with recommended camera placement.
4. **Review analysis.** See motion overlays, confidence indicators, and the highest-priority coaching cue.
5. **Practice a drill.** Repeat the movement with focused feedback.
6. **Measure progress.** Compare sessions and monitor consistency over time.

## Design Principles

- **Individual first:** Optimize for the golfer, not a universal swing template.
- **Explain the why:** Connect feedback to movement and shot outcomes.
- **Practice over perfection:** Reward consistency and meaningful progress.
- **Honest measurements:** Separate observed motion, inferred estimates, and sensor-verified data.
- **Simple coaching:** Deliver clear cues that golfers can apply on the next swing.
- **Privacy by design:** Give players control over their recorded videos and performance history.

## Suggested MVP Roadmap

### Phase 1: Swing Capture and Feedback
- Golfer profiles and club selection
- Video recording/import and swing playback
- Pose landmarks and basic swing-phase detection
- Side-by-side comparisons and session history

### Phase 2: Personalized Practice
- Club-specific drills and coaching cues
- Repetition tracking and consistency trends
- Personalized goals and progress dashboard

### Phase 3: Physics and Course Intelligence
- Calibrated motion estimates and optional launch-monitor integrations
- Shot and lie scenario simulations
- Practice recommendations informed by on-course results

## Technical Direction (Proposed)

The implementation stack has not yet been finalized. Possible building blocks include:
- **Mobile UI:** React Native or Flutter
- **Camera/video:** Native iOS and Android camera APIs
- **Pose estimation:** MediaPipe or an equivalent on-device model
- **Analysis:** A motion-processing pipeline with calibrated geometry and uncertainty estimates
- **Data:** Secure user profiles, session history, and optional cloud sync

These are architectural options, not claims about the current repository.

## Success Criteria

Mulligan succeeds when a golfer can understand a specific swing issue, complete a targeted practice drill, and demonstrate more consistent motion or shot outcomes over repeated sessions. Future evaluations should test both the accuracy of feedback and whether users improve on the course.

## Project Goal

**Make personalized, data-informed golf coaching accessible wherever golfers practice.**

Mulligan is built around the belief that progress comes from understanding your own swing and repeating the right movements with useful feedback, until confidence and consistency become second nature.

---

*Project: Mulligan | AI Golf Coaching App*
