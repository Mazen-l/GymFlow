# GymFlow - Track. Progress. Dominate.

A premium, production-ready fitness application with AI coaching, authentication, workout tracking, and progress management.

## Features

- **Authentication System** - Login/Register with LocalStorage persistence
- **Predefined Accounts** - Omar / 7071, Eyad / 5051, Mazen / Bravo6
- **User Registration** - Unique username validation, account management
- **Data Isolation** - Each user has independent workout, chat, and progress data
- **AI Coach** - Egyptian Arabic-speaking fitness coach with 19 topic categories
- **Exercise Library** - 10 exercises with proper form, common mistakes, and tutorial videos
- **Workout Tracking** - Add, filter, delete workouts with sets/reps/weight
- **Progress Tracking** - Weight history, workout calendar, achievement badges
- **Multi-Language** - Full English and Arabic support with RTL layout
- **Dark/Light Theme** - Persistent theme preference
- **PWA Ready** - Manifest with icons for installable web app
- **Mobile-First** - Responsive design with touch-friendly UI
- **Premium UI** - Glassmorphism, gold accents, smooth animations

## Quick Start

1. Clone or download the repository
2. Open `index.html` in any browser
3. Login with a predefined account or create a new one

### Predefined Accounts

| Username | Password |
|----------|----------|
| Omar     | 7071     |
| Eyad     | 5051     |
| Mazen    | Bravo6   |

## Project Structure

```
GYmmmmm/
├── index.html          # Main application shell
├── manifest.json       # PWA manifest
├── README.md           # This file
├── css/
│   └── style.css       # Complete design system
└── js/
    ├── app.js          # Application logic, routing, exercise DB
    ├── auth.js         # Authentication & data storage
    ├── coach.js        # AI Coach response system
    └── i18n.js         # Internationalization (EN/AR)
```

## Hosting on GitHub Pages

1. Create a new repository on GitHub
2. Upload all files preserving the directory structure
3. Go to Settings → Pages → Deploy from `main` branch
4. Your app will be live at `https://<username>.github.io/<repository>/`

## Tech Stack

- Vanilla JavaScript (ES6+)
- CSS3 with custom properties
- LocalStorage for persistence
- SVG for logos and icons
- Responsive design (mobile-first)
