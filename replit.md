# Pedro Run - Replit Project Guide

## Overview

Pedro Run is a 3D endless runner game set in a cyberpunk-themed Prague. Players control a character running down a three-lane road, dodging obstacles (police, cars, barricades), collecting power-ups (speed boosts, invincibility), and performing tricks (flips, slides) to score points. The game features a neon-lit aesthetic with procedurally generated obstacles, leaderboards, customizable character skins, and synthesized audio.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Framework
- **React 19** with TypeScript for UI components and game state management
- **Vite** as the build tool and development server
- **Tailwind CSS** (via CDN) for styling with custom glassmorphism effects and neon text styles

### 3D Rendering
- **React Three Fiber (R3F)** - React renderer for Three.js, handles all 3D scene rendering
- **@react-three/drei** - Helper components for R3F (Stage, OrbitControls, Html overlays)
- **Three.js** - Core 3D library extended at app initialization for JSX compatibility

### Game Architecture
- **Component-based screens**: MainMenu, GameScreen, PauseMenu, GameOverScreen, SettingsScreen, LeaderboardScreen, SkinsScreen
- **Custom hook (`useGameLogic`)**: Centralized game loop handling player state, collision detection, spawning patterns, and scoring
- **State machine pattern**: `GameStatus` enum controls which screen/component renders

### Audio System
- **Custom AudioManager class** using Web Audio API
- Procedural sound generation with oscillators (no external audio files)
- Supports music playback and sound effects for game events

### Data Persistence
- **localStorage** for all persistent data:
  - Settings (volume, haptics, camera shake, reduced motion)
  - Selected skin
  - Leaderboard entries
  - High score
- **Import/Export functionality** for data backup

### Game Mechanics
- Three-lane movement system with smooth interpolation
- Flip and slide actions with cooldown timers
- Pattern-based obstacle spawning that scales with score
- Power-up system with timed effects (speed boost, invincibility)
- Collision detection using bounding box comparisons
- Progressive difficulty via increasing game speed

### Visual Effects
- Instanced meshes for buildings and rain (performance optimization)
- Particle burst effects for collectibles and collisions
- Dynamic camera with FOV changes based on speed
- Camera shake on damage
- Speech bubbles using drei's Html component for 3D-positioned DOM elements

## External Dependencies

### NPM Packages
- `react` / `react-dom` (v19) - UI framework
- `three` (v0.179) - 3D graphics library
- `@react-three/fiber` (v9) - React renderer for Three.js
- `@react-three/drei` (v10) - R3F utility components
- `typescript` (v5.8) - Type checking
- `vite` (v6) - Build tool

### External CDN Resources
- Tailwind CSS (runtime CDN)
- Google Fonts (Orbitron font family)

### Environment Variables
- `GEMINI_API_KEY` - Referenced in Vite config but not actively used in current game code (placeholder for potential AI features)

### Browser APIs
- Web Audio API for procedural audio
- localStorage for persistence
- Touch events for mobile controls