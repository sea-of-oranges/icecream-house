# Changelog

## Version 1.11 — December 14, 2026

**Quick Note Notebook**
- Quick Note now looks and feels like a little notebook, with lined pages and a page-turn animation.
- Add pages to keep different thoughts together. Your old note stays on the first page.

## Version 1.10 — December 14, 2026

**Task Priorities**
- Put daily and weekly tasks in the order you want by dragging the handle. They slide smoothly into place.
- Your task order is saved, and you can also use Alt+Up or Alt+Down to move tasks.

## Version 1.9 — December 13, 2026

**Study Drawing Tools & Grade Chart**
- Study: Open a drawing-tools sidebar when starting doodling, with pen, highlighter, eraser, and straight-line tools.
- Study: Save separate size and opacity preferences for each tool, or reset the selected tool to its suggested settings.
- Study: Plot assessment mark percentages by their actual dates, with a dashed average line for each selected course.
- Study: Inspect course, assessment, date, and mark details on each plotted point.

## Version 1.8 — November 25, 2026

**Calendar Event Notes**
- Monthly Calendar: Use the New event button above the calendar to open a separate event-creation form in a docked sidebar beside the calendar.
- Monthly Calendar: Double-click an event to open its editor in the same sidebar. Edit its name, date, category, time, repeat settings, or short note, and close the sidebar when finished. Choose whether repeating-event edits apply to one occurrence, that occurrence and future ones, or the entire series.
- Monthly Calendar: Delete an event from its editor. Repeating events can be removed for one occurrence, that occurrence and future ones, or the whole series.
- Monthly Calendar: Add a short note to an event. A star beside each occurrence opens the saved note.
- Calendar: Event updates and notes use the existing account-scoped storage and optional cloud sync.

## Version 1.7 — November 23, 2026

**Study Notebooks**
- Study: Give each course its own notebook with horizontally navigable courses and addable, editable, and deletable auto-saved pages.
- Study: Add files and images directly to notes, move image attachments, and download files using links below their previews.
- Study: Draw directly over notes on a separate transparent layer with pen, translucent highlighter, adjustable eraser, and straight-line tools. Customize pen and eraser sizes and drawing opacity.
- Study: Keep existing course notes on the first notebook page automatically. Each page supports up to 10 files, 512 KB per file, and 1 MB total attachment data.

## Version 1.6 — November 6, 2026

**School Calendar**
- My Account: Choose HDSB or HCDSB to update the secondary school calendar on Home and in the monthly calendar. The selection is saved with the account.

## Version 1.5 — November 6, 2026

**Calendar & Account Updates**
- Monthly Calendar: Added a subtle outline for today that updates automatically each day.
- Monthly Calendar: Added optional event times, displayed in calendar entries, Daily Tasks, and Upcoming; all-day events appear before timed events, which are sorted earliest to latest.
- Daily Tasks: Keep Upcoming and the monthly calendar in sync when deleting a single occurrence or the remaining series of a recurring event.
- Account: Added a My Account panel with the signed-in account name, email, and log-out action.

**Responsive Design & Branding**
- Layout: Adapted the website for desktop, tablet, and phone screen sizes.
- Branding: Added a closely cropped Icecream House logo as the browser-tab icon.

## Version 1.4 — November 1, 2026

**Feature Updates & UI Tweaks**
- Monthly Calendar: Added "Every year" to the repeat options dropdown for tracking anniversaries and annual school events.
- Monthly Calendar: Simplified the event repeat interface by removing redundant custom interval fields, keeping the UI clean while maintaining the math under the hood.
- Monthly Calendar: Keep Upcoming in sync when a repeating event occurrence or the remaining series is deleted from Daily Tasks.
- Monthly Calendar: Save optional event times and show them in calendar entries, Daily Tasks, and Upcoming.
- Monthly Calendar: List events without a time first, then sort timed events from earliest to latest.
- Personal Tables: Added a dynamic row sorting system. Financial tables now default to sorting by Date (Descending/Newest first).
- Table Customizer: Added a "Sort Rows By" interface to choose the active sort column and toggle between Ascending and Descending. Stacked the dropdowns vertically for a better fit on narrow screens.

## Version 1.3 — October 25, 2026

Study Workspace & Gradebook Overhaul
- Grouped assessment types in the general weight settings into four main categories: FPT, Final Exam, Participation, and Other (Quiz, Test, Assignment).
- Added the ability to assign custom percentage weights to individual assessments.
- Added a "Confirm Weights" button to the gradebook settings to safely auto-balance remaining category weights to 100%.
- The assessment history table now calculates and displays the real-time effective weight of every item (using `~` to indicate auto-distributed weights).
- Added smart weight rollover: if a category (e.g., Final Exam) has no marks yet, its weight is automatically and proportionally distributed to active categories, complete with a dynamic explanatory message.

Personal Workspace Enhancements
- Added a "Close" button to the table customizer and the ability to rename tables.
- Improved the "Image Link" column to hide long URLs behind a clean "Edit Link" toggle button.
- Fixed layout bugs causing the custom multi-select dropdowns to be clipped and textareas to collapse on page refresh.

System Fixes
- Fixed the monthly calendar so daily/upcoming tasks no longer clutter the calendar view, while official events correctly sync to daily tasks.
- Fixed a cloud sync bug where clearing the custom background or resetting the clock failed to update across devices.

## Version 1.2 — October 21, 2026

- Added a new "Personal" workspace to organize custom lists and trackers.
- Introduced a command-based typing bar (e.g., `/create_new_table`) to generate content quickly.
- Added dynamic, structured tables with templates for Watching Lists, Financial tracking, Data Management, and Book Lists.
- Updated Image Links to instantly render image thumbnails inside the table rows, with a clean "Edit Link" toggle.
- Upgraded the "Genre" field to use a custom-built Multi-Select dropdown for Watch/Book lists.
- Fixed the calendar sync logic: tasks added in Daily/Weekly/Upcoming no longer clutter the Monthly calendar dots, but Monthly events still sync down into Daily tasks.
- Added a real-time table customizer to rename columns, change data types (Text, Number, Date, Select, Multi-Select), manage dropdown options, and delete tables.
- Enabled automatic cloud and local syncing for all personal tables.

## Version 1.1 — October 17, 2026

- Added the daily mood picker using the supplied illustrated faces; selected moods also appear in the monthly calendar.
- Added the Songs player for supplied audio files and a full-width white noise player to Home.
- Placed theme colors above Songs and White noise, followed by Background Studio and Personalize.
- On wide landscape screens, the clock and weather stay left while the welcome text and HDSB calendar sit on the right.
- Removed the two welcome-screen buttons and enlarged the greeting and description without changing the headline size.
- Updated the Home background glow to match the selected theme color.
- Added the Study workspace, course pages, notes, assessment gradebook, weighted estimates, and grade progress chart.
- Updated the HDSB calendar, added daily refresh, and made monthly calendar task lists scrollable.
- Prioritized Exams/tests tasks in daily tasks and the monthly calendar.
- Opened Quick Note and the Pomodoro timer as separate screens with a Back home option.
- Added an Updates panel for website changes and fixes.