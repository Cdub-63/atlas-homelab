# atlas-homelab

A Purism Librem Mini running PureBoot (coreboot) firmware used to run StartOS from Start9. I wiped it and rebuilt it as "atlas", a headless Ubuntu Server 24.04 home media server. It runs Jellyfin, Immich and Nextcloud, with a Cryptomator end-to-end encrypted vault for sensitive files. It is reachable only over a Tailscale tailnet and has nothing exposed to the internet. Nightly backups go offsite to Backblaze B2 with Object Lock, and a layered alerting setup tells me when anything breaks, including when the box itself goes dark.

This repo holds the sanitized, real configs. Secrets, addresses and account names are replaced with placeholders such as `atlas.<tailnet>.ts.net`, `<lan-subnet>`, `<bucket>` and `<region>`.

## Why migrate off Start9

I wanted a standard Linux host I fully control. That meant plain Docker Compose stacks with pinned versions, my own backup pipeline with immutable offsite copies, my own monitoring and alerting, and no vendor layer between me and the OS. It was also a good way to practice the same operational habits I use on larger systems: least exposure, tested recovery, and alerts that cannot fail silently.

## Architecture

```mermaid
flowchart LR
    subgraph Clients["Client devices"]
        iphone["iPhone"]
        mac["MacBook"]
        win["Windows PC"]
    end

    ts["Tailscale<br/>WireGuard mesh, tailnet only"]

    subgraph atlas["atlas (Ubuntu Server 24.04)"]
        serve["Tailscale serve<br/>HTTPS with tailnet cert"]

        subgraph jf["Jellyfin"]
            jfapp["jellyfin<br/>Quick Sync transcoding"]
        end

        subgraph im["Immich"]
            imsrv["immich-server"]
            imml["machine-learning"]
            impg[("Postgres<br/>vectorchord")]
            imvk[("Valkey")]
            imsrv --- imml
            imsrv --- impg
            imsrv --- imvk
        end

        subgraph nc["Nextcloud"]
            ncapp["Apache app"]
            ncpg[("Postgres 17")]
            ncvk[("Valkey")]
            ncapp --- ncpg
            ncapp --- ncvk
        end

        subgraph stor["Storage"]
            luks["LUKS2 full-disk encryption"]
            lvm["LVM"]
            data["/srv/data<br/>photos, files, media, backups, appdata"]
            luks --- lvm --- data
        end

        serve -- ":443 to 127.0.0.1:8096" --> jfapp
        serve -- ":8443 to 127.0.0.1:2283" --> imsrv
        serve -- ":10000 to 127.0.0.1:8081" --> ncapp
        jf --> data
        im --> data
        nc --> data
    end

    iphone --> ts
    mac --> ts
    win --> ts
    ts --> serve
```

## Device data flow

```mermaid
flowchart LR
    subgraph iph["iPhone"]
        iim["Immich app<br/>auto-backup"]
        inc["Nextcloud app"]
    end

    subgraph macb["MacBook"]
        mbr["Browser"]
    end

    subgraph winpc["Windows PC"]
        crypt["Cryptomator<br/>virtual drive"]
        folder["Local synced folder<br/>contains Vault"]
        ncd["Nextcloud desktop client"]
        crypt -- "encrypts on write" --> folder
        folder --> ncd
    end

    subgraph at["atlas"]
        imm["Immich"]
        nxt["Nextcloud<br/>stores ciphertext only"]
        jel["Jellyfin"]
    end

    iim -- "photos and video" --> imm
    inc --> nxt
    mbr -- "web UI" --> imm
    mbr -- "web UI" --> nxt
    ncd -- "sync" --> nxt
    jel -. "streams to any device" .-> mbr
    jel -. "streams to any device" .-> iph
    jel -. "streams to any device" .-> winpc
```

Files written to the Cryptomator virtual drive are encrypted on the PC before they reach the synced Vault folder, so atlas only ever stores ciphertext for that data.

## Backups and alerting

```mermaid
flowchart TB
    subgraph nightly["Nightly on atlas"]
        d1["02:30 Immich pg_dump"]
        d2["02:40 Nextcloud pg_dump<br/>maintenance mode on, then off"]
        bk["/srv/data/backups"]
        r["03:00 restic backup<br/>random delay up to 30 min<br/>photos, files, backups, /opt/stacks, /etc"]
        d1 --> bk
        d2 --> bk
        bk --> r
    end

    b2[("Backblaze B2 bucket<br/>Object Lock, 30 day immutability<br/>keep 7 daily, 4 weekly, 12 monthly")]
    r --> b2

    subgraph weekly["Weekly"]
        m["Sunday 05:00 restic prune<br/>plus check of a 5% data subset"]
    end
    m --> b2

    subgraph local["Local alerting"]
        fail["Any failed systemd unit"]
        onf["OnFailure handler<br/>notify-failure@.service"]
        disk["Hourly disk-check<br/>alert at 85%, recover at 80%<br/>also reports failed units"]
        disc["Discord webhook<br/>last 15 log lines"]
        fail --> onf --> disc
        disk --> disc
    end

    r -. "failure" .-> fail
    d1 -. "failure" .-> fail
    d2 -. "failure" .-> fail
    m -. "failure" .-> fail

    subgraph dms["Dead man's switch"]
        hcb["atlas-backup check<br/>cron schedule, 2h grace<br/>start, success, fail pings<br/>via systemd drop-in"]
        hch["Heartbeat timer<br/>every 5 minutes"]
    end

    hc["healthchecks.io"]
    r --> hcb --> hc
    hch --> hc
    hc -- "alerts if pings stop,<br/>even if atlas is off or offline" --> disc2["Discord / notification"]
```

Failure alerts come from atlas itself, so they cannot report a dead host. The healthchecks.io checks cover that case, because a missing ping triggers the alert from outside.

## Tech stack

| Layer | Choice |
|---|---|
| Hardware | Purism Librem Mini, Intel 10th gen i7 class, NVMe |
| Firmware | PureBoot (coreboot) |
| OS | Ubuntu Server 24.04 LTS, LUKS2 + LVM |
| Containers | Docker Engine + Compose v2 |
| Access | Tailscale + Tailscale serve, ufw |
| Apps | Jellyfin 12.4 with Intel Quick Sync, Immich v3.4.2, Nextcloud 35.0.3 |
| Encryption at app level | Cryptomator |
| Backups | restic 0.20 to Backblaze B2 with Object Lock |
| Monitoring | systemd timers, Discord webhooks, healthchecks.io |

## Security design

- Nothing is exposed to the internet and there is no port forwarding.
- Apps bind to 127.0.0.1 only and are published solely through Tailscale serve.
- ufw defaults to deny incoming. SSH is key-only from the LAN and the tailnet.
- Docker-published ports bypass ufw by default, so a DOCKER-USER iptables guard ([firewall/after.rules.docker-user](firewall/after.rules.docker-user)) drops anything not from the LAN, the tailnet or Docker bridges.
- LUKS protects data at rest.
- Cryptomator gives zero-knowledge storage for sensitive files.
- Secrets live in root-only 0600 env files and never in the repo. Only `*.env.example` files are tracked.
- Image versions are pinned, some by digest.
- Unattended security upgrades are on with auto-reboot off, since a reboot needs the LUKS passphrase typed at the console.

## Repo layout

```
stacks/      Docker Compose stacks for jellyfin, immich and nextcloud, with .env.example files
systemd/     Service and timer units, restic-backup drop-ins, OnFailure alert template
scripts/     Bash scripts installed to /usr/local/sbin (dumps, restic, alerting, disk check)
restic/      Backup paths, excludes and the b2.env example
alerting/    Example env files for Discord and healthchecks.io
firewall/    DOCKER-USER guard rules appended to ufw's after.rules
docs/        Lessons learned
```

## Lessons learned

See [docs/lessons-learned.md](docs/lessons-learned.md) for the problems I hit and how I fixed them.
