# Joker Card Game - System Architecture

## 🏗️ High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client (Web)  │    │  Backend API    │    │   Database      │
│                 │    │                 │    │                 │
│ • Next.js App   │◄──►│ • Express.js    │◄──►│ • PostgreSQL    │
│ • React/Canvas  │    │ • Socket.io     │    │ • Redis Cache   │
│ • Socket.io     │    │ • Game Engine   │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🔄 Client-Server Communication

### HTTP REST API
```typescript
// Authentication & User Management
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me

// Room Management
GET    /api/rooms
POST   /api/rooms
GET    /api/rooms/:id
PUT    /api/rooms/:id
DELETE /api/rooms/:id
POST   /api/rooms/:id/join
POST   /api/rooms/:id/leave

// Game History & Stats
GET    /api/games/history
GET    /api/games/:id
GET    /api/users/:id/stats
```

### WebSocket Events (Socket.io)

#### Client → Server Events
```typescript
// Room Events
'room:join' → { roomId: string, userId: string }
'room:leave' → { roomId: string, userId: string }
'room:ready' → { roomId: string, isReady: boolean }

// Game Events
'game:start' → { roomId: string }
'game:bid' → { gameId: string, bidAmount: number }
'game:play_card' → { gameId: string, cardId: string, jokerDeclaration?: 'highest' | 'lowest' }
'game:choose_trump' → { gameId: string, trump: Suit | 'no-trump' }

// Chat Events
'chat:message' → { roomId: string, message: string }
```

#### Server → Client Events
```typescript
// Room Events
'room:player_joined' → { player: Player, room: Room }
'room:player_left' → { playerId: string, room: Room }
'room:player_ready' → { playerId: string, isReady: boolean }

// Game State Events
'game:started' → { gameState: GameState }
'game:round_started' → { round: RoundInfo }
'game:deal_started' → { deal: DealInfo, hands: PlayerHand[] }
'game:bidding_phase' → { currentPlayer: string, bids: Bid[] }
'game:playing_phase' → { currentPlayer: string, currentTrick: Card[] }
'game:trick_completed' → { winner: string, trick: Card[], scores: Score[] }
'game:deal_completed' → { scores: Score[], nextDealer: string }
'game:round_completed' → { roundScores: Score[], premiums: Premium[] }
'game:game_completed' → { finalScores: Score[], winner: string }

// Error Events
'error' → { message: string, code: string }
'game:invalid_move' → { reason: string, validMoves: string[] }

// Chat Events
'chat:message' → { playerId: string, message: string, timestamp: Date }
```

## 🎮 Game State Management

### Client-Side State (Zustand)
```typescript
interface GameStore {
  // Connection State
  isConnected: boolean
  connectionError: string | null
  
  // User State
  user: User | null
  
  // Room State
  currentRoom: Room | null
  roomPlayers: Player[]
  
  // Game State
  gameState: GameState | null
  playerHand: Card[]
  currentTrick: Card[]
  gameHistory: GameMove[]
  
  // UI State
  selectedCard: Card | null
  availableMoves: string[]
  showBiddingModal: boolean
  showTrumpSelection: boolean
  
  // Actions
  actions: {
    connectToRoom: (roomId: string) => void
    leaveRoom: () => void
    playCard: (card: Card, jokerDeclaration?: JokerDeclaration) => void
    makeBid: (amount: number) => void
    chooseTrump: (trump: Suit | 'no-trump') => void
  }
}
```

### Server-Side State Management
```typescript
// In-Memory Game State (Redis for production)
interface GameSession {
  id: string
  roomId: string
  players: GamePlayer[]
  currentRound: number
  currentDeal: number
  gamePhase: 'waiting' | 'bidding' | 'trump_selection' | 'playing' | 'completed'
  
  // Current Deal State
  dealer: string
  currentPlayer: string
  trump: Suit | 'no-trump' | null
  playerHands: Map<string, Card[]>
  currentTrick: Card[]
  trickWinner: string | null
  
  // Bidding
  bids: Map<string, number>
  bidOrder: string[]
  
  // Scoring
  roundScores: Map<string, number[]>
  totalScores: Map<string, number>
  
  // Game History
  moves: GameMove[]
  completedTricks: Trick[]
}
```

## 🔐 Authentication & Authorization

### Authentication Flow
```typescript
// JWT-based authentication with refresh tokens
interface AuthTokens {
  accessToken: string  // 15 minutes expiry
  refreshToken: string // 7 days expiry
}

// Middleware for protected routes
const authenticateToken = (req: Request, res: Response, next: NextFunction) => {
  const token = req.headers.authorization?.split(' ')[1]
  if (!token) return res.status(401).json({ error: 'Access denied' })
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!)
    req.user = decoded
    next()
  } catch (error) {
    res.status(403).json({ error: 'Invalid token' })
  }
}
```

### Socket.io Authentication
```typescript
// Socket authentication middleware
io.use((socket, next) => {
  const token = socket.handshake.auth.token
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!)
    socket.userId = decoded.userId
    next()
  } catch (err) {
    next(new Error('Authentication error'))
  }
})
```

## 🎯 Game Logic Architecture

### Game Engine Structure
```typescript
class GameEngine {
  private gameState: GameSession
  private ruleValidator: RuleValidator
  private scoreCalculator: ScoreCalculator
  
  // Core game flow methods
  startGame(players: Player[]): GameSession
  startRound(roundNumber: number): void
  dealCards(dealNumber: number): void
  processBid(playerId: string, bidAmount: number): void
  playCard(playerId: string, card: Card, jokerDeclaration?: JokerDeclaration): void
  
  // Validation methods
  validateMove(playerId: string, card: Card): ValidationResult
  getValidMoves(playerId: string): Card[]
  
  // State management
  updateGameState(update: Partial<GameSession>): void
  getGameState(): GameSession
}

class RuleValidator {
  // Card play validation
  canPlayCard(player: Player, card: Card, currentTrick: Card[], trump: Suit | null): boolean
  mustFollowSuit(playerHand: Card[], ledSuit: Suit): boolean
  mustPlayTrump(playerHand: Card[], ledSuit: Suit, trump: Suit): boolean
  
  // Bidding validation
  isValidBid(bid: number, existingBids: number[], cardsDealt: number, isDealer: boolean): boolean
  
  // Joker rules
  validateJokerPlay(jokerDeclaration: JokerDeclaration, context: GameContext): boolean
}

class ScoreCalculator {
  calculateDealScore(declared: number, taken: number, roundType: RoundType): number
  calculateRoundPremium(playerScores: number[], roundType: RoundType): number
  calculateFinalScores(allRoundScores: number[][]): number[]
}
```

### Move Validation Pipeline
```typescript
interface MoveValidationPipeline {
  // 1. Basic validation
  isPlayerTurn(playerId: string): boolean
  hasCard(playerId: string, card: Card): boolean
  
  // 2. Rule validation
  followsSuitRules(card: Card, currentTrick: Card[], playerHand: Card[]): boolean
  followsTrumpRules(card: Card, trump: Suit | null): boolean
  
  // 3. Joker validation
  validateJokerDeclaration(card: Card, declaration: JokerDeclaration): boolean
  
  // 4. Game state validation
  isValidGamePhase(phase: GamePhase): boolean
  
  // Result
  getValidationResult(): { isValid: boolean, errors: string[], validMoves: Card[] }
}
```

## 🎨 Canvas Game Board Architecture

### Canvas Layer Structure
```typescript
// Using Konva.js layers for optimal performance
interface GameCanvas {
  // Background layer (static)
  backgroundLayer: Konva.Layer
  
  // Card layers (dynamic)
  playerHandsLayer: Konva.Layer
  currentTrickLayer: Konva.Layer
  deckLayer: Konva.Layer
  
  // UI overlay layer
  uiLayer: Konva.Layer
  
  // Animation layer
  animationLayer: Konva.Layer
}

// Card component with animations
class GameCard extends Konva.Group {
  private cardImage: Konva.Image
  private cardBack: Konva.Image
  private isFlipped: boolean
  
  flip(duration: number = 300): Promise<void>
  moveTo(x: number, y: number, duration: number = 500): Promise<void>
  highlight(color: string): void
  removeHighlight(): void
}
```

### Responsive Canvas Design
```typescript
interface CanvasLayout {
  // Responsive breakpoints
  mobile: { width: number, height: number, cardSize: number }
  tablet: { width: number, height: number, cardSize: number }
  desktop: { width: number, height: number, cardSize: number }
  
  // Player positions (relative to canvas size)
  playerPositions: {
    bottom: { x: number, y: number }  // Current player
    left: { x: number, y: number }
    top: { x: number, y: number }
    right: { x: number, y: number }
  }
  
  // Card areas
  trickArea: { x: number, y: number, width: number, height: number }
  deckArea: { x: number, y: number }
  scoreArea: { x: number, y: number, width: number, height: number }
}
```

## 🔄 Real-Time Synchronization

### Event-Driven Architecture
```typescript
// Game event system
class GameEventManager {
  private eventBus: EventEmitter
  private gameEngine: GameEngine
  private socketManager: SocketManager
  
  // Event handlers
  onPlayerJoin(playerId: string, roomId: string): void
  onPlayerMove(playerId: string, move: GameMove): void
  onGameStateChange(newState: GameSession): void
  
  // Event broadcasting
  broadcastToRoom(roomId: string, event: string, data: any): void
  broadcastToPlayer(playerId: string, event: string, data: any): void
}

// Conflict resolution for simultaneous moves
class ConflictResolver {
  resolveSimultaneousMoves(moves: GameMove[]): GameMove[]
  handleNetworkPartition(playerId: string): void
  reconcileGameState(clientState: GameState, serverState: GameState): GameState
}
```

### State Synchronization Strategy
```typescript
// Optimistic updates with rollback
interface StateSync {
  // Client-side optimistic update
  optimisticUpdate(move: GameMove): void
  
  // Server confirmation
  confirmMove(moveId: string): void
  
  // Rollback on rejection
  rollbackMove(moveId: string, reason: string): void
  
  // Full state sync (fallback)
  syncFullState(serverState: GameState): void
}
```

## 📊 Data Flow Architecture

### Request/Response Flow
```
Client Action → Validation → State Update → Database → Broadcast → UI Update
     ↓              ↓            ↓            ↓           ↓          ↓
1. User clicks   2. Client    3. Server    4. Persist  5. Notify  6. Re-render
   play card        validates    validates    to DB       others     UI
```

### Error Handling Strategy
```typescript
interface ErrorHandling {
  // Client-side error boundaries
  GameErrorBoundary: React.Component
  
  // Server-side error handling
  gameErrorHandler: (error: GameError) => void
  
  // Network error recovery
  reconnectionStrategy: {
    maxRetries: number
    backoffMultiplier: number
    maxBackoffTime: number
  }
  
  // Game state recovery
  stateRecovery: {
    saveCheckpoints: boolean
    checkpointInterval: number
    maxCheckpoints: number
  }
}
```

## 🔍 Monitoring & Observability

### Performance Monitoring
```typescript
interface PerformanceMetrics {
  // Client metrics
  renderTime: number
  canvasFrameRate: number
  networkLatency: number
  
  // Server metrics
  gameEngineProcessingTime: number
  databaseQueryTime: number
  socketConnectionCount: number
  
  // Game metrics
  averageGameDuration: number
  moveValidationTime: number
  stateUpdateFrequency: number
}
```

### Logging Strategy
```typescript
interface LoggingSystem {
  // Game events
  logGameMove(playerId: string, move: GameMove): void
  logGameStateChange(before: GameState, after: GameState): void
  
  // Error tracking
  logError(error: Error, context: GameContext): void
  
  // Performance tracking
  logPerformanceMetric(metric: PerformanceMetric): void
  
  // Audit trail
  logUserAction(userId: string, action: UserAction): void
}
```

## 🚀 Deployment Architecture

### Development Environment
```yaml
# docker-compose.yml
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports: ["3000:3000"]
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:4000
      - NEXT_PUBLIC_SOCKET_URL=http://localhost:4000
  
  backend:
    build: ./backend
    ports: ["4000:4000"]
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/joker_game
      - REDIS_URL=redis://redis:6379
  
  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=joker_game
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
  
  redis:
    image: redis:7-alpine
```

### Production Deployment
```typescript
// Deployment configuration
interface DeploymentConfig {
  frontend: {
    platform: 'Vercel'
    domains: ['joker-game.com', 'www.joker-game.com']
    environment: 'production'
    analytics: true
  }
  
  backend: {
    platform: 'Railway' | 'Render'
    instances: 2
    autoScaling: true
    healthCheck: '/api/health'
  }
  
  database: {
    provider: 'Supabase' | 'PlanetScale'
    backups: true
    replication: true
  }
  
  cache: {
    provider: 'Redis Cloud'
    persistence: true
    clustering: true
  }
}
```

---

## 🎯 Architecture Benefits

### Scalability
- Horizontal scaling of backend services
- Database read replicas for game history
- CDN for static assets and card images
- Load balancing for WebSocket connections

### Reliability
- Graceful degradation on network issues
- Automatic reconnection handling
- Game state persistence and recovery
- Comprehensive error handling

### Performance
- Optimistic updates for responsive UI
- Canvas-based smooth animations
- Efficient state synchronization
- Minimal network overhead

### Maintainability
- Clear separation of concerns
- Type-safe interfaces throughout
- Comprehensive testing strategy
- Monitoring and observability built-in
