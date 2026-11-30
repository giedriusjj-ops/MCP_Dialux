# Installing MCP_Dialux in Codex (Windows)

This guide takes a Windows machine with nothing installed to the point where Codex can read a
floor plan and write the STF file that DIALux evo imports. It takes about 15 minutes.

The tools answer in Spanish (room names, warnings, field names), because the project was written
for a Spanish lighting course. You can talk to Codex in any language; it will translate.

## What you need

| | Needed for | Where to get it |
|---|---|---|
| **Windows 10 or 11** | DIALux evo only exists for Windows | |
| **Python 3.12 or newer** | Running the server | `winget install --id Python.Python.3.13` or [python.org](https://www.python.org/downloads/windows/) |
| **Git** | Downloading the code | `winget install --id Git.Git` |
| **Codex** | The assistant that calls the tools | Step 1 below |
| **ODA File Converter** (free) | Reading `.dwg` plans. Not needed for `.dxf` | [opendesign.com](https://www.opendesign.com/guestfiles/oda_file_converter) |
| **DIALux evo** | Importing the result | [dialux.com](https://www.dialux.com) |
| **Your own PDF of UNE-EN 12464-1:2022** | Only the three norm tools (`requisitos_norma`, `buscar_en_norma`, `corregir_trabajo`) | Not included: it is a licensed document |

You can do steps 1 to 5 with only Python, Git and Codex, and add ODA, DIALux and the norm later.

## 1. Install Codex

Install the ChatGPT desktop app for Windows, which includes Codex, and sign in:

```powershell
winget install --id 9PLM9XGG6VKS -s msstore
```

That command and the download link are on the
[official Windows page](https://learn.chatgpt.com/codex/windows/windows-app). If you prefer the
terminal version, follow the [Codex CLI page](https://learn.chatgpt.com/docs/codex/cli) instead.
The desktop app, the CLI and the IDE extension all read the same configuration file, so the rest
of this guide is the same for the three.

## 2. Download the code

The repository is private: ask the owner to add your GitHub account as a collaborator first.
Git will open a browser window to sign in the first time.

```powershell
git clone https://github.com/giedriusjj-ops/MCP_Dialux.git $HOME\MCP_Dialux
```

```powershell
cd $HOME\MCP_Dialux
```

## 3. Create the Python environment

The environment goes in your user folder, not inside the project.

```powershell
python -m venv $HOME\.venvs\mcp_dialux
```

```powershell
& $HOME\.venvs\mcp_dialux\Scripts\python.exe -m pip install -r requirements.txt
```

If `python` is not found, try `py` in its place.

## 4. Check that it works before touching Codex

```powershell
& $HOME\.venvs\mcp_dialux\Scripts\python.exe -m pytest -q pruebas
```

Expected: `26 passed, 12 skipped`. The 12 skipped tests need the course's exam plans and the norm
PDF, which are not in the repository. Any `failed` means something is wrong with the install:
stop here and send the output to the owner.

## 5. Tell Codex about the server

Run this from the project folder. It prints the block to add, with your own paths filled in:

```powershell
$py = "$HOME\.venvs\mcp_dialux\Scripts\python.exe"
$srv = (Resolve-Path .\server.py).Path
"[mcp_servers.dialux]`ncommand = '$py'`nargs = ['$srv']`nstartup_timeout_sec = 30`ntool_timeout_sec = 180"
```

It prints something like this:

```toml
[mcp_servers.dialux]
command = 'C:\Users\you\.venvs\mcp_dialux\Scripts\python.exe'
args = ['C:\Users\you\MCP_Dialux\server.py']
startup_timeout_sec = 30
tool_timeout_sec = 180
```

Open Codex's configuration file and paste the block at the end:

```powershell
notepad $HOME\.codex\config.toml
```

Three things to get right:

- **Single quotes** around the paths. Inside double quotes TOML treats the backslashes of a
  Windows path as escape codes, and the file stops being valid.
- Both paths are **absolute**. Codex starts the server from another folder.
- If the file does not exist yet, open Codex once and close it, or let Notepad create it.

The two timeouts are a margin, not a requirement. The server starts in 2 to 3 seconds (Codex
allows 10 by default). The longer tool timeout (default 60) is for the first `.dwg` conversion
and the first read of the norm PDF, which parse everything once and are cached afterwards.

If you installed the Codex CLI, this one command does the same as editing the file:

```powershell
codex mcp add dialux -- "$HOME\.venvs\mcp_dialux\Scripts\python.exe" "$HOME\MCP_Dialux\server.py"
```

**Close Codex completely and open it again.** The server is started when Codex starts.

## 6. Try it

In the Codex CLI, type `/mcp` to see the active servers, or run `codex mcp list` in a terminal:
`dialux` should be there. The server offers eight tools.

The surest check, in the app or the CLI, is to ask for the example plan that ships with the repository (replace `you`):

> Build the building from `C:\Users\you\MCP_Dialux\ejemplos\plano-ejemplo.dxf`

Codex should call `construir_edificio` and report four rooms (an office, a corridor, an archive
and a bathroom), the doors and windows it found, a marginal zone of 0.5 m, and the file it wrote: `salida\plano-ejemplo.stf` inside the project
folder. It will also list what to add by hand in DIALux (`a_mano`): DIALux evo does not import
doors, windows or the marginal zone from an STF file.

To see the result, in DIALux evo: **File → Import → STF file…** and choose that file.

## 7. Optional: plans in DWG, and the norm

**DWG plans.** Install ODA File Converter with its default options. The server finds it by
itself under `C:\Program Files\ODA\`. If you installed it somewhere else, add this under the
block from step 5 and restart Codex:

```toml
[mcp_servers.dialux.env]
ODA_FILE_CONVERTER = 'D:\path\to\ODAFileConverter.exe'
```

**The norm.** Create the folder `material\norma\` inside the project and put your PDF of
UNE-EN 12464-1:2022 in it (any file name; it must be the only PDF there). The values are read
from your copy every time and cited with table, row and page. Without the PDF, the norm tools
answer that the file is missing and everything else keeps working.

## Updating

```powershell
cd $HOME\MCP_Dialux; git pull
```

```powershell
& $HOME\.venvs\mcp_dialux\Scripts\python.exe -m pip install -r requirements.txt
```

Then restart Codex. It keeps running the old code until it is reopened.

## If something does not work

| What you see | Cause and fix |
|---|---|
| Codex does not know the `dialux` tools | Codex was not fully closed, or `config.toml` has a typo. Start the server by hand with the two paths from step 5: `& 'C:\...\python.exe' 'C:\...\server.py'`. If it sits waiting with no output, the server is fine and the problem is in `config.toml`; press Ctrl+C. If it prints an error, that is the cause. |
| Codex reports an error reading `config.toml` | Almost always double quotes around a Windows path. Use single quotes. |
| `No encuentro ODA File Converter` | You opened a `.dwg` without ODA installed. See step 7. |
| `No hay ningún PDF de la norma en …` | The norm PDF is not in `material\norma\`. See step 7. |
| `No existe el fichero: …` | Codex passed a path that does not exist. Give it the full path, starting with `C:\`. |
| `faltan` lists the room height | The plan does not say it. Codex should ask you; answer with the height in metres. |

## What the server can touch

It runs on your machine with your user's permissions, and the project's code makes no network
connections. It reads
the files whose paths Codex passes to it, and writes only inside the project folder: the STF
files in `salida\` and its caches in `cache\`. Open plans only from people you trust: a `.dwg`
is parsed by ODA File Converter, which is third-party software.
