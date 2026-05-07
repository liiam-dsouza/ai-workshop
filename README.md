# PokéAgent

A Pokédex-style AI agent built with n8n and Groq. Ask questions about any Pokémon in plain English and get back a structured card with stats, typing, abilities, and sprite — rendered in a retro Pokédex UI.

![n8n](https://img.shields.io/badge/n8n-workflow-red) ![Groq](https://img.shields.io/badge/Groq-LLaMA_4-orange) ![PokeAPI](https://img.shields.io/badge/PokéAPI-v2-blue) ![Docker](https://img.shields.io/badge/Docker-compose-2496ED)

---

## What's in this repo

| File | Description |
|------|-------------|
| `docker-compose.yml` | Starts n8n and the nginx web UI together |
| `nginx.conf` | Reverse proxy config — serves the UI and forwards webhook requests to n8n |
| `pokeagent.html` | The Pokédex-style chat UI served by nginx |
| `pokemon-agent-workflow.json` | The n8n workflow — import this to get started |

---

## What it uses

- **[n8n](https://n8n.io)** — open source workflow automation, runs the AI agent and tool calls
- **[Groq](https://console.groq.com)** — free API access to run `meta-llama/llama-4-scout-17b-16e-instruct`
- **[PokéAPI](https://pokeapi.co)** — free, open Pokémon data API, no key required
- **[nginx](https://nginx.org)** — serves the frontend UI and proxies webhook requests to n8n

---

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- A free [Groq API key](https://console.groq.com) — no credit card required

---

## Getting started

**1. Clone the repo**

```bash
git clone https://github.com/YOUR_USERNAME/pokeagent.git
cd pokeagent
```

**2. Start the services**

```bash
docker compose up
```

This pulls and starts two containers:

| Service | URL | Description |
|---------|-----|-------------|
| n8n | [http://localhost:5678](http://localhost:5678) | Workflow editor |
| PokéAgent UI | [http://localhost:8080](http://localhost:8080) | Pokédex chat interface |

The first run pulls the Docker images which may take a minute or two.

**3. Import the workflow**

1. Open [http://localhost:5678](http://localhost:5678)
2. Go to **Workflows → Import from file**
3. Select `pokemon-agent-workflow.json`
4. Open the **Groq Chat Model** node, click **Credential → Create new**, and paste your Groq API key
5. Click **Publish** in the top right to activate the workflow

**4. Open the UI**

Go to [http://localhost:8080](http://localhost:8080), enter `http://localhost:8080/webhook/pokemon` as the webhook URL, and start asking questions.

```
"Tell me about Gengar"
"What type is Dragonite?"
"What does Thunderbolt do?"
"Tell me about the Master Ball"
"What is fire type weak against?"
```

---

## Stopping

```bash
docker compose down
```

Your workflow and credentials are saved in the `n8n_data` Docker volume and persist between restarts. To start completely fresh:

```bash
docker compose down -v
```

---

## Troubleshooting

**Port 5678 or 8080 already in use**
Edit `docker-compose.yml` and change the left side of the port mapping e.g. `"5679:5678"`, then access n8n at the updated port.

**UI shows an error after submitting a question**
- Check the workflow is published (not just saved) — the toggle in the top right of the n8n editor should show active
- Check the webhook URL in the UI field is `http://localhost:8080/webhook/pokemon`
- Check your Groq API key is saved in the Groq Chat Model node

**Workflow imported but Groq node shows an error**
The credential needs to be set manually after import. Click the Groq Chat Model node, click the credential field, and add your key.