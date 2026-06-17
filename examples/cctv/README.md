# Frigate CCTV Setup

A ready-to-customize Frigate configuration for a **Google Coral Edge TPU**
detector, **6 cameras**, focused on **home security (people & vehicles)**.

Files in this directory:
- `config.yml` — the Frigate configuration (fully commented).
- `docker-compose.yml` — deployment compose using the published image.

## 0. Lay out the files

The compose file expects this structure in your deploy directory:

```
my-frigate/
├── docker-compose.yml      # copy of this directory's docker-compose.yml
├── .env                    # secrets (step 1)
├── config/
│   └── config.yml          # copy of this directory's config.yml
└── storage/                # recordings + snapshots (created on first run)
```

```bash
mkdir -p my-frigate/config && cd my-frigate
cp /path/to/examples/cctv/docker-compose.yml .
cp /path/to/examples/cctv/config.yml config/config.yml
```

## 1. Create your secrets

Create a `.env` file next to `docker-compose.yml`:

```env
FRIGATE_RTSP_PASSWORD=your_camera_password
FRIGATE_MQTT_USER=mqtt_user
FRIGATE_MQTT_PASSWORD=mqtt_password
```

These are referenced as `{FRIGATE_RTSP_PASSWORD}` etc. in `config.yml`, so the
password never lives in the config file.

## 2. Fill in your cameras

In `config/config.yml`, under `go2rtc.streams`, replace each placeholder:
- `CHANGE_ME_USER` → your camera's username
- `192.168.1.10x` → each camera's IP
- `/main` and `/sub` → your brand's stream paths

Common RTSP paths by brand:

| Brand     | Main stream                          | Sub stream                           |
|-----------|--------------------------------------|--------------------------------------|
| Reolink   | `/h264Preview_01_main`               | `/h264Preview_01_sub`                |
| Amcrest/Dahua | `/cam/realmonitor?channel=1&subtype=0` | `/cam/realmonitor?channel=1&subtype=1` |
| Hikvision | `/Streaming/Channels/101`            | `/Streaming/Channels/102`            |
| UniFi     | `rtspx://NVR_IP:7441/<token>`        | use a second token                   |

Rename the six cameras (`front_door`, `driveway`, …) to match your layout.
Keep the `_sub` suffix convention: the **sub** stream is used for detection,
the **main** stream for recording.

## 3. Pick a video decode method (optional but recommended)

The Coral does object *detection*. Decoding 6 video streams still uses CPU
unless you enable GPU decode. In `config.yml`, uncomment the `ffmpeg.hwaccel_args`
preset matching your host, and pass the device in the compose file:
- Intel/AMD iGPU → `preset-vaapi` + map `/dev/dri`
- NVIDIA GPU → `preset-nvidia` + the NVIDIA container runtime

Leaving it off works fine on a modern CPU for 6 cameras at 5 fps detect.

## 4. Start it

```bash
docker compose -f docker-compose.cctv.yml up -d
docker logs -f frigate          # watch startup; confirm the Coral is detected
```

Open the UI at `https://<host>:8971` (you'll set an admin password on first
login).

## 5. Tune after first run

In the Frigate UI:
- **Motion masks** — mask timestamps, trees, and busy roads to cut false
  positives and save CPU.
- **Zones** — draw zones (driveway, porch) so alerts only fire where you care.
  An example zone is stubbed in `config.yml` under `front_door`.
- **Object filters** — adjust `min_score` / `threshold` per camera if you get
  too many or too few detections.

See https://docs.frigate.video for the full reference.
