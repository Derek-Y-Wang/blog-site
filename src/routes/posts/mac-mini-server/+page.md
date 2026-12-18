---
title: 'Setting up a Mac mini server'
date: 2026-12-17
description: How I set up a new M6 Mac mini as an always-on personal server for agentic tasks, workflows, local AI models, and self-hosted photo backups on external NVMe storage.
---

<script>
	import Figure from '$lib/Figure.svelte';
	import architecture from '$lib/media/mac-mini-server.svg';
</script>

I recently picked up a new **Mac mini (Apple M6, 12-core, 24 GB unified memory, 512 GB internal SSD)** to run as a quiet, always-on personal server. The main goal is to have a dedicated machine that can run **agentic tasks, automated workflows, and local AI models when needed**—without tying up my main laptop, and at a fraction of the noise and power draw of a traditional tower server.

Its first permanent service is self-hosting phone photo and video backups for myself and family using [Immich](https://immich.app)—a private, self-hosted alternative to Google Photos with face recognition, smart search, and automatic background sync. Because this machine also needs to stay ready for agentic workloads, workflows, and local models, that shaped the entire build: zero media written to the internal disk, zero public ports exposed to the internet, automatic recovery after reboots, and an aggressive memory diet for background services.

Just like in my [shot-loop series](./part-4-agents-as-a-team), I leaned on coding agents to write the server configuration, scripts, and `launchd` jobs, verify container health, and tune memory usage, while I handled the physical drives, macOS UI toggles, and final calls.

## Hardware and the one hard storage rule

Apple's internal storage upgrades are expensive, and a 512 GB boot drive fills up quickly once you start storing years of 4K phone videos. Instead of paying for internal capacity, I paired the Mac mini with two external PCIe NVMe SSDs:

- **Workspace SSD (2 TB Samsung 9100 PRO)** — for dev projects, agentic workflows, and local model weights.
- **Media SSD (1 TB NVMe)** — dedicated exclusively to Immich: originals, thumbnails, transcoded videos, the Postgres database, automatic DB dumps, and the local AI model cache.

The whole server configuration is built around **one hard rule**: _media is only ever written to the external SSD, never to the internal drive._

Relying on discipline alone is an easy way to fill a boot drive the first time a cable comes loose, so the rule is enforced in three places:

1. **Bind mounts only.** Every data path in `docker-compose.yml` points directly to the external media volume. There are no Docker named volumes, because named volumes live inside the container runtime's VM disk on the internal SSD.
2. **A mount guard before startup.** Before the startup script launches Docker, it verifies that the external SSD is a genuine mounted volume (not an empty directory on the boot disk) and contains a marker file created during drive initialization (which also turns Spotlight indexing off on the drive). If the drive is missing, the stack refuses to start.
3. **A 60-second watchdog.** A `launchd` job checks the mount every minute and stops the stack within a minute if the external SSD ever disconnects.

<Figure src={architecture} alt="Architecture diagram showing phones connecting over Tailscale to an M6 Mac mini server running OrbStack, Immich, and launchd jobs, with all media and database files stored on an external 1 TB NVMe SSD." caption="Overview of the Mac mini server: software and container images live on the internal disk; all media, database, and AI caches live on the external media SSD." />

Inside Immich, I enabled the **Storage Template** (`{{y}}/{{MM}}/{{dd}}/{{filename}}`) and assigned a readable **Storage Label** to each account before anyone uploaded a single photo. That way originals land in clean, browsable folders per user instead of opaque UUID directories. The compose file is also structured so additional external drives can be mounted over individual users' subfolders if I ever expand storage.

## Making macOS behave like a server

Out of the box, macOS is tuned to sleep like a desktop computer. Turning it into a reliable, unattended server took a few targeted changes:

- **Power settings (`pmset`).** I disabled system and disk sleep and turned on `autorestart 1` so the Mac boots itself back up after a power outage. _(One Apple Silicon quirk: the older `systemsetup -setrestartfreeze on` flag returns an error on Apple Silicon; `autorestart 1` covers unattended power recovery.)_
- **Recovers on its own.** After a reboot or power cut, the services come back up without manual intervention.
- **Planned reboots only.** I install macOS updates myself during a maintenance window, so the server never restarts mid-upload.
- **Secrets in macOS Keychain.** Secrets stay out of config files and the repo: the database password and API key live in the macOS Keychain and are read at startup.

Four per-user `launchd` agents handle the server lifecycle across reboots:

| Job              | Schedule  | What it does                                                                             |
| ---------------- | --------- | ---------------------------------------------------------------------------------------- |
| Stack startup    | At login  | Waits for the media SSD and OrbStack, reads the DB password from Keychain, starts Immich |
| Mount watchdog   | Every 60s | Checks that the media SSD is mounted; stops the stack if it vanishes                     |
| Nightly ML batch | Overnight | Resumes Immich's AI queues, drains the backlog (up to 2 hours), then pauses them again   |
| Nightly backup   | Overnight | Syncs the media SSD to a dedicated backup drive (skips cleanly until one is attached)    |

## Containers and private remote access: OrbStack + Tailscale

Because Immich ships as four Linux containers (`immich_server`, `immich_postgres`, `immich_machine_learning`, and `immich_redis` running Valkey), macOS needs a Linux VM to host them. I chose **[OrbStack](https://orbstack.dev)** over Docker Desktop: it is noticeably lighter on Apple Silicon, starts cleanly at login, and its bind mounts to external drives are fast. The only footprint on the internal drive is the static container images and VM disk (~3.6 GB).

For remote access, I avoided exposing anything to the public internet—no router port forwarding, no public reverse proxy, and no open ports on the WAN side. Instead, all remote access runs through **[Tailscale](https://tailscale.com)** over an encrypted WireGuard mesh:

- My own devices reach the server privately over my tailnet using MagicDNS.
- For a family member, **Tailscale Machine Sharing** shares just this one machine with them—not the rest of my tailnet or home network—and does not count against the free plan's user limit.

On the Immich side, I enabled **Folders**, **Tags**, and **Albums** in the web sidebar alongside the main chronological timeline. Once the first test photo uploaded, Immich automatically downloaded its local AI models—`ViT-B-32__openai` (~1.2 GB) for natural-language Smart Search and `buffalo_l` for Face Recognition—straight into the external media SSD's cache. Everything runs locally on the server; nothing is sent to third-party cloud APIs.

## Taming memory to leave room for agents, workflows, and local models

With 24 GB of unified memory, the Mac mini has enough headroom to run agentic tasks, background workflows, and respectable local AI models on demand—but unified memory is shared between macOS, background services, and the GPU. Every gigabyte sitting inside a photo server VM is a gigabyte I cannot give to an agent workflow or a local model.

Out of the box, the server's memory footprint was much higher than I wanted:

- **Default VM ceiling:** OrbStack defaulted to a **12 GB** VM memory limit (half the machine's RAM).
- **Idle and boot usage:** Even with almost no photos uploaded, OrbStack's host RAM sat around **2.5–3+ GB** at idle and spiked past **3.6 GB** right after boot (with `immich_postgres` alone taking **~570 MB**, `immich_server` **~730–865 MB**, and Linux VM overhead + file cache adding another **~1–1.5 GB**).
- **Upload spikes:** As soon as phone uploads triggered face detection and CLIP indexing, `immich_machine_learning` loaded its models into memory and added another **1–3 GB**, pushing total host usage into the **4–5+ GB** range.

For a personal server with one or two users, Immich's defaults are sized for much heavier traffic. Two changes brought that footprint under control without giving up any features:

### 1. Overnight AI batching

Instead of letting daytime photo uploads trigger CPU and RAM spikes while I am running agentic workflows or local models, I created a minimal-permission Immich API key (scoped strictly to queue read/update), stored it in the Keychain, and paused the four background ML queues (`smartSearch`, `faceDetection`, `facialRecognition`, and `ocr`).

Daytime uploads save originals and generate thumbnails right away with zero AI spikes. Overnight, a scheduled script resumes all four queues, waits until every job finishes, and pauses them again. Because `immich_machine_learning` stays on standby (~150 MB, ~0% CPU) with its model unload timeout lowered from 300s to **60s**, live Smart Search still works on demand during the day and releases memory a minute later.

### 2. Right-sizing the containers and VM

Next, I capped OrbStack's VM memory from 12 GB down to **4 GB** (`orb config set memory_mib 4096`) and tuned the container limits in `docker-compose.yml`:

- Postgres: `shared_buffers=128MB` and `effective_cache_size=512MB`
- Immich server: `NODE_OPTIONS=--max-old-space-size=512`
- Machine learning: `MACHINE_LEARNING_MODEL_TTL=60`

Here is how memory usage changed from initial startup to the tuned idle state:

| Component                          | Initial (out of the box)               | Tuned (idle)                      |
| ---------------------------------- | -------------------------------------- | --------------------------------- |
| `immich_postgres`                  | ~570 MB                                | **~58 MB**                        |
| `immich_server`                    | ~730–865 MB                            | **~612 MB**                       |
| `immich_machine_learning`          | ~150 MB idle _(+1–3 GB on upload)_     | **~152 MB** _(batched overnight)_ |
| `immich_redis` (Valkey)            | ~10 MB                                 | **~10 MB**                        |
| **Total containers**               | **~1.5 GB idle (3–4+ GB active)**      | **~833 MB**                       |
| **OrbStack host RAM (VM + cache)** | **~2.5–3.6+ GB idle (4–5+ GB active)** | **~2.15 GB** _(4 GB hard cap)_    |

In theory, smaller Postgres buffers mean slightly more cold reads falling back to the OS cache and NVMe SSD, and a capped Node heap could make a massive one-time bulk import a few minutes slower. In practice, for one or two users on an NVMe SSD, browsing and phone backups are bottlenecked by Wi-Fi and Tailscale, not RAM—and the trade-off leaves **over 20 GB of unified memory** available for agentic tasks, workflows, and local models.

Even at ~2.15 GB host RAM, most of what remains beyond the ~833 MB of containers is Linux VM overhead from 12 virtual CPUs and unreclaimed page cache. Trimming OrbStack down to 4 vCPUs with a 2.5 GB cap and tightening `mimalloc` purge settings should shave off another ~500 MB–1 GB whenever I want to push it further.
