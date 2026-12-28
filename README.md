blob:https://cr.m365copilotapp.svc.cloud.microsoft/85dc4746-19ee-4a2d-a0db-e3a28777af88
blob:https://cr.m365copilotapp.svc.cloud.microsoft/ca086a35-a7cb-49e2-a921-5e1c2e8e48ab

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





