# Jetson Nano – Hardware Exploration for Classroom AI – Transcript
**Date:** Wed, Jan 21, 2026  
**Context:** CS210 classroom AI project using NVIDIA Jetson Orin Nano  

← Back to [[Jetson Nano – Hardware Exploration for Classroom AI (Jan 21, 2026)]]

---

## Project Overview & Hardware
- CS210 class project using NVIDIA Jetson Orin Nano hardware
  - Open-ended, education-focused project spanning two quarters
  - Hardware supports ML acceleration, speech-to-text, and visual models
  - Key advantage: privacy-preserving, on-device processing (no cloud recording)

**Proposed Directions from NVIDIA**
1. **Smart Scribe**
   - Contextual note-taking
   - Emphasis detection during lectures
2. **Visual Content Generator**
   - Real-time graphs or diagrams during instruction
3. **Teacher Assistant**
   - Feedback system to improve instructor awareness

---

## Key Discussion Points
**Deployment Questions (To Clarify with NVIDIA)**
- One device per classroom vs. one device per student
- Choice dramatically affects scope, UX, and system design

**Smart Scribe Limitations**
- Overlaps heavily with existing tools (e.g., Otter AI)
- Possible differentiators:
  - Cross-lecture context
  - Strong privacy guarantees
  - Lower latency via local inference

**Visual Generator Potential**
- Considered the most interesting direction for CS courses
- Possible features:
  - Live code execution visualization
  - Big-O complexity graphs
- Risk:
  - Unpredictable AI output during live lectures

**Student Feedback System**
- Aggregates student understanding signals for instructors
- Key challenge:
  - Requires active student input (potential disengagement)
- Existing classrooms already support direct questions (e.g., hand-raising)

---

## Testing & Implementation Strategy
- Start testing in smaller sections before scaling to large lectures
- Explore accommodation-focused use cases for specific student needs
- Conduct hands-on experimentation with hardware before finalizing direction
- May be better suited for non-CS, lecture-heavy subjects (e.g., history)

---

## Next Steps
- Email NVIDIA mentors to clarify:
  - Device distribution model (single vs. mult
