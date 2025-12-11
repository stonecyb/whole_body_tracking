# Documentation

This directory contains supplementary documentation for the whole_body_tracking repository.

## UI-TARS Documentation

Comprehensive analysis of ByteDance's UI-TARS GUI agent system based on:
- **Paper**: [UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.02544)
- **Code**: [github.com/bytedance/UI-TARS](https://github.com/bytedance/UI-TARS)

### Documents

#### [UI_TARS_EXPLANATION.md](UI_TARS_EXPLANATION.md)
**Complete technical analysis (1,621 lines, ~50KB)**

Read this if you want:
- Deep understanding of the UI-TARS-2 paper and its contributions
- Technical architecture details (VLM, action space, coordinate grounding)
- Complete training methodology (SFT, RL, DPO)
- Implementation details with code examples
- Deployment guides (Cloud, Local, Production)
- Connection to BeyondMimic and embodied AI

**Contents:**
1. Executive Summary
2. Paper Overview: UI-TARS-2
3. GitHub Repository Analysis
4. Technical Architecture
5. Training Methodology
6. Implementation Details
7. Performance Benchmarks
8. Deployment Guide
9. Use Cases and Applications
10. Connection to BeyondMimic

#### [UI_TARS_SUMMARY.md](UI_TARS_SUMMARY.md)
**Quick reference guide (468 lines, ~14KB)**

Read this if you want:
- Quick overview of capabilities
- Fast start guide with copy-paste code
- Model selection guidance
- Performance highlights
- Best practices and troubleshooting
- Comparison with other agents

**Contents:**
1. What is UI-TARS?
2. Key Capabilities
3. The Paper (Quick Summary)
4. The Code Repository (Quick Start)
5. Architecture Overview
6. Training Process
7. Performance Highlights
8. Practical Use Cases
9. Connection to BeyondMimic
10. Resources and Links

### Which Document Should I Read?

**Start with UI_TARS_SUMMARY.md if:**
- ✅ You want a quick overview
- ✅ You need to get started quickly
- ✅ You're looking for specific information
- ✅ You want performance numbers
- ✅ You need code examples to copy

**Read UI_TARS_EXPLANATION.md if:**
- ✅ You want deep technical understanding
- ✅ You're planning to extend or modify UI-TARS
- ✅ You're writing a paper or research
- ✅ You need deployment architecture details
- ✅ You want to understand the full training pipeline

**Read both if:**
- ✅ You're working on GUI automation systems
- ✅ You're integrating UI-TARS with robotics (like BeyondMimic)
- ✅ You're building on top of UI-TARS

### Key Takeaways

**UI-TARS is:**
- State-of-the-art GUI agent (88.2% on Mind2Web, 73.3% on AndroidWorld)
- Vision-Language Model that sees screens and takes actions
- Cross-platform (Desktop, Mobile, Web)
- Open source with models from 2B to 72B parameters

**Why It Matters for BeyondMimic:**
- Complements physical robot control with digital interaction
- Enables humanoid robots to use computers
- Shares technologies: RL (PPO), imitation learning, multi-step planning
- Opens path to unified embodied AI (physical + digital)

### Related Resources

**Official UI-TARS:**
- 📄 Paper: https://arxiv.org/abs/2509.02544
- 💻 Code: https://github.com/bytedance/UI-TARS
- 🤗 Models: https://huggingface.co/ByteDance-Seed/UI-TARS-1.5-7B
- 🌐 Website: https://seed-tars.com/

**BeyondMimic (This Repository):**
- 🏠 Home: [../README.md](../README.md)
- 📄 Paper: https://arxiv.org/abs/2508.08241
- 🌐 Website: https://beyondmimic.github.io/
- 🎥 Video: https://youtu.be/RS_MtKVIAzY

---

**Last Updated**: December 11, 2025
