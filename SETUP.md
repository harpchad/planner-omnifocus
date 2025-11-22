# Quick Setup Guide

This guide will help you set up and test the Microsoft Planner OmniFocus plugin.

## Prerequisites Checklist

Before you begin, make sure you have:

- [ ] OmniFocus 3 or later installed
- [ ] A Microsoft account with access to Planner
- [ ] Access to Azure Portal (https://portal.azure.com)
- [ ] At least one task assigned to you in Microsoft Planner

## Step 1: Register Azure AD Application

1. Go to https://portal.azure.com
2. Sign in with your Microsoft account
3. Navigate to **Azure Active Directory**
4. Click **App registrations** in the left sidebar
5. Click **+ New registration**

### Registration Details

- **Name**: `OmniFocus Planner Sync`
- **Supported account types**: Select **"Accounts in any organizational directory and personal Microsoft accounts"**
- **Redirect URI**: Leave blank
- Click **Register**

### Copy Client ID

After registration, you'll see the **Overview** page:
1. Copy the **Application (client) ID** (it looks like: `12345678-1234-1234-1234-123456789abc`)
2. Save this somewhere - you'll need it in Step 3

### Configure Permissions

1. In the left sidebar, click **API permissions**
2. Click **+ Add a permission**
3. Click **Microsoft Graph**
4. Click **Delegated permissions**
5. Search for and check these permissions:
   - `Tasks.Read`
   - `Tasks.ReadWrite`
   - `offline_access`
6. Click **Add permissions**
7. **Optional**: If you have admin rights, click **Grant admin consent for [your org]**

### Enable Public Client Flows

1. In the left sidebar, click **Authentication**
2. Scroll down to **Advanced settings**
3. Find **Allow public client flows**
4. Toggle it to **Yes**
5. Click **Save**

✅ Azure AD setup complete!

## Step 2: Install the Plugin

### Option A: Download and Double-Click (Easiest)

1. Download `planner.omnifocusjs` to your Mac
2. Double-click the file
3. OmniFocus will prompt you to install
4. Choose **On My Mac** or **iCloud Drive**
5. Click **Install**

### Option B: Manual Installation

1. Open OmniFocus
2. Go to **Automation → Configure...**
3. Click the **Plug-Ins** tab
4. Click **Reveal in Finder**
5. Copy `planner.omnifocusjs` into the revealed folder
6. Close and reopen the Configure window to see the plugin

## Step 3: Configure Client ID

1. Open `planner.omnifocusjs` in a text editor (TextEdit, VS Code, etc.)
2. Find this line (around line 137):
   ```javascript
   const clientId = "YOUR_CLIENT_ID"; // Replace with your Azure AD Application (client) ID
   ```
3. Replace `YOUR_CLIENT_ID` with the Application (client) ID you copied in Step 1
4. **Optional**: Adjust other settings:
   ```javascript
   const omnifocusTagToUse = "planner";  // Change tag name if desired
   const syncDueDates = true;             // Enable/disable due date syncing
   ```
5. Save the file

## Step 4: First Sync

1. Open OmniFocus
2. Go to **Automation → 📋 Planner: Sync**
3. You'll see an alert with:
   ```
   To sign in, use a web browser to open the page 
   https://microsoft.com/devicelogin 
   and enter the code ABCD1234 to authenticate.
   
   Code: ABCD1234
   URL: https://microsoft.com/devicelogin
   
   Click OK after you've authorized the app in your browser.
   This code expires in 15 minutes.
   ```
4. **Do NOT click OK yet**
5. Open a web browser
6. Go to https://microsoft.com/devicelogin
7. Enter the code (e.g., `ABCD1234`)
8. Sign in with your Microsoft account
9. Review the permissions and click **Accept**
10. Return to OmniFocus and click **OK**
11. Wait a few seconds...
12. You should see a success alert:
    ```
    Planner Sync Complete
    
    Synced Microsoft Planner tasks
    
    ✓ Found 5 tasks
    ✓ Created 5 new tasks
    ✓ Updated 0 existing tasks
    ✓ Completed 0 removed tasks
    ```

✅ First sync complete!

## Step 5: Verify Sync

1. In OmniFocus, look for tasks tagged with `planner` (or your custom tag)
2. Check that task names match your Planner tasks
3. Open a task and verify:
   - Note contains the task URL (starts with `https://tasks.office.com/tasks/`)
   - Due date is set (if the Planner task has one and `syncDueDates` is enabled)

## Step 6: Test Subsequent Sync

1. Go to **Automation → 📋 Planner: Sync** again
2. This time, it should sync immediately without asking for authentication
3. You'll see the success alert with updated counts

## Troubleshooting

### "Configuration Required" Alert

**Problem**: You see an alert asking you to configure your client ID.

**Solution**: Make sure you completed Step 3 and saved the file with your actual client ID.

### Device Code Expired

**Problem**: You took too long to authorize and the code expired.

**Solution**: Run the plugin again to get a new code. You have 15 minutes to complete the authorization.

### "Authentication Failed" (401)

**Problem**: Access token is invalid.

**Solution**: 
1. The plugin should automatically try to refresh the token
2. If that fails, you'll be prompted for a new device code
3. Follow the device code flow again

### "Access Forbidden" (403)

**Problem**: Your app doesn't have the required permissions.

**Solution**:
1. Go back to Azure Portal
2. Verify `Tasks.Read` permission is added
3. Grant admin consent if required
4. Try syncing again

### No Tasks Found

**Problem**: Sync succeeds but no tasks are created.

**Solution**:
1. Verify you have tasks assigned to you in Microsoft Planner
2. Check the Planner web interface: https://tasks.office.com
3. Make sure at least one task is assigned to your account

### Check Debug Logs

1. Open **Console.app** (macOS)
2. In the search field, type: `OmniFocus`
3. Run the plugin again
4. Look for messages starting with:
   - `DEBUG:` - Normal operation
   - `ERROR:` - Something went wrong
   - `SUCCESS:` - Sync completed

## Next Steps

### Daily Use

- Run **Automation → 📋 Planner: Sync** whenever you want to sync tasks
- Consider setting up an automation shortcut or running it at the start of your day

### Customization

Edit `planner.omnifocusjs` to customize:
- Tag name (`omnifocusTagToUse`)
- Due date syncing (`syncDueDates`)
- Credential storage key (`credentialKey`)

### Reset Authentication

If you need to re-authenticate:

**Method 1**: Let it fail naturally
1. Wait for access token to expire (1 hour)
2. Wait for refresh token to expire (90 days)
3. Plugin will prompt for device code flow automatically

**Method 2**: Manual reset
1. Open **Keychain Access** app
2. Search for `planner-default` (or your custom `credentialKey`)
3. Delete the entry
4. Run the plugin again

## Common Workflows

### Adding New Tasks

1. Create task in Microsoft Planner
2. Assign it to yourself
3. Run **Planner: Sync** in OmniFocus
4. New task appears in OmniFocus inbox with `planner` tag

### Completing Tasks

1. Complete task in OmniFocus
2. **Note**: Currently one-way sync (OmniFocus → Planner sync not yet implemented)
3. Complete the task in Planner as well
4. Next sync will see it's gone from Planner and won't recreate it

### Removing Sync

If you want to stop syncing a task:
1. Remove the `planner` tag from the task in OmniFocus
2. The plugin will ignore it on future syncs

## Support

- **Documentation**: See [README.md](README.md) for full documentation
- **Issues**: Report bugs or request features on GitHub
- **Developer Docs**: See [AGENTS.md](AGENTS.md) for technical details

## Security Notes

- Your Microsoft password is **never** stored
- Access tokens are encrypted in macOS Keychain
- Device codes are temporary (15 minutes) and single-use
- Access tokens expire after 1 hour (auto-refreshed)
- Refresh tokens expire after ~90 days (requires re-auth)

---

**Congratulations!** You've successfully set up the Microsoft Planner OmniFocus plugin. 🎉
