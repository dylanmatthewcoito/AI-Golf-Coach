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

Mulligan's signature experience is a **personalized digital skeleton that overlays the golfer in real time**, guiding them into the intended positions for a chosen swing.

## 📚 Scientific Research & AI Training Resources

Mulligan is being developed using research in golf biomechanics,
physics, computer vision, and motor learning.

### 🧬 Golf Biomechanics Research

- [Golf Swing Biomechanics: Systematic Review (2022)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9227529/)
- [Motor Learning in Golf: Systematic Review (2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10899359/)
- [Ground Reaction Forces and Golf Swing Performance (2026)](https://pubmed.ncbi.nlm.nih.gov/41653371/)
- [Biomechanics of Different Golf Clubs (2025)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0331051)
- [Foot-Ground Interaction and Clubhead Speed (2026)](https://doi.org/10.3389/fspor.2026.1790645)

### ⚙️ Golf Swing Physics

- [Golf Ball Launch Speed, Angle, and Spin](https://doi.org/10.1088/1361-6404/aadda8)
- [Clubhead Kinematics and Ball Flight](https://doi.org/10.1080/14763141.2013.772225)
- [Clubface Angle and Swing Path Research](https://www.mdpi.com/2504-3900/2/6/249)
- [3D Golf Clubhead and Ball Impact Models](https://doi.org/10.1007/s12283-024-00456-6)

### 🤖 AI Training Datasets

- [GolfDB - Golf Swing Video Dataset](https://github.com/wmcnally/golfdb)
- [GolfPose - 2D/3D Golf Skeleton Tracking](https://github.com/MingHanLee/GolfPose)
- [CaddieSet - Golf Swing and Ball Flight Dataset](https://github.com/damilab/CaddieSet)
- [MultiSenseGolf - Multimodal Golf Swing Dataset](https://github.com/Oh-Minwoo/MultiSenseGolf)

### 🎥 Open Golf Swing Video Resources

- [Wikimedia Commons - Golf Videos](https://commons.wikimedia.org/wiki/Category:Videos_of_golf)
- [Wikimedia Commons - Golf Swing Images](https://commons.wikimedia.org/wiki/Category:Swing_%28golf%29)
- [Slow-Motion Golf Swing Video (2021)](https://commons.wikimedia.org/wiki/File:Manpracticinggolfswing-slowmotion-2021-3-24.webm)
- [Slow-Motion Golf Swing Video (2023)](https://en.wikipedia.org/wiki/File:Golf_swing_practice_-_Kanagawa_-_slow_motion_-_2023_June_13.webm)
- [Slow-Motion Golf Swing Video (2026)](https://commons.wikimedia.org/wiki/File:Suvichaya_Vinijchaitham_Golf_Swing_Slow_Mo_2026.webm)

### 🦴 Mulligan Biomechanics Engine

The Mulligan Alignment Engine is designed to:

1. Scan and measure a golfer's body proportions.
2. Generate a personalized digital skeleton.
3. Calculate joint angles and body alignment.
4. Establish individualized swing-position targets.
5. Compare live camera measurements against target ranges.
6. Provide red/green positioning feedback.
7. Reinforce proper movements through repetition.

**Development Files:**

- `Mulligan_Alignment_Implementation_Guide.md`
- `mulligan_alignment_rules_v0.1.json`

**Status:** Research and prototype development.

**Note:** Research publications and publicly accessible datasets
may have separate licensing restrictions. Training permissions
must be verified before incorporating third-party materials.

### 1. Scan and Calibrate Your Body
- Position the phone camera as instructed and stand in view for a guided scan.
- Place a **standard golf ball** in the camera view as a known-size reference (approximately **42.67 mm in diameter**). The app uses its apparent size to help calibrate scale.
- Capture multiple views or guided poses to estimate the golfer's height, arm lengths, shoulder width, and other relevant proportions.
- Review and correct measurements when necessary. A golf ball provides a scale reference but **does not by itself guarantee accurate 3D body measurements**; camera perspective, ball placement, and depth must be accounted for.

### 2. Build Your Digital Skeleton
- Generate a personalized skeletal model from estimated joint landmarks and body proportions.
- Map shoulders, elbows, wrists, hips, knees, and other key joints.
- Create a recommended range of positions for the golfer's body, selected club, and swing phase, rather than assuming one universal perfect pose.

### 3. Choose a Swing to Practice
- Select a club and a specific movement, such as driver address, iron takeaway, top of backswing, impact setup, or putting alignment.
- Mulligan displays the target skeletal position as an **overlay aligned with the live camera image** of the golfer.

### 4. Adjust Until the Skeleton Turns Green
- As the golfer moves, the app compares tracked joints with the personalized target positions.
- **Red** indicates a joint or body segment is outside the target range.
- **Green** indicates the joint or segment is aligned within the selected tolerance.
- Simple prompts guide the next adjustment: **“Move elbows inward,” “Rotate shoulders slightly,”** or **“Shift weight toward lead foot.”**
- For example, if the elbows are too far apart at address, the elbow indicators appear red. As the golfer brings them into the recommended range, they turn green.
- The app should show *how far* a position differs, using estimated angles or distances when camera calibration and tracking confidence permit. If tracking is uncertain, display **“Reposition camera”** instead of misleading red/green feedback.

### 5. Repeat and Build Muscle Memory
- Hold the correct position briefly, then repeat the movement for a guided set of repetitions.
- Progress from static positions to slow-motion transitions and eventually full swings.
- Record how often the golfer reaches target ranges, and whether they can reproduce the movement without visual prompts.
- Gradually reduce guidance as consistency improves, reinforcing skills that transfer to the course.

**Example coaching session:** Select **7-iron → Address position**. Mulligan overlays your personalized skeleton on the camera feed. Your elbows appear red, and the prompt says **“Move elbows inward.”** You adjust until both indicators turn green, hold the position, then repeat for the next rep.

> **Technical note:** Accurate live overlays require stable camera positioning, reliable pose tracking, and calibration. Static-position guidance is a practical first milestone; full-speed swing feedback will require higher frame rates and more sophisticated motion estimation.

## Design Principles

- **Individual first:** Optimize for the golfer, not a universal swing template.
- **Explain the why:** Connect feedback to movement and shot outcomes.
- **Practice over perfection:** Reward consistency and meaningful progress.
- **Honest measurements:** Separate observed motion, inferred estimates, and sensor-verified data.
- **Simple coaching:** Deliver clear cues that golfers can apply on the next swing.
- **Privacy by design:** Give players control over their recorded videos and performance history.

## Suggested MVP Roadmap

### Phase 1: Swing Capture and Feedback
- Guided body scan with golf-ball scale reference and measurement review
- Personalized digital skeleton and camera-aligned overlay
- Club and static swing-position selection
- Real-time red/green joint-alignment cues with tracking-confidence checks

### Phase 2: Personalized Practice
- Club-specific target poses, movement prompts, and adjustable tolerances
- Guided holds, repetitions, and slow-motion transitions
- Alignment consistency trends and progress dashboard

### Phase 3: Physics and Course Intelligence
- Full-speed swing tracking, calibrated motion estimates, and optional launch-monitor integrations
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





