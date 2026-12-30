# Connect Rhino inside Revit to GitHub Copilot

This guide connects Copilot to the Rhino that runs **inside** Revit. From there it can read the Revit model and move geometry in both directions.

## Before you start

You need:

- Windows, with Revit and Rhino 8 working.
- The Rhino MCP plugin, connected at least once with [the Rhino guide](connect-rhino-to-vscode.md).
- The course folder open in VS Code (**File > Open Folder**).
- A **disposable Revit model** with at least one floor.

## Part 1: Install Rhino.Inside.Revit (once)

1. Close Revit and Rhino.
2. Download the installer from the [Rhino.Inside.Revit page](https://www.rhino3d.com/inside/revit/1.0/getting-started) and run it. If you already have it, update it.
3. Open Revit. If it asks whether to load the add-in, check that the name is Rhino.Inside.Revit and choose **Always Load**.
4. You should now see a **Rhino.Inside** tab in the ribbon.

## Part 2: Start the server

1. **Close standalone Rhino**, so that Copilot can't reach the wrong one.
2. In Revit, open your disposable model.
3. In the **Rhino.Inside** tab, click **Start**, then click the Rhino button to open its window.
4. In that Rhino, type `MCPStart`. When it asks for a port, type **`10501`**.
5. Type `MCPStatus` and check the address:

   ```text
   http://localhost:10501/
   ```

Standalone Rhino uses port 10500, and Rhino inside Revit uses 10501. That is how you and Copilot tell them apart.

## Part 3: Connect VS Code

The connection is already in `.mcp.json`, with the name `rhino-in-revit`.

1. Press `Ctrl+Shift+P` and run `MCP: List Servers`.
2. Start `rhino-in-revit`. If VS Code asks whether you trust it, check the name and the address, then accept.
3. Stop `rhino` and `revit`, or switch them off in the chat's tool picker.

## Part 4: Check that it works

Open Copilot Chat, select **Agent**, and paste:

```text
Using the rhino-in-revit server, run one read-only line that prints Rhino.Runtime.HostUtils.RunningAsRhinoInside. Do not change anything.
```

- **True:** you are connected to the Rhino inside Revit.
- **False:** you are connected to standalone Rhino. Close it and repeat Part 2.

## Using Grasshopper

Open Grasshopper **by hand, from the Rhino.Inside tab in Revit**, before you ask Copilot to place components. If Copilot opens it, the Revit components can be missing.

## If something goes wrong

| Problem | What to try |
|---|---|
| There is no **Rhino.Inside** tab in Revit | Run the installer again with Revit closed, then restart Revit. |
| `MCPStart` is an unknown command | Install the plugin with the Rhino guide, then restart Revit. |
| The host check says `False` | Standalone Rhino is answering. Close it, then run `MCPStart` with port `10501` in the Rhino inside Revit. |
| The server doesn't start in VS Code | Run `MCPStatus` in Rhino. The port must be `10501`. |
| Grasshopper has no Revit components | Close Grasshopper and open it from the Rhino.Inside tab. If they are still missing, restart Revit. |
| A script says it can't find Revit | Ask Copilot to use Python instead of C#. |
| Revit says "outside of API context" | Scripts can't write to Revit from here. Use Grasshopper instead. |

## Good habits

- **Work on a disposable copy.** This connection can reach your Revit model.
- **Your approval in VS Code is the only check.** Unlike the pyRevit connection, Revit doesn't show the script first.
- **Run the host check** every time you start.
