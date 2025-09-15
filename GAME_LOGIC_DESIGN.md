# Joker Card Game - Game Logic Design

## 🎯 Overview

This document outlines the comprehensive game logic design for the Joker card game, based on the rules in `joker_comprehensive_rules.md`. The design ensures accurate rule enforcement, prevents illegal moves, and provides clear guidance to players.

## 🃏 Core Game Models

### Card System
```typescript
// Card representation
interface Card {
  id: string                    // Unique identifier
  suit: Suit                   // ♠ ♥ ♦ ♣
  rank: Rank                   // 6, 7, 8, 9, 10, J, Q, K, A
  isJoker: boolean             // True for joker cards
  value: number                // Numeric value for comparison
}

enum Suit {
  SPADES = 'spades',     // ♠
  HEARTS = 'hearts',     // ♥
  DIAMONDS = 'diamonds', // ♦
  CLUBS = 'clubs'        // ♣
}

enum Rank {
  SIX = '6',
  SEVEN = '7',
  EIGHT = '8',
  NINE = '9',
  TEN = '10',
  JACK = 'J',
  QUEEN = 'Q',
  KING = 'K',
  ACE = 'A'
}

// Joker declaration when played
enum JokerDeclaration {
  HIGHEST = 'highest',   // Beats everything
  LOWEST = 'lowest'      // Auto-loses
}

// Card values for comparison (Joker > A > K > Q > J > 10 > 9 > 8 > 7 > 6)
const CARD_VALUES: Record<string, number> = {
  'JOKER': 15,
  'A': 14,
  'K': 13,
  'Q': 12,
  'J': 11,
  '10': 10,
  '9': 9,
  '8': 8,
  '7': 7,
  '6': 6
}
```

### Game State Models
```typescript
interface GameSession {
  id: string
  roomId: string
  players: GamePlayer[]
  currentRound: number          // 1-4
  currentDeal: number           // 1-8 (varies by round)
  gamePhase: GamePhase
  
  // Round configuration
  roundType: RoundType
  cardsPerPlayer: number
  
  // Current deal state
  dealer: string                // Player ID
  currentPlayer: string         // Player ID
  trump: Suit | null           // Trump suit or null for no-trump
  isNoTrump: boolean           // Explicit no-trump flag
  
  // Player hands and game state
  playerHands: Map<string, Card[]>
  currentTrick: TrickCard[]
  trickWinner: string | null
  
  // Bidding state
  bids: Map<string, number>
  bidOrder: string[]
  biddingComplete: boolean
  
  // Scoring
  roundScores: Map<string, number[]>  // Scores for each deal in round
  totalScores: Map<string, number>    // Total game scores
  
  // Game history
  completedTricks: Trick[]
  gameHistory: GameMove[]
  
  // Metadata
  startedAt: Date
  lastMoveAt: Date
}

interface GamePlayer {
  id: string
  userId: string
  username: string
  position: number              // 0-3 (clockwise from dealer)
  isActive: boolean
  isReady: boolean
  connectionStatus: 'connected' | 'disconnected'
}

enum GamePhase {
  WAITING = 'waiting',
  DEALING = 'dealing',
  TRUMP_SELECTION = 'trump_selection',
  BIDDING = 'bidding',
  PLAYING = 'playing',
  TRICK_COMPLETE = 'trick_complete',
  DEAL_COMPLETE = 'deal_complete',
  ROUND_COMPLETE = 'round_complete',
  GAME_COMPLETE = 'game_complete'
}

enum RoundType {
  ASCENDING = 'ascending',      // Round 1: 1→8 cards
  NINES = 'nines',             // Rounds 2&4: 9 cards
  DESCENDING = 'descending'     // Round 3: 8→1 cards
}

interface TrickCard {
  card: Card
  playerId: string
  jokerDeclaration?: JokerDeclaration
  playOrder: number
}

interface Trick {
  id: string
  cards: TrickCard[]
  winner: string
  leadSuit: Suit | null
  trumpPlayed: boolean
  jokerPlayed: boolean
}
```

## 🎮 Game Engine Architecture

### Main Game Engine
```typescript
class GameEngine {
  private gameState: GameSession
  private ruleValidator: RuleValidator
  private scoreCalculator: ScoreCalculator
  private cardDealer: CardDealer
  private trickManager: TrickManager
  
  constructor(roomId: string, players: GamePlayer[]) {
    this.gameState = this.initializeGame(roomId, players)
    this.ruleValidator = new RuleValidator()
    this.scoreCalculator = new ScoreCalculator()
    this.cardDealer = new CardDealer()
    this.trickManager = new TrickManager()
  }
  
  // Game flow control
  startGame(): GameSession {
    this.gameState.gamePhase = GamePhase.DEALING
    this.startRound(1)
    return this.gameState
  }
  
  startRound(roundNumber: number): void {
    this.gameState.currentRound = roundNumber
    this.gameState.roundType = this.getRoundType(roundNumber)
    this.gameState.currentDeal = 1
    this.startDeal()
  }
  
  startDeal(): void {
    const cardsPerPlayer = this.getCardsPerPlayer()
    this.gameState.cardsPerPlayer = cardsPerPlayer
    
    // Deal cards
    const { hands, trump, isNoTrump } = this.cardDealer.dealCards(
      this.gameState.players,
      cardsPerPlayer,
      this.gameState.roundType,
      this.gameState.currentDeal
    )
    
    this.gameState.playerHands = hands
    this.gameState.trump = trump
    this.gameState.isNoTrump = isNoTrump
    
    // Handle trump selection for rounds 2 & 4
    if (this.gameState.roundType === RoundType.NINES) {
      this.gameState.gamePhase = GamePhase.TRUMP_SELECTION
      this.gameState.currentPlayer = this.getPlayerAfterDealer()
    } else {
      this.startBidding()
    }
  }
  
  chooseTrump(playerId: string, trump: Suit | 'no-trump'): void {
    if (!this.canChooseTrump(playerId)) {
      throw new Error('Cannot choose trump at this time')
    }
    
    if (trump === 'no-trump') {
      this.gameState.trump = null
      this.gameState.isNoTrump = true
    } else {
      this.gameState.trump = trump
      this.gameState.isNoTrump = false
    }
    
    this.startBidding()
  }
  
  startBidding(): void {
    this.gameState.gamePhase = GamePhase.BIDDING
    this.gameState.bidOrder = this.getBiddingOrder()
    this.gameState.currentPlayer = this.gameState.bidOrder[0]
    this.gameState.bids.clear()
  }
  
  makeBid(playerId: string, bidAmount: number): void {
    const validation = this.ruleValidator.validateBid(
      playerId,
      bidAmount,
      this.gameState
    )
    
    if (!validation.isValid) {
      throw new Error(validation.reason)
    }
    
    this.gameState.bids.set(playerId, bidAmount)
    
    // Check if bidding is complete
    if (this.gameState.bids.size === this.gameState.players.length) {
      this.startPlaying()
    } else {
      this.gameState.currentPlayer = this.getNextBidder()
    }
  }
  
  startPlaying(): void {
    this.gameState.gamePhase = GamePhase.PLAYING
    this.gameState.currentPlayer = this.getPlayerLeftOfDealer()
    this.gameState.currentTrick = []
  }
  
  playCard(playerId: string, card: Card, jokerDeclaration?: JokerDeclaration): void {
    const validation = this.ruleValidator.validateMove(
      playerId,
      card,
      this.gameState,
      jokerDeclaration
    )
    
    if (!validation.isValid) {
      throw new Error(validation.reason)
    }
    
    // Remove card from player's hand
    const playerHand = this.gameState.playerHands.get(playerId)!
    const cardIndex = playerHand.findIndex(c => c.id === card.id)
    playerHand.splice(cardIndex, 1)
    
    // Add card to current trick
    const trickCard: TrickCard = {
      card,
      playerId,
      jokerDeclaration,
      playOrder: this.gameState.currentTrick.length
    }
    this.gameState.currentTrick.push(trickCard)
    
    // Record move in history
    this.recordMove(playerId, card, jokerDeclaration)
    
    // Check if trick is complete
    if (this.gameState.currentTrick.length === this.gameState.players.length) {
      this.completeTrick()
    } else {
      this.gameState.currentPlayer = this.getNextPlayer()
    }
  }
  
  completeTrick(): void {
    const trick = this.trickManager.resolveTrick(
      this.gameState.currentTrick,
      this.gameState.trump,
      this.gameState.isNoTrump
    )
    
    this.gameState.completedTricks.push(trick)
    this.gameState.trickWinner = trick.winner
    this.gameState.gamePhase = GamePhase.TRICK_COMPLETE
    
    // Check if deal is complete
    if (this.isHandEmpty()) {
      this.completeDeal()
    } else {
      // Winner leads next trick
      this.gameState.currentPlayer = trick.winner
      this.gameState.currentTrick = []
      this.gameState.gamePhase = GamePhase.PLAYING
    }
  }
  
  completeDeal(): void {
    const scores = this.scoreCalculator.calculateDealScores(
      this.gameState.bids,
      this.getTrickCounts(),
      this.gameState.roundType
    )
    
    // Update round scores
    for (const [playerId, score] of scores) {
      const playerRoundScores = this.gameState.roundScores.get(playerId) || []
      playerRoundScores.push(score)
      this.gameState.roundScores.set(playerId, playerRoundScores)
    }
    
    this.gameState.gamePhase = GamePhase.DEAL_COMPLETE
    
    // Check if round is complete
    if (this.isRoundComplete()) {
      this.completeRound()
    } else {
      this.advanceToNextDeal()
    }
  }
  
  completeRound(): void {
    const premiums = this.scoreCalculator.calculatePremiums(
      this.gameState.roundScores,
      this.gameState.roundType
    )
    
    // Add premiums to total scores
    for (const [playerId, premium] of premiums) {
      const currentTotal = this.gameState.totalScores.get(playerId) || 0
      this.gameState.totalScores.set(playerId, currentTotal + premium)
    }
    
    this.gameState.gamePhase = GamePhase.ROUND_COMPLETE
    
    // Check if game is complete
    if (this.gameState.currentRound === 4) {
      this.completeGame()
    } else {
      this.startRound(this.gameState.currentRound + 1)
    }
  }
  
  completeGame(): void {
    this.gameState.gamePhase = GamePhase.GAME_COMPLETE
    // Final scores are already calculated
  }
  
  // Utility methods
  getValidMoves(playerId: string): Card[] {
    return this.ruleValidator.getValidMoves(playerId, this.gameState)
  }
  
  getGameState(): GameSession {
    return { ...this.gameState }
  }
}
```

## 🔍 Rule Validation System

### Rule Validator
```typescript
class RuleValidator {
  validateBid(playerId: string, bidAmount: number, gameState: GameSession): ValidationResult {
    // Check if it's player's turn to bid
    if (gameState.currentPlayer !== playerId) {
      return { isValid: false, reason: 'Not your turn to bid' }
    }
    
    // Check bid range
    if (bidAmount < 0 || bidAmount > gameState.cardsPerPlayer) {
      return { isValid: false, reason: 'Bid must be between 0 and cards dealt' }
    }
    
    // Check dealer constraint (total bids ≠ cards dealt)
    if (this.isDealer(playerId, gameState)) {
      const totalBids = Array.from(gameState.bids.values()).reduce((sum, bid) => sum + bid, 0)
      const projectedTotal = totalBids + bidAmount
      
      if (projectedTotal === gameState.cardsPerPlayer) {
        return { isValid: false, reason: 'Total bids cannot equal cards dealt' }
      }
    }
    
    return { isValid: true }
  }
  
  validateMove(
    playerId: string,
    card: Card,
    gameState: GameSession,
    jokerDeclaration?: JokerDeclaration
  ): ValidationResult {
    // Check if it's player's turn
    if (gameState.currentPlayer !== playerId) {
      return { isValid: false, reason: 'Not your turn to play' }
    }
    
    // Check if player has the card
    const playerHand = gameState.playerHands.get(playerId)!
    if (!playerHand.some(c => c.id === card.id)) {
      return { isValid: false, reason: 'You do not have this card' }
    }
    
    // Validate joker declaration
    if (card.isJoker && !jokerDeclaration) {
      return { isValid: false, reason: 'Must declare joker as highest or lowest' }
    }
    
    if (!card.isJoker && jokerDeclaration) {
      return { isValid: false, reason: 'Cannot declare non-joker card' }
    }
    
    // Check suit following rules
    const suitValidation = this.validateSuitFollowing(card, playerHand, gameState)
    if (!suitValidation.isValid) {
      return suitValidation
    }
    
    return { isValid: true }
  }
  
  validateSuitFollowing(
    card: Card,
    playerHand: Card[],
    gameState: GameSession
  ): ValidationResult {
    // Jokers can always be played
    if (card.isJoker) {
      return { isValid: true }
    }
    
    // If leading (first card in trick), any card is valid
    if (gameState.currentTrick.length === 0) {
      return { isValid: true }
    }
    
    const leadCard = gameState.currentTrick[0].card
    const leadSuit = leadCard.isJoker ? null : leadCard.suit
    
    // If joker was led, any card is valid
    if (!leadSuit) {
      return { isValid: true }
    }
    
    // Must follow suit if possible
    const hasSuit = playerHand.some(c => !c.isJoker && c.suit === leadSuit)
    if (hasSuit && card.suit !== leadSuit) {
      return { isValid: false, reason: `Must follow suit: ${leadSuit}` }
    }
    
    // If can't follow suit, must play trump if possible (unless no-trump)
    if (!hasSuit && !gameState.isNoTrump && gameState.trump) {
      const hasTrump = playerHand.some(c => !c.isJoker && c.suit === gameState.trump)
      if (hasTrump && card.suit !== gameState.trump) {
        return { isValid: false, reason: `Must play trump: ${gameState.trump}` }
      }
    }
    
    return { isValid: true }
  }
  
  getValidMoves(playerId: string, gameState: GameSession): Card[] {
    const playerHand = gameState.playerHands.get(playerId)!
    const validCards: Card[] = []
    
    for (const card of playerHand) {
      const validation = this.validateMove(playerId, card, gameState, 
        card.isJoker ? JokerDeclaration.HIGHEST : undefined)
      if (validation.isValid) {
        validCards.push(card)
      }
    }
    
    return validCards
  }
  
  getValidBids(playerId: string, gameState: GameSession): number[] {
    const validBids: number[] = []
    
    for (let bid = 0; bid <= gameState.cardsPerPlayer; bid++) {
      const validation = this.validateBid(playerId, bid, gameState)
      if (validation.isValid) {
        validBids.push(bid)
      }
    }
    
    return validBids
  }
}

interface ValidationResult {
  isValid: boolean
  reason?: string
  validMoves?: Card[]
  validBids?: number[]
}
```

## 🏆 Scoring System

### Score Calculator
```typescript
class ScoreCalculator {
  calculateDealScores(
    bids: Map<string, number>,
    trickCounts: Map<string, number>,
    roundType: RoundType
  ): Map<string, number> {
    const scores = new Map<string, number>()
    
    for (const [playerId, declared] of bids) {
      const taken = trickCounts.get(playerId) || 0
      const score = this.calculatePlayerScore(declared, taken, roundType)
      scores.set(playerId, score)
    }
    
    return scores
  }
  
  calculatePlayerScore(declared: number, taken: number, roundType: RoundType): number {
    // Exact Success (ზუსტი ნაცხადი)
    if (declared === taken && declared >= 1) {
      return taken * 100
    }
    
    // Pass Success (პასი)
    if (declared === 0 && taken === 0) {
      return 50
    }
    
    // Fail (ხიშტი) - declared ≥1 but took 0
    if (declared >= 1 && taken === 0) {
      return this.getFailPenalty(roundType)
    }
    
    // Mismatch (აცდენა) - took something but not exact
    if (taken >= 1) {
      return taken * 10
    }
    
    // Should not reach here
    return 0
  }
  
  getFailPenalty(roundType: RoundType): number {
    // Standard penalties
    if (roundType === RoundType.ASCENDING || roundType === RoundType.DESCENDING) {
      return -200
    } else {
      return -500  // Nines rounds
    }
    
    // Alternative: Scaled fail penalty
    // return -100 * cardsDealt
  }
  
  calculatePremiums(
    roundScores: Map<string, number[]>,
    roundType: RoundType
  ): Map<string, number> {
    const premiums = new Map<string, number>()
    
    for (const [playerId, scores] of roundScores) {
      if (this.hasAllExactScores(scores)) {
        const premium = this.getHighestExactScore(scores)
        premiums.set(playerId, premium)
      }
    }
    
    return premiums
  }
  
  hasAllExactScores(scores: number[]): boolean {
    // Check if all scores are exact (≥100 or 50 for pass)
    return scores.every(score => score >= 100 || score === 50)
  }
  
  getHighestExactScore(scores: number[]): number {
    return Math.max(...scores.filter(score => score >= 100))
  }
  
  calculateFinalScores(
    roundScores: Map<string, number[][]>,
    premiums: Map<string, number[]>
  ): Map<string, number> {
    const finalScores = new Map<string, number>()
    
    for (const [playerId] of roundScores) {
      let total = 0
      
      // Add all deal scores
      const playerRounds = roundScores.get(playerId) || []
      for (const roundScore of playerRounds) {
        total += roundScore.reduce((sum, score) => sum + score, 0)
      }
      
      // Add all premiums
      const playerPremiums = premiums.get(playerId) || []
      total += playerPremiums.reduce((sum, premium) => sum + premium, 0)
      
      finalScores.set(playerId, total)
    }
    
    return finalScores
  }
}
```

## 🃏 Trick Management

### Trick Manager
```typescript
class TrickManager {
  resolveTrick(
    trickCards: TrickCard[],
    trump: Suit | null,
    isNoTrump: boolean
  ): Trick {
    const leadCard = trickCards[0]
    const leadSuit = leadCard.card.isJoker ? null : leadCard.card.suit
    
    let winner = this.determineWinner(trickCards, leadSuit, trump, isNoTrump)
    
    return {
      id: generateId(),
      cards: trickCards,
      winner: winner.playerId,
      leadSuit,
      trumpPlayed: trickCards.some(tc => !tc.card.isJoker && tc.card.suit === trump),
      jokerPlayed: trickCards.some(tc => tc.card.isJoker)
    }
  }
  
  determineWinner(
    trickCards: TrickCard[],
    leadSuit: Suit | null,
    trump: Suit | null,
    isNoTrump: boolean
  ): TrickCard {
    // Handle joker leading with suit demand
    const leadCard = trickCards[0]
    if (leadCard.card.isJoker && leadCard.jokerDeclaration === JokerDeclaration.HIGHEST) {
      return leadCard  // Joker leading as highest always wins
    }
    
    // Separate cards by type
    const jokers = trickCards.filter(tc => tc.card.isJoker)
    const trumpCards = isNoTrump ? [] : trickCards.filter(tc => 
      !tc.card.isJoker && tc.card.suit === trump
    )
    const suitCards = trickCards.filter(tc => 
      !tc.card.isJoker && tc.card.suit === leadSuit
    )
    const otherCards = trickCards.filter(tc => 
      !tc.card.isJoker && tc.card.suit !== trump && tc.card.suit !== leadSuit
    )
    
    // Priority: Highest Jokers > Trump > Lead Suit > Others
    
    // Check for highest jokers
    const highestJokers = jokers.filter(tc => 
      tc.jokerDeclaration === JokerDeclaration.HIGHEST
    )
    if (highestJokers.length > 0) {
      // Last played highest joker wins
      return highestJokers[highestJokers.length - 1]
    }
    
    // Check trump cards (if not no-trump)
    if (!isNoTrump && trumpCards.length > 0) {
      return this.getHighestCard(trumpCards)
    }
    
    // Check lead suit cards
    if (leadSuit && suitCards.length > 0) {
      return this.getHighestCard(suitCards)
    }
    
    // If no valid cards (shouldn't happen), first card wins
    return trickCards[0]
  }
  
  getHighestCard(cards: TrickCard[]): TrickCard {
    return cards.reduce((highest, current) => {
      const highestValue = this.getCardValue(highest.card)
      const currentValue = this.getCardValue(current.card)
      return currentValue > highestValue ? current : highest
    })
  }
  
  getCardValue(card: Card): number {
    if (card.isJoker) return CARD_VALUES.JOKER
    return CARD_VALUES[card.rank]
  }
}
```

## 🎴 Card Dealing System

### Card Dealer
```typescript
class CardDealer {
  private deck: Card[]
  
  constructor() {
    this.deck = this.createDeck()
  }
  
  createDeck(): Card[] {
    const cards: Card[] = []
    let cardId = 1
    
    // Create regular cards (6-A for each suit, except 6♠ and 6♣)
    for (const suit of Object.values(Suit)) {
      for (const rank of Object.values(Rank)) {
        // Skip 6♠ and 6♣ (replaced by jokers)
        if ((suit === Suit.SPADES || suit === Suit.CLUBS) && rank === Rank.SIX) {
          continue
        }
        
        cards.push({
          id: `card_${cardId++}`,
          suit,
          rank,
          isJoker: false,
          value: CARD_VALUES[rank]
        })
      }
    }
    
    // Add 2 jokers (replacing 6♠ and 6♣)
    cards.push({
      id: `joker_1`,
      suit: Suit.SPADES,  // Original suit for reference
      rank: Rank.SIX,     // Original rank for reference
      isJoker: true,
      value: CARD_VALUES.JOKER
    })
    
    cards.push({
      id: `joker_2`,
      suit: Suit.CLUBS,   // Original suit for reference
      rank: Rank.SIX,     // Original rank for reference
      isJoker: true,
      value: CARD_VALUES.JOKER
    })
    
    return cards
  }
  
  dealCards(
    players: GamePlayer[],
    cardsPerPlayer: number,
    roundType: RoundType,
    dealNumber: number
  ): DealResult {
    // Shuffle deck
    const shuffledDeck = this.shuffleDeck([...this.deck])
    
    // Deal cards to players
    const hands = new Map<string, Card[]>()
    let cardIndex = 0
    
    for (let i = 0; i < cardsPerPlayer; i++) {
      for (const player of players) {
        if (!hands.has(player.id)) {
          hands.set(player.id, [])
        }
        hands.get(player.id)!.push(shuffledDeck[cardIndex++])
      }
    }
    
    // Determine trump
    let trump: Suit | null = null
    let isNoTrump = false
    
    if (roundType === RoundType.NINES) {
      // Trump will be chosen by player after dealer
      trump = null
      isNoTrump = false
    } else {
      // Flip next card for trump
      const trumpCard = shuffledDeck[cardIndex]
      if (trumpCard.isJoker) {
        isNoTrump = true
        trump = null
      } else {
        trump = trumpCard.suit
        isNoTrump = false
      }
    }
    
    return { hands, trump, isNoTrump }
  }
  
  shuffleDeck(deck: Card[]): Card[] {
    // Fisher-Yates shuffle
    for (let i = deck.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1))
      ;[deck[i], deck[j]] = [deck[j], deck[i]]
    }
    return deck
  }
}

interface DealResult {
  hands: Map<string, Card[]>
  trump: Suit | null
  isNoTrump: boolean
}
```

## 🎯 Move Highlighting System

### Valid Move Calculator
```typescript
class MoveHighlighter {
  getPlayableCards(playerId: string, gameState: GameSession): PlayableCard[] {
    const playerHand = gameState.playerHands.get(playerId) || []
    const playableCards: PlayableCard[] = []
    
    for (const card of playerHand) {
      const playability = this.analyzeCardPlayability(card, gameState)
      playableCards.push({
        card,
        isPlayable: playability.isPlayable,
        reason: playability.reason,
        highlight: playability.highlight
      })
    }
    
    return playableCards
  }
  
  analyzeCardPlayability(card: Card, gameState: GameSession): CardPlayability {
    // If not player's turn, no cards are playable
    if (gameState.gamePhase !== GamePhase.PLAYING) {
      return {
        isPlayable: false,
        reason: 'Not in playing phase',
        highlight: 'none'
      }
    }
    
    // Jokers are always playable (with declaration)
    if (card.isJoker) {
      return {
        isPlayable: true,
        reason: 'Joker can always be played',
        highlight: 'joker'
      }
    }
    
    // If leading, any card is playable
    if (gameState.currentTrick.length === 0) {
      return {
        isPlayable: true,
        reason: 'Leading - any card allowed',
        highlight: 'playable'
      }
    }
    
    const leadCard = gameState.currentTrick[0].card
    const leadSuit = leadCard.isJoker ? null : leadCard.suit
    const playerHand = gameState.playerHands.get(gameState.currentPlayer) || []
    
    // If joker was led, any card is playable
    if (!leadSuit) {
      return {
        isPlayable: true,
        reason: 'Joker led - any card allowed',
        highlight: 'playable'
      }
    }
    
    // Check suit following
    const hasSuit = playerHand.some(c => !c.isJoker && c.suit === leadSuit)
    
    if (hasSuit) {
      // Must follow suit
      if (card.suit === leadSuit) {
        return {
          isPlayable: true,
          reason: 'Following suit',
          highlight: 'required'
        }
      } else {
        return {
          isPlayable: false,
          reason: `Must follow suit: ${leadSuit}`,
          highlight: 'invalid'
        }
      }
    }
    
    // Can't follow suit - check trump rules
    if (!gameState.isNoTrump && gameState.trump) {
      const hasTrump = playerHand.some(c => !c.isJoker && c.suit === gameState.trump)
      
      if (hasTrump) {
        // Must play trump
        if (card.suit === gameState.trump) {
          return {
            isPlayable: true,
            reason: 'Playing trump (required)',
            highlight: 'trump'
          }
        } else {
          return {
            isPlayable: false,
            reason: `Must play trump: ${gameState.trump}`,
            highlight: 'invalid'
          }
        }
      }
    }
    
    // No suit, no trump (or no-trump game) - any card allowed
    return {
      isPlayable: true,
      reason: 'No suit or trump - any card allowed',
      highlight: 'playable'
    }
  }
  
  getBidOptions(playerId: string, gameState: GameSession): BidOption[] {
    const options: BidOption[] = []
    
    for (let bid = 0; bid <= gameState.cardsPerPlayer; bid++) {
      const isValid = this.isBidValid(playerId, bid, gameState)
      const reason = this.getBidReason(playerId, bid, gameState)
      
      options.push({
        amount: bid,
        isValid,
        reason,
        highlight: isValid ? 'valid' : 'invalid'
      })
    }
    
    return options
  }
  
  isBidValid(playerId: string, bidAmount: number, gameState: GameSession): boolean {
    // Check if it's player's turn
    if (gameState.currentPlayer !== playerId) return false
    
    // Check if dealer constraint applies
    if (this.isDealer(playerId, gameState)) {
      const totalBids = Array.from(gameState.bids.values()).reduce((sum, bid) => sum + bid, 0)
      const projectedTotal = totalBids + bidAmount
      
      // Dealer cannot make total equal to cards dealt
      if (projectedTotal === gameState.cardsPerPlayer) {
        return false
      }
    }
    
    return true
  }
  
  getBidReason(playerId: string, bidAmount: number, gameState: GameSession): string {
    if (!this.isBidValid(playerId, bidAmount, gameState)) {
      if (this.isDealer(playerId, gameState)) {
        return 'Would make total equal to cards dealt'
      }
      return 'Invalid bid'
    }
    
    if (bidAmount === 0) return 'Pass - take no tricks'
    return `Bid ${bidAmount} trick${bidAmount > 1 ? 's' : ''}`
  }
  
  isDealer(playerId: string, gameState: GameSession): boolean {
    return gameState.dealer === playerId
  }
}

interface PlayableCard {
  card: Card
  isPlayable: boolean
  reason: string
  highlight: 'playable' | 'required' | 'trump' | 'joker' | 'invalid' | 'none'
}

interface CardPlayability {
  isPlayable: boolean
  reason: string
  highlight: 'playable' | 'required' | 'trump' | 'joker' | 'invalid' | 'none'
}

interface BidOption {
  amount: number
  isValid: boolean
  reason: string
  highlight: 'valid' | 'invalid'
}
```

## 🔄 Game State Synchronization

### State Manager
```typescript
class GameStateManager {
  private gameEngine: GameEngine
  private eventEmitter: EventEmitter
  
  constructor(gameEngine: GameEngine) {
    this.gameEngine = gameEngine
    this.eventEmitter = new EventEmitter()
  }
  
  // Public interface for game actions
  async chooseTrump(playerId: string, trump: Suit | 'no-trump'): Promise<GameStateUpdate> {
    try {
      this.gameEngine.chooseTrump(playerId, trump)
      const newState = this.gameEngine.getGameState()
      
      const update: GameStateUpdate = {
        type: 'trump_chosen',
        gameState: newState,
        playerId,
        data: { trump }
      }
      
      this.emitUpdate(update)
      return update
    } catch (error) {
      throw new GameError('Invalid trump selection', error.message)
    }
  }
  
  async makeBid(playerId: string, bidAmount: number): Promise<GameStateUpdate> {
    try {
      this.gameEngine.makeBid(playerId, bidAmount)
      const newState = this.gameEngine.getGameState()
      
      const update: GameStateUpdate = {
        type: 'bid_made',
        gameState: newState,
        playerId,
        data: { bidAmount }
      }
      
      this.emitUpdate(update)
      return update
    } catch (error) {
      throw new GameError('Invalid bid', error.message)
    }
  }
  
  async playCard(
    playerId: string,
    card: Card,
    jokerDeclaration?: JokerDeclaration
  ): Promise<GameStateUpdate> {
    try {
      this.gameEngine.playCard(playerId, card, jokerDeclaration)
      const newState = this.gameEngine.getGameState()
      
      const update: GameStateUpdate = {
        type: 'card_played',
        gameState: newState,
        playerId,
        data: { card, jokerDeclaration }
      }
      
      this.emitUpdate(update)
      return update
    } catch (error) {
      throw new GameError('Invalid move', error.message)
    }
  }
  
  // Helper methods for UI
  getValidMoves(playerId: string): Card[] {
    return this.gameEngine.getValidMoves(playerId)
  }
  
  getPlayableCards(playerId: string): PlayableCard[] {
    const highlighter = new MoveHighlighter()
    return highlighter.getPlayableCards(playerId, this.gameEngine.getGameState())
  }
  
  getBidOptions(playerId: string): BidOption[] {
    const highlighter = new MoveHighlighter()
    return highlighter.getBidOptions(playerId, this.gameEngine.getGameState())
  }
  
  private emitUpdate(update: GameStateUpdate): void {
    this.eventEmitter.emit('game_update', update)
  }
  
  onUpdate(callback: (update: GameStateUpdate) => void): void {
    this.eventEmitter.on('game_update', callback)
  }
}

interface GameStateUpdate {
  type: 'trump_chosen' | 'bid_made' | 'card_played' | 'trick_complete' | 'deal_complete' | 'round_complete' | 'game_complete'
  gameState: GameSession
  playerId: string
  data: any
}

class GameError extends Error {
  constructor(public type: string, message: string) {
    super(message)
    this.name = 'GameError'
  }
}
```

---

## 🎯 Benefits of This Design

### Rule Enforcement
- Comprehensive validation prevents all illegal moves
- Clear error messages guide players
- Server-side validation ensures game integrity

### User Experience
- Visual highlighting shows available options
- Real-time feedback on move validity
- Clear indication of game state and requirements

### Maintainability
- Modular design allows easy rule updates
- Clear separation of concerns
- Comprehensive testing capabilities

### Performance
- Efficient validation algorithms
- Minimal state synchronization
- Optimized for real-time gameplay

This game logic design ensures that players cannot make illegal moves while providing clear guidance on available options, creating a smooth and fair gaming experience that accurately implements the traditional Joker card game rules.
