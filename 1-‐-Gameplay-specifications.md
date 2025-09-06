# BackTrack - Core Gameplay Specifications

## Project Overview

**Genre:** Cooperative arcade game  
**Platform:** Web browser (Nuxt.js + Three.js)  
**Players:** 2 players, local co-op  
**Duration:** ~3:34 minutes (length of "Come Together" by Goldfish)  
**Target:** Corporate event entertainment - easy to learn, hard to master  

## Core Concept

BackTrack is a cooperative navigation game where two players control a single block moving on a 3x3 grid. Players must coordinate to avoid obstacles ("walls") that advance toward them while collecting bonuses and managing penalties to achieve the highest possible score.


![Rough sketch of core gameplay](https://iili.io/Knd3kmu.gif)


## Gameplay Mechanics

### Player Controls
- **Player 1:** Vertical movement only (up/down)
- **Player 2:** Horizontal movement only (left/right)
- **Priority System:** No diagonal movement - first input detected takes priority when both players input simultaneously
- **Movement:** Quick animation between grid positions (prioritizing responsiveness)
- **Shared Controls:** Both players control the same block collaboratively

### Game Field
- **Grid:** 3x3 movement area (9 total positions)
- **View:** Isometric 45-degree perspective
- **Direction:** Obstacles advance from left to right
- **Visibility:** 2-3 upcoming obstacles visible for planning

### Obstacles (Walls)
- **Structure:** Each wall covers the 3x3 grid with filled and empty spaces
- **Movement:** Continuous advancement from right to left
- **Speed:** Constant base speed, can accelerate via malus effects or specific months
- **Passage:** Players can only move through empty spaces
- **Timing:** Players must position before wall reaches their level
- **Collision Detection:** Tested when wall reaches the player block's position on the path
- **Collision:** Touching filled spaces breaks combo and reduces score
- **Variety:** Any combination of filled/empty spaces possible

### Collectibles System
- **Location:** Collectibles appear in empty spaces within walls
- **Choice:** Players can choose to collect or avoid them
- **Risk/Reward Strategy:** High-risk collectibles offer better score rewards
- **Forced Collection:** Sometimes only one path available, forcing collectible interaction

#### Collectible Types

**Neutral Bonuses**
- **Safe Collectibles:** Standard score boosters (coins, etc.)
- **No Drawback:** Pure score increase with no gameplay penalty

**Risk/Reward Collectibles (Malus)**
- **Score Multipliers:** Significantly increase combo value or score multiplier
- **Gameplay Penalty:** Negative effects that make the game temporarily harder
- **Voluntary Risk:** Players choose to collect for better scores despite added difficulty (named _Sabotage!_?)
- **Visual Distinction:** Different appearance from neutral bonuses (design TBD)
- **Examples of Effects:**
  - Control Inversion: Reverse movement controls temporarily
  - Perspective Rotation: Rotate view temporarily  
  - Speed Increase: Faster obstacle advancement
  - Visual Effects: Screen shake, blur, etc.

**Strategic Decision:** Conservative players can avoid malus collectibles for safer gameplay, while score-focused players will deliberately collect them to maximize points despite increased risk of combo loss. In rare cases, level design may force collection when only one path is available.

### Scoring System
- **Quarterly Structure:** Game divided into 4 quarters (Q1-Q4)
- **Quarterly Score:** Points earned during current quarter
- **Total Score:** Sum of 4 quarterly sub-scores
- **Combo Multiplier:** Consecutive successful wall passages increase multiplier within each quarter
- **Combo Reset:** Combo resets after each quarter completion
- **Shared Score:** Both players contribute to single team score
- **Real-time Display:** Quarterly score, total score, and current multiplier visible during gameplay
- **Penalty:** Failed passages reset combo and reduce score
- **Optimization:** Risk-taking with penalties can yield higher scores

### Difficulty Progression
- **Timeline:** Game represents 12 months divided into 4 quarters
- **Quarter Transitions:** Brief slowdowns between quarters for visual/thematic transitions
- **Gradual Increase:** Obstacles become more complex and frequent
- **Seasonal Difficulty:** Q4 (Oct-Dec) significantly harder (corporate rush period)
- **Learning Curve:** Q1 starts progressively for intuitive learning
- **Music Sync:** Difficulty aligns with "Come Together" intensity (nice-to-have)

## Game Flow

### Session Structure
1. **Welcome Screen:** Player name entry interface
2. **Gameplay:** 3:34 minute run through 12 months (4 quarters)
3. **Results:** Final score display and leaderboard position
4. **Quick Restart:** Minimal downtime between sessions

### Learning Integration
- **Progressive Q1:** First quarter introduces core mechanics naturally
- **Intuitive Design:** Players learn by playing rather than reading
- **Bonus/Penalty Introduction:** Early examples with low risk

### End Conditions
- **Time-based:** Game ends when "Come Together" song concludes
- **Completion:** Players can survive entire corporate year
- **Failure Recovery:** No "game over" - only score/combo loss

## Technical Requirements
- **Performance:** Smooth 60fps gameplay
- **Responsiveness:** Minimal input lag for precise coordination
- **Clarity:** High visual contrast for immediate understanding
- **Robustness:** Stable performance across different hardware
- **Accessibility:** Clear visual and audio feedback

## Competitive Elements
- **Daily Leaderboard:** Best scores throughout corporate event day
- **Team Competition:** Pairs compete against other pairs
- **Score Optimization:** Multiple strategies for high-score achievement
- **Replay Value:** Same level, different optimization approaches