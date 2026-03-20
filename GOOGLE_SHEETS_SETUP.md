# Google Sheets Backend Setup for Porchpal Tester Waitlist

## Step 1: Create the Google Sheet

1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet
2. Name it: **Porchpal Tester Registrations**
3. In **Row 1**, add these headers (one per column, A through J):

| A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|
| Timestamp | ID | Full Name | Phone | Email | Device | House Hunting | Area | Source | Notes |

## Step 2: Add the Apps Script

1. In your Google Sheet, go to **Extensions → Apps Script**
2. Delete any existing code in the editor
3. Paste the code below:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);

    sheet.appendRow([
      data.registered_at || new Date().toISOString(),
      data.id || '',
      data.full_name || '',
      data.phone || '',
      data.email || '',
      data.device || '',
      data.house_hunting || '',
      data.area || '',
      data.source || '',
      data.notes || ''
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ status: 'ok' }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ status: 'error', message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

4. Click **Save** (Ctrl+S)

## Step 3: Deploy as Web App

1. Click **Deploy → New deployment**
2. Click the gear icon next to "Select type" and choose **Web app**
3. Set:
   - **Description**: Porchpal tester registration
   - **Execute as**: Me
   - **Who has access**: Anyone
4. Click **Deploy**
5. Authorize when prompted (click through the "unsafe" warning — it's your own script)
6. **Copy the Web app URL** — it looks like:
   ```
   https://script.google.com/macros/s/AKfycbx.../exec
   ```

## Step 4: Update index.html

Open `index.html` and replace `YOUR_APPS_SCRIPT_URL_HERE` on line 554 with the URL you copied:

```javascript
const SHEET_URL = 'https://script.google.com/macros/s/AKfycbx.../exec';
```

## Testing

1. Open `index.html` in a browser
2. Fill out and submit the form
3. Check your Google Sheet — the row should appear within a few seconds

## Notes

- The form also saves to `localStorage` as a fallback if the network request fails
- Duplicate phone numbers are blocked on the client side via localStorage
- The Apps Script runs under your Google account, so you have full access to the data
