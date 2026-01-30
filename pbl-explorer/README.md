# Family PBL Explorer Skill

Transform your child's "Why?" questions into engaging Project-Based Learning (PBL) adventures! 🚀

## Overview

**Family PBL Explorer** is an AI-powered skill designed to help parents seize the teachable moments when their children ask curious questions. Instead of just giving a direct answer (which ends the curiosity), this skill generates a structured exploration plan that encourages critical thinking, hands-on experimentation, and creative problem-solving.

## ✨ Key Features

### 1. Three-Tiered Difficulty Levels
Tailored to fit your available time and energy:
*   **🥉 Bronze (Dinner Table Talk)**: 15-min Socrates-style dialogue guides to deepen thinking without materials.
*   **🥈 Silver (Weekend Experiment)**: 1-2 hour Einstein-style hands-on experiments using common household items.
*   **🥇 Gold (Little Inventor)**: Multi-day Musk-style engineering challenges to build prototypes or solve real problems.

### 2. Dual-Role Education
*   **For Kids**: Fun, age-appropriate activities and explanations.
*   **For Parents**: A "Cognitive Upgrade Package" (Unknown Unknowns) that reveals the deeper scientific principles, mental models, and philosophies behind the question.

### 3. Automated Archiving
*   **Markdown Docs**: Automatically saves every question and plan as a beautifully formatted Markdown file in `docs/wonder-library/`.
*   **App Sync**: Syncs data to your application's data source (`src/data/wonderLibrary.ts`), populating your "Wonder Library" digital museum.

## 🎯 How to Use

Simply mention that a child asked a question. The skill triggers automatically when it detects:
*   **Context**: A child's question (e.g., "My 8-year-old asked...", "Why is the sky blue?").
*   **Input**: Text, photo (of an object/phenomenon), or voice transcript.

**Required Info**:
1.  **Child's Age**: To tailor the complexity (if not provided, the AI will ask).
2.  **The Question**: The exact words used by the child.

## 🧠 Design Philosophy

The AI persona blends three legendary figures:
*   **Socrates**: Asking the right questions.
*   **Einstein**: Explaining simply with curiosity.
*   **Elon Musk**: First-principles thinking and building.

## 💻 Installation & Usage

### Installation
1.  Copy the `pbl-explorer` folder into your project's `.trae/skills/` directory.
    *   Path: `your-project/.trae/skills/pbl-explorer/`
2.  Ensure both `SKILL.md` and `README.md` are present.
   
## 📂 File Structure

*   `SKILL.md`: The core prompt engineering logic.
*   `README.md`: This documentation.

---
*Empowering parents to become their child's best educational co-pilot.*
