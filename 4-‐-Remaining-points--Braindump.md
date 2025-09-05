# BackTrack - Remaining points/ Braindump

## Decision Required

### Gameplay Mechanics
- [ ] **Wall Generation:** Fixed vs. random patterns for all players
- [ ] **Daily Seeds:** If random, session-based seed system for fair comparison
- [ ] **Malus Effect Duration:** How long effects last (currently: minimum until end of quarter)
- [ ] **Malus Stacking:** Can multiple malus effects be active simultaneously?
- [ ] **Wall advancement speed:** Base speed value and acceleration mechanics
- [ ] **Movement animation timing:** Duration for grid position transitions
- [ ] **Input buffer:** Immediate-only vs. buffered input handling
- [ ] **Forced malus collection:** When/how often to force players through malus-only paths

### Scoring & Balance
- [ ] **Base scoring values:** Points for passages, neutral collectibles
- [ ] **Combo multiplier progression:** Mathematical formula for combo system
- [ ] **Risk/reward balance:** Optimal malus difficulty vs. score reward ratio
- [ ] **Quarterly score calculation:** Exact mechanics for quarterly accumulation

### Visual Design
- [ ] **Malus visual distinction:** How to differentiate from neutral bonuses
- [ ] **Color palettes:** Specific schemes for each month/quarter
- [ ] **Block design:** Final player character appearance
- [ ] **Visual feedback:** Active malus effect indicators

### Technical Implementation
- [ ] **Control schemes:** Final keyboard/gamepad layouts
- [ ] **API design:** Score submission and leaderboard endpoints
- [ ] **Performance optimization:** Rendering and memory management strategies
- [ ] **Browser compatibility:** Testing scope and minimum requirements

## Pistes d'Exploration (Chronological Braindump)

### Session Ideas
- **Quarterly structure:** Game separated by quarters (3 months each) with brief slowdowns between quarters
- **Score management:** Real-time centralization across multiple game stations
- **Player identification:** Name-based + optional photo capture via webcam
- **Photo integration:** Pre-game ritual and event memory creation

### Visual Style Exploration
- **3D background objects:** Items appearing in front/behind path during wall movement
- **Isometric illustration methods:** Best practices for readable 3D art
- **Corporate background elements:** Code freeze, production incidents, blocked deployments, internet outages, DDoS attacks
- **Meeting references:** Bot updates, chapter meetings, Monday briefs, "Some hands" (monthly meeting)
- **Progression elements:** Promotion committees enabling character evolution

### Advanced Mechanics (Future)
- **Dynamic obstacles:** Walls changing shape while approaching
- **Multi-layer walls:** Requiring multiple coordinated movements
- **Time pressure zones:** Areas with accelerated requirements
- **Special quarterly events:** Seasonal gameplay variations

### Technical Clarifications
- **Priority system:** First input detected takes priority (not direction-specific)
- **Quarter transitions:** Brief slowdowns, not full pauses
- **Timing calibration:** Total duration must match "Come Together" song length
- **Collision detection:** Tested when wall reaches player block position

---

*Note: Braindump section captures ideas chronologically without analysis. Decision points require concrete choices to move forward.*