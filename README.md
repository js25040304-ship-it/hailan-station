# MN-Δ Audit Terminal: Station 7 (Hailan Station)

![Version](https://img.shields.io/badge/version-3.1.2-brightgreen)
![Tech Stack](https://img.shields.io/badge/tech-Vanilla_JS_|_HTML5_|_CSS3-blue)
![Dependencies](https://img.shields.io/badge/dependencies-0-success)

An immersive, retro-futuristic narrative puzzle game built entirely with **Vanilla JavaScript, HTML5, and CSS3**. 

This project was developed as a technical and narrative experiment to demonstrate the ability to translate complex abstract rules (decision trees, state management, and progression locks) into an interactive, zero-dependency front-end web application.

## 🎮 Live Demo
**[Play the Game Online Here](https://js25040304-ship-it.github.io/hailan-station/hailan_mn_delta.html)**

*(Note: Best experienced on a desktop browser. Please turn on your audio for the full immersive experience.)*

## 💡 Overview

Set in the dystopian "Hailan Biological Research Station," the player acts as an auditor tasked with investigating a catastrophic incident involving a memory-transfer experiment. The game simulates a corrupted terminal interface. Players must decrypt logs, cross-reference timelines, and make critical logic deductions to reconstruct the truth behind the deaths of the station's crew.

## ⚙️ Technical Architecture & Highlights

This application is built as a **Single-File Zero-Dependency** project. It does not rely on React, Vue, or any external libraries, showcasing a deep understanding of core web technologies.

### 1. Custom Logic State Machine
Implemented a robust internal state management system (`const state = {}`) to track:
* **Timeline Progression (`unlockedDays`, `currentDay`)**: Dynamically locks/unlocks narrative branches based on prerequisite discoveries.
* **System Corruption (`corruption`)**: A penalty metric. Incorrect logic deductions increase the corruption percentage. Reaching 100% triggers a hard lock and browser refresh, simulating a system crash.
* **Audit Checklist (`checks`)**: Tracks completion of critical narrative objectives.

### 2. Native Web Audio API Engine
Bypassed static audio files by dynamically generating sound waves using the browser's native `AudioContext`:
* **Procedural Sound Effects**: Synthesized custom oscillators for typing feedback (`square` wave), error glitches (`sawtooth`), and success chimes (`sine`).
* **Continuous Drone**: Maintained an atmospheric low-frequency background hum (55Hz) with precise gain control to build psychological tension without bloating the file size.
* **Interactive Audio Puzzles**: Simulated dual-channel audio decryption (left/right channel splitting logic) and a decryption loading bar mechanism.

### 3. Advanced UI/UX & CSS Animations
* **Retro CRT Aesthetic**: Utilized CSS pseudo-elements (`::before`, `::after`), radial gradients, and repeating linear gradients to create a continuous scanning line effect.
* **Keyframe Glitches**: Engineered complex CSS `@keyframes` (e.g., `glitchbig`, `textglitch`) to simulate screen tearing and corrupted text blocks dynamically.
* **CSS Custom Properties**: Fully tokenized the color palette (e.g., `--green-dim`, `--amber`, `--bg3`) for a consistent, easily maintainable terminal theme.

### 4. Interactive Terminal Interface
Built a mock command-line interface (CLI) that parses string inputs (`SCAN`, `AUTH`, `DECRYPT_MAIL`) and triggers hidden DOM updates. This includes a simulated signal-tuning hacking minigame that requires user spacebar inputs synchronized with a dynamically moving JavaScript loop.

## 🕹️ Core Game Mechanics

* **Deduction Puzzles**: Players must read daily logs and make psychological and logical assessments. Wrong answers penalize the system.
* **Time-Gated Progression**: Information is strictly siloed. Discovering a clue on Day 9 might retroactively provide the context needed to understand a glitch on Day 3.
* **Terminal Commands**: Certain archives require discovering passwords hidden within the narrative text and executing decryption commands in the terminal.

## 🚀 How to Run Locally

Because this project is a zero-dependency static file, no build tools or package managers (like npm) are required.

1. Clone this repository:
   ```bash
   git clone [https://js25040304-ship-it.github.io/hailan-station/hailan_mn_delta.html](https://js25040304-ship-it.github.io/hailan-station/hailan_mn_delta.html)
