# Joker Card Game - Project Structure

## 📁 Root Directory Structure

```
joker-game/
├── 📁 frontend/                 # Next.js frontend application
├── 📁 backend/                  # Express.js backend API
├── 📁 shared/                   # Shared types and utilities
├── 📁 docs/                     # Documentation
├── 📁 scripts/                  # Build and deployment scripts
├── 📄 docker-compose.yml        # Development environment
├── 📄 docker-compose.prod.yml   # Production environment
├── 📄 .gitignore               # Git ignore rules
├── 📄 README.md                # Project overview
├── 📄 TECH_STACK.md            # Technology decisions
├── 📄 ARCHITECTURE.md          # System architecture
├── 📄 UI_GUIDELINES.md         # Design system
├── 📄 PROJECT_STRUCTURE.md     # This file
└── 📄 joker_comprehensive_rules.md # Game rules
```

## 🎨 Frontend Structure (`/frontend`)

```
frontend/
├── 📁 src/
│   ├── 📁 app/                     # Next.js 14 App Router
│   │   ├── 📁 (auth)/              # Auth route group
│   │   │   ├── 📁 login/
│   │   │   │   └── 📄 page.tsx
│   │   │   ├── 📁 register/
│   │   │   │   └── 📄 page.tsx
│   │   │   └── 📄 layout.tsx       # Auth layout
│   │   ├── 📁 (game)/              # Game route group
│   │   │   ├── 📁 lobby/
│   │   │   │   └── 📄 page.tsx
│   │   │   ├── 📁 room/
│   │   │   │   └── 📁 [id]/
│   │   │   │       └── 📄 page.tsx
│   │   │   ├── 📁 game/
│   │   │   │   └── 📁 [id]/
│   │   │   │       └── 📄 page.tsx
│   │   │   └── 📄 layout.tsx       # Game layout
│   │   ├── 📁 api/                 # API routes
│   │   │   ├── 📁 auth/
│   │   │   │   ├── 📄 login/route.ts
│   │   │   │   ├── 📄 register/route.ts
│   │   │   │   └── 📄 me/route.ts
│   │   │   ├── 📁 rooms/
│   │   │   │   ├── 📄 route.ts
│   │   │   │   └── 📁 [id]/
│   │   │   │       └── 📄 route.ts
│   │   │   └── 📁 games/
│   │   │       ├── 📄 route.ts
│   │   │       └── 📁 [id]/
│   │   │           └── 📄 route.ts
│   │   ├── 📁 globals.css          # Global styles
│   │   ├── 📄 layout.tsx           # Root layout
│   │   ├── 📄 page.tsx             # Home page
│   │   ├── 📄 loading.tsx          # Global loading UI
│   │   ├── 📄 error.tsx            # Global error UI
│   │   └── 📄 not-found.tsx        # 404 page
│   ├── 📁 components/              # Reusable components
│   │   ├── 📁 ui/                  # Base UI components
│   │   │   ├── 📄 Button.tsx
│   │   │   ├── 📄 Input.tsx
│   │   │   ├── 📄 Modal.tsx
│   │   │   ├── 📄 Card.tsx
│   │   │   ├── 📄 Avatar.tsx
│   │   │   ├── 📄 Badge.tsx
│   │   │   └── 📄 index.ts         # Barrel exports
│   │   ├── 📁 game/                # Game-specific components
│   │   │   ├── 📄 GameBoard.tsx
│   │   │   ├── 📄 PlayerArea.tsx
│   │   │   ├── 📄 TrickArea.tsx
│   │   │   ├── 📄 ScorePanel.tsx
│   │   │   ├── 📄 BiddingModal.tsx
│   │   │   ├── 📄 TrumpSelector.tsx
│   │   │   ├── 📄 GameCard.tsx
│   │   │   ├── 📄 HandArea.tsx
│   │   │   └── 📄 index.ts
│   │   ├── 📁 layout/              # Layout components
│   │   │   ├── 📄 Header.tsx
│   │   │   ├── 📄 Footer.tsx
│   │   │   ├── 📄 Sidebar.tsx
│   │   │   ├── 📄 Navigation.tsx
│   │   │   └── 📄 index.ts
│   │   ├── 📁 forms/               # Form components
│   │   │   ├── 📄 LoginForm.tsx
│   │   │   ├── 📄 RegisterForm.tsx
│   │   │   ├── 📄 CreateRoomForm.tsx
│   │   │   └── 📄 index.ts
│   │   └── 📁 providers/           # Context providers
│   │       ├── 📄 AuthProvider.tsx
│   │       ├── 📄 SocketProvider.tsx
│   │       ├── 📄 GameProvider.tsx
│   │       ├── 📄 ThemeProvider.tsx
│   │       └── 📄 index.ts
│   ├── 📁 hooks/                   # Custom React hooks
│   │   ├── 📄 useAuth.ts
│   │   ├── 📄 useSocket.ts
│   │   ├── 📄 useGame.ts
│   │   ├── 📄 useLocalStorage.ts
│   │   ├── 📄 useDebounce.ts
│   │   ├── 📄 useCanvas.ts
│   │   └── 📄 index.ts
│   ├── 📁 store/                   # Zustand stores
│   │   ├── 📄 authStore.ts
│   │   ├── 📄 gameStore.ts
│   │   ├── 📄 roomStore.ts
│   │   ├── 📄 uiStore.ts
│   │   └── 📄 index.ts
│   ├── 📁 lib/                     # Utility libraries
│   │   ├── 📄 api.ts               # API client
│   │   ├── 📄 socket.ts            # Socket.io client
│   │   ├── 📄 auth.ts              # Auth utilities
│   │   ├── 📄 canvas.ts            # Canvas utilities
│   │   ├── 📄 validation.ts        # Form validation
│   │   ├── 📄 constants.ts         # App constants
│   │   ├── 📄 utils.ts             # General utilities
│   │   └── 📄 index.ts
│   ├── 📁 styles/                  # Styling files
│   │   ├── 📄 globals.css          # Global CSS
│   │   ├── 📄 components.css       # Component styles
│   │   ├── 📄 animations.css       # Animation definitions
│   │   └── 📄 variables.css        # CSS custom properties
│   ├── 📁 assets/                  # Static assets
│   │   ├── 📁 images/
│   │   │   ├── 📁 cards/           # Card images
│   │   │   │   ├── 📄 hearts/
│   │   │   │   ├── 📄 diamonds/
│   │   │   │   ├── 📄 spades/
│   │   │   │   ├── 📄 clubs/
│   │   │   │   └── 📄 jokers/
│   │   │   ├── 📄 logo.svg
│   │   │   ├── 📄 background.jpg
│   │   │   └── 📄 favicon.ico
│   │   ├── 📁 sounds/              # Game sounds
│   │   │   ├── 📄 card-flip.mp3
│   │   │   ├── 📄 card-play.mp3
│   │   │   ├── 📄 win.mp3
│   │   │   └── 📄 lose.mp3
│   │   └── 📁 fonts/               # Custom fonts
│   │       ├── 📄 inter.woff2
│   │       └── 📄 noto-sans-georgian.woff2
│   ├── 📁 locales/                 # Internationalization
│   │   ├── 📄 en.json              # English translations
│   │   ├── 📄 ka.json              # Georgian translations
│   │   └── 📄 index.ts
│   └── 📁 types/                   # TypeScript type definitions
│       ├── 📄 auth.ts
│       ├── 📄 game.ts
│       ├── 📄 room.ts
│       ├── 📄 user.ts
│       ├── 📄 socket.ts
│       └── 📄 index.ts
├── 📄 package.json                 # Dependencies and scripts
├── 📄 tsconfig.json               # TypeScript configuration
├── 📄 tailwind.config.js          # Tailwind CSS configuration
├── 📄 next.config.js              # Next.js configuration
├── 📄 .env.local                  # Environment variables
├── 📄 .env.example                # Environment template
├── 📄 .eslintrc.json              # ESLint configuration
├── 📄 .prettierrc                 # Prettier configuration
└── 📄 README.md                   # Frontend documentation
```

## 🔧 Backend Structure (`/backend`)

```
backend/
├── 📁 src/
│   ├── 📄 server.ts                # Application entry point
│   ├── 📄 app.ts                   # Express app configuration
│   ├── 📁 config/                  # Configuration files
│   │   ├── 📄 database.ts          # Database configuration
│   │   ├── 📄 redis.ts             # Redis configuration
│   │   ├── 📄 socket.ts            # Socket.io configuration
│   │   ├── 📄 auth.ts              # Auth configuration
│   │   └── 📄 index.ts
│   ├── 📁 controllers/             # Route controllers
│   │   ├── 📄 authController.ts
│   │   ├── 📄 userController.ts
│   │   ├── 📄 roomController.ts
│   │   ├── 📄 gameController.ts
│   │   └── 📄 index.ts
│   ├── 📁 routes/                  # Express routes
│   │   ├── 📄 auth.ts
│   │   ├── 📄 users.ts
│   │   ├── 📄 rooms.ts
│   │   ├── 📄 games.ts
│   │   └── 📄 index.ts
│   ├── 📁 middleware/              # Express middleware
│   │   ├── 📄 auth.ts              # Authentication middleware
│   │   ├── 📄 validation.ts        # Request validation
│   │   ├── 📄 errorHandler.ts      # Error handling
│   │   ├── 📄 rateLimiter.ts       # Rate limiting
│   │   ├── 📄 cors.ts              # CORS configuration
│   │   └── 📄 index.ts
│   ├── 📁 models/                  # Database models (Prisma)
│   │   ├── 📄 User.ts
│   │   ├── 📄 Room.ts
│   │   ├── 📄 Game.ts
│   │   ├── 📄 GameSession.ts
│   │   └── 📄 index.ts
│   ├── 📁 services/                # Business logic services
│   │   ├── 📄 authService.ts
│   │   ├── 📄 userService.ts
│   │   ├── 📄 roomService.ts
│   │   ├── 📄 gameService.ts
│   │   ├── 📄 socketService.ts
│   │   └── 📄 index.ts
│   ├── 📁 game/                    # Game engine
│   │   ├── 📄 GameEngine.ts        # Main game engine
│   │   ├── 📄 RuleValidator.ts     # Rule validation
│   │   ├── 📄 ScoreCalculator.ts   # Score calculation
│   │   ├── 📄 CardDealer.ts        # Card dealing logic
│   │   ├── 📄 TrickManager.ts      # Trick management
│   │   ├── 📄 GameState.ts         # Game state management
│   │   └── 📄 index.ts
│   ├── 📁 socket/                  # Socket.io handlers
│   │   ├── 📄 socketHandler.ts     # Main socket handler
│   │   ├── 📄 roomHandler.ts       # Room events
│   │   ├── 📄 gameHandler.ts       # Game events
│   │   ├── 📄 chatHandler.ts       # Chat events
│   │   └── 📄 index.ts
│   ├── 📁 utils/                   # Utility functions
│   │   ├── 📄 logger.ts            # Logging utility
│   │   ├── 📄 validation.ts        # Data validation
│   │   ├── 📄 encryption.ts        # Encryption utilities
│   │   ├── 📄 constants.ts         # App constants
│   │   ├── 📄 helpers.ts           # Helper functions
│   │   └── 📄 index.ts
│   ├── 📁 types/                   # TypeScript types
│   │   ├── 📄 auth.ts
│   │   ├── 📄 game.ts
│   │   ├── 📄 room.ts
│   │   ├── 📄 socket.ts
│   │   ├── 📄 database.ts
│   │   └── 📄 index.ts
│   └── 📁 tests/                   # Test files
│       ├── 📁 unit/
│       │   ├── 📄 gameEngine.test.ts
│       │   ├── 📄 ruleValidator.test.ts
│       │   └── 📄 scoreCalculator.test.ts
│       ├── 📁 integration/
│       │   ├── 📄 auth.test.ts
│       │   ├── 📄 rooms.test.ts
│       │   └── 📄 games.test.ts
│       ├── 📁 fixtures/
│       │   ├── 📄 users.json
│       │   ├── 📄 games.json
│       │   └── 📄 rooms.json
│       └── 📄 setup.ts
├── 📁 prisma/                      # Prisma database
│   ├── 📄 schema.prisma            # Database schema
│   ├── 📁 migrations/              # Database migrations
│   └── 📄 seed.ts                  # Database seeding
├── 📄 package.json                 # Dependencies and scripts
├── 📄 tsconfig.json               # TypeScript configuration
├── 📄 .env                        # Environment variables
├── 📄 .env.example                # Environment template
├── 📄 .eslintrc.json              # ESLint configuration
├── 📄 .prettierrc                 # Prettier configuration
├── 📄 jest.config.js              # Jest testing configuration
├── 📄 Dockerfile                  # Docker configuration
└── 📄 README.md                   # Backend documentation
```

## 🔗 Shared Structure (`/shared`)

```
shared/
├── 📁 types/                       # Shared TypeScript types
│   ├── 📄 game.ts                  # Game-related types
│   ├── 📄 user.ts                  # User types
│   ├── 📄 room.ts                  # Room types
│   ├── 📄 socket.ts                # Socket event types
│   ├── 📄 api.ts                   # API request/response types
│   └── 📄 index.ts
├── 📁 constants/                   # Shared constants
│   ├── 📄 game.ts                  # Game constants
│   ├── 📄 cards.ts                 # Card definitions
│   ├── 📄 scoring.ts               # Scoring constants
│   └── 📄 index.ts
├── 📁 utils/                       # Shared utilities
│   ├── 📄 validation.ts            # Validation schemas
│   ├── 📄 gameLogic.ts             # Pure game logic
│   ├── 📄 cardUtils.ts             # Card utilities
│   └── 📄 index.ts
├── 📄 package.json                 # Shared package config
├── 📄 tsconfig.json               # TypeScript config
└── 📄 README.md                   # Shared module docs
```

## 📚 Documentation Structure (`/docs`)

```
docs/
├── 📁 api/                         # API documentation
│   ├── 📄 authentication.md
│   ├── 📄 rooms.md
│   ├── 📄 games.md
│   └── 📄 websockets.md
├── 📁 game/                        # Game documentation
│   ├── 📄 rules.md
│   ├── 📄 scoring.md
│   ├── 📄 card-logic.md
│   └── 📄 state-management.md
├── 📁 deployment/                  # Deployment guides
│   ├── 📄 development.md
│   ├── 📄 production.md
│   ├── 📄 docker.md
│   └── 📄 monitoring.md
├── 📁 contributing/                # Contribution guides
│   ├── 📄 setup.md
│   ├── 📄 coding-standards.md
│   ├── 📄 testing.md
│   └── 📄 pull-requests.md
└── 📄 README.md                   # Documentation index
```

## 🛠️ Scripts Structure (`/scripts`)

```
scripts/
├── 📄 setup.sh                    # Initial project setup
├── 📄 dev.sh                      # Start development environment
├── 📄 build.sh                    # Build for production
├── 📄 deploy.sh                   # Deploy to production
├── 📄 test.sh                     # Run all tests
├── 📄 lint.sh                     # Run linting
├── 📄 db-migrate.sh               # Database migrations
├── 📄 db-seed.sh                  # Seed database
└── 📄 backup.sh                   # Backup database
```

## 🔧 Configuration Files

### Root Level Configuration
```
joker-game/
├── 📄 .gitignore                  # Git ignore patterns
├── 📄 .env.example                # Environment variables template
├── 📄 docker-compose.yml          # Development containers
├── 📄 docker-compose.prod.yml     # Production containers
├── 📄 .github/                    # GitHub workflows
│   └── 📁 workflows/
│       ├── 📄 ci.yml              # Continuous integration
│       ├── 📄 cd.yml              # Continuous deployment
│       └── 📄 test.yml            # Automated testing
└── 📄 Makefile                    # Build automation
```

### Package.json Scripts

#### Frontend Scripts
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "lint:fix": "next lint --fix",
    "type-check": "tsc --noEmit",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:e2e": "playwright test",
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build"
  }
}
```

#### Backend Scripts
```json
{
  "scripts": {
    "dev": "nodemon src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "lint": "eslint src/**/*.ts",
    "lint:fix": "eslint src/**/*.ts --fix",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "db:migrate": "prisma migrate dev",
    "db:generate": "prisma generate",
    "db:seed": "ts-node prisma/seed.ts",
    "db:studio": "prisma studio"
  }
}
```

## 📦 Import/Export Patterns

### Barrel Exports
```typescript
// components/ui/index.ts
export { Button } from './Button'
export { Input } from './Input'
export { Modal } from './Modal'
export { Card } from './Card'
export { Avatar } from './Avatar'
export { Badge } from './Badge'

// Usage
import { Button, Input, Modal } from '@/components/ui'
```

### Path Aliases (tsconfig.json)
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/store/*": ["./src/store/*"],
      "@/types/*": ["./src/types/*"],
      "@/shared/*": ["../shared/*"]
    }
  }
}
```

### Consistent Import Order
```typescript
// 1. React and Next.js imports
import React from 'react'
import { NextPage } from 'next'

// 2. Third-party libraries
import { motion } from 'framer-motion'
import { useTranslation } from 'next-intl'

// 3. Internal imports (absolute paths)
import { Button, Input } from '@/components/ui'
import { useAuth } from '@/hooks'
import { GameState } from '@/types'

// 4. Relative imports
import './GameBoard.css'
```

## 🧪 Testing Structure

### Frontend Testing
```
frontend/src/
├── 📁 __tests__/                   # Test files
│   ├── 📁 components/
│   │   ├── 📄 Button.test.tsx
│   │   ├── 📄 GameBoard.test.tsx
│   │   └── 📄 PlayerArea.test.tsx
│   ├── 📁 hooks/
│   │   ├── 📄 useAuth.test.ts
│   │   └── 📄 useGame.test.ts
│   ├── 📁 utils/
│   │   └── 📄 gameLogic.test.ts
│   └── 📁 e2e/
│       ├── 📄 auth.spec.ts
│       ├── 📄 game-flow.spec.ts
│       └── 📄 room-management.spec.ts
├── 📁 __mocks__/                   # Mock files
│   ├── 📄 socket.io-client.ts
│   ├── 📄 next-auth.ts
│   └── 📄 canvas.ts
└── 📄 setupTests.ts                # Test setup
```

### Backend Testing
```
backend/src/tests/
├── 📁 unit/                        # Unit tests
│   ├── 📄 gameEngine.test.ts
│   ├── 📄 ruleValidator.test.ts
│   ├── 📄 scoreCalculator.test.ts
│   └── 📄 cardDealer.test.ts
├── 📁 integration/                 # Integration tests
│   ├── 📄 auth.test.ts
│   ├── 📄 rooms.test.ts
│   ├── 📄 games.test.ts
│   └── 📄 socket.test.ts
├── 📁 fixtures/                    # Test data
│   ├── 📄 users.json
│   ├── 📄 games.json
│   └── 📄 rooms.json
└── 📄 setup.ts                     # Test setup
```

## 🌐 Environment Configuration

### Environment Variables Structure
```bash
# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_SOCKET_URL=http://localhost:4000
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=http://localhost:3000

# Backend (.env)
NODE_ENV=development
PORT=4000
DATABASE_URL=postgresql://user:pass@localhost:5432/joker_game
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-jwt-secret
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_SECRET=your-refresh-secret
REFRESH_TOKEN_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:3000
```

## 📋 Development Workflow

### Git Branch Structure
```
main                    # Production branch
├── develop            # Development branch
├── feature/auth       # Feature branches
├── feature/game-logic
├── feature/ui-components
├── hotfix/bug-fix     # Hotfix branches
└── release/v1.0.0     # Release branches
```

### Commit Convention
```
feat: add user authentication
fix: resolve card animation bug
docs: update API documentation
style: format code with prettier
refactor: reorganize game engine
test: add unit tests for scoring
chore: update dependencies
```

---

## 🎯 Benefits of This Structure

### Scalability
- Clear separation of concerns
- Modular architecture
- Easy to add new features
- Horizontal scaling ready

### Maintainability
- Consistent file organization
- Clear naming conventions
- Centralized configuration
- Comprehensive documentation

### Developer Experience
- Fast development setup
- Hot reload and fast refresh
- Type safety throughout
- Excellent tooling integration

### Team Collaboration
- Clear ownership boundaries
- Consistent code patterns
- Comprehensive testing
- Automated quality checks
