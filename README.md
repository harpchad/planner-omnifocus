# planner-omnifocus

An OmniFocus plugin for syncing Microsoft Planner tasks using OAuth 2.0 Device Code Flow authentication.

## Features

- **OAuth 2.0 Authentication**: Secure authentication using Device Code Flow (no passwords stored)
- **Automatic Token Refresh**: Access tokens automatically refresh when expired
- **Task Synchronization**: Creates new tasks, updates existing ones, and completes removed tasks
- **Due Date Syncing**: Optional syncing of Planner due dates to OmniFocus
- **Secure Storage**: Tokens stored in macOS Keychain, never in plain text
- **Microsoft Graph API v1.0**: Uses latest stable API endpoints

## Prerequisites

### 1. Azure AD App Registration

Before using this plugin, you **must** register an application in Azure AD:

1. Go to https://portal.azure.com
2. Navigate to **Azure Active Directory** → **App registrations**
3. Click **New registration**
4. Configure the registration:
   - **Name**: "OmniFocus Planner Sync" (or your preferred name)
   - **Supported account types**: "Accounts in any organizational directory and personal Microsoft accounts"
   - **Redirect URI**: Leave blank (not needed for device code flow)
5. Click **Register**
6. **Copy the Application (client) ID** - you'll need this for the plugin configuration
7. Navigate to **API permissions**:
   - Click **Add a permission**
   - Select **Microsoft Graph**
   - Select **Delegated permissions**
   - Add these permissions:
     - `Tasks.Read` (required)
     - `Tasks.ReadWrite` (optional, for marking tasks complete)
     - `offline_access` (required for token refresh)
   - Click **Add permissions**
   - **Optional**: Click **Grant admin consent** if you have admin rights
8. Navigate to **Authentication**:
   - Under **Advanced settings**, find **Allow public client flows**
   - Set to **Yes**
   - Click **Save**

### 2. OmniFocus

- OmniFocus 3 or later (macOS, iOS, or iPadOS)
- Omni Automation support enabled

## Installation

### Method 1: Double-Click Installation (Easiest)

1. Download `planner.omnifocusjs` from this repository
2. **macOS**: Double-click the file or select it and choose File → Open
   - An installation dialog will appear
   - Choose where to install (On My Mac or iCloud Drive)
   - Click "Install"
3. **iOS/iPadOS**: Tap the file in Files app
   - Installation dialog will appear
   - Choose storage location
   - Tap "Install"

### Method 2: Manual Installation

1. Download `planner.omnifocusjs` from this repository
2. Open OmniFocus
3. Go to **Automation → Configure...** (or **Automation → Plug-Ins...**)
4. Click the **Plug-Ins** tab
5. Click **Reveal in Finder** (or **Add Linked Folder...** to use a custom location)
6. Copy `planner.omnifocusjs` into the revealed folder
7. The plugin will appear in the Automation menu

### Method 3: Linked Folder (Advanced)

For easier management, you can use a linked folder:

1. Create a folder for your OmniFocus plugins (e.g., `~/Documents/OmniFocus Plug-Ins`)
2. Place `planner.omnifocusjs` in this folder
3. In OmniFocus: **Automation → Configure... → Plug-Ins tab**
4. Click **Add Linked Folder...**
5. Select your created folder
6. All plugins in this folder will now be available

## Configuration

Before first run, you must configure the plugin with your Azure AD Application (client) ID:

1. Open the plugin file in a text editor
2. Find the configuration section (around line 135):

```javascript
// Configuration
const tenantId = "common"; // Use "common" for multi-tenant, or your specific tenant ID
const clientId = "YOUR_CLIENT_ID"; // Replace with your Azure AD Application (client) ID
const credentialKey = "planner-default";
const omnifocusTagToUse = "planner";
const plannerFilter = "all"; // "all", "plan:PLAN_ID", or "bucket:BUCKET_ID"
const syncDueDates = true;
```

3. Replace `YOUR_CLIENT_ID` with the Application (client) ID from your Azure AD app registration
4. Optionally customize other settings:
   - `tenantId`: Use "common" for personal and work accounts, or your specific tenant ID for single-tenant
   - `credentialKey`: Unique identifier for Keychain storage (change if using multiple configurations)
   - `omnifocusTagToUse`: Tag name for synced tasks (supports nested tags like "Work : Planner")
   - `syncDueDates`: Set to `true` to sync Planner due dates to OmniFocus
5. Save the file

## Usage

### First Run

1. Open OmniFocus
2. Run the plugin: **Automation → 📋 Planner: Sync**
3. You'll see an alert with:
   - A URL to visit (https://microsoft.com/devicelogin)
   - A device code to enter
4. Open the URL in your browser
5. Enter the device code
6. Sign in with your Microsoft account
7. Grant the requested permissions
8. Return to OmniFocus and click **OK**
9. The plugin will complete the authentication and sync your tasks

### Subsequent Runs

1. Run the plugin: **Automation → 📋 Planner: Sync**
2. The plugin will:
   - ✓ Check if access token is expired and refresh if needed
   - ✓ Fetch all tasks assigned to you from Microsoft Planner
   - ✓ Create OmniFocus tasks for new Planner tasks
   - ✓ Update existing tasks (mark incomplete, update due dates)
   - ✓ Complete tasks that no longer exist in Planner (if no incomplete children)
3. You'll see a success alert with sync statistics

### Success/Failure Notifications

The plugin shows user-friendly alerts:
- **Success**: Shows count of found, created, updated, and completed tasks
- **Failure**: Shows specific error with actionable guidance

## How It Works

### Task Identification

- Tasks are identified by their Planner task ID stored in the OmniFocus note
- The note contains the task URL: `https://tasks.office.com/tasks/{taskId}`
- You can edit the task name in OmniFocus without breaking the sync
- If you remove the tag from a task, the plugin will no longer sync it

### Synchronization Behavior

- **New Tasks**: Created in OmniFocus inbox with tag and note containing task URL
- **Existing Tasks**: Marked incomplete (reopened if previously completed)
- **Removed Tasks**: Marked complete if no incomplete children
- **Due Dates**: Synced from Planner if `syncDueDates` is enabled

### Token Management

- **Access Token**: Valid for 1 hour, automatically refreshed when expired
- **Refresh Token**: Long-lived (typically 90 days), stored in Keychain
- **Automatic Refresh**: Plugin checks token expiration before each sync
- **Re-authentication**: If refresh fails, you'll be prompted for device code flow again

## Configuration Options

### tenantId

- **"common"**: For personal Microsoft accounts and multi-tenant scenarios (recommended)
- **Specific tenant ID**: For single-tenant Azure AD scenarios
- Get your tenant ID from Azure portal if needed

### plannerFilter

- **"all"**: Sync all tasks assigned to you (default)
- **"plan:PLAN_ID"**: Sync tasks from a specific plan (future feature)
- **"bucket:BUCKET_ID"**: Sync tasks from a specific bucket (future feature)

**Note**: Current version syncs all tasks. Plan/bucket filtering is planned for future release.

### syncDueDates

- **`true`**: Sync due dates from Planner to OmniFocus
  - New tasks get due dates from Planner
  - Existing tasks have due dates updated if changed in Planner
  - Due dates are cleared if removed from Planner
- **`false`**: Don't sync due dates

### omnifocusTagToUse

- Single tag: `"planner"`
- Nested tag: `"Work : Projects : Planner"`
- The tag will be created automatically if it doesn't exist

## Troubleshooting

### Plugin Not Appearing in Automation Menu

**Check plugin location:**
1. Go to **Automation → Configure... → Plug-Ins tab**
2. Verify the plugin appears in the list
3. If not, check you copied the file to the correct folder
4. Click **Reveal in Finder** to see the plugins folder

**Verify file extension:**
- File must end with `.omnifocusjs`
- Not `.js` or `.txt`

### Configuration Error: "Configuration Required"

**Cause**: Client ID not configured in plugin code

**Solution**:
1. Edit `planner.omnifocusjs`
2. Replace `YOUR_CLIENT_ID` with your actual Azure AD Application (client) ID
3. Save the file

### Authentication Errors (401, 403)

**Error 401 - Authentication Failed:**
- Access token may be invalid or expired
- Plugin automatically attempts to refresh the token
- If refresh fails, you'll be prompted for device code flow again
- Check that your Azure AD app permissions are granted

**Error 403 - Access Forbidden:**
- Your Azure AD app may lack necessary permissions
- Verify `Tasks.Read` permission is added and granted
- Check admin consent is granted if required by your organization

### Device Code Expired

**Cause**: You didn't authorize within the timeout period (typically 15 minutes)

**Solution**:
1. Run the plugin again to generate a new device code
2. Complete the authorization more quickly

### No Tasks Synced

**Possible causes:**
1. No tasks are assigned to you in Planner
2. API permissions not granted
3. Network connectivity issues

**Debug steps:**
1. Open **Console.app** (macOS)
2. Filter for "OmniFocus"
3. Run the plugin
4. Look for ERROR or DEBUG messages
5. Check that tasks appear in Microsoft Planner web interface

### Tasks Not Completing

**Cause**: Tasks with incomplete children won't auto-complete (by design)

**Solution**:
- Manually complete child tasks first
- Or manually complete the parent task

### Due Dates Not Syncing

**Cause**: `syncDueDates` is `false` in configuration

**Solution**:
1. Edit `planner.omnifocusjs`
2. Set `syncDueDates = true`
3. Save the file
4. Run sync again

## Viewing Detailed Logs

### macOS

1. Open **Console.app**
2. In the search field, enter "OmniFocus"
3. Run the plugin
4. Look for messages prefixed with:
   - `DEBUG:` - Normal operation details
   - `ERROR:` - Error conditions
   - `SUCCESS:` - Successful completion

### Example Log Output

```
DEBUG: Loaded tokens from Keychain
DEBUG: Token is valid, expires in 45 minutes
DEBUG: Fetching tasks from: https://graph.microsoft.com/v1.0/me/planner/tasks
DEBUG: Response status: 200
DEBUG: Found 12 tasks
DEBUG: First task keys: id, title, planId, bucketId, dueDateTime, assignments
DEBUG: Set due date for Project Documentation: Fri Nov 22 2025 00:00:00 GMT-0500
SUCCESS: Planner sync complete. Found 12, Created 3, Updated 9, Completed 0
```

## Managing Credentials

### Viewing Stored Tokens

**macOS Keychain Access:**
1. Open **Keychain Access** app
2. Search for your credential key (e.g., "planner-default")
3. You'll see the credential entry (but tokens are encrypted)

### Resetting Credentials

**Method 1 - Delete via Keychain Access (macOS):**
1. Open **Keychain Access** app
2. Search for your credential key (e.g., "planner-default")
3. Delete the credential entry
4. Re-run the plugin to re-authenticate

**Method 2 - Let Plugin Handle It:**
1. If authentication fails (401 error), the plugin automatically removes invalid credentials
2. Simply run the plugin again to re-authenticate

**Method 3 - Manual Code Edit:**
1. Edit the plugin code temporarily
2. Add `credentials.remove(credentialKey);` at the start of the action
3. Run the plugin once
4. Remove the line and save
5. Run the plugin again to re-authenticate

## Security & Privacy

### What's Stored

- **Keychain**: OAuth access token, refresh token, expiration timestamp
- **Plugin Code**: Azure AD client ID, configuration settings
- **OmniFocus**: Task names, notes (containing task URLs), tags, due dates

### What's NOT Stored

- Your Microsoft password
- Your device code
- Task descriptions or other Planner metadata (only what's shown in OmniFocus)

### Security Best Practices

- Never share your `client_id` publicly if using a single-tenant app
- Use "common" tenant for personal use
- Regularly review app permissions in Azure portal
- Revoke access if you stop using the plugin (Azure portal → App registrations → Your app → Permissions)

## Limitations

- **Read-only sync**: Currently only syncs from Planner to OmniFocus (one-way)
- **All tasks**: Currently syncs all assigned tasks (plan/bucket filtering coming soon)
- **No descriptions**: Planner task descriptions not yet synced to notes
- **No attachments**: Planner attachments not synced
- **No checklists**: Planner checklist items not synced as subtasks
- **Token lifetime**: Access tokens expire after 1 hour (auto-refreshed)
- **Refresh token lifetime**: Refresh tokens typically expire after 90 days (requires re-auth)

## Planned Features

- [ ] Filter by specific plan or bucket
- [ ] Sync task descriptions to OmniFocus notes
- [ ] Sync checklist items as subtasks
- [ ] Two-way sync (update Planner from OmniFocus)
- [ ] Support for task assignments
- [ ] Custom field mapping
- [ ] Progress tracking (percentComplete)

## Changelog

### Version 1.0 (2025-11-22)

- Initial release
- OAuth 2.0 Device Code Flow authentication
- Task synchronization (create, update, complete)
- Automatic token refresh
- Due date syncing (optional)
- Secure Keychain storage
- Comprehensive error handling
- Debug logging

## Technical Details

### Device Code Flow

This plugin uses OAuth 2.0 Device Code Flow, which is designed for devices without browsers:

1. **Request device code**: Plugin requests a device code from Microsoft
2. **Display to user**: User sees URL and code in alert
3. **User authorizes**: User visits URL in browser, enters code, signs in
4. **Poll for token**: Plugin polls Microsoft for access token
5. **Token granted**: Once authorized, tokens are returned and stored

### API Endpoints Used

- **Authentication**:
  - `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/devicecode`
  - `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token`
  
- **Microsoft Graph**:
  - `GET https://graph.microsoft.com/v1.0/me/planner/tasks`

### Required Permissions

- `Tasks.Read` - Read Planner tasks
- `Tasks.ReadWrite` - Update Planner tasks (for future two-way sync)
- `offline_access` - Receive refresh tokens

## Resources

- [Microsoft Graph API - Planner](https://learn.microsoft.com/en-us/graph/api/resources/planner-overview)
- [OAuth 2.0 Device Code Flow](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-device-code)
- [Omni Automation Documentation](https://omni-automation.com/omnifocus/)
- [Azure AD App Registration](https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)

## Support

- **Issues**: [GitHub Issues](https://github.com/harpchad/planner-omnifocus/issues)
- **Documentation**: See [AGENTS.md](AGENTS.md) for developer documentation

## Credits

- **Author**: [Chad Harp](https://github.com/harpchad)
- **Inspired by**: [jira-omnifocus-improved](https://github.com/harpchad/jira-omnifocus-improved)

## License

MIT License - See LICENSE file for details
