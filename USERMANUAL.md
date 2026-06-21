# RenovoDoc User Manual

This manual explains the main workflows in RenovoDoc: creating projects, documenting rooms, managing photos and todos, tracking materials and costs, generating PDF reports, and syncing with Google Drive.

Website: https://olympstack.com  
Support: https://olympstack.com/support

## 1. First Start

After launching RenovoDoc, the main navigation appears in the bottom bar:

- `Projects`
- `All Materials`
- `Sync`
- `Settings`

Start with `Projects`. Most other sections work in the context of a specific project and its rooms.

![Projects overview with bottom navigation bar](screenshots/RenovoDocProjectsOverviewLightMode.png)

## 2. Create A Project

Open `Projects`, then select the `+` button or `New Project`.

Fill in:

| Field | Description |
| --- | --- |
| Name | Short display name for the project |
| Description | Optional notes about the project (address, scope, client) |

Save the project. It appears in the project list with a creation date.

To edit a project, open the project menu and choose `Edit`. To delete a project, choose `Delete` — this also removes all rooms, photos, todos, and materials associated with the project.

<table>
<tr>
<td><img src="screenshots/RenovoDocNewProjectLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocNewProjectDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>New project dialog — Light Mode</em></td>
<td align="center"><em>New project dialog — Dark Mode</em></td>
</tr>
</table>

## 3. Add And Manage Rooms

Open a project, then select `Add Room`.

Fill in:

| Field | Description |
| --- | --- |
| Name | Room label (e.g. Kitchen, Bathroom, Living Room) |
| Description | Markdown notes about the room's current state or planned work |

Rooms are listed under the project. Open a room to access its photos, todos, and materials.

Common room actions:

| Action | How |
| --- | --- |
| Open room | Select the room card |
| Edit room | Open room menu, choose `Edit` |
| Delete room | Open room menu, choose `Delete` |

<table>
<tr>
<td><img src="screenshots/RenovoDocEmptyProjectOverviewWithAddRoomButtonLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocProjectDashboardOverviewRoomsLightMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Empty project — Add Room button</em></td>
<td align="center"><em>Project with rooms</em></td>
</tr>
</table>

<table>
<tr>
<td><img src="screenshots/RenovoDocNewRoomLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocNewRoomDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>New room dialog — Light Mode</em></td>
<td align="center"><em>New room dialog — Dark Mode</em></td>
</tr>
</table>

## 4. Document Rooms With Photos

Inside a room, open the `Photos` tab and select `Add Photo`.

- Choose one or more photos from your device.
- Photos are stored locally and displayed in a gallery view.
- Tap a photo to preview it.
- Photos can be included in PDF reports.

To remove a photo, open the photo menu and select `Delete`.

<table>
<tr>
<td><img src="screenshots/RenovoDocPhotosOverviewLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocPhotosOverviewDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Photo gallery — Light Mode</em></td>
<td align="center"><em>Photo gallery — Dark Mode</em></td>
</tr>
</table>

## 5. Manage Todos And Tasks

Each room has a todo list with a kanban board view.

### Create A Todo

Open the `Todos` tab inside a room, then select `Add Todo`.

Fill in:

| Field | Description |
| --- | --- |
| Title | Short task description |
| Description | Optional markdown notes about the task |
| Status | Initial kanban column (e.g. Open) |

~~~### Kanban Board

The kanban board shows todos as cards organized by status column. Common statuses: `Open`, `In Progress`, `Done`.

| Action | How |
| --- | --- |
| Move a todo | Drag the card to a different column |
| Open todo details | Select the card |
| Edit a todo | Open todo menu, choose `Edit` |
| Delete a todo | Open todo menu, choose `Delete` |~~~

### Todo Comments

Open a todo to view its detail screen. Select `Add Comment` to leave a note, decision, or update.

Comments are included in the room's PDF report when the `Include Comments` option is selected.

<table>
<tr>
<td><img src="screenshots/RenovoDocTodoKanbanBoardLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocTodoKanbanBoardDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Kanban board — Light Mode</em></td>
<td align="center"><em>Kanban board — Dark Mode</em></td>
</tr>
</table>

<table>
<tr>
<td><img src="screenshots/RenovoDocTodoDetailViewWithPhotosAndCommentsLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocTodoDetailViewWithPhotosAndCommentsDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Todo detail with photos and comments — Light Mode</em></td>
<td align="center"><em>Todo detail with photos and comments — Dark Mode</em></td>
</tr>
</table>

<table>
<tr>
<td><img src="screenshots/RenovoDocTodoOverviewFilterAndSortLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocTodoOverviewFilterAndSortDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Todo overview across all projects — Light Mode</em></td>
<td align="center"><em>Todo overview across all projects — Dark Mode</em></td>
</tr>
</table>

## 6. Track Materials And Costs

RenovoDoc lets you log material purchases and bills per room.

### Add A Material Bill

Inside a room, open the `Materials` tab, then select `Add Bill`.

Fill in:

| Field | Description |
| --- | --- |
| Name | Description of the material or purchase |
| Amount | Cost in the configured currency |
| Date | Purchase or invoice date |
| Status | Open or closed |

Bills are listed per room with totals. Mark a bill as `Closed` when it is paid or no longer pending.

### All Materials View

From the main sidebar, open `All Materials` to see a cross-project view of all bills.

| Action | How |
| --- | --- |
| Filter by project | Use the project filter |
| Sort by date or name | Use the sort dropdown |
| Show closed bills | Toggle `Show Closed` |

<table>
<tr>
<td><img src="screenshots/RenovoDocMaterialsAndBillsRoomViewLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocMaterialsAndBillsRoomViewDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Material & Bills — Room view — Light Mode</em></td>
<td align="center"><em>Material & Bills — Room view — Dark Mode</em></td>
</tr>
</table>

<table>
<tr>
<td><img src="screenshots/RenovoDocMaterialsAndBillsOverviewFilterAndSortLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocMaterialsAndBillsOverviewFilterAndSortDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Materials & Bills overview with filter — Light Mode</em></td>
<td align="center"><em>Materials & Bills overview with filter — Dark Mode</em></td>
</tr>
</table>

## 7. Generate PDF Reports

Open a project, then select `Reports` or `Generate Report`.

### Report Options

| Option | Description |
| --- | --- |
| Select rooms | Choose which rooms to include, or include all |
| Include photos | Add room photos to the report |
| Include todos | List todos for each room |
| Include comments | Add todo comments to the report |
| Include materials | Add material bills and cost totals |
| Photo appendix | Add a separate appendix with all photos at the end |

### Preview And Export

After selecting options, the report is generated as a PDF. From the preview:

- **Print**: Send to a printer directly.
- **Save**: Save the PDF to a location on your device.
- **Share**: Share the PDF using the system share dialog.

Generated reports do not require a cloud connection and are available offline.

<table>
<tr>
<td><img src="screenshots/RenovoDocGenerateReportFromProjectOrRoomsLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocGenerateReportFromProjectOrRoomsDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Report options dialog — Light Mode</em></td>
<td align="center"><em>Report options dialog — Dark Mode</em></td>
</tr>
</table>

## 8. Google Drive Sync

RenovoDoc can sync project data to a Google Drive folder for backup or multi-device use.

### Connect Google Drive

Open `Settings > Sync` or the `Sync` screen from the sidebar.

1. Select `Connect Google Drive`.
2. A browser window opens for Google OAuth sign-in.
3. After signing in, grant the requested permissions.
4. Return to the app — the connection status changes to `Connected`.

RenovoDoc saves the OAuth credentials so you do not need to sign in again on the next launch.

### Select A Sync Folder

After connecting:

1. Select `Choose Folder` to open the Drive folder picker.
2. Navigate to the folder where you want to store project data.
3. Confirm the selection.

### Sync Data

| Action | Description |
| --- | --- |
| Push | Upload local project data to Drive |
| Pull | Download project data from Drive |

Sync does not run automatically. Use Push after significant changes and Pull when switching devices.

### Disconnect

To disconnect Google Drive, open the Sync screen and select `Disconnect`. Saved credentials are removed from the device.

<table>
<tr>
<td><img src="screenshots/RenovoDocGoogleDriveSyncConnectedLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocGoogleDriveSyncConnectedDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Google Drive Sync connected — Light Mode</em></td>
<td align="center"><em>Google Drive Sync connected — Dark Mode</em></td>
</tr>
</table>

## 9. Settings

Open `Settings` from the main navigation.

| Setting | Description |
| --- | --- |
| Appearance | Switch between light and dark mode |
| Currency | Set the display currency for cost tracking |
| Activation | Manage your RenovoDoc license |
| Sync | Configure Google Drive sync |
| Export / Import | Export or import app configuration |
| Diagnostics | View app logs for support |

<table>
<tr>
<td><img src="screenshots/RenovoDocAppearanceWindowLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocAppearanceWindowDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Appearance settings — Light Mode</em></td>
<td align="center"><em>Appearance settings — Dark Mode</em></td>
</tr>
</table>

## 10. Activation And Licensing

RenovoDoc offers a Free tier and a Pro Lifetime license.

### Activate Pro

1. Open `Settings > Activation`.
2. Enter your Activation Token or Invoice ID.
3. Select `Activate`.
4. The app verifies the license online and stores a signed license file locally.

After activation, Pro features remain available offline using the locally stored license.

### Free Vs Pro

| Capability | Free | Pro Lifetime |
| --- | --- | --- |
| Projects | Limited | Unlimited |
| Rooms and todos | Included | Included |
| Photo documentation | Included | Included |
| PDF reports | Limited | Full reports with all sections |
| Material and cost tracking | Limited | Full access |
| Google Drive sync | Not included | Included |
| Offline use after activation | Not applicable | Supported |

To purchase a Pro license, visit https://olympstack.com/renovodoc/pricing.

<table>
<tr>
<td><img src="screenshots/RenovoDocActivationWindowWithProPlanLightMode.png" width="360"/></td>
<td><img src="screenshots/RenovoDocActivationWindowWithProPlanDarkMode.png" width="360"/></td>
</tr>
<tr>
<td align="center"><em>Activation — Pro plan active — Light Mode</em></td>
<td align="center"><em>Activation — Pro plan active — Dark Mode</em></td>
</tr>
</table>

## 11. Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + N` | New project or new item in current context |
| `Ctrl + ,` | Open Settings |

## 12. Support

For product questions, licensing, and support:

- Website: https://olympstack.com
- Support: https://olympstack.com/support
- Contact: contact@olympstack.com
- EULA: https://olympstack.com/legal/eula/renovodoc

When reporting an issue, include the app version, operating system, and a description of the workflow. Do not include passwords, activation tokens, or other secrets.
