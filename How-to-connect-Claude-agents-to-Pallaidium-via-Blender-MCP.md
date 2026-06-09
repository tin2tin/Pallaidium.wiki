# Connecting Claude Agents to Pallaidium via Blender MCP

This guide explains how to connect Claude generative agents to **Pallaidium** (the AI movie studio add-on for Blender) using the **Blender MCP** (Model Context Protocol) server.

The integration uses a helper file (`pallaidium_mcp_tools.py`) to provide clean Python wrappers around Pallaidium's operators and scene properties, allowing Claude to execute complex generation tasks without needing to interact directly with Blender's low-level Python API.

---

## Prerequisites
* **Blender** (v4.2 or higher recommended)
* **Node.js** installed on your system (required to run `npx`)
* **Pallaidium Add-on** installed and active in Blender

---

## Step-by-Step Setup

### Step 1: Install the Blender MCP Add-on
1. Download the Blender MCP add-on from [github.com/ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp).
2. Open Blender.
3. Go to **Edit → Preferences → Get Extensions** (or **Add-ons**).
4. Click the dropdown menu in the top-right corner and select **Install from Disk...**, then select the downloaded `.zip` file.
5. Enable the add-on. Once activated, it starts a local socket server on `localhost:9876`.

### Step 2: Configure Claude Code
You need to register the Blender MCP server so that Claude Code knows how to launch it. Choose **one** of the three options below:

#### Option A: One-Line Terminal Command (Easiest)
Before running Claude, or in a separate terminal window, run the following command to register the server:
```bash
claude mcp add blender -- npx -y blender-mcp
```

#### Option B: Interactive Configuration (Inside Claude)
If you already have an active Claude Code session running:
1. Type `/mcp` in the Claude chat prompt and press **Enter**.
2. Select **Manage servers** (or **Add a server**) from the interactive menu.
3. Fill in the details when prompted:
   * **Server Name:** `blender`
   * **Command:** `npx`
   * **Arguments:** `-y`, `blender-mcp`

#### Option C: Manual Configuration File Edit
If you prefer to edit configuration files directly on your disk, open Claude's global configuration file:
* **Mac/Linux:** `~/.claude.json`
* **Windows:** `C:\Users\<YOUR_USERNAME>\.claude.json`

Add the `blender` server block under `"mcpServers"`:
```json
{
  "mcpServers": {
    "blender": {
      "command": "npx",
      "args": ["-y", "blender-mcp"]
    }
  }
}
```

---

### Step 3: Load the Helper Script (Once per Session)
To register the simplified Pallaidium helper tools, run the loading script inside Blender via the `execute_blender_code` tool. 

#### Option A: Dynamic Cross-Platform Script (Recommended)
This script dynamically resolves the user folder, operating system, and Blender version directory:

```python
import os
import bpy

# Dynamically locate the Pallaidium extension path
scripts_dir = bpy.utils.user_resource('SCRIPTS', path="extensions")
mcp_tools_path = os.path.join(scripts_dir, "user_default", "pallaidium_generative_ai", "pallaidium_mcp_tools.py")

if os.path.exists(mcp_tools_path):
    exec(open(mcp_tools_path).read())
    print("Pallaidium MCP tools successfully loaded.")
else:
    print(f"Error: Could not locate helper at: {mcp_tools_path}")
```

#### Option B: Hardcoded Default Paths
Alternatively, you can manually point to the absolute path of the helper script:

* **Windows:**
  ```python
  exec(open(r"C:\Users\<YOUR_USERNAME>\AppData\Roaming\Blender Foundation\Blender\<VERSION>\extensions\user_default\pallaidium_generative_ai\pallaidium_mcp_tools.py").read())
  ```
* **macOS:**
  ```python
  exec(open("/Users/<YOUR_USERNAME>/Library/Application Support/Blender/<VERSION>/extensions/user_default/pallaidium_generative_ai/pallaidium_mcp_tools.py").read())
  ```
* **Linux:**
  ```python
  exec(open("/home/<YOUR_USERNAME>/.config/blender/<VERSION>/extensions/user_default/pallaidium_generative_ai/pallaidium_mcp_tools.py").read())
  ```

---

## API & Usage Examples

Once loaded, you can ask Claude to run the following Python commands to drive Pallaidium:

### Utility & Information
Check available resources, active models, and preset styles:
```python
pallaidium_info()
list_image_models()
list_styles()
```

### Blocking Image Generation
Select a generation model and trigger a high-resolution, blocking generation:
```python
set_model("image", "diffusers/FLUX.2-dev-bnb-4bit")
generate_image("a sunset over golden mountains", width=1920, height=1080, steps=30)
```

### Asynchronous Video Generation
For longer tasks like video processing, run generations asynchronously and monitor the render queue status:
```python
# Queue a video job
job_id = queue_generate("video", "timelapse of clouds", frames=97, steps=25)

# Check queue status (poll until status == "COMPLETED")
get_job_status(job_id)   
```

### Parallel Batch Generation
Generate multiple variations in parallel:
```python
generate_variations("a red apple on a table", count=4)
```

### Style Comparisons
Generate the same prompt across different creative styles in a single batch:
```python
style_compare("a dramatic portrait", ["no_style", "Flux Klein / Realism", "Watercolor"])
```