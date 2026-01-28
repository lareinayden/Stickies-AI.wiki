# Multimodal Models & Jetson Tooling Research – Transcript
**Date:** Jan 2026  
**Context:** Background research on multimodal models and Jetson tooling to inform classroom AI project decisions

← Back to [[Multimodal Models & Jetson Tooling Research (Jan 2026)]]

---

## Research Focus
- Investigate multimodal models (audio, vision, text) relevant to classroom AI
- Decide whether this research should happen **before or after** detailed tool discussions
- Understand Jetson hardware capabilities and constraints

---

## Jetson AI Lab & Tooling
**Jetson AI Lab**
- Resource: https://www.jetson-ai-lab.com/
- Tutorials: https://www.jetson-ai-lab.com/tutorials/
- Provides examples, models, and deployment guides for Jetson devices

**Model Usage**
- Models available via Hugging Face
  - Plug-and-play usage with pretrained weights
  - Apply models locally for inference
  - Privacy-preserving (no cloud dependency)

---

## Hardware Capabilities
**Jetson Orin Nano**
- Up to ~72 teraFLOPs of compute
- Capable of running multimodal models:
  - Camera-based vision models
  - Audio / speech input
  - Environment-aware inference
- Supports inference on large models (up to ~70B parameters, depending on setup and optimization)

**Key Advantage**
- High compute in a compact, local device
- Enables deployment where WiFi is limited or unreliable
- Local inference can outperform cloud-based systems with poor connectivity

---

## Deployment & System Setup
- Flash OS onto SD card
  - Download Linux image
  - Use an etching tool to flash image
- Optional hardware extensions:
  - Add SSD for additional storage
- Monitoring & system tools:
  - `jtop` to monitor GPU utilization
  - Linux package management (`apt-get`) for installing tools

---

## Constraints & Considerations
- Verify licenses on any datasets or web-sourced data
- Ensure models and data usage comply with licensing terms
- Identify core differentiating functionality:
  - What makes the system compelling?
  - What capability is uniquely enabled by Jetson hardware?

---

## Use Case Discussion
- Potential deployment in public high schools with limited WiFi/resources
- Offline-first AI functionality as a primary value proposition

---

## Upcoming Milestones
- February milestone:
  - NVIDIA collaborators plan to visit campus
  - In-person discussion and alignment on direction
