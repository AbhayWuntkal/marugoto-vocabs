# N5 Vocabs - まるごと 理解

A Progressive Web App (PWA) for learning Japanese N5 vocabulary from Marugoto Rikai.

## Features

- ✨ **18 Complete Lessons** - All vocabulary from Marugoto Rikai organized by lesson
- 🔄 **Flashcard System** - Click to flip between hiragana and English meanings
- 🎨 **Dark/Light Mode** - Toggle between themes for comfortable studying
- 🔀 **Shuffle Cards** - Randomize vocabulary order for better retention
- 📱 **PWA Support** - Install as an app on iOS and Android
- 📊 **Progress Tracking** - Mark lessons as complete and track your progress
- 🌐 **Offline Access** - Works without internet after first load
- ⌨️ **Keyboard Shortcuts** - Arrow keys for navigation, spacebar to flip

## Installation

### As a Web App (Install on Phone/Desktop)

1. **Host the files** on any web server:
   - GitHub Pages (free, recommended)
   - Netlify
   - Vercel
   - Your own server

2. **Visit the URL** on your phone or desktop

3. **Install the app**:
   - **iOS Safari**: Tap Share → Add to Home Screen
   - **Android Chrome**: Tap menu (⋮) → Install app
   - **Desktop Chrome**: Click install icon in address bar

### Quick Deployment to GitHub Pages

1. Create a new GitHub repository
2. Upload all files from this folder
3. Go to Settings → Pages
4. Select "main" branch as source
5. Your app will be live at: `https://yourusername.github.io/repo-name`

## File Structure

```
n5-vocabs/
├── index.html          # Main menu
├── lesson1.html        # Lesson 1 flashcards
├── lesson2.html        # Lesson 2 flashcards
├── ...                 # Lessons 3-18
├── manifest.json       # PWA manifest
├── sw.js              # Service worker for offline support
├── icon-192.svg       # App icon (small)
├── icon-512.svg       # App icon (large)
└── README.md          # This file
```

## Usage

### Main Menu
- View all 18 lessons
- See completion progress
- Track completed lessons
- Toggle dark/light mode
- Reset all progress

### Flashcard View
- **Click/Tap card** to flip
- **Next/Previous buttons** to navigate
- **Arrow keys** (←/→) for keyboard navigation
- **Spacebar** to flip card
- **Shuffle** to randomize order
- **Mark Complete** when finished

## Lesson Overview

Each lesson contains vocabulary organized by topic:

- **Lesson 1** (28 words): Basic nouns and greetings
- **Lesson 2** (45 words): Countries and common items
- **Lesson 3** (33 words): Occupations and self-introduction
- **Lesson 4** (41 words): Family members
- **Lesson 5** (18 words): Food and drinks
- **Lesson 6** (28 words): Restaurants and meals
- **Lesson 7** (27 words): Adjectives and locations
- **Lesson 8** (21 words): Positions and household items
- **Lesson 9** (43 words): Daily activities and time
- **Lesson 10** (32 words): Days and schedules
- **Lesson 11** (39 words): Hobbies and interests
- **Lesson 12** (43 words): Events and dates
- **Lesson 13** (41 words): Transportation
- **Lesson 14** (16 words): Places and descriptions
- **Lesson 15** (32 words): Shopping and gifts
- **Lesson 16** (37 words): Colors and clothing
- **Lesson 17** (16 words): Activities and feelings
- **Lesson 18** (15 words): Tourist attractions

## Technical Details

- **Framework**: Vanilla HTML/CSS/JavaScript (no dependencies)
- **Storage**: LocalStorage for progress and theme
- **PWA**: Service Worker for offline functionality
- **Responsive**: Works on all screen sizes
- **Browser Support**: Modern browsers (Chrome, Safari, Firefox, Edge)

## Customization

### Changing Colors
Edit the CSS variables in any HTML file:
```css
:root {
    --accent: #ff6b6b;  /* Main theme color */
}
```

### Adding More Vocabulary
Edit the `vocabulary` array in any lesson file:
```javascript
const vocabulary = [
    { hiragana: "あさ", romaji: "asa", english: "morning", emoji: "🌅" }
];
```

## License

Educational use - Based on Marugoto Rikai vocabulary materials.

## Credits

- Vocabulary from: まるごと 日本のことばと文化 入門（A1）＜りかい＞
- Created with ❤️ for Japanese learners
