# MDAC Autofill

A Tampermonkey userscript that auto-fills the **Malaysia Digital Arrival Card (MDAC)** form for travelers who need to submit it for themselves and their family members.

> ⚠️ **Disclaimer**
> This tool only fills your own real travel information into the official form to reduce manual typing. It does **not** bypass any security mechanism, does not modify field semantics, and does not submit on your behalf — you still review and submit the form yourself. You are solely responsible for the accuracy of the information you enter. Use at your own risk.

---

## Features

- 🤖 One-click fill of personal info, travel info, and accommodation
- 👨‍👩‍👧 Switch between multiple travelers (e.g. family members) from a dropdown
- 🔒 Configuration is stored **locally** in Tampermonkey storage — the script ships with **zero personal data**
- 📋 Removes the site's paste/copy restriction so you can paste freely
- 📥📤 Import / export config as JSON for backup or migration

---

## Installation

### 1. Install Tampermonkey

- Chrome / Edge: <https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo>
- Firefox: <https://addons.mozilla.org/firefox/addon/tampermonkey/>

After install, pin the Tampermonkey icon to your toolbar.

### 2. Install the userscript

Pick whichever is easiest:

**Option A — One-click install from GitHub (recommended)**
Open `mdac-autofill.user.js` in this repo, click the **Raw** button, and Tampermonkey will prompt you to install. Confirm.

**Option B — Open a local file (great for updates)**
Download `mdac-autofill.user.js`, then double-click it (or right-click → Open With → Google Chrome). Chrome opens the file, Tampermonkey detects it, and prompts you to install or update.

This requires a one-time setup:
1. Make sure **Chrome** is the default app for `.user.js` files. On macOS: right-click the file → *Get Info* → "Open with: Google Chrome" → *Change All…*
2. In `chrome://extensions`, find Tampermonkey → *Details* → enable **Allow access to file URLs**.

After that, every time you save a new version of the file locally, just double-click it again — Tampermonkey will offer to update the installed script (your saved config stays intact).

**Option C — Manual paste**
Open the Tampermonkey dashboard → "Create a new script" → paste the entire file → Save.

### 3. Configure your travelers

1. Open <https://imigresen-online.imi.gov.my/> and log in / start a new MDAC.
2. The floating panel **🛫 MDAC Autofill** appears in the top-right corner.
3. Click **⚙️ Edit Config**.
4. Copy the contents of [`config.example.json`](./config.example.json), paste into the textarea, and replace every field with your own real values.
5. Click **Save**. The traveler dropdown will populate.

### 4. Fill the form

1. Pick a traveler from the dropdown.
2. Click **🤖 Auto Fill**.
3. Review every field, then submit the form yourself.
4. Switch traveler → repeat.

---

## Configuration reference

The config is a single JSON object with two top-level keys: `shared` (info common to everyone on this trip) and `travelers` (per-person info).

### `shared`

| Field | Meaning | Example |
|---|---|---|
| `arrDt` | Date of arrival, **DD/MM/YYYY**. *Optional — defaults to tomorrow if omitted or empty.* | `"01/01/2030"` |
| `depDt` | Date of departure, **DD/MM/YYYY**. *Optional — defaults to tomorrow if omitted or empty.* | `"05/01/2030"` |
| `trvlMode` | Travel mode: `1`=AIR, `2`=LAND, `3`=SEA | `"1"` |
| `embark` | Country of embarkation, ISO-3 code (see [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3), or open DevTools and inspect the `<select id="embark">` options on the form) | `"USA"` |
| `vesselNm` | Flight number / vehicle plate / vessel name | `"XX1234"` |
| `email` | Contact email (also written into "confirm email") | `"your-email@example.com"` |
| `region` | Mobile country calling code, no leading `+` (see [E.164 list](https://en.wikipedia.org/wiki/List_of_country_calling_codes), or inspect the `<select id="region">` options) | `"1"` |
| `mobile` | Mobile number | `"5551234567"` |

### `shared.accommodation`

| Field | Meaning | Example |
|---|---|---|
| `stay` | Accommodation type: `01`=Hotel/Motel, `02`=Friends/Relatives, `99`=Others | `"01"` |
| `address1` | Address line 1 | `"123 EXAMPLE STREET"` |
| `address2` | Address line 2 (optional) | `""` |
| `state` | Malaysian state code (see table below) | `"14"` (WP Kuala Lumpur) |
| `postcode` | Postcode | `"50000"` |
| `city` | City name as it appears in the dropdown — script waits for the city list to load after state is selected | `"KUALA LUMPUR"` |

#### Malaysian state codes (commonly used)

| Code | State |
|---|---|
| `01` | Johor |
| `02` | Kedah |
| `03` | Kelantan |
| `04` | Melaka |
| `05` | Negeri Sembilan |
| `06` | Pahang |
| `07` | Pulau Pinang |
| `08` | Perak |
| `09` | Perlis |
| `10` | Selangor |
| `11` | Terengganu |
| `12` | Sabah |
| `13` | Sarawak |
| `14` | WP Kuala Lumpur |
| `15` | WP Labuan |
| `16` | WP Putrajaya |

> If a code above doesn't match what the site shows, open DevTools (F12) on the form, inspect the `<select id="accommodationState">` element, and read the actual `value` attributes.

### `travelers[]`

Each traveler is an object with these fields:

| Field | Meaning | Example |
|---|---|---|
| `label` | Display label in the dropdown (any text, optional) | `"Demo Adult 1"` |
| `name` | Full name as on passport | `"JOHN DOE"` |
| `passNo` | Passport number | `"X00000001"` |
| `nationality` | Nationality, ISO-3 code (same source as `embark` above) | `"USA"` |
| `pob` | Place of birth, ISO-3 code | `"USA"` |
| `sex` | `1`=Male, `2`=Female | `"1"` |
| `dob` | Date of birth, **DD/MM/YYYY** | `"01/01/1990"` |
| `passExpDte` | Passport expiry, **DD/MM/YYYY** | `"01/01/2032"` |

---

## Data privacy

🔒 **Your config never leaves your machine — by default.**

- The script uses Tampermonkey's `GM_setValue` API, which writes to the extension's local storage on this machine only.
- It is **not** sent to any server.

⚠️ **However**, if you turn on Tampermonkey's *Sync via Chrome* option (Tampermonkey dashboard → Settings → Config mode: Advanced → Sync), the config will be uploaded via `chrome.storage.sync` and synced to your Google account. **Do not enable that option** if you want to keep your config offline.

---

## FAQ

**Q: City field is empty after fill.**
A: The city dropdown is loaded async after the state is selected. The script retries for ~5 seconds. If your network is slow, click **🤖 Auto Fill** again.

**Q: Date fields didn't update.**
A: The site uses jQuery UI Datepicker; the script calls its API directly. Make sure the form has finished loading before clicking auto-fill (you should see the date input rendered with the calendar icon).

**Q: Some fields are blank.**
A: Open DevTools → Console and look for `MDAC:` warnings. The site occasionally renames `id`/`name` attributes; if that happens, please open an issue or PR.

**Q: How do I update my config later?**
A: Click **⚙️ Edit Config** any time. The textarea is pre-filled with your current config.

**Q: How do I back up my config?**
A: Click **📤 Export**. The full JSON is copied to your clipboard — save it somewhere safe.

**Q: I want to use this on a different computer.**
A: On computer A, click 📤 export and copy the JSON. On computer B, install the script, click ⚙️, paste, save.

---

## License

[MIT](./LICENSE)
