# AI Healthcare Assistant - Design Guidelines

## Design Approach
**Hybrid System**: Material Design foundation adapted for healthcare context, drawing inspiration from MyFitnessPal's data clarity and Calm's trustworthy aesthetics. Optimized for low-bandwidth mobile environments.

## Typography System
**Font Family**: Inter (Google Fonts) - single family for performance
- Display: 32px/bold (patient names, dashboard headers)
- H1: 24px/semibold (page titles)
- H2: 20px/semibold (section headers)
- H3: 16px/medium (card headers, metric labels)
- Body: 16px/regular (primary content, chat messages)
- Small: 14px/regular (timestamps, secondary info)
- Caption: 12px/regular (helper text, legal)

## Layout System
**Spacing Scale**: Use Tailwind units 2, 4, 6, 8, 12, 16, 24 only
- Component padding: p-4 (mobile), p-6 (desktop)
- Section spacing: py-8 (mobile), py-12 (desktop)
- Card gaps: gap-4
- Form field spacing: space-y-6

**Container Strategy**:
- Mobile app screens: max-w-md mx-auto (390px)
- Dashboard: max-w-7xl mx-auto
- Reading content: max-w-2xl

## Component Library

### Navigation
**Mobile App**: Bottom tab bar (4 icons max) - Home, Track, Chat, Profile
**Admin Dashboard**: Left sidebar navigation (collapsed on tablet)

### Cards & Containers
- **Health Metric Cards**: Rounded corners (rounded-lg), subtle shadow, large numbers (32px/bold), trend indicators (↑↓ with 16px)
- **Daily Summary Cards**: White background, 16px padding, stacked metrics with dividers
- **Chat Bubbles**: User (right-aligned, rounded-2xl), AI (left-aligned, rounded-2xl), 12px padding, max 75% width

### Forms & Input
- **Input Fields**: Single line border-bottom style (not boxes), 48px height for touch targets, floating labels
- **Buttons**: Primary (full rounded-full, 48px height), Secondary (rounded-full outline), Icon-only (rounded-full, 40px)
- **Photo Upload**: Large dashed border upload zone (min 200px height), thumbnail grid preview (grid-cols-3 gap-2)

### Data Visualization
- **Progress Rings**: Simple SVG circles (no heavy libraries), 120px diameter for primary metrics
- **Line Charts**: Minimal axis lines, single data series, 7-day default view
- **Status Badges**: Small pills (rounded-full, 6px padding horizontal), icon + text

### Overlays
- **Bottom Sheets**: Slide-up modals for mobile actions (rounded-t-3xl)
- **Alerts**: Toast-style notifications (top-center, auto-dismiss, rounded-lg)

## Page Structures

### Landing Page (Marketing Site)
**Hero Section**: (80vh) Full-width background image showing diverse patients using mobile phones in healthcare settings. Centered headline + subheadline + dual CTAs (Download App / Healthcare Provider Login). Blurred button backgrounds (backdrop-blur-md).

**Sections** (5 total):
1. **Features Grid**: 3-column (lg), 2-column (md), 1-column (mobile) - Icon + Title + Description for multi-channel access, AI coaching, meal tracking
2. **How It Works**: Alternating image-text blocks (3 steps), images show app screenshots
3. **For Healthcare Providers**: Admin dashboard preview image, capability list
4. **Trust Section**: 4-column stats (patients helped, accuracy rate, response time, languages), testimonial cards (2-column)
5. **CTA Section**: Dark background section with newsletter signup + app store badges + contact info

**Footer**: 3-column - About/Contact, Features/Resources, Legal/Social

### Mobile App Screens

**Home Dashboard**: 
- Header: Greeting + notification icon
- Hero metric card: Primary health score (large circular progress)
- Quick action buttons (grid-cols-2, gap-4): Log Meal, Record Symptoms, Chat Now, View Trends
- Recent activity feed: Timeline-style list

**Symptom Tracker**:
- Body diagram (simple illustration) for pain point selection
- Intensity slider (1-10)
- Duration picker
- Notes textarea
- Submit button (sticky bottom)

**Meal Logger**:
- Camera capture button (primary, centered)
- Photo grid (recent meals, grid-cols-3)
- Manual entry link
- Nutrition insights cards

**Chat Interface**:
- Fixed header: AI Health Coach title + status
- Scrollable message area
- Input bar (sticky bottom): Text input + send icon + attachment icon

**Weekly Summary**:
- Date range header
- Metric cards (grid-cols-2): Steps, Meals logged, Symptoms tracked, Chat sessions
- Trend graphs (stacked vertically)
- Recommendations list
- Share/Download buttons

### Admin Dashboard

**Layout**: Sidebar (240px) + Main content area

**Overview Page**:
- KPI row (grid-cols-4): Active patients, Avg engagement, Risk alerts, Response rate
- Patient list table: Sortable columns, status indicators, quick actions
- Charts section (grid-cols-2): Patient acquisition, Engagement trends

**Patient Detail**:
- Profile header: Photo + vitals + risk score
- Tab navigation: Timeline, Health Metrics, Communications, Care Plan
- Activity feed with filters

## Images

**Hero Image**: Authentic photo of 2-3 patients of diverse ages using smartphones in bright, clean healthcare setting. Soft focus background. Dimensions: 1920x1080, optimized to <150kb.

**Feature Images**: App screenshot mockups on phone frames showing actual interface. 750x1334 per image, <100kb each.

**Dashboard Preview**: Wide screenshot of admin interface showing data visualization. 1440x900, <120kb.

**Section Backgrounds**: Subtle gradient overlays, no additional images needed for performance.

## Accessibility
- Minimum 4.5:1 contrast ratios throughout
- 48px minimum touch targets
- Focus indicators (2px solid ring)
- Screen reader labels on all icons
- Error states with both color and icon indicators