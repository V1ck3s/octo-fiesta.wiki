This guide explains how to obtain your Deezer ARL token required to configure octo-fiesta with Deezer.

## Prerequisites

- An active Deezer account (free or premium)
- A web browser (Chrome, Firefox, Edge, etc.)

## Step 1 - Log into Deezer

1. Open your browser and go to **[https://www.deezer.com/](https://www.deezer.com/)**
2. Log in with your Deezer credentials (email & password)
3. Wait for the page to fully load

## Step 2 - Extract Your ARL Token Using Browser Developer Tools

This method works on all modern browsers. Screenshots below are from Google Chrome, but the process is similar in Firefox, Edge, and Safari.

1. **Open Developer Tools:**
   - **Chrome/Edge:** Press `F12` or `Ctrl+Shift+I` (Windows/Linux) / `Cmd+Option+I` (Mac)
   - **Firefox:** Press `F12` or `Ctrl+Shift+K` (Windows/Linux) / `Cmd+Option+K` (Mac)
   - **Safari:** Enable Developer menu in Preferences, then press `Cmd+Option+I`

2. **Navigate to Cookies:**
   - Click on the **`Application`** tab (Chrome/Edge) or **`Storage`** tab (Firefox)
   - In the left sidebar, expand **`Cookies`**
   - Click on **`https://www.deezer.com`**

3. **Find Your ARL Token:**
   - Look for the cookie named **`arl`** in the list
   - Click on it to display its value
   - The **Value** column contains your ARL token

4. **Copy the ARL Token:**
   - Select and copy the entire value from the **Value** column
   - This is your `DEEZER_ARL` token

## Step 3 - Configure octo-fiesta

Once you have your ARL token, add it to your environment configuration:

### Using Docker (`.env` file):

```env
MUSIC_SERVICE=Deezer
DEEZER_ARL=your_arl_token_here
DEEZER_QUALITY=FLAC  # Optional: FLAC, MP3_320, MP3_128
```

### Using `appsettings.json`:

```json
{
  "Subsonic": {
    "MusicService": "Deezer"
  },
  "Deezer": {
    "Arl": "your_arl_token_here",
    "ArlFallback": "",
    "Quality": "FLAC"
  }
}
```

## Step 4 - Verify Configuration

When you start octo-fiesta, you should see a startup validation message:

```
========================================
       octo-fiesta starting up...       
========================================

  Deezer ARL (primary): ea6a********
  Deezer ARL (fallback): NOT CONFIGURED
  Deezer Quality: FLAC
  Deezer ARL (primary): VALID
    -> User ID: 123456789
    -> Account Type: premium

========================================
       Startup validation complete      
========================================
```

If your ARL token is invalid or expired, you'll see an error message and will need to retrieve a new token.

## Troubleshooting

### "Invalid ARL" error
- Your ARL token may have expired. Deezer ARL tokens can expire after a period of time.
- Solution: Log out from www.deezer.com, log back in, and retrieve a fresh ARL token.

### "Unable to verify ARL" error
- Check your internet connection
- Verify that you can access https://www.deezer.com from your server
- Make sure there are no firewall rules blocking Deezer API access

### ARL Token Expiration
Deezer ARL tokens can expire. If downloads suddenly stop working:
1. Log into https://www.deezer.com again
2. Extract a new ARL token using the steps above
3. Update your configuration
4. Restart octo-fiesta

## Fallback ARL Token (Optional)

You can configure a fallback ARL token in case your primary token fails or expires:

```env
DEEZER_ARL=primary_arl_token
DEEZER_ARL_FALLBACK=fallback_arl_token
```

This is useful if you have multiple Deezer accounts or want to ensure uninterrupted service.

## Quality Options

Deezer supports multiple quality levels:

- **`FLAC`** - Lossless FLAC (CD quality, 16-bit/44.1kHz) - Requires Deezer Premium/HiFi
- **`MP3_320`** - MP3 320 kbps - Requires Deezer Premium
- **`MP3_128`** - MP3 128 kbps - Available for all accounts

If not specified, octo-fiesta will automatically use the highest quality available for your account.

---

**Note:** Your Deezer subscription tier determines which qualities are available to you. FLAC quality requires a Deezer HiFi subscription.
