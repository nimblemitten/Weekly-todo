# Weekly To-Do

A simple weekly planner in a single HTML file. See your week as seven day columns, add tasks to specific days, and tick them off as you go.

## Features

- **Week view** – Monday to Sunday, with today highlighted
- **Add tasks to any day** – type and press Enter
- **Check off tasks** – done tasks are struck through, with a "done" count per day
- **Edit** – double-click a task to change its text
- **Delete** – the × button on each task
- **Priority colours** – high (red), medium (amber), low (green); click the dot to change it
- **Due times** – optional time per task; each day sorts by time
- **Categories** – Work, Home, Health, Other, with a filter in the header
- **Drag and drop** – drag a task to another day to reschedule it
- **Weekly progress bar** – how much of the week is done
- **Search** – find a task in any week and jump straight to it
- **Week navigation** – previous, this and next week
- **Light and dark mode** – follows your system setting
- **Works on phones** – the days stack into a single column on small screens

## How to use

No install needed.

1. Download `index.html`
2. Double-click it to open it in your browser

Or open it online with GitHub Pages: in this repository go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.

## Where your tasks are saved

Tasks are stored in your browser's local storage. They stay after you close the browser, but:

- they live only in the browser and device where you created them
- clearing your browser data deletes them

## Self-test

Open `index.html?test` to run the built-in checks. A green **PASS** banner means everything works, and the results also appear in the browser console. The test uses its own storage, so your real tasks are not touched.

## Known limitations

- Drag and drop needs a mouse; it doesn't work on touch screens
- Text typed in one day's box but not yet added is cleared when another change is made

## Built with

Plain HTML, CSS and JavaScript, with no libraries and no build step.
