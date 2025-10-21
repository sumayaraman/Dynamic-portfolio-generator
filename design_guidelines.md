# Dynamic Portfolio Generator - Design Guidelines

## Design Approach

**Selected Approach:** Hybrid Reference-Based + Material Design System
- **Primary References:** LinkedIn (professional profiles), Notion (clean data organization), Canva (creation tools)
- **Supporting System:** Material Design principles for forms and interactions
- **Justification:** Portfolio builders require both professional aesthetics and efficient data entry. The design balances visual appeal with functional form design, ensuring users can create impressive portfolios while enjoying a smooth creation experience.

## Core Design Principles

1. **Professional First:** Every element should reinforce credibility and professionalism
2. **Progressive Disclosure:** Show complexity gradually, don't overwhelm with all fields at once
3. **Instant Feedback:** Visual confirmation for saves, uploads, and validations
4. **Preview-Driven:** Let users see their portfolio taking shape in real-time

## Color Palette

**Light Mode:**
- Primary: 220 90% 50% (professional blue)
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Text Primary: 220 20% 15%
- Text Secondary: 220 15% 45%
- Success: 140 75% 45%
- Border: 220 15% 88%

**Dark Mode:**
- Primary: 220 85% 60%
- Background: 220 20% 8%
- Surface: 220 18% 12%
- Text Primary: 220 10% 95%
- Text Secondary: 220 10% 65%
- Success: 140 65% 55%
- Border: 220 15% 20%

**Accent:** Use sparingly - 200 85% 55% (trust-building teal for CTAs and highlights)

## Typography

**Font Families:**
- Primary: 'Inter' - clean, professional sans-serif for UI
- Headings: 'Poppins' - slightly more personality for section headers
- Code/Technical: 'JetBrains Mono' - for skills tags and technical elements

**Hierarchy:**
- H1: 2.5rem (40px), font-weight 700, Poppins
- H2: 2rem (32px), font-weight 600, Poppins
- H3: 1.5rem (24px), font-weight 600, Inter
- Body: 1rem (16px), font-weight 400, Inter
- Small: 0.875rem (14px), font-weight 400, Inter
- Labels: 0.875rem (14px), font-weight 500, Inter, uppercase tracking

## Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16
- Component padding: p-6 or p-8
- Section spacing: my-12 or my-16
- Input gaps: gap-4 or gap-6
- Card margins: m-4

**Grid System:**
- Dashboard: Single column on mobile, 2-column (sidebar + main) on desktop (300px sidebar, flex-1 main)
- Form sections: Stack vertically with clear section dividers
- Multi-entry lists: Cards with consistent spacing (gap-4)

**Container Widths:**
- Max content width: max-w-5xl (1024px) for optimal readability
- Form inputs: Full width within container
- Dashboard sidebar: Fixed 280px on desktop

## Component Library

### Navigation
- **Top Navigation Bar:** Fixed header with logo, user menu, "Generate PDF" CTA
- **Dashboard Sidebar:** Vertical navigation showing all portfolio sections with progress indicators
- **Section Pills:** Show completion status (empty, partial, complete) with color coding

### Forms
- **Input Fields:** Rounded corners (rounded-lg), subtle borders, focus ring with primary color
- **Text Areas:** Min-height 120px, resize vertical, same styling as inputs
- **File Upload:** Drag-and-drop zone with preview, circular avatar crop for profile photo
- **Skill Tags:** Pill-shaped chips with remove button, auto-suggest dropdown
- **Multi-Entry Sections:** Card-based layout with "Add Another" button, each entry collapsible

### Buttons
- **Primary CTA:** Solid primary color, rounded-lg, px-8 py-3, font-weight 600
- **Secondary:** Outlined variant with hover background
- **Icon Buttons:** Circular, minimal for edit/delete actions
- **Add Entry:** Dashed border button with plus icon, full-width in sections

### Cards & Containers
- **Section Cards:** White/dark surface, rounded-xl, shadow-sm, p-8, mb-6
- **Entry Cards:** Nested cards for work experience/education with lighter background
- **Preview Card:** Right-side panel showing live portfolio preview (desktop only)

### Data Display
- **Progress Indicators:** Stepped progress bar showing section completion
- **Badges:** Small pills for skills, rounded-full with background tint
- **Empty States:** Friendly illustrations with call-to-action text
- **Validation Messages:** Toast notifications for success, inline errors for form fields

### Navigation Patterns
- **Tabbed Sections:** Large, clear section headers that are clickable
- **Next/Previous:** Bottom navigation between sections with save progress
- **Quick Jump:** Sidebar menu allowing instant section access

## Images

**Profile Photo:**
- Location: Personal Info section, top of form
- Treatment: Circular crop, 160px diameter, border with primary color
- Upload: Drag-and-drop zone, centered, with camera icon placeholder
- Preview: Shows immediately upon upload with edit/remove options

**Empty State Illustrations:**
- Use minimal, friendly line illustrations for empty sections
- Placement: Center of empty multi-entry sections (work experience, projects when zero entries)
- Style: Simple, optimistic, encouraging users to add content

**No Hero Image:** This is a dashboard application focused on form completion and data entry

## PDF Output Styling

**Professional Template:**
- Clean header with name and contact info
- Two-column layout for content sections
- Profile photo: Top-right, circular, 100px
- Typography: Traditional serif for headings (Georgia), sans-serif for body
- Color: Minimal - black text, primary accent for section headers
- Spacing: Generous margins, clear section breaks

## Authentication Pages

**Login/Register:**
- Centered card layout (max-w-md)
- Split-screen optional: Left side with benefits/testimonials, right side with form
- Minimal fields with social proof ("Join 10,000+ professionals")
- Clean, distraction-free design focusing on conversion

## Accessibility & Interactions

- Focus states: Prominent rings on all interactive elements
- Loading states: Skeleton screens for data fetching, spinners for actions
- Auto-save: Subtle indicator showing "Last saved 2 minutes ago"
- Responsive: Mobile-first with stacked layout, collapsible sidebar
- Animations: Minimal - subtle fade-ins, smooth transitions (200ms), no distracting effects