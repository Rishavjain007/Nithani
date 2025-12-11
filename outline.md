# Nathani Decorators - Project Outline

## File Structure

```
/mnt/okcomputer/output/
├── index.html              # Main landing page
├── services.html           # Service categories and details
├── gallery.html           # Portfolio showcase
├── contact.html           # Contact information and form
├── main.js               # Core JavaScript functionality
├── resources/            # Images and media assets
│   ├── hero-image.png    # Generated hero image
│   ├── wedding-1.jpg     # Wedding decoration images
│   ├── wedding-2.jpg
│   ├── wedding-3.jpg
│   ├── birthday-1.jpg    # Birthday party images
│   ├── birthday-2.jpg
│   ├── corporate-1.jpg   # Corporate event images
│   ├── corporate-2.jpg
│   ├── traditional-1.jpg # Traditional/religious images
│   ├── traditional-2.jpg
│   └── ...              # Additional service images
├── interaction.md        # Interaction design document
├── design.md            # Design style guide
└── outline.md           # This project outline
```

## Page Structure & Content

### 1. index.html - Main Landing Page

#### Header Section
- **Navigation Bar**: Logo, menu items (Home, Services, Gallery, Contact)
- **Floating WhatsApp Icon**: Fixed position with click-to-chat

#### Hero Section
- **Background**: Generated hero image with luxury tent setup
- **Animated Heading**: "Nathani Decorators - Creating Magical Moments"
- **Subheading**: "Premium Tent House & Event Decoration Services in Jaipur"
- **CTA Button**: "Explore Our Services" → links to services.html
- **Scroll Indicator**: Animated down arrow

#### About Section
- **Company Introduction**: 15+ years experience, family business
- **Key Highlights**: Professional team, quality materials, timely service
- **Statistics Counter**: 500+ events, 1000+ happy clients, 15+ years experience

#### Services Preview
- **Service Categories Grid**: 
  - Wedding Decorations (with mandap/stage image)
  - Birthday Parties (with balloon theme image)
  - Corporate Events (with professional setup image)
  - Religious Functions (with traditional decor image)
- **Hover Effects**: 3D tilt with service details overlay
- **View All Button**: Links to services.html

#### Why Choose Us
- **Key Features**: 
  - 24/7 Service Availability
  - Custom Decoration Packages
  - Professional Team
  - Quality Assurance
- **Visual Icons**: Animated icons with hover effects

#### Contact Preview
- **Quick Contact**: Phone number, address, hours
- **CTA**: "Get Quote" button → links to contact.html

#### Footer
- **Business Info**: Name, address, phone, email
- **Hours**: Open 24 hours
- **Copyright**: © 2025 Nathani Decorators

### 2. services.html - Service Categories

#### Header
- Same navigation as index.html
- **Page Title**: "Our Services - Nathani Decorators"

#### Services Overview
- **Hero Banner**: Collage of different service images
- **Introduction**: Detailed service offerings description

#### Service Categories (Detailed)

##### Wedding Decorations
- **Subcategories**:
  - Mandap Decoration (traditional & modern)
  - Stage Setup with lighting
  - Floral Arrangements
  - Entrance Decorations
  - Reception Setup
- **Image Gallery**: 6+ wedding decoration images
- **Pricing**: Starting from ₹25,000
- **Features**: Custom themes, premium flowers, professional lighting

##### Birthday Parties
- **Subcategories**:
  - Theme-based Decorations
  - Balloon Arrangements
  - Cake Table Setup
  - Kids' Play Area
  - Photo Booth Setup
- **Image Gallery**: 4+ birthday party images
- **Pricing**: Starting from ₹8,000
- **Features**: Age-appropriate themes, colorful setups, entertainment options

##### Corporate Events
- **Subcategories**:
  - Conference Setup
  - Product Launch Decor
  - Award Ceremony Stage
  - Exhibition Stalls
  - Branding Displays
- **Image Gallery**: 4+ corporate event images
- **Pricing**: Starting from ₹15,000
- **Features**: Professional ambiance, branding integration, AV setup

##### Religious Functions
- **Subcategories**:
  - Temple Decorations
  - Festival Celebrations
  - Community Events
  - Traditional Mandaps
  - Cultural Programs
- **Image Gallery**: 4+ traditional decoration images
- **Pricing**: Starting from ₹12,000
- **Features**: Traditional elements, cultural authenticity, auspicious designs

#### Additional Services
- **Lighting Solutions**: LED setups, fairy lights, spotlights
- **Floral Services**: Fresh flowers, artificial arrangements, garlands
- **Furniture Rental**: Chairs, tables, stages, sofas
- **Sound Systems**: Professional audio equipment
- **Catering Setup**: Food station decorations

#### Booking Process
- **Step 1**: Consultation and requirement gathering
- **Step 2**: Design proposal and quotation
- **Step 3**: Confirmation and advance payment
- **Step 4**: Setup and execution
- **Step 5**: Event completion and feedback

### 3. gallery.html - Portfolio Showcase

#### Header
- Same navigation structure
- **Page Title**: "Our Gallery - Nathani Decorators"

#### Gallery Hero
- **Background**: Slideshow of best work images
- **Heading**: "Our Portfolio"
- **Description**: "Explore our stunning decoration setups"

#### Interactive Gallery
- **Filter Buttons**: All, Weddings, Birthdays, Corporate, Traditional
- **Masonry Grid**: Mixed image sizes for visual interest
- **Image Modal**: Full-screen view with navigation
- **Image Details**: Service type, event date, client feedback

#### Featured Projects
- **Case Studies**: 3-4 major events with detailed descriptions
- **Before/After**: Transformation showcases
- **Client Testimonials**: Reviews with star ratings

#### Video Gallery
- **Event Videos**: Short clips of decoration setups
- **Time-lapse**: Setup process videos
- **Client Reactions**: Happy moments capture

### 4. contact.html - Contact Information

#### Header
- Same navigation structure
- **Page Title**: "Contact Us - Nathani Decorators"

#### Contact Hero
- **Background**: Image of team or office
- **Heading**: "Get In Touch"
- **Subtitle**: "Let's Create Something Beautiful Together"

#### Contact Information
- **Business Name**: Nathani Decorators
- **Address**: Lane Number 5, near Rr mart, Rani Sati Nagar, Nirman Nagar, Brijlalpura, Jaipur, Rajasthan 302019
- **Phone**: 073405 06208
- **Hours**: Open 24 hours
- **Email**: nathani.decorators@example.com

#### Interactive Map
- **Location**: Embedded Google Maps
- **Marker**: Business location with custom icon
- **Directions**: Click for directions link

#### Contact Form
- **Fields**: 
  - Name (required)
  - Phone (required)
  - Email
  - Event Type (dropdown)
  - Event Date
  - Guest Count
  - Location
  - Message/Requirements
- **Features**: 
  - Form validation
  - Floating labels
  - Success/error messages
  - WhatsApp integration option

#### Quick Quote
- **Service Selection**: Checkboxes for services needed
- **Budget Range**: Slider or dropdown
- **Timeline**: Urgency selection
- **Submit**: Instant quote estimation

#### FAQ Section
- **Common Questions**: 
  - What's included in decoration packages?
  - How far in advance should I book?
  - Do you provide setup and teardown?
  - What's your cancellation policy?
  - Do you work outside Jaipur?

## JavaScript Functionality (main.js)

### Core Features
1. **Navigation**: Smooth scrolling, mobile menu toggle
2. **Animations**: Scroll-triggered animations using Anime.js
3. **Image Gallery**: Modal functionality with keyboard navigation
4. **Form Handling**: Validation and submission
5. **WhatsApp Integration**: Click-to-chat functionality
6. **Map Integration**: Interactive map with markers
7. **Responsive Design**: Mobile-specific interactions

### Animation Systems
- **Scroll Reveal**: Elements animate when entering viewport
- **Hover Effects**: 3D transforms and color transitions
- **Loading States**: Skeleton screens and progress indicators
- **Particle Effects**: Background decorations using Pixi.js

### Interactive Components
- **Service Cards**: Hover with detailed information
- **Image Gallery**: Lightbox with swipe navigation
- **Contact Form**: Real-time validation and feedback
- **Filter System**: Gallery filtering with smooth transitions

## Content Strategy

### SEO Optimization
- **Keywords**: "tent house Jaipur", "wedding decoration", "event planners"
- **Meta Tags**: Descriptive titles and descriptions
- **Alt Text**: Descriptive image alternatives
- **Schema Markup**: Business and service structured data

### Mobile Optimization
- **Responsive Design**: Mobile-first approach
- **Touch Interactions**: Swipe gestures for gallery
- **Performance**: Optimized images and lazy loading
- **Accessibility**: Proper contrast and font sizes

### Performance Metrics
- **Page Speed**: <3 seconds load time
- **Image Optimization**: WebP format with fallbacks
- **Code Splitting**: Critical CSS inlined
- **Caching**: Browser caching for static assets

This comprehensive outline ensures a professional, feature-rich website that showcases Nathani Decorators' services effectively while providing excellent user experience across all devices.