# Northstar Supply reliability workshop

A hands-on Chaos Engineering workshop with a three-product shop. Inject Inventory and Shipping faults, observe their impact in Grafana, and test timeouts, circuit breakers, fallbacks and response validation across four challenges.


## Start

**Participants only need Docker. Bun, Node.js and Git are not required.**

1. Install Docker Desktop for [Mac](https://docs.docker.com/desktop/setup/install/mac-install/) or [Windows](https://docs.docker.com/desktop/setup/install/windows-install/). Complete its first-run setup, including any requested Windows/WSL restart. On Linux, Docker Engine with the Compose plugin also works.
2. Start Docker Desktop and wait until the engine is ready.
3. Download the repository ZIP from GitHub and **extract it completely**. Open the extracted folder containing this README, `start.bat`, `start.command` and `src/`.
4. Run the launcher for your OS:

| Platform | Start |
| --- | --- |
| Windows | Double-click `start.bat` |
| Mac | Double-click `start.command` |

The first start downloads and builds the Docker images and may take several minutes. The launcher starts background traffic and opens all five pages once ready.

If the launcher is blocked, see the next section or use the terminal alternative below. Linux users can use the terminal alternative directly.

### Downloaded launcher blocked

- **Mac:** After attempting to open `start.command` or `stop.command`, go to **System Settings → Privacy & Security → Open Anyway** and confirm the named file. macOS may require approval for each launcher. See [Apple's instructions](https://support.apple.com/en-us/102445).
- **Windows:** Downloaded `.bat` files can also trigger a security warning or be blocked. For a trusted workshop download, right-click the ZIP, choose **Properties → Unblock → Apply** if available, then extract it again. An extracted launcher can also have its own **Properties → Unblock** option. Managed computers may enforce additional restrictions. See [Microsoft's instructions](https://support.microsoft.com/en-us/windows/security/information-about-the-attachment-manager-in-microsoft-windows).

### Alternative: start from a terminal with Docker only

After installing Docker, **fully close and reopen your terminal application** so it picks up the updated PATH. If using an editor's integrated terminal, restart the editor too.

Open PowerShell (Windows) or Terminal (Mac/Linux). Type `cd `, drag the extracted repository folder into the terminal to insert its path, then press Enter. You should be in the folder containing this README and `src/`, **not inside `src/`**.

Check Docker before starting:

```sh
docker --version
docker compose version
docker info
```

All three commands must succeed. Then run this single line from the repository root; it is the same on Windows, Mac and Linux:

```sh
docker compose -f src/workshop/compose.yaml --profile load up --build -d --wait --wait-timeout 120
```

This builds the workshop, starts background traffic and waits for readiness, just like the launchers. It does not open browser tabs automatically. Once it succeeds, open [the workshop](http://localhost:8088); the other addresses are listed under [Pages](#pages). Containers keep running after you close the terminal.

On Mac, you can also run the existing launcher through Bash from the repository root:

```sh
bash ./start.command
```

This uses the launcher's Docker-path detection and opens the browser tabs without double-clicking the downloaded file. Do not paste the whole contents of a `.command` or `.bat` file into a terminal: their file-location variables only work correctly when the file runs as a script.
## Stop

| Platform | Stop |
| --- |-----|
| Windows | Double-click `stop.bat` |
| Mac | Double-click `stop.command` |

Or run this from the repository root on any platform:

```sh
docker compose -f src/workshop/compose.yaml --profile load down
```

On Mac, `bash ./stop.command` also works from the repository root. Browser notes remain saved in your browser.


## Pages


| Page                                          | Address |
|-----------------------------------------------| --- |
| Workshop and challenges                       | [localhost:8088](http://localhost:8088) |
| Storefront                                    | [localhost:8088/storefront](http://localhost:8088/storefront) |
| Network Faults                                | [localhost:8089](http://localhost:8089) |
| Grafana                                       | [Workshop dashboard](http://localhost:3008/d/field-workshop/field-workshop) |
| Prometheus (Used to collect data for Grafana) | [localhost:9098](http://localhost:9098) |

## Run an experiment

Open Challenge 1 in the workshop. Measure a healthy baseline, inject a fault in **Network Faults**, then apply protections under **Fallbacks & timeouts**. Compare Storefront results and Grafana over equal 60–90-second windows with unchanged traffic. Clear faults and restore default settings afterward.

Notes are saved in your browser; use **Download notes** to export them.

## Repository guide

- `src/workshop/`: application, Docker configuration, monitoring and tests.
- `src/scripts/`: ZIP packaging script.
- `docs/`: challenge briefs and workshop guidance.
- [Chaos Engineering presentation](presentation/Chaos_Engineering.pdf): presentation slides (PDF).
- [Chaos Engineering fact sheet](factsheet/factsheet.pdf): presentation slides (PDF).
- [Challenge briefs](docs/assignments.md): a quick overview of the four experiments.



_Optional: trouble shooting and development_
---

### Startup troubleshooting

| Symptom | Action |
| --- | --- |
| `docker: command not found` or Docker is not recognized | Reopen the terminal application after installation. If it persists, use the Docker PATH steps below or a launcher, which checks common Docker Desktop installation paths. |
| Docker exists but cannot connect to the engine | Start Docker Desktop, complete its setup and wait until the engine is ready. On Windows, complete any requested WSL setup or restart. |
| `docker compose` is unavailable | Install/update Docker Desktop, or install the Docker Compose plugin if using Docker Engine on Linux. |
| Compose cannot find `src/workshop/compose.yaml` | Change to the extracted repository root containing this README and `src/`. Do not run from the ZIP preview. |
| Startup reports an unhealthy container | Run `docker compose -f src/workshop/compose.yaml --profile load ps -a` and `docker compose -f src/workshop/compose.yaml --profile load logs --tail 50` from the repository root to inspect the error. |

If Docker is still missing from PATH on **Mac**, check that Docker Desktop is installed in Applications and run:

```sh
export PATH="$HOME/.docker/bin:/usr/local/bin:/Applications/Docker.app/Contents/Resources/bin:$PATH"
docker --version
```

This updates the current terminal only. For a permanent fix, check Docker Desktop's CLI tools setting and your shell PATH; see [Docker's Mac permission and CLI setup](https://docs.docker.com/desktop/setup/install/mac-permission-requirements/).

On **Windows PowerShell**, the standard Docker Desktop locations can be added to the current terminal with:

```powershell
$env:Path = "$env:ProgramFiles\Docker\Docker\resources\bin;$env:LOCALAPPDATA\Programs\DockerDesktop\resources\bin;$env:Path"
docker --version
```

### Development


Use this only when editing the workshop with live UI rebuilding. Docker must still be installed, running and available to the terminal. For attending the workshop, use [Start](#start) above.

Install [Bun](https://bun.com/docs/installation) once:

Windows PowerShell:

```powershell
powershell -c "irm bun.sh/install.ps1|iex"
```

Mac or Linux Terminal:

```sh
curl -fsSL https://bun.com/install | bash
```

On Linux, install `curl` and `unzip` first if missing (Ubuntu/Debian: `sudo apt install curl unzip`). Fully close and reopen the terminal application after installation, then check `bun --version`, `docker compose version` and `docker info` before continuing.

From the **repository root**, run each line separately:

```sh
bun --cwd ./src install --frozen-lockfile
bun --cwd ./src run dev
```

`--cwd ./src` selects the package containing the `dev` script. There is no `package.json` in the repository root. A “script not found: dev” error means you should check the extracted folder and `src/package.json`. On Mac/Linux, use forward slashes; do not add `\` to the end of these lines because it joins the next line into the same command.

The host-side install provides development tools; Docker installs the application's dependencies. Keep the development terminal open. Press **Ctrl+C** to stop, then remove development containers with:

```sh
bun --cwd ./src run stop
```

If `bun` is still not found after reopening the terminal, use its default installed path for the current session:

Mac/Linux:

```sh
export PATH="$HOME/.bun/bin:$PATH"
bun --version
```

Windows PowerShell:

```powershell
$env:Path = "$env:USERPROFILE\.bun\bin;$env:Path"
bun --version
```

If that works, add the Bun directory to your shell configuration (Mac/Linux) or user PATH (Windows) using the [Bun installation instructions](https://bun.com/docs/installation). If it still fails, the Bun installation itself needs checking.






