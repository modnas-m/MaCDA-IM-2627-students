# Connect Revit to GitHub Copilot in VS Code

This guide connects Copilot, inside VS Code, to the Revit model you have open. You do the setup once. It takes longer than the Rhino one, so **finish it before class**.

## How it works

```text
Copilot in VS Code  ->  Python program (started by uv)  ->  pyRevit, inside Revit  ->  your model
```

Copilot and Revit don't speak the same language, so a small Python program translates between them:

- **pyRevit** is a free Revit add-in. It receives the requests inside Revit.
- **The Revit MCP server** is the translator. It comes as a pyRevit extension.
- **uv** is the tool that prepares the translator and starts it. VS Code runs it for you.

You don't need to know Python.

## Before you start

You need:

- Windows, with Revit installed and working.
- VS Code, signed in to GitHub with Copilot active.
- The course folder open in VS Code (**File > Open Folder**).
- A **disposable Revit model**: a copy, not workshared, and never a live Forma model.

## Step 1: Check whether you have uv

1. Open **PowerShell** from the Windows Start menu.
2. Run:

   ```powershell
   uv --version
   ```

- **You see a version number**, for example `uv 0.9.26`: you have uv. Go to step 3.
- **You see an error** saying `uv` is not recognized: go to step 2.

## Step 2: Install uv (only if you don't have it)

1. In PowerShell, run:

   ```powershell
   winget install astral-sh.uv
   ```

   If Windows asks you to accept the source terms, read them and type `Y`.
2. **Close PowerShell and VS Code, then open them again.** They only find new tools when they start.
3. Run `uv --version` again. You should now see a number.

You don't need to install Python yourself. uv downloads it if it is missing.

<details>
<summary>If <code>winget</code> is not recognized or does not work</summary>

Use the official uv installer instead. In PowerShell, run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Then close and reopen PowerShell and VS Code, and run `uv --version`.

</details>

## Step 3: Install pyRevit

1. Close Revit.
2. Download the latest installer from the [pyRevit releases page](https://github.com/pyrevitlabs/pyRevit/releases) and run it. If you already have pyRevit, update it to 7.1 or newer.
3. Open Revit. You should see a **pyRevit** tab.

## Step 4: Install the Revit MCP extension

1. In Revit, open the **pyRevit** tab and choose **Extensions**.
2. Find `mcp-server-for-revit-python` and install it.
3. **Copy the Path** shown for the extension. You need it in step 8. It normally ends with:

   ```text
   mcp-server-for-revit-python.extension
   ```

4. Wait for pyRevit to reload. You should now see an **MCP** tab. If not, restart Revit.

## Step 5: Turn on the connection in pyRevit

1. In Revit, open **pyRevit > Settings > Routes**.
2. Turn on **Routes Server** and save.
3. **Close Revit.**
4. Press `Windows + R`, paste this and press Enter:

   ```text
   %APPDATA%\pyRevit\pyRevit_config.ini
   ```

5. Find the section that starts with `[routes]`. Add these two lines to it, or change them if they are already there:

   ```ini
   host = "127.0.0.1"
   port = 48884
   ```

   48884 is pyRevit's default port. The number has no special meaning. Many programs can listen on one laptop at the same time, so each one needs its own number. Rhino's MCP uses 10500 in the same way.

6. Save the file.

`127.0.0.1` means "this computer only". Without that line, other computers on the same Wi-Fi could reach the connection, so don't skip it.

## Step 6: Pair Revit

1. Open Revit and your disposable model. Keep **only one Revit window** open.
2. Go to **MCP > Bridge > Connect**, read the notice and accept it.

You only pair once. To cancel it later, use **MCP > Bridge > Disconnect**.

## Step 7: Check the connection before using Copilot

These checks use no Copilot credits. Keep Revit open.

1. In PowerShell, run:

   ```powershell
   netstat -ano | findstr 48884
   ```

   Look for `127.0.0.1:48884`. If you see `0.0.0.0:48884`, go back to step 5.

2. Go to the extension folder. If your path from step 4 is different, use yours:

   ```powershell
   cd "$env:APPDATA\pyRevit\Extensions\mcp-server-for-revit-python.extension"
   ```

3. Run:

   ```powershell
   uv run --frozen python -c "import anyio; from main import revit_get; print(anyio.run(revit_get, '/status/'))"
   ```

   The first time, uv downloads what it needs, so give it a few minutes. A reply that includes `'status': 'active'` means Revit is answering.

## Step 8: Add the server in VS Code

1. In the course folder, open `.mcp.json`. If it already has a `revit` entry, only check that the folder matches your path from step 4, then go to point 4.
2. Make the file look like this. Keep the `rhino` and `rhino-in-revit` entries if you have them:

   ```json
   {
     "mcpServers": {
       "rhino": {
         "url": "http://localhost:10500/",
         "type": "http"
       },
       "rhino-in-revit": {
         "url": "http://localhost:10501/",
         "type": "http"
       },
       "revit": {
         "type": "stdio",
         "command": "uv",
         "args": [
           "run",
           "--directory",
           "${APPDATA}/pyRevit/Extensions/mcp-server-for-revit-python.extension",
           "--frozen",
           "main.py"
         ],
         "tools": [
           "get_revit_status",
           "get_revit_model_info",
           "list_levels",
           "list_revit_views",
           "get_current_view_info",
           "get_current_view_elements",
           "list_category_parameters"
         ]
       }
     }
   }
   ```

   If you installed the extension somewhere else, replace the `${APPDATA}/...` line with your full path. Use forward slashes: `C:/Users/...`

3. Save the file.
4. Press `Ctrl+Shift+P`, run `MCP: List Servers`, choose `revit` and start it. If VS Code asks whether you trust it, check the name and the folder, then accept.

The `tools` list only lets Copilot **read** the model. We add the tool that runs code and makes changes later, in class.

## Step 9: Try it

Open Copilot Chat, select **Agent**, switch `rhino` off in the tool picker, and paste:

```text
Using the revit server, tell me the name of the open model and list its levels. Do not change anything.
```

Copilot may ask permission to use a Revit tool. Read the request, then allow it. If the levels match your model, you are connected.

## Each time you work

1. Open Revit first, with one window and your model.
2. Open the course folder in VS Code.
3. Run `MCP: List Servers` and check that `revit` is running.

## If something goes wrong

| Problem | What to try |
|---|---|
| `uv` is not recognized | Close and reopen PowerShell and VS Code. If it still fails, restart the computer, then repeat step 2. |
| There is no **MCP** tab in Revit | Check that the extension is installed and enabled in **pyRevit > Extensions**, then restart Revit. |
| `netstat` shows nothing | Revit must be open and **Routes Server** turned on (step 5). |
| `netstat` shows `0.0.0.0:48884` | The `host` line is missing or in the wrong section. Repeat step 5 with Revit closed. |
| `Bridge is disconnected or pairing is invalid` | Click **MCP > Bridge > Connect** again. |
| Step 7 works, but `revit` does not start in VS Code | Check the folder path in `.mcp.json`, and that no comma or bracket is missing. |
| Copilot reads the wrong model, or none | Close all Revit windows, then open only the one you need. |
| A request times out | Look at Revit first: a window may be waiting for your answer. Don't repeat the request until you have checked. |

## Good habits

- **Work on a disposable copy.** Never connect Copilot to a live Forma model.
- **Read before you approve.** When Copilot wants to run code, Revit shows it first. That code can also reach files on your computer, so say no if you don't understand it.
- **Save credits.** Ask about one category or view at a time, switch off the servers you aren't using, and start a new chat for each new task.
