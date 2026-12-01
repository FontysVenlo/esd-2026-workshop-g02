# Northstar Supply reliability workshop

A hands-on Chaos Engineering workshop with a three-product shop. Inject Inventory and Shipping faults, observe their impact in Grafana, and test timeouts, circuit breakers, fallbacks and response validation across four challenges.


## Start

1. Start ```Docker Desktop``` and wait until the engine is ready.
2. Download the ```ZIP``` in GitHub, extract it.
3. Run one of the following scripts, based on your OS: 

| Platform | Start |
| --- | --- |
| Windows | Double-click `start.bat` |
| Mac | Double-click `start.command` |

The first start downloads and builds the Docker images and may take several minutes. The launcher starts background traffic and opens all five pages once ready.

On Linux, use the Bun instructions below.

### _Alternative_: Start with Bun 

Start Docker and install [Bun](https://bun.com/docs/installation) once:

Windows PowerShell:

```powershell
powershell -c "irm bun.sh/install.ps1|iex"
```

Mac or Linux Terminal:

```sh
curl -fsSL https://bun.com/install | bash
```

On Linux, install `curl` and `unzip` first if missing (Ubuntu/Debian: `sudo apt install curl unzip`).

Open a new terminal in the repository root, then run:

```sh
cd src
bun install --frozen-lockfile
bun run dev
```

Docker installs the workshop dependencies and opens the pages once ready.

## Stop

| Platform | Stop |
| --- |-----|
| Windows | Double-click `stop.bat` |
| Mac | Double-click `stop.command` |

**OR**

Keep the terminal open. Press **Ctrl+C** to stop; remove the containers with:

```sh
bun run stop
```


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



