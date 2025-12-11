# Nathani Decorators - Design Style Guide

## Design Philosophy

### Color Palette
- **Primary Colors**: Deep Royal Blue (#1e3a8a), Warm Gold (#f59e0b), Cream White (#fef7ed)
- **Accent Colors**: Soft Rose (#fecdd3), Sage Green (#84cc16), Rich Maroon (#7c2d12)
- **Neutral Base**: Warm Gray (#6b7280), Pure White (#ffffff)
- **Text Colors**: Charcoal (#374151) for body text, ensuring 4.5:1 contrast ratio

### Typography
- **Display Font**: "Playfair Display" - Elegant serif for headings and hero text
- **Body Font**: "Inter" - Clean, modern sans-serif for readability
- **Accent Font**: "Dancing Script" - Script font for decorative elements
- **Font Hierarchy**: 
  - Hero: 4rem (64px) bold
  - H1: 3rem (48px) bold
  - H2: 2.25rem (36px) semibold
  - H3: 1.875rem (30px) medium
  - Body: 1rem (16px) regular
  - Small: 0.875rem (14px) regular

### Visual Language
- **Aesthetic**: Luxury event planning with traditional Indian hospitality
- **Mood**: Celebratory, elegant, trustworthy, and professionally crafted
- **Style**: Modern sophistication meets cultural richness
- **Imagery**: High-quality photography with warm, golden hour lighting

## Visual Effects & Animations

### Core Libraries Used
1. **Anime.js** - Smooth element animations and transitions
2. **Pixi.js** - Particle effects and interactive backgrounds
3. **ECharts.js** - Service statistics visualization
4. **Splide.js** - Image carousels and galleries
5. **Matter.js** - Physics-based floating elements
6. **p5.js** - Creative coding for decorative elements
7. **Shader-park** - Background visual effects

### Animation Specifications

#### Text Effects
- **Hero Title**: Gradient color cycling with gold highlights
- **Section Headings**: Split-by-letter stagger animation on scroll
- **Service Names**: Character shuffle effect on hover
- **Contact Info**: Glow pulse animation for emphasis

#### Image Effects
- **Service Cards**: 3D tilt on hover with depth shadow
- **Gallery Images**: Ken Burns pan/zoom effect
- **Hero Image**: Subtle parallax movement on scroll
- **Category Images**: Circular mask reveal animation

#### Background Effects
- **Hero Section**: Aurora gradient flow with golden particles
- **Service Sections**: Subtle geometric pattern overlay
- **Gallery**: Floating light orbs with physics simulation
- **Contact**: Warm gradient with subtle texture

### Interactive Elements

#### Buttons & Links
- **Primary Buttons**: Gradient background with hover glow expansion
- **Secondary Buttons**: Outline to fill animation with color shift
- **Navigation**: Smooth underline slide-in effect
- **Service Cards**: Lift with shadow expansion and slight rotation

#### Floating WhatsApp Icon
- **Design**: Circular button with WhatsApp green (#25D366)
- **Animation**: Gentle floating motion with pulse effect
- **Hover**: Scale up with shadow expansion
- **Position**: Fixed bottom-right, 20px margin

#### Mobile Menu
- **Trigger**: Hamburger to X animation
- **Panel**: Slide-in from right with backdrop blur
- **Links**: Stagger fade-in with slide-up animation
- **Background**: Semi-transparent overlay with blur effect

### Scroll Motion Effects

#### Reveal Animations
- **Trigger**: Element enters top 50% of viewport
- **Duration**: 300ms with ease-out timing
- **Movement**: TranslateY(30px) to TranslateY(0)
- **Opacity**: 0 to 1
- **Stagger**: 100ms delay between elements

#### Parallax Elements
- **Hero Background**: -5% translateY on scroll
- **Section Decorations**: ±3% translateY for depth
- **Floating Elements**: Physics-based movement with Matter.js

### 3D Effects

#### Card Hover Transformations
- **Rotation**: ±5 degrees on X and Y axis
- **Scale**: 1.05x with smooth transition
- **Shadow**: Dynamic shadow that follows cursor
- **Perspective**: 1000px for realistic depth

#### Image Gallery Transitions
- **Modal Open**: Scale from thumbnail to full size
- **Navigation**: Slide transitions with 3D rotation
- **Close**: Shrink back to thumbnail position

### Color Cycling Effects

#### Gradient Animations
- **Hero Text**: Gold to rose gold color transition
- **Service Icons**: Multi-color cycle on hover
- **Background Gradients**: Subtle hue rotation
- **Button States**: Color morphing on interaction

### Particle Systems

#### Background Particles
- **Type**: Golden light particles with glow
- **Movement**: Slow upward drift with slight horizontal sway
- **Interaction**: Mouse proximity creates ripple effects
- **Density**: Sparse for elegance, dense for celebration

#### Decorative Elements
- **Floating Petals**: Occasional marigold petals in wedding sections
- **Light Orbs**: Soft glowing spheres in service areas
- **Sparkles**: Subtle shimmer effects on hover states

## Layout & Composition

### Grid System
- **Desktop**: 12-column grid with 24px gutters
- **Tablet**: 8-column grid with 20px gutters  
- **Mobile**: 4-column grid with 16px gutters
- **Max Width**: 1200px container with centered alignment

### Spacing Scale
- **XS**: 4px - Fine details
- **SM**: 8px - Tight spacing
- **MD**: 16px - Standard spacing
- **LG**: 24px - Section spacing
- **XL**: 48px - Major section breaks
- **XXL**: 96px - Hero section padding

### Responsive Breakpoints
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px - 1440px
- **Large**: 1440px+

## Component Styling

### Navigation Bar
- **Height**: 80px with transparent background
- **Logo**: Left-aligned with custom typography
- **Menu**: Right-aligned with hover effects
- **Mobile**: Hamburger menu with full-screen overlay

### Hero Section
- **Height**: 100vh with background image
- **Content**: Centered with animated text overlay
- **CTA**: Prominent button with glow effect
- **Scroll Indicator**: Subtle bounce animation

### Service Cards
- **Layout**: Grid with 3 columns on desktop
- **Image**: 16:9 aspect ratio with overlay
- **Content**: Title, description, and CTA button
- **Hover**: 3D tilt with shadow expansion

### Gallery
- **Layout**: Masonry grid with varying image sizes
- **Modal**: Full-screen with navigation arrows
- **Captions**: Overlay with service information
- **Transitions**: Smooth zoom and fade effects

### Contact Section
- **Layout**: Split design with map and form
- **Map**: Interactive with custom markers
- **Form**: Floating labels with validation
- **Info**: Contact details with animated icons

This design system ensures a cohesive, professional, and visually stunning website that perfectly represents Nathani Decorators' luxury tent house services while maintaining excellent usability across all devices.