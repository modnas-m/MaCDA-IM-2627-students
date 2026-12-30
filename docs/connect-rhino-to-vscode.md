# Connect Rhino to GitHub Copilot in VS Code

This guide connects Copilot, inside VS Code, to the Rhino file you have open. The link between them is an **MCP server**: a small service running inside Rhino that lets Copilot read the model and use Rhino tools.

You only add the server once. After that, you just start it in Rhino each time you work.

## Before you start

You need:

- Rhino 8, with the **Rhino-MCP-Platform** plugin. To install it, run `PackageManager` in Rhino, search for the name, install it and restart Rhino.
- VS Code, signed in to GitHub with Copilot active.
- The course folder open in VS Code (**File > Open Folder**).

## Part 1: Start the server in Rhino

1. Open Rhino with a test file or a copy of your model, not your only version.
2. Type `MCPStart` in the command line. If it asks for a port, press Enter to accept `10500`.
3. Type `MCPStatus`. Check that the server is running and **note the address**. It is normally:

   ```text
   http://localhost:10500/
   ```

   If yours shows a different number, use your own address in Part 2.

Keep Rhino open. If you close it, the connection stops.

## Part 2: Add the server in VS Code

> If the course folder already contains a file called `.mcp.json` with a `rhino` entry, the server has been added for you. Check that its address matches yours, then go to step 7.

1. Press `Ctrl+Shift+P` to open the Command Palette.
2. Type `MCP: Add Server` and press Enter.
3. Choose **HTTP (HTTP or Server-Sent Events)**.
4. Enter the address you noted from `MCPStatus`, for example `http://localhost:10500/`.
5. For the server ID, type `rhino`.
6. Choose where to save it:
   - **Workspace (recommended):** Rhino is only available in this course folder. If you are offered several files, choose `.mcp.json`.
   - **Global:** Rhino is available in every folder you open in VS Code.

   VS Code may ask whether you trust the server. Check that the name is `rhino` and the address is yours, then accept and start it.
7. Press `Ctrl+Shift+P` again and run `MCP: List Servers`. `rhino` should be listed as **Running**. If it is stopped, select it and choose **Start Server**.

## Part 3: Check that it works

Open Copilot Chat, select **Agent**, and paste:

```text
Using the rhino server, tell me how many objects and layers are in the open Rhino file. Do not change anything.
```

Copilot may ask permission to use a Rhino tool. Read the request, then allow it. Compare the answer with your file: if the numbers match, you are connected.

## If something goes wrong

| Problem | What to try |
|---|---|
| Rhino says `Unknown command` for `MCPStart` | The plugin is not installed or loaded. Check it in `PackageManager`, then restart Rhino. |
| `rhino` does not start, or shows an error | Run `MCPStatus` in Rhino. The server must be running and the address must match the one in VS Code. |
| The address in VS Code is wrong | Open `.mcp.json`, correct the `url`, save, and start the server again. |
| `rhino` is running, but Copilot does not use it | Check that you are in Agent mode and that `rhino` is ticked in the chat's tool picker. Then start a new chat. |
| `rhino` appears twice | It was added in both Workspace and Global. Remove one. |

## Good habits

- **Work on a copy.** Copilot can change your model and run code in Rhino.
- **Read each permission request** before you allow it.
- **Save credits.** Switch `rhino` off in the tool picker when you don't need it, and start a new chat for each new task.
