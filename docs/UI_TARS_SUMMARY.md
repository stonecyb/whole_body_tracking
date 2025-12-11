# UI-TARS: Quick Reference Guide

## What is UI-TARS?

**UI-TARS** is ByteDance's state-of-the-art GUI (Graphical User Interface) agent powered by Vision-Language Models. It can autonomously control computers, mobile devices, and web browsers through visual understanding and natural language instructions.

**Think of it as**: An AI that can see your screen, understand what to do, and execute actions just like a human would.

---

## Key Capabilities

### 1. Cross-Platform Control
- ✅ **Desktop**: Windows, Linux, macOS applications
- ✅ **Mobile**: Android and iOS apps  
- ✅ **Web**: Browser automation and navigation
- ✅ **Games**: Strategy and puzzle game playing

### 2. Actions It Can Perform
- Mouse: Click, double-click, right-click, drag, scroll
- Keyboard: Type text, hotkeys (Ctrl+C, etc.)
- Mobile: Swipe, long-press, pinch, app navigation
- Control: Wait, finish task, request help

### 3. Intelligence Features
- **Visual Understanding**: Sees and understands UI elements
- **Reasoning**: Explains its thinking before acting
- **Multi-Step Planning**: Breaks complex tasks into steps
- **Error Recovery**: Adapts when things don't work

---

## The Paper (arXiv:2509.02544)

### Main Problem Solved
Traditional GUI agents struggle with:
1. Limited training data
2. Unstable long-horizon learning
3. Single-platform restrictions
4. Poor evaluation frameworks

### UI-TARS-2 Solutions

#### 1. **Data Flywheel** 🔄
- Self-generates training data
- Automatically filters by quality
- Continuously improves through practice

#### 2. **Stable Multi-Turn RL** 🎯
- Handles tasks requiring 50+ steps
- Parallel training across VMs
- Adaptive rewards for better learning

#### 3. **Hybrid Environment** 🌐
- Combines GUI + File System + Terminal
- Solves real-world complex tasks
- Trains on diverse scenarios

#### 4. **Benchmark Performance** 📊
Best results on all major benchmarks:
- OSWorld: **47.5%** (previous: 38.1%)
- AndroidWorld: **73.3%** (previous: 59.5%)
- WindowsAgentArena: **50.6%** (previous: 29.8%)
- Online-Mind2Web: **88.2%** (previous: 71.0%)

---

## The Code Repository

### Quick Start

**1. Install Dependencies**
```bash
pip install vllm==0.6.6 ui-tars transformers
```

**2. Download Model**
```python
from huggingface_hub import snapshot_download
model_path = snapshot_download("ByteDance-Seed/UI-TARS-1.5-7B")
```

**3. Start Server**
```bash
python -m vllm.entrypoints.openai.api_server \
    --model ByteDance-Seed/UI-TARS-1.5-7B \
    --served-model-name ui-tars
```

**4. Use It**
```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="empty")

response = client.chat.completions.create(
    model="ui-tars",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Open Calculator and compute 123 + 456"},
            {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{screenshot}"}}
        ]
    }]
)
```

### Core Components

#### 1. **Action Parser** (`action_parser.py`)
Converts model output to executable actions:
```python
from ui_tars.action_parser import parse_action_to_structure_output

parsed = parse_action_to_structure_output(
    response="Thought: Click button\nAction: click(start_box='(100,200)')",
    origin_resized_width=1920,
    origin_resized_height=1080
)
# Returns: {"action_type": "click", "x": 192, "y": 216}
```

#### 2. **Prompt Templates** (`prompt.py`)
Three templates for different use cases:
- **COMPUTER_USE**: Desktop applications
- **MOBILE_USE**: Android/iOS apps  
- **GROUNDING**: Training and evaluation

#### 3. **Coordinate System**
Model outputs relative coordinates (0-1000):
```
(235, 512) on 1920×1080 screen
→ x = 235/1000 * 1920 = 451 pixels
→ y = 512/1000 * 1080 = 553 pixels
```

---

## Model Versions

| Model | Size | GPU Memory | Use Case |
|-------|------|-----------|----------|
| UI-TARS-2B | 2B params | 16GB | Edge devices, quick tasks |
| UI-TARS-7B | 7B params | 24GB | **Recommended for most users** |
| UI-TARS-72B | 72B params | 320GB (4×A100) | Research, SOTA performance |

**DPO vs SFT:**
- **SFT**: Supervised fine-tuning only
- **DPO**: Enhanced with preference learning (better reasoning)
- **Recommendation**: Use DPO variants when available

---

## Architecture Overview

```
┌─────────────────────────────────────────┐
│           Screenshot Input              │
│           (e.g., 1920×1080)            │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│         Vision Encoder                  │
│    (CNN + Vision Transformer)           │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│      Cross-Modal Fusion                 │
│  (Visual + Text Understanding)          │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│       Language Decoder                  │
│     (Qwen2.5-VL Transformer)           │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  Output: Thought + Action               │
│  "Thought: Need to click search button  │
│   Action: click(start_box='(500,300)')" │
└─────────────────────────────────────────┘
```

---

## Training Process

### Three Stages

**Stage 1: Supervised Fine-Tuning (SFT)**
- Dataset: 500K+ human demonstrations
- Objective: Learn to imitate expert actions
- Duration: ~7 days on 64 GPUs

**Stage 2: Reinforcement Learning (RL)**
- Algorithm: PPO (Proximal Policy Optimization)
- Reward: Task success + efficiency + naturalness
- Duration: ~14 days on 128 GPUs

**Stage 3: Direct Preference Optimization (DPO)**
- Learns from human preferences
- Improves reasoning coherence
- Duration: ~3 days on 32 GPUs

**Total Training Cost**: ~55K GPU-hours for 7B model

---

## Performance Highlights

### Grounding Accuracy
| Benchmark | UI-TARS-7B | Claude 3.7 | GPT-4o |
|-----------|-----------|-----------|---------|
| ScreenSpot V2 | **91.6%** | 87.6% | 87.9% |
| ScreenSpot Pro | **61.6%** | 27.7% | 23.4% |

### Task Completion
| Benchmark | Success Rate | Previous SOTA |
|-----------|--------------|---------------|
| OSWorld | **42.5%** | 38.1% |
| AndroidWorld | **64.2%** | 59.5% |
| WindowsAgentArena | **42.1%** | 29.8% |
| Mind2Web | **75.8%** | 71.0% |

### Game Playing (14 Poki Games)
- **UI-TARS-1.5**: 100% on 12/14 games
- **OpenAI CUA**: Best was 92.25%
- **Claude 3.7**: Best was 82.00%

---

## Practical Use Cases

### 1. Software Testing
```python
agent.execute_task("Open application, click all menu items, verify no crashes")
```

### 2. Data Entry
```python
for row in csv_data:
    agent.execute_task(f"Fill form with: {row}")
```

### 3. Web Scraping
```python
agent.execute_task("Search for 'iPhone 15', extract top 10 prices to CSV")
```

### 4. Accessibility
```python
# Voice commands → GUI actions
agent.execute_task(voice_to_text(user_speech))
```

### 5. Game Bots
```python
agent.execute_task("Complete level 1 of puzzle game")
```

---

## Connection to BeyondMimic

### BeyondMimic vs UI-TARS

| Aspect | BeyondMimic | UI-TARS |
|--------|-------------|---------|
| **Domain** | Physical robot control | Digital interface control |
| **Input** | Motion capture data | Screenshots + text |
| **Output** | Joint commands | GUI actions |
| **Control** | 50 Hz (continuous) | 1-5 Hz (discrete) |
| **Environment** | Isaac Sim physics | Operating systems |

### Shared Technologies
- ✅ Reinforcement Learning (PPO)
- ✅ Imitation Learning
- ✅ Multi-step planning
- ✅ Isaac Sim simulation

### Future Integration

**Humanoid + Computer User**:
```python
# Physical motion (BeyondMimic)
robot.walk_to_desk()
robot.sit_down()

# Digital interaction (UI-TARS)
screen_action = uitars.predict_action(screenshot, "Open email")

# Combined execution
robot.move_hand_to(screen_action["coordinates"])
robot.press_mouse_button()
```

**Potential Applications**:
- 🤖 Office robots (typing, scheduling, data entry)
- 🏠 Home assistants (cooking + online ordering)
- 🔬 Lab automation (experiment + data analysis)
- 🎮 Gaming (physical + digital controls)

---

## Limitations

### Current Challenges
1. **Computational Cost**: 72B model needs 4× A100 GPUs
2. **Hallucination**: Can misidentify UI elements (~15% error rate)
3. **Timing Issues**: May act before UI loads (~18% of failures)
4. **Language**: Primarily English/Chinese support
5. **Ethics**: Can solve CAPTCHAs (potential for misuse)

### Failure Modes
- **Incorrect grounding** (35%): Clicks wrong element
- **Misunderstanding** (28%): Misinterprets task
- **UI timing** (18%): Acts too quickly
- **Premature completion** (12%): Finishes early
- **Environment errors** (7%): Unexpected changes

---

## Quick Tips

### Best Practices
1. **Use 7B-DPO model** for balanced performance/cost
2. **Add delays** between actions (1-2 seconds)
3. **Verify screenshots** match training resolution
4. **Implement retry logic** for failed actions
5. **Monitor GPU memory** usage

### Debugging
```python
# Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Visualize coordinates
from ui_tars.visualize import draw_action_on_screenshot
draw_action_on_screenshot(screenshot, parsed_action, save_path="debug.png")

# Test coordinate conversion
assert parsed_action["x"] < screen_width
assert parsed_action["y"] < screen_height
```

### Optimization
- Use **quantization** (int8/int4) for faster inference
- Enable **Flash Attention 2** in vLLM
- Deploy on **cloud endpoints** for scalability
- Cache **vision features** for repeated screenshots

---

## Resources

### Official Links
- 📄 **Paper**: https://arxiv.org/abs/2509.02544
- 💻 **Code**: https://github.com/bytedance/UI-TARS
- 🤗 **Models**: https://huggingface.co/ByteDance-Seed/UI-TARS-1.5-7B
- 🌐 **Website**: https://seed-tars.com/
- 💬 **Discord**: https://discord.gg/pTXwYVjfcs

### Related Projects
- **UI-TARS-desktop**: Local computer control
- **Midscene.js**: Web automation SDK
- **OSWorld**: Benchmark environment
- **BeyondMimic**: Physical robot control (this repo!)

### Documentation
- Full explanation: See `UI_TARS_EXPLANATION.md`
- Deployment guide: `README_deploy.md` in UI-TARS repo
- Coordinates guide: `README_coordinates.md` in UI-TARS repo

---

## Getting Help

**For UI-TARS issues**:
- 📧 Email: TARS@bytedance.com
- 💬 Discord: https://discord.gg/pTXwYVjfcs
- 🐛 GitHub Issues: https://github.com/bytedance/UI-TARS/issues

**For BeyondMimic issues**:
- See this repository's Issues/Discussions

---

## Comparison with Other GUI Agents

| Agent | Type | Grounding | Reasoning | Open Source |
|-------|------|-----------|-----------|-------------|
| **UI-TARS** | Native VLM | ✅ SOTA | ✅ Explicit | ✅ Yes |
| Claude Computer Use | API | ✅ Good | ✅ Implicit | ❌ No |
| GPT-4o | API | ⚠️ Limited | ✅ Good | ❌ No |
| OS-Atlas | VLM | ✅ Good | ⚠️ Limited | ✅ Yes |
| Aguvis | VLM | ✅ Good | ✅ Good | ✅ Yes |
| SeeClick | Framework | ⚠️ Limited | ❌ None | ✅ Yes |

**UI-TARS Advantages**:
- Best overall benchmark performance
- Explicit reasoning (Thought + Action)
- Multiple model sizes (2B/7B/72B)
- Active development and community

---

## Version History

| Version | Release | Key Features |
|---------|---------|--------------|
| **UI-TARS v1** | Jan 2025 | Initial release, basic GUI control |
| **UI-TARS-1.5** | Apr 2025 | Enhanced game playing, reasoning |
| **UI-TARS-2** | Sep 2025 | Multi-turn RL, hybrid environments, SOTA results |

---

## Future Roadmap

### Planned Features
- [ ] Mobile browser automation
- [ ] Multi-agent collaboration
- [ ] Enhanced safety mechanisms
- [ ] More language support
- [ ] Real-world deployment studies
- [ ] Integration with physical robots (BeyondMimic!)

### Research Directions
- Faster inference (<100ms per action)
- Smaller models (<1B params)
- Better error recovery
- Long-term memory systems
- Human-AI collaboration

---

## Summary

**UI-TARS** is the state-of-the-art GUI agent that can:
- ✅ See and understand any user interface
- ✅ Reason about what actions to take
- ✅ Execute complex multi-step tasks
- ✅ Work across desktop, mobile, and web
- ✅ Achieve best-in-class benchmark results

**Key Innovation**: End-to-end VLM beats modular frameworks through:
1. Scalable self-supervised data generation
2. Stable multi-turn reinforcement learning
3. Explicit reasoning before acting
4. Training across diverse platforms

**Best For**:
- Software testing and QA
- Web scraping and automation
- Accessibility applications
- Game AI development
- Research in embodied AI

**Try It**: Start with the 7B-DPO model for the best balance of performance and resource requirements!

---

**Document Version**: 1.0  
**Last Updated**: December 11, 2025  
**See Also**: `UI_TARS_EXPLANATION.md` for detailed technical analysis
