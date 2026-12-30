# Class notes

What we learned while testing this setup in December 2026. Copilot reads this file too, so it doesn't repeat known mistakes.

## Which tool to use

| | `rhino` | `rhino-in-revit` | `revit` |
|---|---|---|---|
| **Use it for** | Geometry, and your first contact with MCP | Moving geometry between Rhino and Revit | Model data and parameters |
| **Setup** | Easy: one plugin | Medium: Rhino.Inside, port 10501 | Longest: pyRevit, uv and pairing |
| **What works best** | Native Rhino commands | Python to read, Grasshopper to write | Its own read tools, then Python |
| **Who checks the changes** | You, in VS Code | You, in VS Code, **and it can reach Revit** | You, in VS Code and again in a Revit window |

**In short:** parameters go through `revit`; geometry goes through Rhino.Inside components in Grasshopper.

Use one connection at a time. We haven't tested them together.

## Rhino

- Use McNeel's official plugin, **Rhino-MCP-Platform**. A community plugin has a similar name (`rhinomcp`); don't install that one.
- Creating a layer and a box with native Rhino commands worked. Two C# scripts for the same task failed, so ask for native commands first.

## Revit

- The seven tools in `.mcp.json` only read the model. `execute_revit_code` runs Python and can change it, so we enable it in class.
- Revit shows a review window before code runs. If a request seems stuck, look at Revit first.
- `ElementId.IntegerValue` fails in Revit 2027. Use `str(element.Id)` to print an ID.
- An empty parameter is normal. In our test model, 12 floors had no `Comments` value.

## Rhino inside Revit

- **Two Rhinos can look the same to Copilot.** Close standalone Rhino, use port 10501, and always run the host check first.
- **Open Grasshopper by hand** from the Rhino.Inside tab. When Copilot opened it, the Revit components were missing.
- **C# scripts couldn't find Revit.** Python worked, once it loaded `RevitAPI`, `RevitAPIUI` and `RhinoInside.Revit`.
- **Creating an ID from a number in Python failed.** To find an element by its ID, use Query Element in Grasshopper.
- **Scripts can't write to Revit from here.** Revit answers "outside of API context", because it only accepts changes at certain moments. Grasshopper's Rhino.Inside components handle this for you.
- **Check the units.** Revit works in feet internally, while Rhino uses the units of your file. Our 11,000 x 4,000 x 300 mm floor matched in both once converted.
- **Baking:** do it by hand from the Element Geometry component, and choose the layer yourself.

## Copilot credits

Copilot Student includes a limited number of credits a month (200, according to GitHub in June 2026). They reset on the 1st, and unused ones are lost. To make them last:

- Start a new chat for each exercise.
- Switch off the connections you aren't using.
- Ask about one category or view, not the whole model.
- If the same error appears twice, stop and ask in class.

You can see your usage from the Copilot icon in the VS Code status bar. If you run out, work in pairs until the reset.

## Links

- [Optimize AI credit usage (VS Code)](https://code.visualstudio.com/docs/agents/guides/optimize-usage)
- [Monitor AI usage (GitHub)](https://docs.github.com/en/copilot/how-tos/manage-and-track-spending/monitor-ai-usage)
- [Rhino.Inside.Revit guides (McNeel)](https://www.rhino3d.com/inside/revit/1.0/guides/)

## My notes

Write your own findings here: what you tried, what worked and what didn't.
