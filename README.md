# Clint Wells GK Coaching

## Mac local use
Unzip. In Terminal type `cd ` (with a space), drag the extracted folder into Terminal, press Return. Run `python3 -m http.server 8000 --bind 127.0.0.1`. Open http://localhost:8000 in Safari. Python 3 must be installed. Keep the terminal running for initial loading. Safari on macOS Sonoma or newer supports File > Add to Dock.

## Both devices
Host the contents on an HTTPS static host. GitHub Pages is an option if you accept public source hosting; do not upload backups or player data. In a GitHub repository upload all files preserving icons folder, then Settings > Pages > Deploy from a branch > main / root > Save. Open the published HTTPS URL in Safari on both devices. Mac: File > Add to Dock. iPad: Share > Add to Home Screen > Add (enable Open as Web App if offered). Open the installed app online first, then test in airplane mode. A plain local-network HTTP URL is not sufficient for service-worker offline installation on iPad.

## Use
Create roster profiles and dated reflection notes. Create sessions/drills, then use Draw diagram to attach a tactical diagram. Create a match and tap events; enter minute manually if desired. Add evaluation and print or export the report. Calendar entries have manual MD labels and linked sessions. Backup exports all saved records; importing replaces them. Print uses the system print dialog: choose Save as PDF on Mac; on iPad use Print preview and Share/Save to Files. Data is local to each browser/app installation and is not automatically synchronized. Export before switching devices or clearing browser data. Offline storage may be evicted by the OS; maintain regular backups. No authentication or encryption is provided; protect devices and backups, especially youth player information.

## Verification
JavaScript syntax checked. Actual Safari/iPad installation and touch behavior require device testing. This is a functional first release, not a certified production deployment. Calendar MD labels are manual, diagrams are schematic, and each session record represents one drill/session card. No automatic live match clock or cloud sync. Unsaved diagrams must be saved explicitly.
