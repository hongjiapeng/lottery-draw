# 🎲 Lucky Draw Game

An interactive lottery draw web application with three mystery boxes, each containing different types of questions. Perfect for team building activities, icebreakers, and fun group interactions!

## ✨ Features

- **Three Question Categories:**
  - 🎯 **Daily Choices**: Two-choice preference questions
  - ✨ **Amazing Hypotheticals**: Creative and imaginative scenarios
  - 🌟 **Team & Personality**: Self-reflection and team dynamics

- **Interactive UI:**
  - Beautiful gradient backgrounds
  - Smooth animations and transitions
  - 3D hover effects
  - Modal popups for question display

- **Smart Question Management:**
  - No question repeats until all have been drawn
  - Continue drawing from the same box with "Next" button
  - Automatic question pool reset

- **Configurable:**
  - Easy to modify questions in the code
  - All questions stored in a simple JavaScript array

## 🚀 Usage

1. Open `lottery.html` in any modern web browser
2. Click on any of the three boxes to draw a question
3. Use the "Next" button to continue drawing from the same box
4. Use the "Close" button to return to the main screen

## 🎨 Responsive Design

Works seamlessly on desktop, tablet, and mobile devices.

## 📝 Customization

To add or modify questions, edit the `boxes` array in the JavaScript section:

```javascript
const boxes = [
    {
        icon: '🎯',
        title: 'Daily Choices',
        questions: [
            // Add your questions here
        ]
    },
    // ... more boxes
];
```

## 🌐 Live Demo

Simply download and open `lottery.html` in your browser - no server or installation required!

## 📄 License

Free to use and modify for personal and commercial projects.

---

**Perfect for:** Team building, orientation activities, party games, classroom icebreakers, and casual gatherings!
