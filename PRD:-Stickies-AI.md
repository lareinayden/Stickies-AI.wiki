# PRD: Stickies AI  
## Voice-First AI Habit & Recall Dashboard

---

## Changelog

- **02/11/2026** – Initial version

---

## Related Documents

- [UI Design Prototype](#)
- [Interview Questions](#)

---

## Introduction

Stickies AI is a voice-first AI productivity dashboard that transforms spoken thoughts, technical knowledge, and curated news into dynamic, interactive **Sticky Notes** designed to promote task completion, active recall, and habit formation.

Traditional productivity tools are static and fragmented. Users rely on separate apps for tasks, learning, and staying informed. Stickies AI unifies these workflows into a single, low-friction system powered by AI that not only captures information but actively resurfaces and reinforces it.

The initiative aims to redefine personal productivity from passive storage (to-do lists) to active engagement (recall loops + habit reinforcement).

---

## Known Customers and Customer Requests

### Target Users

- University students managing coursework and technical learning  
- Early-career professionals tracking tasks and industry updates  
- AI / CS learners using spaced repetition tools (e.g., Anki)  
- Knowledge workers overwhelmed by fragmented productivity apps  

### Common Requests Identified

- “I want an easier way to capture ideas without typing.”  
- “I forget what I read.”  
- “To-do lists don’t keep me accountable.”  
- “I want reminders that actually help me remember.”  

### Early Validation Signals

- Verbal interest from students piloting AI-driven learning tools  
- Internal testing feedback shows strong engagement with recall-based prompts  

---

## Non-Functional Requirements

### Performance

- Voice-to-transcript latency < 2 seconds  
- Sticky generation latency < 3 seconds  
- Push notification delivery reliability ≥ 95%  

### Scalability

- Support 10,000 concurrent users (initial target)  
- Cloud-based LLM inference scaling  

### Reliability

- 99% uptime target  
- Sticky data auto-save  

### Privacy & Security

- User data encrypted in transit and at rest  
- Clear opt-in for data usage  
- No automatic public sharing  

---

## Design

### Design Principles

- Minimal cognitive load  
- Micro-interactions over dashboards  
- Calm, not gamified chaos  
- Encouragement over pressure  

### Key UX Patterns

- Tap to flip (recall)  
- Swipe to progress  
- Long-press to edit  
- Voice-first primary CTA  

### Design References

- Flashcard simplicity (Anki)  
- Sticky metaphor (physical notes)  
- Apple-like minimal UI  

---

## Technical Specifications

### Core Components

- Speech-to-Text (e.g., Whisper)  
- LLM Task Parser  
- Sticky Generator Logic  
- Recall Scheduling Engine  
- Push Notification System  
- Frontend Dashboard (Mobile-first)  

### Technical Challenges

- Accurate task parsing from natural language  
- Preventing over-generation by LLM  
- Designing adaptive resurfacing without being intrusive  
- Maintaining low-latency AI inference  

### Risks

- User churn if AI output feels incorrect  
- Overcomplicated UX  
- Habit fatigue  

### Mitigation Strategies

- Always show AI suggestions before saving  
- Keep daily interaction < 5 minutes  
- Make recall optional but rewarding  

---

## Closing Summary

Stickies AI aims to transform productivity from passive tracking into active reinforcement. By combining voice capture, AI structuring, and habit loops, the product seeks to reduce friction, increase retention, and create meaningful daily engagement.

The success of this initiative will be defined not by the number of features, but by whether users return daily — not because they have to, but because it helps.
