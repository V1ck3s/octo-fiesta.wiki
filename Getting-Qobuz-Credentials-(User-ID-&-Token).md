This guide explains how to obtain your Qobuz User ID and User Auth Token required to configure octo-fiesta with Qobuz.

## Prerequisites

- An active Qobuz account (free or premium)
- A web browser (Chrome, Firefox, Edge, etc.)

## Step 1 - Log into the Qobuz Web Player

1. Open your browser and go to **[https://play.qobuz.com/](https://play.qobuz.com/)**
2. Log in with your Qobuz credentials (email & password)
3. Wait for the page to fully load

## Step 2 - Extract Your Credentials Using Browser Developer Tools

This method works on all modern browsers. Screenshots below are from Google Chrome, but the process is similar in Firefox, Edge, and Safari.

1. **Open Developer Tools:**
   - **Chrome/Edge:** Press `F12` or `Ctrl+Shift+I` (Windows/Linux) / `Cmd+Option+I` (Mac)
   - **Firefox:** Press `F12` or `Ctrl+Shift+K` (Windows/Linux) / `Cmd+Option+K` (Mac)
   - **Safari:** Enable Developer menu in Preferences, then press `Cmd+Option+I`

2. **Navigate to Local Storage:**
   - Click on the **`Application`** tab (Chrome/Edge) or **`Storage`** tab (Firefox)
   - In the left sidebar, expand **`Local Storage`**
   - Click on **`https://play.qobuz.com`**

3. **Find Your Credentials:**
   - Look for the key named **`localuser`** in the list
   - Click on it to display its value
   - You'll see a JSON object with several fields

4. **Copy the Required Values:**
   - **`token`** → This is your `QOBUZ_USER_AUTH_TOKEN`
   - **`id`** → This is your `QOBUZ_USER_ID`

![Example of Local Storage view](https://i.imgur.com/eFJNfOB.png)
*(Screenshot showing where to find the token and id)*

## Step 3 - Configure octo-fiesta

Once you have your credentials, add them to your environment configuration:

### Using Docker (`.env` file):

```env
MUSIC_SERVICE=Qobuz
QOBUZ_USER_AUTH_TOKEN=your_token_here
QOBUZ_USER_ID=your_user_id_here
QOBUZ_QUALITY=FLAC  # Optional: FLAC, FLAC_24_HIGH, FLAC_24_LOW, FLAC_16, MP3_320
```

### Using `appsettings.json`:

```json
{
  "Subsonic": {
    "MusicService": "Qobuz"
  },
  "Qobuz": {
    "UserAuthToken": "your_token_here",
    "UserId": "your_user_id_here",
    "Quality": "FLAC"
  }
}
```

### Token from another Qobuz app

A user auth token only works with the app that issued it. The steps above give a token of the web player, whose App ID and secret octo-fiesta fetches on its own. If your token comes from another Qobuz app, such as the desktop or mobile one, also set that app's ID and secret:

```env
QOBUZ_APP_ID=your_app_id
QOBUZ_APP_SECRET=your_app_secret
```

## Step 4 - Verify Configuration

When you start octo-fiesta, you should see a startup validation message:

```
========================================
       octo-fiesta starting up...       
========================================

  Qobuz UserAuthToken: mhs4********
  Qobuz UserId: 8807208
  Qobuz Quality: FLAC
  Qobuz credentials: VALID
    -> User ID: 8807208

========================================
       Startup validation complete      
========================================
```

If your credentials are invalid or expired, you'll see an error message and will need to retrieve new credentials.

## Troubleshooting

### "Invalid credentials" error
- Your token may have expired. Qobuz tokens can expire after a period of inactivity.
- Solution: Log out from play.qobuz.com, log back in, and retrieve fresh credentials.

### "Unable to verify credentials" error
- Check your internet connection
- Verify that you can access https://www.qobuz.com from your server
- Make sure there are no firewall rules blocking Qobuz API access

### Token expiration
Qobuz tokens can expire. If downloads suddenly stop working:
1. Log into https://play.qobuz.com again
2. Extract new credentials using the steps above
3. Update your configuration
4. Restart octo-fiesta

## Quality Options

Qobuz supports multiple quality levels:

- **`FLAC`** - Standard FLAC (CD quality, 16-bit/44.1kHz)
- **`FLAC_24_HIGH`** - Hi-Res 24-bit high quality (up to 24-bit/192kHz)
- **`FLAC_24_LOW`** - Hi-Res 24-bit standard quality (up to 24-bit/96kHz)
- **`FLAC_16`** - FLAC 16-bit
- **`MP3_320`** - MP3 320 kbps

If not specified, octo-fiesta will automatically use the highest quality available for your account.

---

**Note:** Your Qobuz subscription tier determines which qualities are available to you. Hi-Res formats require a Qobuz Sublime/Studio subscription.
