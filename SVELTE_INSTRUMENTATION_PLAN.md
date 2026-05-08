# Svelte Instrumentation Plan for Lion Game

## Overview
This document outlines the plan to instrument and potentially migrate the Cowardly Lion Builder game from vanilla Phaser 3 to a Svelte-based architecture. The goal is to improve maintainability, reactivity, and component reusability while preserving the core gameplay mechanics.

## Current Architecture Analysis

### Existing Stack
- **Framework**: Phaser 3 (game framework)
- **Language**: JavaScript (ES6+)
- **Build System**: None (direct script loading)
- **Structure**: Single-file game with two scene classes

### Current Components
1. **GameScene** - Main gameplay scene with:
   - Courage tracking system
   - Part dropping mechanics
   - Physics-based interactions
   - Audio management
   - Visual effects (fog, lightning, CRT overlay)
   - UI elements (courage text, roar meter)

2. **WinScene** - Victory screen

## Instrumentation Strategy

### Phase 1: Project Setup & Build Configuration

#### 1.1 Initialize Svelte Project
- [ ] Create Svelte project structure using SvelteKit or Vite + Svelte
- [ ] Configure build tools and bundlers
- [ ] Set up TypeScript support (optional but recommended)
- [ ] Configure CSS/SCSS preprocessing

#### 1.2 Dependency Management
- [ ] Add Phaser 3 as npm dependency
- [ ] Add Svelte-specific state management (Svelte stores)
- [ ] Add development dependencies (Vite, SvelteKit, etc.)
- [ ] Configure package.json with appropriate scripts

#### 1.3 Development Environment
- [ ] Set up hot module replacement (HMR)
- [ ] Configure development server
- [ ] Set up linting (ESLint, Prettier)
- [ ] Configure testing framework (Vitest, Playwright)

### Phase 2: Component Architecture Design

#### 2.1 Identify Svelte Components
```
App.svelte (root)
├── GameContainer.svelte (Phaser game wrapper)
├── UI/
│   ├── CourageDisplay.svelte (courage counter)
│   ├── RoarMeter.svelte (roar meter visualization)
│   └── GameStatus.svelte (game state display)
├── Scenes/
│   ├── GameScene.svelte (main gameplay)
│   └── WinScene.svelte (victory screen)
└── Effects/
    ├── FogEffect.svelte (fog particles)
    └── LightningEffect.svelte (thunder/flash effects)
```

#### 2.2 State Management Design
- [ ] Create Svelte stores for:
  - `courageStore` - Current courage level (0-5)
  - `gameStateStore` - Game state (playing, won, paused)
  - `partsStore` - Active game parts
  - `audioStore` - Audio state and playback
  - `settingsStore` - Game settings (volume, difficulty)

#### 2.3 Component Responsibilities
- **GameContainer**: Manages Phaser instance lifecycle
- **CourageDisplay**: Reactive display of courage value
- **RoarMeter**: Visual feedback for courage progression
- **GameScene**: Wraps Phaser scene with Svelte reactivity
- **WinScene**: Victory screen with restart functionality

### Phase 3: Core Game Logic Refactoring

#### 3.1 Separate Concerns
- [ ] Extract game logic from scene classes
- [ ] Create service modules:
  - `gameService.ts` - Core game mechanics
  - `physicsService.ts` - Physics calculations
  - `audioService.ts` - Sound management
  - `particleService.ts` - Visual effects
  - `uiService.ts` - UI state management

#### 3.2 Phaser Integration Layer
- [ ] Create Phaser wrapper component
- [ ] Implement lifecycle hooks (create, update, destroy)
- [ ] Handle canvas mounting/unmounting
- [ ] Manage scene transitions

#### 3.3 Event System
- [ ] Implement event bus for game events
- [ ] Create event types:
  - `PartDropped`
  - `CourageIncreased`
  - `GameWon`
  - `SoundPlayed`
  - `EffectTriggered`

### Phase 4: UI/UX Enhancements

#### 4.1 Reactive UI Components
- [ ] Courage counter with animations
- [ ] Roar meter with visual feedback
- [ ] Game status indicators
- [ ] Control instructions overlay
- [ ] Settings panel (volume, graphics quality)

#### 4.2 Accessibility
- [ ] Add ARIA labels to interactive elements
- [ ] Implement keyboard controls
- [ ] Add screen reader support
- [ ] Ensure color contrast compliance

#### 4.3 Responsive Design
- [ ] Mobile-friendly layout
- [ ] Touch event handling
- [ ] Adaptive canvas sizing
- [ ] Responsive UI overlays

### Phase 5: State Management Implementation

#### 5.1 Svelte Stores
```typescript
// stores/game.ts
export const courage = writable(0);
export const gameState = writable('playing');
export const parts = writable([]);

// stores/audio.ts
export const audioEnabled = writable(true);
export const volume = writable(1);

// stores/ui.ts
export const showSettings = writable(false);
export const showInstructions = writable(true);
```

#### 5.2 Store Subscriptions
- [ ] Subscribe to store changes in components
- [ ] Implement reactive updates
- [ ] Handle store cleanup on component destroy

### Phase 6: Audio Management

#### 6.1 Audio Service Refactoring
- [ ] Create centralized audio manager
- [ ] Implement sound pooling for efficiency
- [ ] Add volume control
- [ ] Support audio enable/disable toggle
- [ ] Implement audio preloading

#### 6.2 Audio Events
- [ ] Thunder sound on lightning
- [ ] Witch laugh at intervals
- [ ] Roar sound on courage increase
- [ ] Victory fanfare on win

### Phase 7: Visual Effects System

#### 7.1 Particle Effects
- [ ] Fog particle system
- [ ] Lightning flash effect
- [ ] Courage increase visual feedback
- [ ] Part collision effects

#### 7.2 CRT Overlay
- [ ] Implement scanline effect
- [ ] Add vignette effect
- [ ] Create retro visual style
- [ ] Performance optimization

### Phase 8: Testing Strategy

#### 8.1 Unit Tests
- [ ] Test game logic functions
- [ ] Test store mutations
- [ ] Test service methods
- [ ] Test component rendering

#### 8.2 Integration Tests
- [ ] Test component interactions
- [ ] Test store subscriptions
- [ ] Test event propagation
- [ ] Test scene transitions

#### 8.3 E2E Tests
- [ ] Test full game flow
- [ ] Test win condition
- [ ] Test UI interactions
- [ ] Test audio playback

### Phase 9: Performance Optimization

#### 9.1 Code Splitting
- [ ] Lazy load game scenes
- [ ] Code split audio assets
- [ ] Optimize bundle size
- [ ] Implement tree-shaking

#### 9.2 Runtime Performance
- [ ] Profile Phaser rendering
- [ ] Optimize particle systems
- [ ] Minimize store subscriptions
- [ ] Implement requestAnimationFrame optimization

#### 9.3 Asset Optimization
- [ ] Compress images
- [ ] Optimize audio files
- [ ] Implement asset caching
- [ ] Use CDN for external assets

### Phase 10: Documentation & Deployment

#### 10.1 Code Documentation
- [ ] Document component APIs
- [ ] Document store interfaces
- [ ] Document service methods
- [ ] Add JSDoc comments

#### 10.2 User Documentation
- [ ] Create game instructions
- [ ] Document controls
- [ ] Add accessibility guide
- [ ] Create troubleshooting guide

#### 10.3 Deployment
- [ ] Configure production build
- [ ] Set up CI/CD pipeline
- [ ] Deploy to hosting platform
- [ ] Set up monitoring and analytics

## Implementation Timeline

| Phase | Duration | Priority |
|-------|----------|----------|
| Phase 1: Setup | 1-2 days | High |
| Phase 2: Architecture | 2-3 days | High |
| Phase 3: Refactoring | 3-4 days | High |
| Phase 4: UI/UX | 2-3 days | Medium |
| Phase 5: State Management | 2-3 days | High |
| Phase 6: Audio | 1-2 days | Medium |
| Phase 7: Effects | 2-3 days | Medium |
| Phase 8: Testing | 3-4 days | High |
| Phase 9: Optimization | 2-3 days | Medium |
| Phase 10: Documentation | 2-3 days | Medium |

**Total Estimated Time**: 20-32 days

## Key Benefits

### Maintainability
- Clear component separation of concerns
- Reactive state management
- Easier to debug and test
- Better code organization

### Developer Experience
- Hot module replacement
- Better TypeScript support
- Svelte's reactive syntax
- Smaller bundle size

### User Experience
- Improved performance
- Better accessibility
- Responsive design
- Enhanced visual feedback

## Risks & Mitigation

### Risk 1: Phaser Integration Complexity
- **Mitigation**: Create abstraction layer early, test thoroughly

### Risk 2: State Management Overhead
- **Mitigation**: Use Svelte stores efficiently, avoid over-engineering

### Risk 3: Performance Regression
- **Mitigation**: Profile early and often, optimize critical paths

### Risk 4: Breaking Changes
- **Mitigation**: Maintain feature parity during migration, extensive testing

## Success Criteria

- [ ] All game features working identically to original
- [ ] Improved code maintainability (measured by cyclomatic complexity)
- [ ] Reduced bundle size (target: <500KB gzipped)
- [ ] 100% test coverage for game logic
- [ ] Accessibility score: 95+
- [ ] Performance: 60 FPS on target devices
- [ ] Mobile responsiveness verified
- [ ] Complete documentation

## Future Enhancements

1. **Multiplayer Support**: Add real-time multiplayer using WebSockets
2. **Leaderboard**: Implement global leaderboard system
3. **Progressive Web App**: Convert to PWA for offline play
4. **Mobile App**: Package as native mobile app using Capacitor
5. **Advanced Graphics**: Implement WebGL shaders for enhanced effects
6. **Sound Design**: Add dynamic music system
7. **Level System**: Create multiple difficulty levels
8. **Achievements**: Implement achievement/badge system

## Conclusion

This instrumentation plan provides a comprehensive roadmap for modernizing the Lion Game with Svelte. By following this plan, we can improve code quality, maintainability, and user experience while preserving the core gameplay that makes the game enjoyable.
