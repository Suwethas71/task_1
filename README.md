# EduPulse AI - Smart Course Registration Assistant

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Platform](https://img.shields.io/badge/platform-Web-blue.svg)]()
[![License](https://img.shields.io/badge/license-MIT-purple.svg)]()

**EduPulse AI** is a modern, client-side web application designed to streamline and automate university course selection, eligibility verification, and academic scheduling. With an embedded conversational AI advisor, real-time prerequisite engine, live credit tracker, and instant enrollment slip generation, it delivers a friction-free registration experience for students.

---

## 🌟 Key Features

### 1. 🤖 Conversational AI Advisor
- **Intelligent Course Recommendations**: Context-aware recommendations tailored to the student's major, career goals, and completed coursework.
- **Natural Language Course Search & Inquiries**: Answers queries about prerequisites, credit caps, corequisites, and course difficulty.
- **Interactive Quick-Action Prompts**: One-click actions to explore electives, check graduation readiness, or ask for balanced workload advice.

### 2. ⚡ Real-Time Prerequisite & Eligibility Engine
- **Automated Prerequisite Validation**: Instantly flags missing requirements before adding a course to the schedule.
- **Credit Limit & Conflict Detector**: Prevents schedule clashes and overload exceeding maximum semester credit limits.
- **Academic Standing Verification**: Enforces GPA thresholds and standing requirements dynamically.

### 3. 📚 Dynamic Course Catalog & Exploration
- **Multi-Factor Filtering**: Filter by department, level (100-400), credit count, delivery mode (Online, In-Person, Hybrid), and time slots.
- **Rich Course Cards**: Clear display of instructors, syllabus topics, grading weightage, seat availability, and prerequisite badges.
- **Instant Search**: Fuzzy search by course title, code, keyword, or instructor name.

### 4. 🧾 Automated Enrollment Slip Generation
- **Formal Academic Slip**: Auto-generates a formatted enrollment verification document upon course confirmation.
- **Verification QR Code & Timestamp**: Digital verification stamp with student ID, term, total credits, and enrolled course breakdown.
- **Print & PDF Export Ready**: Styled print stylesheet for instant saving or physical submission.

### 5. 🎨 Modern Glassmorphic Design System
- **Dark & Light Mode**: Seamless theme toggling with smooth CSS variable transitions.
- **Responsive Layout**: Designed for mobile, tablet, and desktop viewing.
- **Micro-Animations & Visual Hierarchy**: Polished typography with *Plus Jakarta Sans* and *Fira Code*.

---

## 🛠️ Technology Stack

- **Frontend Core**: HTML5 (Semantic), Modern CSS3 (Variables, Flexbox, Grid, Glassmorphism backdrop filters)
- **Logic & State Management**: Vanilla JavaScript (ES6+ modular classes, reactive state, event delegation)
- **Typography**: [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) & [Fira Code](https://fonts.google.com/specimen/Fira+Code)
- **Zero External Runtime Dependencies**: Fully self-contained, standalone web application.

---

## 🚀 Getting Started

### Prerequisites
All you need is a modern web browser (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari, Brave, etc.).

### Running Locally

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Suwethas71/task_1.git
   cd task_1
   ```

2. **Open the Application**:
   - Simply double-click `index.html` to open in your default browser, or
   - Use VS Code Live Server extension, or
   - Run a lightweight HTTP server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Or using Node.js
     npx serve .
     ```

3. Open `http://localhost:8000` (or `http://localhost:3000`) in your browser.

---

## 📁 Project Structure

```text
task_1/
├── .gitignore          # Git ignore rules for editor and system files
├── index.html          # Complete standalone application (UI, styling, scripts & data)
└── README.md           # Project documentation and guide
```

---

## 👤 Author

- **GitHub**: [@Suwethas71](https://github.com/Suwethas71)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
