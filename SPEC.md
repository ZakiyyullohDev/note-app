# Note.com - Specification

## Project Overview
- **Project Name**: Note.com
- **Type**: Single-page web application (notes manager)
- **Core Functionality**: A personal notes app where users register via command, login, and manage notes
- **Target Users**: Individual users wanting to store personal notes

## UI/UX Specification

### Layout Structure
- **Full viewport height** with two main sections: sidebar (notes list) and main content area
- **Sidebar**: Left side, ~300px wide, contains notes list with search bar at top
- **Main Content**: Right side, contains text editor area and background toggle

### Responsive Breakpoints
- Desktop: Full sidebar + main content
- Mobile (<768px): Hamburger menu to toggle sidebar

### Visual Design

#### Color Palette
- **Background Primary**: #0a0a0f (deep dark)
- **Background Secondary**: #12121a (slightly lighter)
- **Accent**: #00d4aa (teal/mint)
- **Accent Secondary**: #ff6b9d (pink)
- **Text Primary**: #e8e8e8
- **Text Secondary**: #8a8a9a
- **Border**: #2a2a3a

#### Backgrounds (10 variations)
1. Default dark with subtle gradient
2. Matrix green
3. Ocean blue gradient
4. Sunset orange
5. Purple haze
6. Neon cyan
7. Fire red
8. Snow white
9. Forest green
10. Midnight blue

#### Typography
- **Font Family**: 'JetBrains Mono', monospace for headings; 'DM Sans', sans-serif for body
- **Heading Size**: 24px (app title), 18px (note titles)
- **Body Size**: 14px
- **Line Height**: 1.6

#### Spacing
- **Base Unit**: 8px
- **Sidebar Padding**: 16px
- **Content Padding**: 24px
- **Note Card Padding**: 12px

### Components

#### Login Page
- Centered card (max 400px width)
- USERNAME input field (placeholder: "Username")
- PASSWORD input field (placeholder: "Password")
- CMD input field (placeholder: "/register -uname user -passwd 1234")
- Login button
- Register button (appears after CMD is entered)

#### Main Page - Sidebar
- Search bar with icon (magnifying glass)
- New note button (+)
- Notes list (scrollable)
- Each note card shows: title, preview, date
- Note actions: rename, delete, open

#### Main Page - Editor
- Title input (editable)
- Textarea (max 100 lines, auto-scroll)
- Note info footer (created date, word count)

#### Background Toggle
- Bottom-right corner icon (image/photo icon)
- Click opens background selector (small grid)
- 10 background options as small previews

## Functionality Specification

### Authentication
1. **Registration via CMD**: `/register -uname <username> -passwd <password>`
   - Username: 1-20 characters
   - Password: 4-8 characters
2. **Login**: Enter username + password, click Login
3. **Session**: Store current user in localStorage

### Notes Management
1. **Create Note**: Click + button, creates new note with timestamp title
2. **Edit Note**: Click note card to open in editor
3. **Rename Note**: Double-click title or click rename icon
4. **Delete Note**: Click delete icon, confirm dialog
5. **Search Notes**: Type in search bar, filter notes by title/content in real-time

### Text Editor
1. **Max Lines**: 100 lines, textarea scrolls when exceeded
2. **Auto-save**: Save to localStorage on every change (debounced 500ms)
3. **Character Limit**: None

### Background Switching
1. Click background icon in bottom-right
2. Shows grid of 10 background options
3. Click to apply, click outside to close
4. Persist selected background in localStorage

## Acceptance Criteria
1. User can register with `/register -uname X -passwd Y` command
2. User can login with Username and Password
3. User can create, edit, rename, delete notes
4. Search filters notes in real-time
5. Textarea limits to ~100 lines visually
6. Background can be changed and persists
7. All data persists in localStorage