# Premium Motion Design — Visual Flow Diagrams

## Navigation Link Interaction Flow

```
IDLE STATE
┌─────────────┐
│ Services    │  ← Color: --text-muted (#7A8278)
└─────────────┘     Underline: width 0
    │
    │ MOUSE ENTER
    ↓
HOVER STATE (300ms ease-snappy)
┌─────────────┐
│ Services    │  ← Color: --moss (#4A5D4E)
├─────────────┤     Underline: width 100% (expands from center)
│ ─────────── │     
└─────────────┘
    │
    │ MOUSE LEAVE
    ↓
IDLE STATE (reverse 300ms)
┌─────────────┐
│ Services    │  ← Smooth return
└─────────────┘
```

---

## Button Magnetic Hover Effect

```
IDLE STATE
      ┌─────────────┐
      │  Inquire    │  ← Position: center
      └─────────────┘     Transform: translate(0, 0)
            │
            │ MOUSE MOVE (enter hotzone)
            ↓
HOVER STATE - Magnetic Drift
      ┌─────────────┐
   ↗  │  Inquire    │  ↙  ← Follows cursor within 30px radius
      └─────────────┘     Strength: 0.3x mouse distance
    /        │        \   Damping: 0.15 (spring-like)
   /         │         \  
  *          │          * ← Mouse position
             │
             │ MOUSE LEAVE
             ↓
RETURN STATE - Spring Back (smooth)
      ┌─────────────┐
      │  Inquire    │  ← Lerp: translate(0, 0) in 300ms
      └─────────────┘     No overshoot (damped)
```

---

## Button Click Tactile Feedback

```
BEFORE CLICK (resting)
┌─────────────┐
│  Inquire    │  ← scale: 1.0
└─────────────┘

        │
        │ MOUSE DOWN
        ↓
CLICK PHASE (120ms)
┌───┐
│ I │       ← scale: 0.94 (peak contraction)
└───┘
    Box-shadow: reduced

        │
        ↓ Midway (60ms)
┌─────────┐
│ Inquire │  ← scale: 0.95

        │
        ↓ Release (120ms)
┌─────────────┐
│  Inquire    │  ← scale: 0.96 (sustains briefly)
└─────────────┘
Box-shadow: elevated

        │
        ↓ Return to hover (300ms)
┌─────────────┐
│  Inquire    │  ← Back to scale: 1.0
└─────────────┘
```

---

## Project Card 3D Tilt Effect

```
IDLE STATE (top view)
┌─────────────────┐
│   Project       │  ← flat, no rotation
│   Card          │
└─────────────────┘

        │
        │ MOUSE MOVE (hover)
        ↓
TILT STATE (perspective view)
        ╱─────╲
       ╱ Proj- ╲     ← rotateX: ±6deg (up/down)
      ╱ ect    ╲     ← rotateY: ±6deg (left/right)
     ╱         ╲    ← scale: 1.01
    ╱ Card      ╲    ← Shadow: 0 16px 40px
   ╱             ╲
  ╱ +glow overlay ╲  ← Glow follows cursor position
 ╱___________________╲

    │
    │ MOUSE LEAVE
    ↓
RESET STATE (smooth 0.3s)
┌─────────────────┐
│   Project       │  ← Back to flat, no rotation
│   Card          │     scale: 1.0
└─────────────────┘
```

---

## Scroll-Driven Reveal System

```
BEFORE VIEWPORT (above fold)
───────────────────────────────────────────────────────────
                                    ↕ Scroll (40px margin)
┌─────────────────────────────────────┐
│ Services Section                    │ ← opacity: 0
│ [Item 0]  [Item 1]  [Item 2]  [Item 3] │     translateY: +30px
│                                    │
└─────────────────────────────────────┘ ↕ Intersection threshold: 10%
───────────────────────────────────────────────────────────
                                    Viewport

        │ SCROLL DOWN
        ↓
ENTERING VIEWPORT (trigger reveal)
───────────────────────────────────────────────────────────
┌─────────────────────────────────────┐
│ Services Section                    │
│ [Item 0] [Item 1] [Item 2] [Item 3] │ ← Animation starts
│                                    │    opacity: 0 → 1
└─────────────────────────────────────┘    translateY: 30px → 0
───────────────────────────────────────────────────────────

        │ DURING ANIMATION (700ms)
        ↓
STAGGER TIMING
┌─────────────────────────────────────┐
│ Services Section                    │ ← Item 0: 0ms delay
│ ████░░░░░░░░░░░░░░░░               │ ← Item 1: 50ms delay
│ ░░░░░░░░░░░░░░░░░░░░               │ ← Item 2: 100ms delay
│ ░░░░░░░░░░░░░░░░░░░░               │ ← Item 3: 150ms delay
└─────────────────────────────────────┘
         Progress: 50%

        │ ANIMATION COMPLETE
        ↓
FINAL STATE (reveal.visible)
┌─────────────────────────────────────┐
│ Services Section                    │ ← All items visible
│ [Item 0] [Item 1] [Item 2] [Item 3] │    opacity: 1
│                                    │    translateY: 0
└─────────────────────────────────────┘
───────────────────────────────────────────────────────────
```

---

## Global Easing Curve Comparison

```
CUBIC-BEZIER VISUAL (0.25, 1, 0.5, 1) - EASE-SNAPPY
                            Peak (1.0)
                               ↑
                              ╱╲
Progress (%)                 ╱  ╲  ← Smooth power-out
                        ╱╱╱  ╱╱╱╱ ╲╲╲
                       ╱   ╱      ╲   ╲
                      ╱           ╲   ╲
                  Start ──────────────────→ End (Time)

Characteristics:
- Fast ease-out at beginning
- Smooth deceleration at end
- Feels "snappy" and responsive
- No overshoot
- Perfect for UI transitions (220-700ms range)


CUBIC-BEZIER VISUAL (0.34, 1.56, 0.64, 1) - EASE-SPRING
                            Peak (1.56)
                             ╱╲      ← Overshoot!
                            ╱  ╲
Progress (%)               ╱    ╲╱╲
                       ╱╱╱      ╱  ╲  ← Spring bounce
                      ╱        ╱    ╲  ╲
                  Start ─────────────────→ End (Time)

Characteristics:
- Elastic bounce effect
- Overshoot beyond target (156%)
- Returns smoothly to 100%
- Playful, premium feel
- Ideal for stagger delays


DAMPED LERP (0.15 coefficient) - MAGNETIC SPRING
                            Target
                               ↑
                              ╱|
Progress (%)                ╱╱|╱╲  ← Exponential approach
                         ╱╱╱ |   ╲ ╲
                        ╱   │    ╲   ╲
                    Start ───│─────────→ End (Time)
                            No overshoot
                         Smooth asymptote

Characteristics:
- Smooth acceleration toward target
- No overshoot (asymptotic approach)
- Per-frame continuous interpolation
- 60fps animation loop
- Perfect for following cursor
```

---

## Prefers Reduced Motion Decision Tree

```
                    User Agent
                        │
                        ↓
        Does user prefer reduced motion?
                   (matchMedia check)
                    /           \
                  YES            NO
                  /              \
                 ↓                ↓
            Animation            Animation
            Disabled             Enabled
                │                │
                ├─────┬─────┬────┼────┬────┐
                │     │     │    │    │    │
                ↓     ↓     ↓    ↓    ↓    ↓
              Nav   Button Card Tilt Para Reveal
              Link  Mag.   3D    llax  Stagger
              ────────────────────────────────
              Color Color  Color None  Instant
              Only  Shift  Shift  
              (no   (no    (no
              motion motion motion)
              )     )

              ✓ Full accessibility
              ✓ Users still get features (color, text)
              ✓ Motion is instantly disabled
              ✓ No impact on performance
```

---

## Interaction Timeline (Single Scroll Session)

```
TIME (seconds)
0s      ├─ Page Load
        │  └─ All sections: opacity 0, translateY +30px
        │     All buttons: ready for magnetic hover
        │
1.5s    ├─ User scrolls to Services section
        │  └─ Section enters viewport (10% threshold)
        │     ├─ Item 0: fade in + slide (0ms delay)
        │     ├─ Item 1: fade in + slide (50ms delay)
        │     ├─ Item 2: fade in + slide (100ms delay)
        │     └─ Item 3: fade in + slide (150ms delay)
        │        [700ms animation duration]
        │
2.5s    ├─ Animation complete
        │  └─ Services section fully visible
        │
3.2s    ├─ User hovers over nav link "Work"
        │  └─ Underline expands from center (300ms)
        │     Color shifts: sage → moss
        │
3.5s    ├─ User hovers over "Inquire" button
        │  └─ Magnetic drift toward cursor begins
        │     Spring-return lerp: 0.15 damping
        │     [Continuous while hovering]
        │
3.8s    ├─ User clicks "Inquire"
        │  └─ Scale contraction: 1.0 → 0.96 (120ms)
        │     Shadow pulse feedback
        │
4.0s    ├─ User moves to next section
        │  └─ Projects section enters viewport
        │     Hover on project card
        │     3D tilt begins (±6deg rotation)
        │     Shadow depth increases (16px blur)
        │
5.5s    ├─ User scrolls to Process
        │  └─ Staggered reveals trigger again
        │     Items pop in sequentially (50ms gaps)
        │
6.0s    ├─ Page fully explored
        │  └─ All animations complete
        │     Ready for next user interaction
```

---

## Performance Impact During Interaction

```
CPU/GPU USAGE TIMELINE
100% ├─────────────────────────────────────────────────
    │              ╱╲         ╱╲
 75% │             ╱  ╲       ╱  ╲     ╱╲
    │            ╱    ╲     ╱    ╲   ╱  ╲
 50% │───────────╱──────╲───╱──────╲─╱────╲─────────
    │          │       └──┘        └─┘     
 25% │    idle  │ scroll   │ hover  │ click │ idle
    │          │ reveals  │ magnetic│ tactile
  0% └─────────────────────────────────────────────────

Frame Rate
60fps ├────────────────────────────────────────────
    │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
 30fps │
    │
  0fps └────────────────────────────────────────────

Notes:
- Scroll reveals: GPU-accelerated (low CPU)
- Magnetic hover: JavaScript lerp + GPU transform
- Click feedback: Direct scale transform (no layout)
- Sustained 60fps: No dropped frames
- No CLS (Cumulative Layout Shift)
```

---

## Mobile Touch vs Desktop Mouse

```
DESKTOP (Mouse)           MOBILE (Touch)
─────────────────         ──────────────
Hover Supported           Hover Not Available
├─ Link underline         ├─ Link color change
├─ Button magnetic        ├─ Button color change
├─ Card tilt              ├─ Card color change
└─ Parallax               └─ Static position

Active/Click Available    Active/Click Available
├─ Scale feedback         ├─ Scale feedback
├─ Shadow pulse           ├─ Shadow pulse
└─ 120ms tactile          └─ 120ms tactile

Scroll Reveals            Scroll Reveals
└─ Full animation         └─ Full animation
   (700ms stagger)           (700ms stagger)

Performance
├─ Magnetic: 0.15 lerp   ├─ Touch: 60fps scroll
├─ Tilt: 3D transform    ├─ Tap-to-activate
└─ 60fps sustained        └─ 60fps sustained
```

---

## Summary: Motion Design Hierarchy

```
Premium Feel
    ↑
 5  │                              ╭─── Magnetic hover
    │                             ╱      + spring-return
 4  │                    ╭────────       (playful,
    │                   ╱               premium)
 3  │    ╭────────────
    │   ╱              Staggered reveals
 2  │  ╱               + 3D cards
    │ ╱   ╭────────────(polished)
 1  │╱   ╱             Click feedback
    └───────────────────────────────
       Standard       Enhanced      Premium
       Static         Motion        Motion
       (no animation) (smooth)      (responsive)

Your Portfolio: PREMIUM MOTION ✓
├─ Smooth responsive interactions
├─ Thoughtful easing curves
├─ Tactile feedback
├─ Accessible (prefers-reduced-motion)
└─ 60fps sustained performance
```

