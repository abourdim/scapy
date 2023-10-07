# 📖 Scapy Kids Lab — HOWTO Guide

> Step-by-step installation and usage instructions.

## Installation

### Prerequisites
- Any modern web browser (Chrome, Firefox, Edge, Safari)
- No Python, no Node.js, no server required!

### Steps

1. **Download** the `scapy-kids-lab-v1.1.0.zip` file
2. **Extract** the ZIP to any folder on your computer
3. **Open** `index.html` by double-clicking it or right-click → Open With → Browser
4. **Done!** The app loads instantly.

### Offline Usage
The app works offline except for Google Fonts (decorative only). All functionality is self-contained.

---

## How to Use

### Navigation
- Click the top navigation buttons: **Demos**, **Learn**, **Lab**, **Security**, **Challenges**, **Help**
- Each section focuses on a different aspect of packet learning

### Choosing Your Level
- Click **🟢 Newb** for simple analogies (ages 8+)
- Click **🟡 Explorer** for technical vocabulary (ages 12+)
- Click **🔴 Developer** for deep architecture (advanced)
- Switch levels anytime — all demos adapt instantly

### Playing a Demo
1. Go to the **Demos** section
2. Click any demo card (e.g., "TCP 3-Way Handshake")
3. Use controls at the bottom:
   - **▶ Play** — Auto-advance through steps
   - **► Next** — Manual step forward
   - **◄ Back** — Go to previous step
   - **⏮ Reset** — Start over
   - **🐇 Speed** — Toggle animation speed
4. Watch the console, animation, packet inspector, and narration update
5. Complete the quiz at the end of each demo!

### Using the Lab
1. Go to the **Lab** section
2. Type a Scapy command in the input field, e.g.:
   - `IP(dst="10.0.0.1")/TCP(dport=80)`
   - `ls(TCP)`
   - `hexdump(pkt)`
3. Press **Run ▶** or hit Enter
4. See the simulated output, packet inspector, and hex view

### Lab Commands Reference
| Command | Example |
|---------|---------|
| Create packet | `IP(dst="10.0.0.1")/TCP(dport=80)` |
| Show fields | `IP(dst="10.0.0.1").show()` |
| List layer fields | `ls(TCP)` or `ls(IP)` |
| Hex dump | `hexdump(pkt)` |
| Send packet | `send(pkt)` |
| Send & receive | `sr1(pkt)` |
| Sniff | `sniff(count=3)` |
| Help | `help` |

### Challenges
1. Go to the **Challenges** section
2. Read each question carefully
3. Click your answer
4. Green = correct ✅, Red = wrong ❌
5. Review the correct answer and learn!

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Page is blank | Ensure you opened `index.html` directly in a browser |
| Fonts look different | You may be offline — app uses fallback fonts |
| Animations too fast/slow | Click the Speed button to adjust |
| Console not responding | Type `help` to see available commands |
| Demo won't play | Click Reset, then Play again |

---

## Tips for Educators

- Start students at **Newb** level, progress to **Explorer** as they gain confidence
- Use the **TCP Handshake demo** (#10) as the main teaching moment
- The **Lab** section is great for free exploration
- **Challenges** work well as assessment tools
- Print the **Glossary** from the Help page for reference cards

---

*Scapy Kids Lab v1.1.0*
