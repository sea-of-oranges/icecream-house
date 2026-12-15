# Website Structure

## Project files

```text
Website(Icecream house)/
├── index.html             # App markup, sections, and controls
├── style.css              # Themes, layout, responsive styles, and components
├── script.js              # Navigation, state, rendering, and interactions
├── audio/                 # Local OGG songs used by the Home music player
├── mood-faces/            # Illustrated mood choices and calendar markers
├── supabase-config.js     # Optional Supabase connection settings
├── CHANGELOG.md           # User-facing website update history
└── WEBSITE-STRUCTURE.md   # This architecture and page guide

## Application shell

`index.html` defines the document and loads the stylesheet and scripts. The page contains:

- **Authentication screen** — sign-in, account creation, and password recovery.
- The authentication screen always uses a white day appearance. New accounts start with Day mode and the white classic accent; existing saved appearance preferences are preserved.
- **My Account panel** — account details, school-board preference, and log out.
- **Persistent top bar** — Icecream House home link at the left; live clock, Mood today, Updates, and My Account at the right.
- **Mood check-in** — Saves the chosen illustrated face for the current date and shows it in the monthly calendar.
- **Workspace layout** — sidebar navigation beside the main content.
- **Updates popover** — versioned release notes, opened from the top bar and dismissed by its close control, outside click, or Escape.
- **Footer** — shown on the main workspace, hidden while a standalone tool is open.

## Workspace views

The sidebar switches between four workspace views. The JavaScript moves the existing HTML sections into these view containers when the app starts.

### Home

- Welcome message
- Flip clock and clock controls
- Halton weather
- Upcoming secondary-school calendar for the selected board (HDSB or HCDSB)
- Theme colors and light/dark mode
- Songs player with the local playlist and playback controls
- White noise player
- Background Studio and personalization controls

Theme colors appear above Songs and White noise; Background Studio and Personalize follow those sections. On wide landscape screens, the clock and weather stay together on the left while the welcome text sits above the selected board's calendar on the right. Portrait and narrow layouts retain a stacked arrangement.

### Calendar & Events

- Monthly calendar with per-day task and event labels
- Event creation form, including repeat options
- Daily tasks for the selected date
- Weekly due tasks
- Move daily and weekly tasks into the order you want by dragging their handles or using Alt+Up/Down; your order is saved
- Upcoming task list


`script.js` combines user events, daily and upcoming tasks, and the selected board's school dates when drawing the monthly calendar. The board preference is changed in My Account and saved with the account. The Home calendar refreshes its upcoming list daily. Exam/test tasks are prioritized, and busy month cells have scrollable task lists.

### Tools

- Pomodoro countdown timer
- Quick Note notebook with lined pages, a page-turn animation, and saved pages; existing notes stay on the first page

Each tool opens as a standalone screen within the app shell, rather than as a section below the workspace. Both screens provide a Back home control. Browser history also tracks workspace and tool navigation.

### Study

- First-time setup starts with four searchable course fields; more rows can be added and custom course names can be entered.
- Each selected course has its own horizontally navigable notebook, with pages users can add, rename, edit, delete, and navigate between. Existing course notes are kept on the first notebook page.
- Notebook pages support rich-text notes and inline files or images. Image attachments can be moved within a note; file and image download links appear below each preview. A page allows up to 10 files, each no larger than 512 KB, with 1 MB total attachment data.
- Doodles are drawn directly over the note on a separate transparent layer, not inserted as images. Starting doodling opens a tool sidebar for the pen, translucent highlighter, adjustable eraser, and straight lines. Each tool has independently configurable, account-saved size and opacity, with a reset to its suggested settings. Notebook data is account-scoped and follows the app's local storage and optional cloud sync.
- The Grades subpage records exams/tests, quizzes, and assignments for any selected course. Assessment categories have configurable percentage weights, defaulting to equal weights.
- Estimated grades average marks within each assessment category and use the configured weights for categories with marks.
- Assessment marks can be plotted by actual date with a per-course average line, and filtered by one, multiple, or all courses. Assessments can be edited or deleted from the history table.
- Restarting course selection requires confirmation and preserves existing grades and notes.

###Personal
- Command-Based Typing Bar: A hidden-by-default input bar that supports commands (e.g., /create_new_table) to rapidly generate structured content.
- Dynamic Tables: Generates specialized tables from templates (Watching List, Financial, Data Management, Book List, Custom).
- Interactive UI Elements: Features built-in financial total calculations, auto-expanding text areas, custom multi-select dropdowns, and instant inline image previews for URLs.
- Table Customizer: A slide-out settings panel to rename columns, change data types (Text, Number, Date, Select, Multi-Select), define custom dropdown options, add new columns, and delete tables.

## JavaScript responsibilities
`script.js` is a plain browser script. Its main responsibilities include:

- Reading and writing account-scoped browser storage.
- Restoring sessions and coordinating optional Supabase sync.
- Setting up sidebar, browser-history, and tool navigation.
- Rendering calendars, task lists, the selected HDSB or HCDSB schedule, and updates.
- Saving daily mood choices and rendering their illustrations in the mood picker and calendar.
- Managing course setup, per-course notebook pages and media, assessment records, grade estimates, and the SVG course comparison chart.
- Handling event repeats, task completion, deletion, and forms.
- Updating the clock and loading weather data.
- Building the Songs playlist from `audio/` and handling playback.
- Saving the selected song and mood to the signed-in account when Supabase sync is available.
- Saving appearance, timer, and note preferences.

The app uses local storage for its core data. Supabase support is optional and configured in `supabase-config.js`.

## Styling and external services

`style.css` contains shared components, color themes, page layouts, and responsive breakpoints. When a custom background image is active, panels, widgets, form controls, and calendar days use semi-transparent surfaces tuned for the current light or dark theme to retain text contrast. Wide screens use the full workspace layout, tablet widths adapt the navigation and content grids, and phone widths stack panels and controls while keeping calendars, forms, and popovers within the viewport. The Home dashboard also has a wide-landscape layout.
The page also loads Google Fonts, the Supabase JavaScript client, and weather information from Open-Meteo. The selected board's official site or school-year calendar is linked from the school-calendar widget.