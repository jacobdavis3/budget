# 💰 Budget

A simple, free budgeting app that runs in your browser. No account, no ads, no install.
Optionally keeps a live copy in **your own Google Sheet**, so your data is backed up and
shared between your phone and computer.

**Open the app:** https://jacobdavis3.github.io/budget/

## Features

- Track income and expenses by month
- Set a monthly limit for each category, with progress bars that turn amber when you're close and red when you're over
- A chart of where your money went
- Search and filter transactions
- Edit, add, recolor or remove categories
- Back up and restore (`.json`), or export to CSV for Excel or Google Sheets
- Works on phones, supports dark mode, and can be added to your home screen
- **Google Sheets sync** (optional): every change is saved to a sheet in your Google account, with a Dashboard tab of charts

## Privacy

The app is a single `index.html` file. Your data is stored on your device and, if you connect
one, in your own Google Sheet. It's never sent anywhere else, and nothing personal is stored in
this repository.

## Using it

- **Website:** open the link above. On a phone, use **Share → Add to Home Screen** to open it like an app.
- **Offline / on your computer:** download `index.html` and open it in any browser.

Each browser or device keeps its own copy of your data. Connect them all to the same Google Sheet to keep them in sync.

## Google Sheets sync

### Set up (one time, about 3 minutes)

1. In the app, click **Connect a Google Sheet** under *Your data* and follow the steps:
   create a sheet, paste the provided code into **Extensions → Apps Script**, and deploy it as a
   **Web app** (*Execute as: Me*, *Who has access: Anyone*).
2. Paste the `/exec` link it gives you into the app and click **Connect**.
3. On every other device, open the app, click **Connect a Google Sheet**, and paste the **same link**.

> **Keep the link private.** Anyone who has it can see and change your budget. Save it
> somewhere safe: if a device's data is ever cleared, pasting the link again brings everything back.

### How syncing works

- Changes save to the sheet a second or two after you make them.
- Devices pick up each other's changes when you open the app, switch back to it, or every 2 minutes while it's open.
- If the same item is changed in two places, the most recent change wins. Deleted items stay deleted everywhere.
- Offline? Changes are kept on the device and sync when you're back online.

### Editing the sheet directly

On the **Transactions** and **Categories** tabs you can:

- change amounts, descriptions, dates, income/expense, category names, monthly limits and colors
- move a transaction to another category by typing an existing category name
- add a row (Date, Type `expense`/`income`, Description, Category, Amount)
- delete a row, which deletes it on every device

Please don't:

- edit the **Dashboard** tab, which is rebuilt automatically (add your own tab instead)
- rename tabs or columns, or touch the hidden columns or the hidden *Deleted* and *Known* tabs
- sort with "Sort range" on a selection (use **Data → Sort sheet**)

Deleted something by mistake? Use **File → Version history** in Google Sheets.

### Updating the sheet script

When the script in the app changes, update your copy:

1. In the app, click **Disconnect** → **Connect a Google Sheet** → **Copy code**.
2. In Apps Script, paste it over the old code and save.
3. Click **Deploy → Manage deployments → ✏️ → Version: New version → Deploy**. Your link stays the same.
4. Back in the app, click **Connect**.

## Hosting your own copy

Fork this repository and turn on **Settings → Pages → Deploy from a branch → `main` / root**.
It's a single static file, so there's no build step.
