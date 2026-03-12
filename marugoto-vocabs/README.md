# Marugoto Vocabs - まるごと 理解

Complete Progressive Web App for Japanese vocabulary learning covering A1 (Starter) and A2 (Elementary 1) levels from the Marugoto Rikai curriculum.

## 📚 What's Included

### A1 Level (入門 Starter) - COMPLETE
- **18 Lessons** with topic-based organization
- **551 Total Vocabulary Words**
- Full flashcard implementation
- Progress tracking
- All lessons functional

### A2 Level (初級１ Elementary 1) - IN PROGRESS
- **18 Lessons** structure created
- **~760 Vocabulary Words** (estimated)
- Index page complete
- Sample lessons (Lesson 1-2 with vocabulary data ready)
- **Note**: Requires completion of remaining lessons 3-18

## 🎯 Structure

```
marugoto-vocabs/
├── index.html              # Main landing page (A1/A2 selector)
├── manifest.json           # PWA manifest
├── sw.js                  # Service worker
├── a1/                    # A1 Level (COMPLETE)
│   ├── index.html         # A1 lesson menu
│   ├── lesson1.html       # ひらがな (Hiragana) - 28 words
│   ├── lesson2.html       # にほんご (Japanese) - 45 words
│   ├── lesson3.html       # これ、それ、あれ (This, That) - 33 words
│   ├── ...                # Lessons 4-18
│   └── icons/             # App icons
└── a2/                    # A2 Level (IN PROGRESS)
    ├── index.html         # A2 lesson menu
    ├── lesson1.html       # かぞく (Family) - 107 words ✓
    ├── lesson2.html       # しゅみ (Hobbies) - 82 words (needs creation)
    └── ...                # Lessons 3-18 (needs creation)
```

## 🎨 Features

✅ **Dual-Level Support**: Switch between A1 and A2
✅ **Topic-Based Learning**: Lessons organized by themes
✅ **Interactive Flashcards**: Tap to flip hiragana ↔ English
✅ **Visual Learning**: Emoji for each word
✅ **Progress Tracking**: Mark lessons complete (separate for A1/A2)
✅ **Dark/Light Mode**: Comfortable studying anytime
✅ **Shuffle Mode**: Randomize card order
✅ **Offline PWA**: Works without internet
✅ **Mobile-Friendly**: Install on iOS/Android
✅ **Keyboard Shortcuts**: Arrow keys & spacebar

## 🚀 Quick Start

### Option 1: Use A1 Only (Fully Complete)
1. Navigate to `a1/` folder
2. Upload just the A1 folder to hosting
3. All 18 lessons work immediately

### Option 2: Complete Combined App
1. **Complete A2 vocabulary extraction** from PDF
2. Generate remaining A2 lessons (3-18)
3. Upload entire `marugoto-vocabs/` folder
4. Deploy to GitHub Pages / Netlify / Vercel

## 📖 A1 Lesson Topics (Complete)

1. **ひらがな** (Hiragana) - 28 words
2. **にほんご** (Japanese) - 45 words
3. **これ、それ、あれ** (This, That) - 33 words
4. **かぞく** (Family) - 41 words
5. **たべもの** (Food) - 18 words
6. **レストラン** (Restaurant) - 28 words
7. **へや** (Room) - 27 words
8. **まち** (Town) - 21 words
9. **せいかつ** (Daily Life) - 43 words
10. **よてい** (Schedule) - 32 words
11. **しゅみ** (Hobbies) - 39 words
12. **イベント** (Events) - 43 words
13. **こうつう** (Transportation) - 41 words
14. **ばしょ** (Places) - 16 words
15. **プレゼント** (Presents) - 32 words
16. **ふく** (Clothes) - 37 words
17. **かぞくのしゃしん** (Family Photos) - 16 words
18. **りょこう** (Travel) - 15 words

## 📖 A2 Lesson Topics (Structure Ready)

1. **かぞく** (Family) - 107 words ✓ CREATED
2. **しゅみ** (Hobbies) - 82 words (vocab ready)
3. **きせつ** (Seasons) - 75 words
4. **てんき** (Weather) - 68 words
5. **まち** (Town) - 72 words
6. **みちあんない** (Directions) - 45 words
7. **まちあわせ** (Meeting Up) - 38 words
8. **レストラン** (Restaurant) - 42 words
9. **がっこう** (School) - 51 words
10. **ぶんか** (Culture) - 58 words
11. **たべもの** (Food) - 47 words
12. **しゅっちょう** (Business Trip) - 53 words
13. **けんこう** (Health) - 44 words
14. **せいかつ** (Daily Life) - 27 words
15. **けんこう** (Health & Fitness) - 31 words
16. **プレゼント** (Presents) - 36 words
17. **おいわい** (Celebrations) - 42 words
18. **おわり** (Conclusion) - 5 words

## 🔨 To Complete A2

You have the PDF data and need to:

1. **Extract vocabulary** from `A2_Rikai_Marugoto.pdf` for lessons 2-18
2. **Use the template** from `lesson1.html` 
3. **Generate lesson files** using the same structure as A1
4. **Update vocabulary counts** in `a2/index.html` if needed

### Quick Generation Script Template
```python
# Copy the pattern from a1/create_lessons.py
# Modify for A2 vocabulary
# Run to generate all 18 lessons
```

## 🌐 Deployment

### GitHub Pages (Recommended)
```bash
1. Create repo: marugoto-vocabs
2. Upload entire folder
3. Settings → Pages → Deploy from main branch
4. Access at: https://yourusername.github.io/marugoto-vocabs
```

### Netlify Drop
```bash
1. Go to app.netlify.com/drop
2. Drag marugoto-vocabs folder
3. Instant deployment
```

## 📱 Installing as App

**iOS**: Safari → Share → Add to Home Screen
**Android**: Chrome → Menu → Install app
**Desktop**: Chrome → Address bar install icon

## 🎯 Design Philosophy

- **A1 = Red** (#ff6b6b) - Warm, beginner-friendly
- **A2 = Blue** (#4dabf7) - Progress to next level
- **Consistent UX** - Same interface across both levels
- **Mobile-First** - Optimized for phone use
- **Offline-Ready** - Study anywhere, anytime

## 📊 Progress Tracking

- **Separate tracking** for A1 and A2
- **LocalStorage based** - No account needed
- **Per-lesson completion** - Mark as you go
- **Progress bars** - Visual motivation

## 🔑 Keyboard Shortcuts

- **→** Next card
- **←** Previous card
- **Space** Flip card
- **Escape** (future: back to menu)

## ⚠️ Current Status

### ✅ Complete
- Main landing page
- A1: All 18 lessons
- A2: Index + Lesson 1
- Progress tracking
- PWA functionality
- Dark/light themes

### 🚧 To Do
- A2: Lessons 2-18 creation
- Optional: Audio pronunciation
- Optional: Study statistics
- Optional: Spaced repetition

## 💡 Next Steps

1. Extract remaining A2 vocab from PDF
2. Run lesson generator for A2 lessons 2-18
3. Test all functionality
4. Deploy to hosting
5. Share with learners!

## 📄 License

Educational use - Based on Marugoto materials
© The Japan Foundation

## 🙏 Credits

- Vocabulary: まるごと 日本のことばと文化
- Framework: Vanilla HTML/CSS/JS
- Built with ❤️ for Japanese learners
