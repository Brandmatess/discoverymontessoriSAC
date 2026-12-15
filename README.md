# Discovery Montessori Preschool — website

Homepage for Discovery Montessori, a parent-run cooperative preschool (ages 2–4) in Sacramento, CA.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | The homepage as a standalone static page. Open it in a browser, or publish it with GitHub Pages. |
| `assets/images/` | Logo, hummingbird illustration and decorative shapes used on the page. |
| `staff/index.html` | Meet Our Staff page (at `/staff/`). Staff profiles load from a spreadsheet (see below). |
| `staff/data/staff.csv` | Saved copy of the staff sheet, and its column template. Used if the Google Sheet can't be reached. |
| `design/` | Source of the "Discovery Montessori homepage v2" design from Claude (`Main.dc.html` and `canvas.json`), kept for reference. |

## Still to do

- Replace the photo placeholders (hero, four approach photos, multi-age classroom) with real photos.
- Point the buttons ("Schedule a tour", "Learn more", etc.) and nav links at real pages or forms; most are anchor links for now.

## Staff profiles from a Google Sheet

The Meet Our Staff page reads one row per staff member. Edit the sheet and the live site picks up the change; no code changes needed.

1. **Make the sheet.** In Google Sheets: File → Import → Upload `staff/data/staff.csv`. Keep the first row exactly as is:
   `name, role, photo, about_me, my_experience, things_i_love`. Rows show in sheet order.
2. **Photos.** Put each photo in Google Drive, share it as *Anyone with the link can view*, and paste its share link in the `photo` column. Any other `https://` image link works too. Leave it empty to show the person's initials.
3. **Publish it.** File → Share → Publish to web → choose the sheet tab → *Comma-separated values (.csv)* → Publish. Copy the link.
4. **Connect it.** In `staff/index.html`, the link goes in `SHEET_CSV_URL` (already set to the Discovery staff sheet).

Google refreshes a published sheet within about 5 minutes of an edit. Open pages check again every 2 minutes and whenever the tab is reopened.

The Claude artifact preview of this page can't reach Google, so it shows the saved copy in `staff/data/staff.csv`.

## Publishing with GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`.
