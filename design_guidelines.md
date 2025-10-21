# Design Guidelines for Institute Device Management System

## Design Approach

**Selected Approach:** Design System - Material Design inspired with educational/administrative focus

**Justification:** This is a utility-focused application prioritizing efficiency, data density, and learnability over visual experimentation. The interface serves educational staff who need rapid access to device information and incident tracking.

**Core Principles:**
- Clarity over decoration
- Hierarchical information architecture
- Consistent, predictable interactions
- Professional, trustworthy appearance suitable for educational institutions

## Color Palette

**Light Mode:**
- Primary: 220 90% 45% (Professional blue - main actions, headers)
- Secondary: 220 20% 25% (Dark slate - body text, icons)
- Success: 145 65% 45% (Green - resolved incidents, positive states)
- Warning: 35 90% 55% (Amber - pending incidents)
- Error: 5 75% 50% (Red - critical incidents, errors)
- Background: 220 15% 97% (Off-white)
- Surface: 0 0% 100% (White cards/panels)
- Border: 220 15% 85% (Subtle dividers)

**Dark Mode:**
- Primary: 220 85% 65% (Lighter blue for contrast)
- Secondary: 220 10% 75% (Light gray text)
- Success: 145 55% 55%
- Warning: 35 80% 65%
- Error: 5 70% 60%
- Background: 220 20% 12% (Deep blue-gray)
- Surface: 220 18% 16% (Card backgrounds)
- Border: 220 15% 22%

## Typography

**Font Families:**
- Primary: 'Inter' (Google Fonts) - Clean, readable for data-heavy interfaces
- Monospace: 'JetBrains Mono' - For device IDs, serial numbers, technical details

**Type Scale:**
- Display (Dashboard headers): text-3xl font-bold (30px)
- H1 (Page titles): text-2xl font-semibold (24px)
- H2 (Section headers): text-xl font-semibold (20px)
- H3 (Card/table headers): text-lg font-medium (18px)
- Body: text-base (16px)
- Small (metadata, timestamps): text-sm (14px)
- Tiny (labels, badges): text-xs (12px)

## Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16, 20 for consistent rhythm
- Component padding: p-4 to p-6
- Section spacing: space-y-6 to space-y-8
- Card gaps: gap-4
- Form field spacing: space-y-4

**Grid System:**
- Container: max-w-7xl mx-auto px-4
- Dashboard cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Data tables: Full-width responsive with horizontal scroll on mobile
- Forms: max-w-2xl for optimal readability

## Component Library

### Navigation
**Top Navigation Bar:**
- Fixed header with institute logo/name on left
- Main navigation links (Dashboard, Classrooms, Devices, Incidents, Users)
- User profile dropdown on right showing role badge (Admin/Professor/Student)
- Height: h-16, background: surface color, shadow: shadow-sm

**Sidebar (Optional on desktop, drawer on mobile):**
- Collapsible for classrooms list
- Quick filters for device types and incident status

### Dashboard Components

**Stat Cards:**
- Grid of 3-4 metric cards showing: Total Classrooms, Total Devices, Open Incidents, Recent Activity
- Each card: rounded-lg border p-6 with icon, large number, and label
- Color-coded accent borders for different metrics

**Recent Activity Feed:**
- Timeline-style list of latest incidents and updates
- Each item shows: timestamp, user, action, device/classroom affected
- Avatar + text layout with subtle connecting lines

**Quick Actions Panel:**
- Prominent action buttons: "Report Incident", "Add Classroom", "Add Device"
- Arranged in grid or horizontal row

### Data Tables

**Device Inventory Table:**
- Sortable columns: Device ID, Type (Computer/Monitor/Power Strip/Cable), Classroom, Status, Last Updated
- Row actions: View Details, Edit, Report Incident icons
- Status indicators: colored badges (green=operational, yellow=pending, red=critical)
- Zebra striping for readability
- Sticky header on scroll

**Incident Table:**
- Columns: Incident ID, Device, Type, Status, Priority, Reported By, Date, Actions
- Expandable rows to show incident details inline
- Filter chips above table for status, priority, date range

### Forms

**Incident Report Form:**
- Clear visual hierarchy with grouped sections
- Dropdown selects for: Classroom → Device Type → Specific Device
- Textarea for description (min-height: 120px)
- Priority selector (radio buttons or segmented control): Low, Medium, High, Critical
- Image upload option for evidence (drag-and-drop zone)
- Timestamp automatically captured
- Submit button prominent at bottom-right

**Device Management Forms:**
- Tabs for Computer subsections: Hardware, Software, Upgrades
- Hardware tab: specs form (CPU, RAM, Storage, etc.)
- Software tab: installed programs list with add/remove actions
- Upgrades tab: chronological list of updates with dates

**User Management (Admin only):**
- User list with role badges
- Create user form with role selector (radio group)
- Permission matrix showing what each role can do

### Interactive Elements

**Status Badges:**
- Rounded-full px-3 py-1 text-xs font-medium
- Color-coded: green (Resolved), yellow (In Progress), red (Open), gray (Archived)

**Action Buttons:**
- Primary: filled with primary color for main actions
- Secondary: outlined for alternative actions
- Danger: red for destructive actions (delete, archive)
- Icon buttons for table row actions

**Cards:**
- Rounded-lg with subtle shadow (shadow-sm)
- White/surface background
- Border for definition
- Hover state: slight shadow increase (shadow-md)

### Hierarchical Navigation

**Breadcrumb Trail:**
- Always visible at top of content area
- Format: Classrooms > Room 101 > Computer 5 > Incidents
- Each segment clickable except current page
- Separated by chevrons, text-sm

**Tree View (Classroom > Device hierarchy):**
- Expandable/collapsable sections
- Indent levels with connecting lines
- Icons for device types (monitor, computer, power strip, cable icons)

## Visual Enhancements

**Empty States:**
- Centered icon + message + action button
- Friendly but professional tone
- Example: "No incidents reported yet. Click 'Report Incident' to get started."

**Loading States:**
- Skeleton screens for tables (shimmer effect)
- Spinner for form submissions
- Progress indicators for multi-step processes

**Icons:**
- Use Heroicons throughout for consistency
- Device type icons: Computer (desktop-computer), Monitor (tv), Power Strip (lightning-bolt), Cable (link)
- Action icons: Edit (pencil), Delete (trash), View (eye), Add (plus)

**Notifications/Toasts:**
- Top-right corner positioning
- Color-coded by type: success (green), error (red), info (blue), warning (amber)
- Auto-dismiss after 5 seconds with manual close option

## Accessibility & Usability

- All form inputs have clear labels above the field
- Required fields marked with asterisk
- Error messages inline below fields in red text
- Focus states clearly visible with ring-2 ring-primary
- Keyboard navigation fully supported
- ARIA labels on icon-only buttons
- Color not the only indicator (use icons + text for status)

## Responsive Behavior

- Mobile (< 768px): Single column, stacked cards, hamburger menu, full-width tables with horizontal scroll
- Tablet (768px - 1024px): 2-column grids, side drawer navigation
- Desktop (> 1024px): 3-column grids, persistent sidebar (optional), full table layouts

## Animation Guidelines

**Minimal, purposeful animations only:**
- Modal/drawer entrance: slide-in from side (200ms ease-out)
- Dropdown menus: fade + slight slide (150ms)
- Toast notifications: slide-in from top-right (200ms)
- No decorative animations - focus on efficiency

This design creates a professional, efficient workspace for institute staff to manage their device inventory and incidents with clarity and speed.