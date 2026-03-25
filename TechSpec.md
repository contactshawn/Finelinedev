# FLD Website — Technical Specification

---

## 1. COMPONENT INVENTORY

### shadcn/ui Components (Built-in)
| Component | Purpose | Customization Needed |
|-----------|---------|---------------------|
| Button | CTAs throughout | Custom purple gradient, pill shape |
| Card | Case study cards | Glassmorphism styling |
| Badge | Service tags | Border-only style, small text |
| Separator | Visual dividers | Subtle white opacity |

### Custom Components
| Component | Purpose | Location |
|-----------|---------|----------|
| LensReveal | Hero mouse-tracking effect | `components/LensReveal.tsx` |
| AuroraBackground | Animated gradient background | `components/AuroraBackground.tsx` |
| GlassCard | Glassmorphism card wrapper | `components/GlassCard.tsx` |
| AnimatedCounter | Stats counter animation | `components/AnimatedCounter.tsx` |
| ServiceItem | Service row with hover effects | `components/ServiceItem.tsx` |
| CaseStudyCard | Case study with flip animation | `components/CaseStudyCard.tsx` |
| ScrollReveal | Wrapper for scroll animations | `components/ScrollReveal.tsx` |
| CustomCursor | Custom cursor effect | `components/CustomCursor.tsx` |

### Section Components
| Section | Component File |
|---------|---------------|
| Navigation | `sections/Navigation.tsx` |
| Hero | `sections/Hero.tsx` |
| TrustBar | `sections/TrustBar.tsx` |
| WhyPartner | `sections/WhyPartner.tsx` |
| Services | `sections/Services.tsx` |
| CaseStudies | `sections/CaseStudies.tsx` |
| FinalCTA | `sections/FinalCTA.tsx` |
| Footer | `sections/Footer.tsx` |

---

## 2. ANIMATION IMPLEMENTATION TABLE

| Animation | Library | Implementation Approach | Complexity |
|-----------|---------|------------------------|------------|
| Hero lens tracking | GSAP + React | `gsap.quickTo()` for smooth mouse follow, CSS clip-path for circular mask | High |
| Hero text reveal | GSAP SplitText | Character/word stagger animation on load | Medium |
| Stats stagger in | GSAP ScrollTrigger | `stagger: 0.1` with opacity/translateY/blur | Low |
| Text reveal up | GSAP ScrollTrigger | Single element fade + slide up | Low |
| Service item slide | GSAP ScrollTrigger | `stagger: 0.15` with translateX from left | Medium |
| Service hover glow | CSS + Framer Motion | CSS gradient + border-left transition | Low |
| Case study card flip | GSAP ScrollTrigger | `rotateX` from 20deg to 0, translateY | High |
| CTA items fade | GSAP ScrollTrigger | Staggered fade up animation | Low |
| Aurora background | CSS Keyframes | Multiple radial gradient divs with rotation | Medium |
| Custom cursor | React + CSS | Mouse position tracking, blend-mode difference | Low |
| Nav underline | CSS | `scaleX` transform on hover | Low |
| Button hover | CSS | Scale + brightness transition | Low |
| Smooth scroll | Lenis | Global smooth scrolling wrapper | Low |

---

## 3. ANIMATION LIBRARY CHOICES

### Primary: GSAP + ScrollTrigger
**Rationale**: 
- Best performance for complex scroll-linked animations
- ScrollTrigger provides precise control over animation timelines
- SplitText for character-level text animations
- Flip plugin for layout transitions

**Installation**:
```bash
npm install gsap @gsap/react
```

### Secondary: Framer Motion
**Rationale**:
- Excellent for React component-level animations
- Simple hover/tap animations
- AnimatePresence for mount/unmount

**Installation**:
```bash
npm install framer-motion
```

### Smooth Scroll: Lenis
**Rationale**:
- Lightweight smooth scrolling
- Works seamlessly with GSAP ScrollTrigger
- Better performance than native scroll

**Installation**:
```bash
npm install lenis
```

---

## 4. PROJECT FILE STRUCTURE

```
/mnt/okcomputer/output/app/
├── public/
│   ├── images/
│   │   ├── hero-bg.jpg
│   │   ├── case-1.jpg
│   │   ├── case-2.jpg
│   │   └── case-3.jpg
│   └── fonts/
│       └── (if needed)
├── src/
│   ├── components/
│   │   ├── ui/              # shadcn components
│   │   ├── LensReveal.tsx
│   │   ├── AuroraBackground.tsx
│   │   ├── GlassCard.tsx
│   │   ├── AnimatedCounter.tsx
│   │   ├── ServiceItem.tsx
│   │   ├── CaseStudyCard.tsx
│   │   ├── ScrollReveal.tsx
│   │   └── CustomCursor.tsx
│   ├── sections/
│   │   ├── Navigation.tsx
│   │   ├── Hero.tsx
│   │   ├── TrustBar.tsx
│   │   ├── WhyPartner.tsx
│   │   ├── Services.tsx
│   │   ├── CaseStudies.tsx
│   │   ├── FinalCTA.tsx
│   │   └── Footer.tsx
│   ├── hooks/
│   │   ├── useMousePosition.ts
│   │   ├── useSmoothScroll.ts
│   │   └── useScrollProgress.ts
│   ├── lib/
│   │   └── utils.ts
│   ├── styles/
│   │   └── globals.css
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── tailwind.config.js
├── vite.config.ts
└── package.json
```

---

## 5. DEPENDENCIES

### Core (Already installed via template)
- react
- react-dom
- typescript
- vite
- tailwindcss
- @radix-ui/* (via shadcn)
- lucide-react
- class-variance-authority
- clsx
- tailwind-merge

### Animation (To install)
```bash
npm install gsap @gsap/react framer-motion lenis
```

### Fonts
- Inter (via Google Fonts CDN)
- Geist (already included in template)

---

## 6. KEY IMPLEMENTATION DETAILS

### 6.1 Lens Reveal Effect

```typescript
// hooks/useMousePosition.ts
export const useMousePosition = () => {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };
    window.addEventListener('mousemove', handleMouseMove);
    return () => window.removeEventListener('mousemove', handleMouseMove);
  }, []);
  
  return position;
};
```

```typescript
// components/LensReveal.tsx
// - Full viewport container
// - Blurred background image (CSS filter)
// - Circular lens div with sharp image inside
// - GSAP quickTo for smooth following
```

### 6.2 Aurora Background

```css
/* CSS Keyframes for aurora effect */
@keyframes aurora-1 {
  0% { transform: rotate(0deg) scale(1) translate(0, 0); }
  50% { transform: rotate(180deg) scale(1.2) translate(50px, -50px); }
  100% { transform: rotate(360deg) scale(1) translate(0, 0); }
}

.aurora-blob {
  position: absolute;
  width: 800px;
  height: 800px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(124,58,180,0.4) 0%, transparent 70%);
  animation: aurora-1 20s infinite linear;
}
```

### 6.3 Scroll Reveal Animation

```typescript
// components/ScrollReveal.tsx
// Uses GSAP ScrollTrigger
// Props: children, delay, direction, duration
// Wraps children and applies entrance animation
```

### 6.4 Glassmorphism Card

```typescript
// components/GlassCard.tsx
// Props: children, className
// Styles: bg-black/60, backdrop-blur-xl, border border-white/10
```

---

## 7. TAILWIND CONFIG EXTENSIONS

```javascript
// tailwind.config.js additions
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#7C3AED',
        'primary-light': '#A855F7',
        background: '#050505',
        surface: '#0A0A0A',
        'text-secondary': '#A1A1AA',
      },
      fontFamily: {
        sans: ['Inter', 'Geist', 'sans-serif'],
      },
      animation: {
        'aurora-1': 'aurora-1 20s linear infinite',
        'aurora-2': 'aurora-2 15s linear infinite reverse',
        'aurora-3': 'aurora-3 25s linear infinite',
      },
      keyframes: {
        'aurora-1': {
          '0%, 100%': { transform: 'rotate(0deg) scale(1)' },
          '50%': { transform: 'rotate(180deg) scale(1.2)' },
        },
        // ... more keyframes
      },
    },
  },
};
```

---

## 8. PERFORMANCE OPTIMIZATIONS

1. **Images**: Use WebP format, lazy loading
2. **Animations**: 
   - Use `transform` and `opacity` only
   - Add `will-change` to animated elements
   - Use `contain: layout style paint` where possible
3. **Lens Effect**:
   - Use `translate3d` for GPU acceleration
   - Throttle to requestAnimationFrame
   - Use compressed background image
4. **Fonts**: Preload critical fonts
5. **Code Splitting**: Lazy load below-fold sections

---

## 9. ACCESSIBILITY

1. **Reduced Motion**: Respect `prefers-reduced-motion`
2. **Focus States**: Visible focus indicators
3. **Color Contrast**: WCAG 4.5:1 for text
4. **Semantic HTML**: Proper heading hierarchy
5. **Alt Text**: All images have descriptive alt text

---

## 10. BUILD CHECKLIST

- [ ] All sections render correctly
- [ ] Hero lens tracks mouse smoothly
- [ ] All scroll animations trigger correctly
- [ ] Hover effects work on all interactive elements
- [ ] Mobile responsive (lens disabled)
- [ ] Custom cursor works (desktop only)
- [ ] Aurora animation runs smoothly
- [ ] No console errors
- [ ] Performance audit passes (Lighthouse 90+)
- [ ] All images optimized and loading