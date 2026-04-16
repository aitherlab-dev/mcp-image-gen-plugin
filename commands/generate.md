---
description: Generate an image from a text prompt
argument-hint: <prompt>
---

Generate an image using the `generate_image` MCP tool with the following prompt:

$ARGUMENTS

After the image is generated:
1. Extract the file path from the tool response (the `path` field in the JSON result)
2. Open the image with `xdg-open <path>` so the user can see it
3. Report the file path to the user

If generation fails, report the error clearly.
