# FULL STUDIO BUILDOUT - RESEARCH SESSION HANDOFF
**Date:** 2026-03-22
**Session Type:** Discovery & Research
**Purpose:** Define business model, technical requirements, and sequencing for 3-studio Warrior facility
**Next Session:** Technical implementation planning

---

## EXECUTIVE SUMMARY

**Business Model:** Rental service with Warrior as anchor tenant (80% usage) + external clients (20%)
**Current Reality:** 15.1 hrs/week Main Studio (virtual), periodic Hybrid events (3 days/week bursts), Podcast studio aspirational (daily goal)
**Buildout Philosophy:** Reuse existing equipment, minimize construction, automate what Warrior uses, human-tech for rentals

---

## THE THREE STUDIOS - PURPOSE & DIFFERENTIATION

### 1. MAIN STUDIO ("Virtual Studio")
**Purpose:** Intimate online container for weekly coaching calls via Zoom
**Why It Exists:** 
- Contains coach's energy without requiring massive space to fill
- Optimized for eye-level, close-connection framing
- Different energy than grand hybrid space
**Usage:** 15.1 hrs/week baseline (Monday-Wednesday calls)
**Operator Required:** Yes (Zoom moderation, breakout rooms, camera switching)
**Automation Potential:** HIGH (breakout automation, auto-camera switching)
**Current Pain Points:**
- Manual breakout room management (dead space between transition)
- Manual editing of dead space (music, silence, transitions)
- File management: Vimeo upload → embed → Go High Level

### 2. HYBRID STUDIO ("Grand Experience")
**Purpose:** Large in-person events (55 people) + Zoom hybrid
**Why It Exists:**
- Opulent, grand energy that fills with people
- Cannot be replicated in intimate main studio
**Usage:** Burst pattern - 3 days/week for weeks at a time, otherwise idle
**Operator Required:** YES (DJing, Zoom moderation, camera movement, lighting)
**Automation Potential:** LOW (requires human presence for DJ/emcee role)
**Key Technical Challenge:** Eye-contact camera for Tony Robbins-style connection
**Current State:** Mostly built (TVs mounted, some cameras, need 2 more PTZ cameras)

### 3. PODCAST STUDIO ("Intimate Enclosure")
**Purpose:** Small, cozy, separated space for podcast/interview recording
**Why It Exists:**
- Mental/energetic barrier from main space
- Intimate conversation aesthetic
- Views of back office for beautiful backdrop
**Usage:** Target: daily rentals
**Operator Required:** NO (idiot-proof mode) or YES (premium switching)
**Automation Potential:** VERY HIGH (static cameras, auto-record, simple workflow)
**Vision:** Walk in, press button, record 3 camera ISOs + program, files delivered

---

## KEY TECHNICAL DISCOVERIES

### Breakout Room Automation (ZoomOSC)
**Finding:** ZoomOSC Pro 4.6.0 supports full breakout automation
**Command Sequence:**
1. `/zoom/createBreakout "Room 1"`
2. `/zoom/configureBreakouts {timer} {allowChoose} {allowReturn}`
3. `/zoom/assignToBreakout {username} {roomName}`
4. `/zoom/openBreakouts`
5. `/zoom/sendToBreakout /me {roomIndex}` (assign host)

**Gap:** No "random assignment" command - requires programmatic distribution
**Solution:** Script receives participant list → randomly assigns → sends commands

### Eye-Contact Camera Options (Hybrid Studio)
**Rejection:** Periscope ($50K+ transparent OLED)
**Realistic Options:**
- **A:** Off-center camera ($500) - Garrett looks at camera, room sees profile
- **B:** Split TV array with 2" center gap ($2-3K) - Camera behind gap, true eye contact
- **C:** Large single display + side monitors ($3-4K) - 85-98" center for eye contact

**Recommendation:** Option C (large single display) - simplest, cleanest, fits "opulent" aesthetic

### HyperDeck Recording Control
**Finding:** HyperDeck supports Ethernet control (TCP port 9993) via `pyperdeck` library
**Commands:** `record`, `stop`, `play` - **NO PAUSE** (creates new files)
**Implication:** Stop/start recording creates multiple files requiring concatenation

### Non-Copyrighted Music for Working Sessions
**Sources:**
- MusicalHypnosis.com - $7-15 per track
- Tera Mangala (Bandcamp) - $14 for 7-hour collections
- TunePocket - Unlimited subscription model
**Recommendation:** Purchase isochronic tone collections matching emotional states:
- 174Hz for reflection/pain release
- Theta 6Hz for meditation
- Various Hz for different energetic needs

---

## BUSINESS MODEL CLARIFICATION

**What It Is:** Time-share facility with Warrior as anchor tenant
**Revenue Logic:** 
- Warrior pays the baseline (guaranteed income)
- External rentals are bonus revenue
- Facility must work for Warrior first, rentals second

**File Isolation Requirements (Critical):**
- Separate Vimeo/Frame.io accounts for external clients
- Separate cloud storage (no external files in Warrior's Google Drive)
- File retention policy needed
- Client deliverables: raw files vs. edited content TBD

**Staffing Model:**
- Warrior events: You or trained tech (high complexity)
- Rentals: 
  - Main/Hybrid: Tech required (current system)
  - Podcast: Idiot-proof mode (no tech) OR premium mode (tech included)

**Pricing:** Hourly rate TBD (market research needed)

---

## OPERATIONAL REALITY CHECKS

### Soundproofing
**Current State:** Moderate isolation tested (webinar + hybrid event simultaneously, minimal interference)
**Music Disturbance:** Will bleed between spaces (not tested with music)
**Proposed Solution:** Drop curtain on sliding rack ($5-10K)
**Reality:** Mass-loaded vinyl achieves only 15-20 dB reduction - music at 85dB = 65dB on other side (still audible)
**Constraint:** Cannot do construction (wall drilling, resilient channel, double drywall)
**Implication:** Only 2 studios can run simultaneously - Main + Podcast OK, Hybrid + anything = conflict

### Equipment Status
**What We Have:**
- 5 CR-N500 cameras (3 white, 2 black)
- Full Skaarhoj control system
- ATEM Constellation + HyperDeck
- X32 audio + Waves Server
- Ubiquiti network infrastructure
- TVs for Hybrid Studio (mostly mounted)

**What We Need:**
- Hybrid Studio: 2 more PTZ cameras (medium priority)
- Main Studio: 2-3 fixed zoom cameras (lower priority than hybrid)
- Podcast Studio: Static 3-camera setup + acoustic treatment

---

## AUTOMATION OPPORTUNITIES (Prioritized)

### HIGH IMPACT / LOW COMPLEXITY
1. **Breakout Room Automation**
   - Skaarhoj button triggers ZoomOSC sequence
   - Random participant assignment
   - Auto-assign host to room
   - Eliminates 30-60 seconds dead space

2. **Recording Workflow**
   - HyperDeck control via Skaarhoj (start/stop)
   - Auto-file naming with timestamps
   - Local ISO recording for Podcast Studio

3. **Podcast Studio "Idiot-Proof" Mode**
   - One-button record (all 3 cameras + program)
   - Auto-focus enabled
   - Confidence monitor showing all angles
   - Files auto-organized to client folder

### MEDIUM IMPACT / MEDIUM COMPLEXITY
4. **Camera Switching Automation**
   - Who's-speaking detection (audio threshold)
   - Auto-cut to active speaker
   - Reduces operator attention requirement

5. **File Delivery Pipeline**
   - Auto-upload to client-specific storage
   - Separate workflows for Warrior vs. external
   - Notification on completion

### LOWER PRIORITY (Complex / Low ROI)
6. **Auto-Editing**
   - Silence removal
   - Dead space detection
   - Music handling

---

## BUILDOUT SEQUENCING (Dead-End Avoidance)

**PHASE 1: Main Studio Lock-Down (Weeks 1-2)**
- Document current configuration completely
- Establish as "never moves" baseline
- Optimize automation for 15.1 hrs/week usage
- Test breakout room automation
- Create idiot-proof presets

**PHASE 2: Hybrid Studio Completion (Weeks 3-6)**
- Install 2 additional PTZ cameras
- Configure Skaarhoj for Hybrid (device index 2)
- Implement eye-contact camera solution
- Test full event workflow

**PHASE 3: Podcast Studio MVP (Weeks 7-10)**
- 3 static cameras with auto-focus
- One-button record workflow
- Basic acoustic treatment
- Test with 5 external clients before expanding

**PHASE 4: Rental Systems (Weeks 11+)**
- File isolation workflows
- Client onboarding documentation
- Pricing model validation
- Tech staffing plan

---

## CRITICAL OPEN QUESTIONS

1. **GitHub Repository:** Need username to create "Warrior Tech Solutions 3 Studio Build Out"
2. **Eye-Contact Camera:** Choose Option A, B, or C for Hybrid Studio
3. **Breakout Automation:** Build ZoomOSC script or use existing tools?
4. **Music Licensing:** Purchase royalty-free collections or generate custom?
5. **Soundproofing Reality:** Accept 2-studio limit or invest in real isolation?
6. **Staffing:** Hire techs or keep it founder-operated initially?
7. **Pricing:** What's the Miami market rate for podcast studios?
8. **File Workflow:** Raw files only or offer editing services?

---

## TECHNICAL REQUIREMENTS SUMMARY

### For Breakout Automation:
- ZoomOSC Pro license (already have)
- Python/Node.js script for random assignment
- Skaarhoj integration (OSC command triggering)
- Testing with live calls

### For Podcast "Idiot-Proof" Mode:
- HyperDeck Ethernet control
- Static camera positions with auto-focus
- One-button Skaarhoj or Stream Deck
- Local file management system

### For Camera Switching Automation:
- Audio level detection (X32 output analysis)
- Skaarhoj preset triggering
- Threshold tuning for different mics

### For File Isolation:
- Separate Vimeo account for rentals
- Client-specific folder structures
- Automated upload/separation logic

---

## CONTEXT LINKS

**Previous Sessions:**
- Post-Production Pipeline: `/MEMORY/WORK/2026-02-22-post-production-pipeline/`
- Pipeline Documentation: `/MEMORY/WORK/2026-03-02-pipeline-documentation/`
- Studio Project: `/USER/PROJECTS/studio-project/`

**Equipment Inventory:**
- Full list in: `/MEMORY/projects/full-studio-buildout/PRD-20260305-full-studio-buildout.md`
- 9 PTZ cameras total (5 CR-N500, 2 CR-N300, 1 Panasonic, 1 Marshall)
- Complete Skaarhoj system (Rack Fly Trio, Fusion Live, Mini Fly)
- Audio: X32 Rack, Waves Server, 8 wireless channels

**Current Automation:**
- Project Alpha (v3.0): Autonomous video pipeline
- T7 drive deployment tested and working
- Vimeo API + Slack integration functional

---

## NEXT SESSION FOCUS

**Options for next research session:**

**A. Technical Deep-Dive: Breakout Automation**
- ZoomOSC command sequencing
- Skaarhoj integration architecture
- Random assignment algorithm
- Testing protocol

**B. Technical Deep-Dive: Podcast "Idiot-Proof" Mode**
- One-button workflow design
- HyperDeck control implementation
- Auto-focus configuration
- File delivery system

**C. Business Model: Rental Operations**
- Pricing research
- File isolation workflows
- Client onboarding process
- Tech staffing plan

**D. Eye-Contact Camera Engineering**
- Large display research (85-98" options)
- Camera positioning analysis
- Cost-benefit by option
- Integration with existing ATEM

---

## NOTES FOR NEXT SESSION

**User Context:**
- Sylvan, Head Broadcasting Engineer at Warrior HQ
- Miami, Florida location
- 4 years coding + CS degree
- Expert in Skaarhoj, video routing, live production
- Values: modularity, freedom, specificity, efficiency
- Working style: Wed/Thu/Fri 10am-4pm
- Personality: Results-driven, engaging, concise

**Constraints to Remember:**
- Cannot do major construction (no wall drilling, resilient channel)
- Budget: $47-75K for full buildout
- Must reuse existing equipment where possible
- Warrior is anchor tenant, rentals are bonus
- Only 2 studios can run simultaneously (acoustic limits)

**Success Criteria for Buildout:**
1. Warrior's 15.1 hrs/week is frictionless
2. Hybrid events require minimal setup
3. Podcast studio can run untrained
4. External rentals are operationally viable
5. No dead-end technical decisions

---

**Created by:** Markiplier (AI Sparring Partner)
**Session Duration:** Research phase - no execution
**Status:** Ready for implementation planning phase
