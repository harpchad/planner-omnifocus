# AI Agent Context: Microsoft Planner-OmniFocus Plugin

This document provides context for AI coding agents working on the planner-omnifocus plugin.

**⚠️ Important**: This plugin uses the Device Code Flow for OAuth authentication, which is different from the simple API token approach used in the Jira plugin. See the Authentication section below.

## Project Overview

**Type**: OmniFocus plugin (JavaScript)  
**Purpose**: Sync Microsoft Planner tasks to OmniFocus  
**Runtime**: OmniFocus Automation/Omni Automation (JavaScript for Automation)  
**Platform**: macOS, iOS, iPadOS  
**API**: Microsoft Graph API v1.0

## Key Constraints

### JavaScript Environment

✅ **Good news!** OmniFocus supports modern JavaScript (ES6+). You can use:
- `const` and `let` (preferred over `var`)
- Arrow functions
- Template literals
- Destructuring, spread operators
- Array methods (map, filter, find) - **Note**: `forEach` cannot be made async
- Promises and `async`/`await`
- All modern JavaScript features

**⚠️ Important**: Cannot use `await` inside `forEach` callbacks. Use `for...of` or traditional `for` loops instead when you need to await async operations.

### The ONE Critical Constraint

❌ **Credentials objects MUST be instantiated at plugin load time**

```javascript
(() => {
  // ✅ CORRECT: Create Credentials at top of IIFE (plugin load time)
  const credentials = new Credentials();
  
  const action = new PlugIn.Action((selection, sender) => {
    // ✅ Use the credentials instance here
    const cred = credentials.read("my-key");
    
    // ❌ WRONG: Cannot create new Credentials here!
    // const newCreds = new Credentials(); // Error: "Credential objects may only be constructed when loading a plug-in"
  });
  
  return action;
})();
```

**Why?** The OmniFocus Credentials API requires the object to be created during plugin initialization, not during action execution. This is a security/lifecycle constraint, not a JavaScript limitation.

### API Constraints

1. **Microsoft Graph API v1.0** - Uses `/me/planner/tasks` and related endpoints
   - **Authentication**: OAuth 2.0 using Device Code Flow
   - **Tokens**: Access tokens expire after 1 hour, must be refreshed
   - **Refresh tokens**: Long-lived, stored in Keychain for automatic renewal

2. **Device Code Flow** - OAuth flow for devices without browsers
   - User visits URL and enters code
   - Plugin checks authorization after user confirms (single check, not polling)
   - Returns access token and refresh token
   - More complex than API token but necessary for Microsoft Graph
   - **Note**: OmniFocus doesn't support timers, so we can't poll. User must complete auth before clicking OK.

3. **OmniFocus Credentials API** - Secure storage in macOS Keychain
   ```javascript
   const credentials = new Credentials();  // MUST be at plugin load time (top of IIFE)
   const credential = credentials.read(credentialKey);
   credentials.write(credentialKey, "oauth_tokens", JSON.stringify({
     access_token: "...",
     refresh_token: "...",
     expires_at: timestamp
   }));
   credentials.remove(credentialKey);
   ```

## Architecture

### Core Flow

1. **OAuth Authentication (Device Code Flow)**
   - Check for existing tokens in Keychain
   - If missing or expired, initiate Device Code Flow
   - Display URL and code to user
   - User completes authorization in browser
   - User clicks OK in alert after authorizing
   - Plugin checks for token (single request, not polling)
   - Store access token and refresh token in Keychain
   - Token refresh happens automatically when expired

2. **API Request**
   - Check if access token is expired
   - Refresh if needed using refresh token
   - Fetch tasks from Microsoft Planner
   - Use Bearer token authentication

3. **Task Synchronization**
   - **Existing tasks**: 
     - Sync completion status (mark complete/incomplete based on Planner)
     - Update descriptions/notes if enabled
     - Update due dates if enabled
   - **New tasks**: 
     - Create in OmniFocus inbox with tag
     - Add URL to task in note
     - Add description if enabled and available
     - Set due date if enabled and available
     - Mark complete if already complete in Planner
   - **Removed tasks**: Mark complete if no incomplete children

4. **Error Handling**
   - HTTP errors with specific messages (401, 403, 404)
   - Auto-refresh expired tokens
   - Device code flow timeout handling
   - JSON parsing errors
   - Date parsing errors

### Key Functions

#### Device Code Flow Functions

**`initiateDeviceCodeFlow(clientId, tenantId, scopes)`**
Starts the OAuth device code flow.

**Input**: 
- `clientId`: Azure AD application client ID
- `tenantId`: Azure AD tenant ID (or "common")
- `scopes`: Array of permission scopes

**Output**: Promise that resolves to tokens object
```javascript
{
  access_token: "eyJ0...",
  refresh_token: "0.AXEA...",
  expires_in: 3599,
  token_type: "Bearer"
}
```

**Flow**:
1. POST to `/oauth2/v2.0/devicecode` with client_id and scope
2. Display `user_code` and `verification_uri` to user
3. Poll `/oauth2/v2.0/token` every `interval` seconds
4. Return tokens when user authorizes

**`refreshAccessToken(clientId, tenantId, refreshToken)`**
Refreshes an expired access token.

**Input**: 
- `clientId`: Azure AD application client ID
- `tenantId`: Azure AD tenant ID
- `refreshToken`: Previously saved refresh token

**Output**: Promise that resolves to new tokens object

**Flow**:
1. POST to `/oauth2/v2.0/token` with refresh_token grant type
2. Return new access_token and refresh_token
3. Update stored tokens in Keychain

**`isTokenExpired(expiresAt)`**
Checks if the current access token is expired.

**Input**: `expiresAt` - Unix timestamp when token expires  
**Output**: Boolean - true if expired or expires within 5 minutes  

#### Task Sync Functions

**Main Action Flow**
1. Load or acquire OAuth tokens (device code flow if needed)
2. Check token expiration, refresh if needed
3. Fetch tasks from Microsoft Planner API
4. Parse response
5. Sync tasks (create/update/complete)
6. Show success/failure alert

## Configuration Options

```javascript
const tenantId = "common";  // Azure AD tenant ID or "common" for multi-tenant
const clientId = "YOUR_CLIENT_ID";  // Azure AD application (client) ID
const credentialKey = "planner-default";  // Keychain identifier
const omnifocusTagToUse = "planner";  // Tag for synced tasks
const plannerFilter = "all";  // "all", "plan:PLAN_ID", or "bucket:BUCKET_ID"
const syncDueDates = true;  // Sync Planner due dates to OmniFocus
const syncCompletionStatus = true;  // Sync completion status from Planner to OmniFocus
const syncDescriptions = true;  // Sync task descriptions/notes from Planner to OmniFocus
```

### Required Azure AD App Registration

Before using this plugin, you must register an application in Azure AD:

1. Go to https://portal.azure.com
2. Navigate to **Azure Active Directory** → **App registrations**
3. Click **New registration**
4. Set **Supported account types** to "Accounts in any organizational directory and personal Microsoft accounts"
5. **Redirect URI**: Leave blank (not needed for device code flow)
6. Copy the **Application (client) ID** - this is your `clientId`
7. Under **API permissions**, add:
   - `Tasks.Read` (Delegated)
   - `Tasks.ReadWrite` (Delegated) - if you want to mark tasks complete
8. **Important**: Enable public client flows:
   - Go to **Authentication** → **Advanced settings**
   - Set "Allow public client flows" to **Yes**

### syncDueDates Behavior

When `true`:
- Requests `dueDateTime` field from API
- Sets `newTask.dueDate` for new tasks
- Updates `existingTask.dueDate` for existing tasks
- Clears `dueDate` if Planner task has none

When `false`:
- Doesn't request dueDateTime field
- No due date operations

### syncCompletionStatus Behavior

When `true` (default):
- Checks `percentComplete` field (0 = incomplete, 100 = complete)
- Marks OmniFocus tasks complete when Planner tasks are complete
- Reopens OmniFocus tasks when Planner tasks are uncompleted
- New tasks created as complete if already complete in Planner

When `false`:
- Always marks existing tasks as incomplete (old behavior)
- Doesn't sync completion status

### syncDescriptions Behavior

When `true` (default):
- Fetches task details via `/planner/tasks/{taskId}/details` for each task
- Adds description to OmniFocus note (below URL)
- Updates description for existing tasks on each sync
- **Performance impact**: Makes one additional API call per task

When `false`:
- Doesn't fetch or sync descriptions
- Faster sync, minimal notes (only URL and metadata)

## Common Issues & Solutions

### Issue: "Credentials objects may only be constructed when loading a plug-in"
**Cause**: Trying to create `new Credentials()` inside the action function  
**Solution**: Move Credentials instantiation to top of IIFE (plugin load time)

```javascript
// ✅ CORRECT
(() => {
  const credentials = new Credentials();  // At plugin load time
  const action = new PlugIn.Action((selection, sender) => {
    const cred = credentials.read("key");
  });
  return action;
})();

// ❌ WRONG
(() => {
  const action = new PlugIn.Action((selection, sender) => {
    const credentials = new Credentials();  // Error!
  });
  return action;
})();
```

### Issue: HTTP 401 errors
**Cause**: Expired or invalid access token  
**Solution**: Plugin auto-refreshes using refresh token. If refresh fails, initiates new device code flow.

### Issue: Device code expired
**Cause**: User didn't authorize within timeout period (typically 15 minutes)  
**Solution**: Re-run plugin to generate new device code

### Issue: Tasks not syncing
**Cause**: Missing API permissions in Azure AD app  
**Solution**: Verify `Tasks.Read` delegated permission is granted in Azure portal

### Issue: Due dates not syncing
**Cause**: `syncDueDates` is `false`  
**Solution**: Set `syncDueDates = true` in configuration

## Testing Guidelines

### Test Scenarios

1. **First Run (No Tokens)**
   - No credentials → Should show device code flow
   - Display URL and code to user
   - Wait for authorization
   - Save tokens → Should store in Keychain
   - Run again → Should not re-prompt

2. **Token Refresh**
   - Expired access token → Should auto-refresh
   - Valid refresh token → Success
   - Invalid refresh token → Falls back to device code flow

3. **API Connectivity**
   - Valid credentials → Success alert with counts
   - Network error → Clear error message
   - Permission denied → 403 error with helpful message

4. **Task Creation**
   - New Planner task → Creates OmniFocus task
   - Task name: Task title from Planner
   - Task note: URL + description
   - Task tags: Includes configured tag

5. **Task Updates**
   - Existing task → Marks incomplete
   - With `syncDueDates=true` → Updates due date
   - Planner task removed → Marks complete (if no children)

6. **Due Date Syncing** (when enabled)
   - Planner task with due date → OmniFocus task gets due date
   - Existing task, date changed → OmniFocus task updated
   - Planner due date removed → OmniFocus due date cleared

### Debug Logging

Console.app shows debug output:
```
DEBUG: Checking token expiration...
DEBUG: Token expires at: 2025-11-22T15:30:00Z
DEBUG: Token is valid
DEBUG: Fetching tasks from: https://graph.microsoft.com/v1.0/me/planner/tasks
DEBUG: Response status: 200
DEBUG: Found 5 tasks
DEBUG: Creating task: Complete project documentation
DEBUG: Set due date for task: Fri Nov 22 2025...
```

## Code Style

- **Variables**: Use `const` for immutable values, `let` for mutable, descriptive names
- **Constants**: Uppercase with underscores (e.g., `HTTP_UNAUTHORIZED`)
- **Functions**: Arrow functions preferred for callbacks, traditional for standalone functions
- **Arrays**: Use modern methods (map, filter, find, forEach) over traditional for loops
- **Strings**: Template literals preferred over concatenation
- **Error handling**: Try-catch with specific error messages
- **Logging**: Use `console.log()` for DEBUG, `console.error()` for ERROR
- **Alerts**: User-friendly messages with actionable guidance

## File Structure

```
planner.omnifocusjs           # Main plugin file
├── Metadata (lines 1-10)     # Plugin info, version, identifier
├── Helper Functions          # OAuth flow, token refresh
├── Action Function           # Main sync logic
│   ├── Configuration        # User-editable settings
│   ├── Constants            # API endpoints, HTTP codes
│   ├── OAuth Management     # Device code flow, token refresh
│   ├── API Request          # Fetch tasks from Planner
│   ├── Response Parsing     # Handle Graph API response
│   ├── Task Sync            # Create/update/complete tasks
│   └── Error Handling       # Catch and display errors
└── Validation Function       # Always return true
```

## API Reference

### Microsoft Graph API - Planner

**Endpoint**: `GET https://graph.microsoft.com/v1.0/me/planner/tasks`  
**Auth**: Bearer token (OAuth 2.0)  
**Headers**:
- `Authorization: Bearer {access_token}`
- `Content-Type: application/json`

**Response**:
```json
{
  "@odata.context": "...",
  "value": [
    {
      "id": "task-id-123",
      "planId": "plan-id-456",
      "bucketId": "bucket-id-789",
      "title": "Complete project documentation",
      "percentComplete": 0,
      "dueDateTime": "2025-11-30T00:00:00Z",
      "assignments": {
        "user-id": {
          "@odata.type": "#microsoft.graph.plannerAssignment"
        }
      }
    }
  ]
}
```

### OAuth 2.0 Device Code Flow

**Step 1: Request Device Code**
```
POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/devicecode
Content-Type: application/x-www-form-urlencoded

client_id={clientId}&scope={scopes}
```

**Response**:
```json
{
  "user_code": "ABCD1234",
  "device_code": "BAQABAAEAAAAm...",
  "verification_uri": "https://microsoft.com/devicelogin",
  "expires_in": 900,
  "interval": 5,
  "message": "To sign in, use a web browser to open the page https://microsoft.com/devicelogin and enter the code ABCD1234 to authenticate."
}
```

**Step 2: Poll for Token**
```
POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:device_code
&client_id={clientId}
&device_code={device_code}
```

**Success Response** (200):
```json
{
  "token_type": "Bearer",
  "scope": "Tasks.Read Tasks.ReadWrite",
  "expires_in": 3599,
  "access_token": "eyJ0eXAiOiJKV1Qi...",
  "refresh_token": "0.AXEAHm..."
}
```

**Pending Response** (400):
```json
{
  "error": "authorization_pending",
  "error_description": "...",
  "error_codes": [...]
}
```

**Step 3: Refresh Token**
```
POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&client_id={clientId}
&refresh_token={refresh_token}
&scope={scopes}
```

### OmniFocus Automation API

**Task Creation**:
```javascript
const task = new Task(name, inbox.beginning);
task.addTag(tag);
task.note = "text";
task.dueDate = new Date("2025-11-30");
```

**Task Modification**:
```javascript
existingTask.markIncomplete();
existingTask.markComplete();
existingTask.dueDate = null;  // Clear due date
```

**Tags**:
```javascript
const tag = tags.byName("tagName") || new Tag("tagName");
```

## Version History

- **v1.0**: Initial release with Device Code Flow authentication, task syncing, due date sync

## Resources

- [Omni Automation Docs](https://omni-automation.com/omnifocus/)
- [Microsoft Graph API - Planner](https://learn.microsoft.com/en-us/graph/api/resources/planner-overview)
- [OAuth 2.0 Device Code Flow](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-device-code)
- [Azure AD App Registration](https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)

## Agent Instructions

When modifying this plugin:

1. **Use `const`/`let`** - Modern JavaScript is fully supported
2. **Test OAuth flow** - First run, token refresh, expiration
3. **Handle token expiration** - Always check and refresh before API calls
4. **Test device code flow** - Ensure timeout and error handling works
5. **Add debug logging** - Help users troubleshoot OAuth and API issues
6. **Update version number** - In metadata when making changes
7. **Preserve backward compatibility** - Default new features to `false`
8. **Test with actual Planner** - Use real Azure AD app and tasks
9. **Document configuration** - Add comments for new options
10. **Update README.md** - Reflect new features/changes

## Common Enhancement Patterns

### Adding a New Configuration Option

1. Add to configuration section with comment
2. Add default value (usually `false` for new features)
3. Use in conditional logic throughout sync
4. Update README.md Configuration section
5. Update version number
6. Commit with descriptive message

### Adding a New Planner Field to Sync

1. Check field name in Graph API documentation
2. Parse field from `task.fieldname` 
3. Set on OmniFocus task (new and existing)
4. Add error handling for parsing
5. Add debug logging
6. Test with tasks that have/don't have the field

### Improving Error Handling

1. Identify error scenario (HTTP code, OAuth error, etc.)
2. Add specific catch or check
3. Create user-friendly error message
4. Log detailed error to console
5. Provide actionable guidance (e.g., "Re-authorize in Azure portal")
6. Test error scenario

## Security Considerations

### Token Storage

- **Access tokens**: Stored in Keychain, expire after 1 hour
- **Refresh tokens**: Stored in Keychain, long-lived (90 days typical)
- **Never log tokens**: Sensitive data should not appear in console logs
- **Keychain protection**: macOS encrypts credentials automatically

### Azure AD App Configuration

- **Public client**: Must enable "Allow public client flows"
- **Permissions**: Request minimum necessary (Tasks.Read, Tasks.ReadWrite)
- **Redirect URI**: Not needed for device code flow
- **Tenant**: Use "common" for multi-tenant, specific tenant ID for single-tenant

### Best Practices

- Always use HTTPS for API calls
- Validate all server responses
- Handle token refresh failures gracefully
- Clear invalid tokens from Keychain
- Provide clear error messages for OAuth failures
- Never hardcode credentials or tokens in plugin code
