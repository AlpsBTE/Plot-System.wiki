A list of all commands and their functions.

Each command has an individual permission depending on its name. For example, the command **/plot tp** requires the permission `plotsystem.plot.tp`.

## General Commands
Commands which can be given to all players.

* `/spawn` - Teleport to the spawn point.
* `/companion` - Open the Companion menu (Display all city projects, manage your ongoing projects and more...).
* `/plots`, `/plots <Player>` - Shows all plots of the given player.
* `/tpll <lat> <lon>` - Teleport to a specific RL coordinate.

## Plot Commands
Commands which can be given to all players.
> **Permission: `plotsystem.plot.*`**

* `/plot help` - List all plot commands.
* `/plot links` - Sends you the links of the plot you are currently on.
* `/plot tp <ID>` - Teleport to a specific plot.
* `/plot submit` `/plot submit <ID>` - Submit a unfinished plot.
* `/plot abandon` `/plot abandon <ID>` - Abandons a unfinished plot.
* `/plot feedback` `/plot feedback <ID>` - Shows all feedback information of a plot (Points, Feedback and Reviewer).
* `/plot invite <Accept/Deny>` - Accept or deny a incoming invitation.
* `/plot undosubmit` `/plot undoSubmit <ID>` - Undo a submission of a unreviewed plot.

## Reviewer Commands
Commands which can be given to reviewers.
> **Permission: `plotsystem.review.*`**

* `/review` - Open the review menu or review plot menu.
* `/undoreview <ID>` - Undo a review of a plot.
* `/sendfeedback <ID> <Text>` - Updates feedback of a plot.
* `/editplot` - Enables/disables build permissions for reviewers on a plot.

## Admin Commands
Commands which can be given to administrators.
> **Permission: `plotsystem.admin.*`**

* `/deleteplot <ID>` - Delete a plot from the system.
* `/cleanplot <All/ID>` - Clean up / Refresh a plot due to bugs or updates.
* `/sethologram <Name>` - Sets the position of a hologram
* `/preload` - Reloads config and holograms

## Admin Setup Commands
Commands which can be given to administrators.
> **Permission: `plotsystem.admin.pss.*`**

### FTP-Configuration
> **Permission: `plotsystem.admin.pss.ftp.*`**
* `/pss ftp list`
* `/pss ftp add <Address> <Port> <Username> <Password>`
* `/pss ftp remove <FTP-ID>`
* `/pss ftp setpath <FTP-ID> <Path>`

### Server
> **Permission: `plotsystem.admin.pss.server.*`**
* `/pss server list`
* `/pss server add <Name>`
* `/pss server remove <Server-ID>`
* `/pss server setftp <Server-ID> <FTP-ID/None>`

### Country
> **Permission: `plotsystem.admin.pss.country.*`**
* `/pss country list`
* `/pss country add <Server-ID> <Name>`
* `/pss country remove <Country-ID>`
* `/pss country sethead <Country-ID> <Head-ID>`

### City
> **Permission: `plotsystem.admin.pss.city.*`**
* `/pss city list`
* `/pss city add <Country-ID> <Name>`
* `/pss city remove <City-ID>`
* `/pss city setname <City-ID> <Name>`
* `/pss city setdescription <City-ID> <Description>`
* `/pss city setvisible <City-ID> <True/False>`


### Difficulty
> **Permission: `plotsystem.admin.pss.difficulty.*`**
* `/pss difficulty list`
* `/pss difficulty setmultiplier <Difficulty-ID> <Multiplier>`
* `/pss difficulty setrequirement <Difficulty-ID> <Score Requirement`