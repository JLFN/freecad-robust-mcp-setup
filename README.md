# FreeCAD Robust MCP — Setup Guide

## Architecture

```
AI Assistant (OpenCode / Gemini Antigravity)
    │
    ▼ stdio (MCP protocol)
freecad-robust-mcp server (pipx, v0.6.1)
    │
    ▼ XML-RPC (port 9875)
FreeCAD (flatpak, v1.1.1)
    │
    ▼
Robust MCP Bridge addon (v0.6.2)
```

## Prerequisites

- **FreeCAD** 1.0+ installed via flatpak: `flatpak install org.freecad.FreeCAD`
- **Python 3.11+** available
- **pipx** installed: `apt install pipx` or `pip install pipx`

## 1. Install the MCP Server

```bash
pipx install freecad-robust-mcp
```

This puts `freecad-mcp` at `~/.local/bin/freecad-mcp`.

Verify:

```bash
freecad-mcp --version
freecad-mcp --check --mode xmlrpc
```

## 2. Install the Robust MCP Bridge Addon in FreeCAD

Download and extract into FreeCAD's Mod directory (flatpak path):

```bash
# For FreeCAD 1.1 flatpak
MOD_DIR=~/.var/app/org.freecad.FreeCAD/data/FreeCAD/v1-1/Mod

# Download
wget -O /tmp/workbench.tar.gz \
  https://github.com/spkane/freecad-addon-robust-mcp-server/releases/download/robust-mcp-workbench-v0.6.2/freecad-mcp-workbench-0.6.2.tar.gz

# Extract
tar xzf /tmp/workbench.tar.gz -C "$MOD_DIR"
mv "$MOD_DIR/freecad-mcp-workbench-0.6.2" "$MOD_DIR/RobustMCPBridge"
```

Enable auto-start via freecadcmd:

```bash
flatpak run --command=freecadcmd org.freecad.FreeCAD -c "
import FreeCAD
param = FreeCAD.ParamGet('User parameter:BaseApp/Preferences/Mod/RobustMCPBridge')
param.SetBool('AutoStart', True)
FreeCAD.saveParameter()
"
```

## 3. Start FreeCAD

```bash
flatpak run org.freecad.FreeCAD &
```

Wait ~15 seconds for the bridge to auto-start. Verify:

```bash
python3 -c "
import xmlrpc.client
p = xmlrpc.client.ServerProxy('http://127.0.0.1:9875', allow_none=True)
print('Ping:', p.ping())
print('Version:', p.execute('import FreeCAD; _result_ = FreeCAD.Version()[:3]')['result'])
"
```

## 4. MCP Client Configuration

### OpenCode

`~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "mcp": {
    "freecad": {
      "type": "local",
      "command": ["/home/leandro/.local/bin/freecad-mcp", "--mode", "xmlrpc"],
      "enabled": true
    }
  }
}
```

### Gemini / Antigravity IDE

`~/.gemini/antigravity-ide/mcp_config.json`:

```json
{
  "mcpServers": {
    "freecad": {
      "command": "freecad-mcp",
      "args": ["--mode", "xmlrpc"]
    }
  }
}
```

### Gemini Global Config

`~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "freecad": {
      "command": "freecad-mcp",
      "env": {
        "FREECAD_MODE": "xmlrpc"
      }
    }
  }
}
```

## 5. Skill / Instruction Files

### OpenCode

`~/.opencode/mcp_instructions.md` — full tool catalog + best practices.

### Gemini Antigravity

- `~/.gemini/config/skills/freecad-mcp/SKILL.md` — skill definition with 83 tools
- `~/.gemini/config/AGENTS.md` — FreeCAD section with key tools

## 6. Key Tools (83 total)

| Category | Tools |
|---|---|
| **Primary** | `execute_python` — run arbitrary FreeCAD Python |
| **Debug** | `get_freecad_version`, `get_connection_status`, `get_console_output` |
| **Documents** | `list_documents`, `create_document`, `open_document`, `save_document`, `close_document`, `recompute_document` |
| **Primitives** | `create_box`, `create_cylinder`, `create_sphere`, `create_cone`, `create_torus`, `create_wedge`, `create_helix` |
| **Objects** | `list_objects`, `inspect_object`, `edit_object`, `delete_object`, `set_placement`, `scale_object`, `rotate_object`, `copy_object`, `mirror_object`, `boolean_operation` |
| **Sketches** | `create_sketch`, `add_sketch_rectangle`, `add_sketch_circle`, `add_sketch_line`, `add_sketch_arc`, `add_sketch_point`, `pad_sketch`, `pocket_sketch`, `revolution_sketch`, `groove_sketch`, `create_hole`, `loft_sketches`, `sweep_sketch` |
| **Edges** | `fillet_edges`, `chamfer_edges`, `linear_pattern`, `polar_pattern`, `mirrored_feature` |
| **View** (GUI) | `get_screenshot`, `set_view_angle`, `fit_all`, `zoom_in`, `zoom_out`, `set_object_visibility`, `set_object_color` |
| **Export** | `export_step`, `export_stl`, `export_3mf`, `export_obj`, `export_iges`, `import_step`, `import_stl` |
| **Macros** | `list_macros`, `run_macro`, `create_macro`, `read_macro`, `delete_macro`, `create_macro_from_template` |
| **Undo** | `undo`, `redo`, `get_undo_redo_status` |

## 7. Best Practices

### Primary tool: `execute_python`

Always assign output to `_result_`:

```python
import FreeCAD, Part

doc = FreeCAD.newDocument("MyPart")
box = doc.addObject("Part::Box", "Box")
box.Height = 20
box.Width = 50
box.Length = 30
doc.recompute()

Part.export([box], "/tmp/my_part.step")
_result_ = "exported"
```

### After geometry changes

```python
doc.recompute()
```

### Timeouts

Default 30 seconds. Long operations (STL → B-Rep) may exceed this — FreeCAD continues in background. Check output files on disk before retrying.

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `FREECAD_MODE` | `embedded` | `xmlrpc` (recommended), `socket`, or `embedded` |
| `FREECAD_XMLRPC_PORT` | `9875` | XML-RPC bridge port |
| `FREECAD_SOCKET_HOST` | `localhost` | FreeCAD host |
| `FREECAD_TIMEOUT_MS` | `30000` | Execution timeout in ms |

## 8. Troubleshooting

```bash
# Check FreeCAD is running
flatpak ps | grep freecad

# Check bridge is active
python3 -c "import xmlrpc.client; p = xmlrpc.client.ServerProxy('http://127.0.0.1:9875', allow_none=True); print(p.ping())"

# Check MCP server connects
freecad-mcp --check --mode xmlrpc

# Kill stuck processes
flatpak kill org.freecad.FreeCAD
pkill -f freecad-mcp
```

## 9. Files Overview

```
~/
├── .config/opencode/opencode.jsonc        # Main opencode config
├── .opencode/
│   ├── opencode.json                      # Fallback config (no freecad)
│   └── mcp_instructions.md                # Tool catalog for opencode
├── .gemini/
│   ├── config/
│   │   ├── mcp_config.json               # Global gemini MCP config
│   │   ├── AGENTS.md                      # FreeCAD section
│   │   └── skills/freecad-mcp/SKILL.md   # Gemini skill definition
│   ├── antigravity-ide/mcp_config.json   # Antigravity IDE config
│   ├── antigravity/mcp_config.json       # Antigravity config
│   └── antigravity-backup/mcp_config.json# Backup config
├── .local/bin/freecad-mcp                # pipx symlink → freecad-robust-mcp
└── .var/app/org.freecad.FreeCAD/data/
    └── FreeCAD/v1-1/Mod/RobustMCPBridge/ # FreeCAD addon
```

## 10. Uninstall

```bash
# Remove MCP server
pipx uninstall freecad-robust-mcp

# Remove addon from FreeCAD
rm -rf ~/.var/app/org.freecad.FreeCAD/data/FreeCAD/v1-1/Mod/RobustMCPBridge

# Remove configs (remove freecad sections manually)
# Remove skill file
rm -rf ~/.gemini/config/skills/freecad-mcp
```

---

**Package:** freecad-robust-mcp v0.6.1  
**Addon:** Robust MCP Bridge v0.6.2  
**FreeCAD:** 1.1.1 (flatpak)  
**OS:** Debian 13
