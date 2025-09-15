# Joker Card Game - UI/UX Guidelines & Design System

## 🎨 Design Philosophy

### Core Principles
- **Clarity First**: Game state should always be immediately clear
- **Accessibility**: Usable by players with different abilities
- **Cultural Sensitivity**: Respectful representation of Georgian culture
- **Mobile-First**: Touch-friendly interactions on all devices
- **Performance**: Smooth 60fps animations and interactions

### Visual Theme
- **Style**: Modern card game aesthetic with subtle Georgian cultural elements
- **Mood**: Sophisticated, friendly, and engaging
- **Accessibility**: WCAG 2.1 AA compliant

## 🎯 Color System

### Primary Palette
```css
/* Brand Colors */
--primary-red: #DC2626;      /* Card suits (hearts, diamonds) */
--primary-black: #1F2937;    /* Card suits (spades, clubs) */
--joker-gold: #F59E0B;       /* Joker highlight color */
--trump-blue: #2563EB;       /* Trump suit indicator */

/* Background Colors */
--bg-primary: #0F172A;       /* Dark game table */
--bg-secondary: #1E293B;     /* Card areas */
--bg-tertiary: #334155;      /* UI panels */
--bg-surface: #475569;       /* Elevated elements */

/* Text Colors */
--text-primary: #F8FAFC;     /* Primary text */
--text-secondary: #CBD5E1;   /* Secondary text */
--text-muted: #94A3B8;       /* Muted text */
--text-inverse: #1E293B;     /* Text on light backgrounds */
```

### Semantic Colors
```css
/* Game State Colors */
--success: #10B981;          /* Exact bid success */
--warning: #F59E0B;          /* Mismatch warning */
--error: #EF4444;            /* Fail penalty */
--info: #3B82F6;             /* Information */

/* Interactive Colors */
--interactive-primary: #3B82F6;
--interactive-hover: #2563EB;
--interactive-active: #1D4ED8;
--interactive-disabled: #6B7280;
```

### Card-Specific Colors
```css
/* Suit Colors */
--suit-hearts: #DC2626;      /* ♥ */
--suit-diamonds: #DC2626;    /* ♦ */
--suit-spades: #1F2937;      /* ♠ */
--suit-clubs: #1F2937;       /* ♣ */
--joker: #F59E0B;            /* Joker cards */

/* Card States */
--card-playable: #10B981;    /* Can be played */
--card-selected: #3B82F6;    /* Currently selected */
--card-invalid: #EF4444;     /* Cannot be played */
--card-trump: #2563EB;       /* Trump suit highlight */
```

## 📐 Typography

### Font Stack
```css
/* Primary Font - Clean and readable */
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Georgian Font - For Georgian text */
--font-georgian: 'Noto Sans Georgian', 'BPG Arial', sans-serif;

/* Monospace - For scores and numbers */
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
```

### Type Scale
```css
/* Headings */
--text-4xl: 2.25rem;   /* Game title */
--text-3xl: 1.875rem;  /* Section headers */
--text-2xl: 1.5rem;    /* Card values */
--text-xl: 1.25rem;    /* Player names */
--text-lg: 1.125rem;   /* UI labels */

/* Body Text */
--text-base: 1rem;     /* Default text */
--text-sm: 0.875rem;   /* Secondary text */
--text-xs: 0.75rem;    /* Captions */

/* Line Heights */
--leading-tight: 1.25;
--leading-normal: 1.5;
--leading-relaxed: 1.625;
```

## 🃏 Card Design System

### Card Dimensions
```css
/* Card Sizes (maintaining 5:7 aspect ratio) */
--card-width-sm: 60px;    /* Mobile/small screens */
--card-height-sm: 84px;

--card-width-md: 80px;    /* Tablet */
--card-height-md: 112px;

--card-width-lg: 100px;   /* Desktop */
--card-height-lg: 140px;

/* Card Spacing */
--card-gap: 8px;          /* Gap between cards */
--card-overlap: 24px;     /* Overlap in hand */
```

### Card States & Animations
```css
/* Card Hover Effects */
.card {
  transition: all 0.2s ease-in-out;
  cursor: pointer;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
}

.card.selected {
  transform: translateY(-12px);
  box-shadow: 0 0 0 2px var(--interactive-primary);
}

.card.playable {
  box-shadow: 0 0 0 2px var(--success);
}

.card.invalid {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Card Flip Animation */
@keyframes cardFlip {
  0% { transform: rotateY(0deg); }
  50% { transform: rotateY(90deg); }
  100% { transform: rotateY(0deg); }
}
```

### Joker Card Design
```css
.joker-card {
  background: linear-gradient(135deg, var(--joker-gold), #F97316);
  border: 2px solid #D97706;
  position: relative;
}

.joker-card::before {
  content: "🃏";
  font-size: 2rem;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.joker-highest {
  box-shadow: 0 0 20px var(--joker-gold);
  animation: jokerGlow 2s ease-in-out infinite alternate;
}

.joker-lowest {
  opacity: 0.7;
  filter: grayscale(0.3);
}

@keyframes jokerGlow {
  from { box-shadow: 0 0 20px var(--joker-gold); }
  to { box-shadow: 0 0 30px var(--joker-gold), 0 0 40px var(--joker-gold); }
}
```

## 🎮 Game Board Layout

### Responsive Layout System
```css
/* Game Board Container */
.game-board {
  display: grid;
  grid-template-areas: 
    "opponent-left opponent-top opponent-right"
    "player-hand trick-area score-panel"
    "controls controls controls";
  grid-template-rows: 1fr 2fr auto;
  grid-template-columns: 1fr 2fr 1fr;
  height: 100vh;
  padding: 1rem;
  gap: 1rem;
}

/* Mobile Layout */
@media (max-width: 768px) {
  .game-board {
    grid-template-areas: 
      "opponent-top"
      "trick-area"
      "player-hand"
      "controls";
    grid-template-rows: auto 1fr auto auto;
    grid-template-columns: 1fr;
  }
}
```

### Player Position Layout
```css
/* Player Areas */
.player-area {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  background: var(--bg-secondary);
  border-radius: 0.75rem;
}

.player-bottom {
  grid-area: player-hand;
  justify-content: center;
}

.player-top {
  grid-area: opponent-top;
  justify-content: center;
  flex-direction: row-reverse;
}

.player-left {
  grid-area: opponent-left;
  flex-direction: column;
  writing-mode: vertical-rl;
}

.player-right {
  grid-area: opponent-right;
  flex-direction: column-reverse;
  writing-mode: vertical-lr;
}
```

### Trick Area Design
```css
.trick-area {
  grid-area: trick-area;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg-primary);
  border-radius: 50%;
  position: relative;
  min-height: 200px;
}

.trick-card {
  position: absolute;
  transition: all 0.5s ease-in-out;
}

.trick-card.bottom { bottom: 10px; }
.trick-card.top { top: 10px; }
.trick-card.left { left: 10px; }
.trick-card.right { right: 10px; }
```

## 🎯 Interactive Elements

### Button System
```css
/* Primary Button */
.btn-primary {
  background: var(--interactive-primary);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
}

.btn-primary:hover {
  background: var(--interactive-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}

.btn-primary:active {
  background: var(--interactive-active);
  transform: translateY(0);
}

.btn-primary:disabled {
  background: var(--interactive-disabled);
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

/* Secondary Button */
.btn-secondary {
  background: transparent;
  color: var(--text-primary);
  border: 2px solid var(--interactive-primary);
  padding: 0.75rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
}

.btn-secondary:hover {
  background: var(--interactive-primary);
  color: white;
}
```

### Input Components
```css
/* Text Input */
.input {
  background: var(--bg-surface);
  border: 2px solid transparent;
  color: var(--text-primary);
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
  font-size: 1rem;
  transition: all 0.2s ease-in-out;
}

.input:focus {
  outline: none;
  border-color: var(--interactive-primary);
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.input::placeholder {
  color: var(--text-muted);
}

/* Number Input for Bidding */
.bid-input {
  width: 80px;
  text-align: center;
  font-size: 1.5rem;
  font-weight: bold;
  background: var(--bg-secondary);
  border: 3px solid var(--interactive-primary);
}
```

### Modal System
```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(4px);
}

.modal {
  background: var(--bg-tertiary);
  border-radius: 1rem;
  padding: 2rem;
  max-width: 90vw;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.5);
  animation: modalSlideIn 0.3s ease-out;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-20px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
```

## 📊 Score Display System

### Score Panel Design
```css
.score-panel {
  grid-area: score-panel;
  background: var(--bg-secondary);
  border-radius: 0.75rem;
  padding: 1rem;
  overflow-y: auto;
}

.score-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid var(--bg-tertiary);
}

.score-exact {
  color: var(--success);
  font-weight: bold;
}

.score-mismatch {
  color: var(--warning);
}

.score-fail {
  color: var(--error);
  font-weight: bold;
}

.score-premium {
  color: var(--joker-gold);
  font-weight: bold;
}
```

### Bidding Interface
```css
.bidding-modal {
  text-align: center;
}

.bid-options {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
  margin: 1rem 0;
  flex-wrap: wrap;
}

.bid-option {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: var(--bg-surface);
  border: 2px solid var(--interactive-primary);
  color: var(--text-primary);
  font-size: 1.25rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
}

.bid-option:hover {
  background: var(--interactive-primary);
  transform: scale(1.1);
}

.bid-option.invalid {
  opacity: 0.3;
  cursor: not-allowed;
  border-color: var(--error);
}
```

## 🌐 Internationalization UI

### Language Switching
```css
.language-switcher {
  position: fixed;
  top: 1rem;
  right: 1rem;
  z-index: 100;
}

.language-option {
  padding: 0.5rem 1rem;
  background: var(--bg-surface);
  border: none;
  color: var(--text-primary);
  cursor: pointer;
  border-radius: 0.25rem;
  margin-left: 0.25rem;
  transition: all 0.2s ease-in-out;
}

.language-option.active {
  background: var(--interactive-primary);
}

.language-option:hover {
  background: var(--interactive-hover);
}
```

### Georgian Text Styling
```css
.text-georgian {
  font-family: var(--font-georgian);
  font-weight: 500;
}

/* Ensure proper Georgian character rendering */
.georgian-term {
  font-family: var(--font-georgian);
  font-size: 1.1em;
  color: var(--joker-gold);
  font-weight: 600;
}
```

## 📱 Mobile Optimizations

### Touch-Friendly Interactions
```css
/* Minimum touch target size */
.touch-target {
  min-width: 44px;
  min-height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Card selection on mobile */
@media (max-width: 768px) {
  .card {
    margin: 0 -12px; /* Overlap for space efficiency */
  }
  
  .card.selected {
    transform: translateY(-20px);
    z-index: 10;
    margin: 0 4px; /* Expand when selected */
  }
  
  .player-hand {
    padding-bottom: 2rem; /* Space for selected card */
  }
}

/* Swipe gestures for card selection */
.card-swipe-area {
  touch-action: pan-y; /* Allow vertical scrolling */
  overflow-x: auto;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.card-swipe-area::-webkit-scrollbar {
  display: none;
}
```

### Mobile Game Controls
```css
.mobile-controls {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--bg-secondary);
  padding: 1rem;
  border-top: 1px solid var(--bg-tertiary);
  display: flex;
  gap: 1rem;
  justify-content: center;
}

@media (min-width: 769px) {
  .mobile-controls {
    display: none;
  }
}
```

## ⚡ Animation Guidelines

### Performance Principles
- Use `transform` and `opacity` for animations (GPU accelerated)
- Avoid animating `width`, `height`, `top`, `left` (causes layout)
- Use `will-change` sparingly and remove after animation
- Target 60fps for all animations

### Animation Timing
```css
/* Standard easing curves */
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in: cubic-bezier(0.4, 0, 1, 1);

/* Animation durations */
--duration-fast: 150ms;
--duration-normal: 300ms;
--duration-slow: 500ms;
```

### Card Animation Library
```css
/* Card dealing animation */
@keyframes dealCard {
  from {
    transform: translateX(-100vw) rotate(-180deg);
    opacity: 0;
  }
  to {
    transform: translateX(0) rotate(0deg);
    opacity: 1;
  }
}

/* Card play animation */
@keyframes playCard {
  0% {
    transform: translateY(0) scale(1);
  }
  50% {
    transform: translateY(-50px) scale(1.1);
  }
  100% {
    transform: translateY(-100px) scale(0.8);
    opacity: 0;
  }
}

/* Trick collection animation */
@keyframes collectTrick {
  to {
    transform: translateX(var(--winner-direction)) scale(0);
    opacity: 0;
  }
}
```

## 🎯 Accessibility Guidelines

### WCAG 2.1 AA Compliance
- Minimum contrast ratio of 4.5:1 for normal text
- Minimum contrast ratio of 3:1 for large text
- All interactive elements keyboard accessible
- Screen reader friendly markup

### Keyboard Navigation
```css
/* Focus indicators */
.focusable:focus {
  outline: 2px solid var(--interactive-primary);
  outline-offset: 2px;
}

/* Skip to main content */
.skip-link {
  position: absolute;
  top: -40px;
  left: 6px;
  background: var(--bg-primary);
  color: var(--text-primary);
  padding: 8px;
  text-decoration: none;
  border-radius: 4px;
  z-index: 1000;
}

.skip-link:focus {
  top: 6px;
}
```

### Screen Reader Support
```html
<!-- Card announcements -->
<div class="card" 
     role="button" 
     tabindex="0"
     aria-label="Seven of Hearts, playable"
     aria-describedby="card-instructions">
  <!-- Card visual content -->
</div>

<!-- Game state announcements -->
<div aria-live="polite" aria-atomic="true" class="sr-only">
  Current player: John. Trump suit: Diamonds. Your turn to bid.
</div>

<!-- Instructions -->
<div id="card-instructions" class="sr-only">
  Press Enter or Space to select this card
</div>
```

## 🎨 Component Library Structure

### Base Components
- `Button` - All button variants
- `Input` - Form inputs with validation
- `Modal` - Overlay dialogs
- `Card` - Game card component
- `Avatar` - Player avatars
- `Badge` - Status indicators

### Game Components
- `GameBoard` - Main game layout
- `PlayerArea` - Player hand and info
- `TrickArea` - Center playing area
- `ScorePanel` - Score tracking
- `BiddingModal` - Bid selection
- `TrumpSelector` - Trump suit selection

### Layout Components
- `GameLayout` - Overall game structure
- `LobbyLayout` - Room and lobby structure
- `AuthLayout` - Login/register pages

---

## 🎯 Design System Benefits

### Consistency
- Unified visual language across all components
- Predictable user interactions
- Consistent spacing and typography

### Maintainability
- CSS custom properties for easy theming
- Component-based architecture
- Clear naming conventions

### Performance
- Optimized animations using GPU acceleration
- Minimal CSS bundle size
- Efficient responsive design

### Accessibility
- WCAG 2.1 AA compliant
- Keyboard navigation support
- Screen reader friendly
- High contrast support
