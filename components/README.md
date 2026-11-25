# Radio audio backend compatibility

Keep this directory beside `radio.yaml` when copying or publishing the sources.
`esp_audio_stack/` is a local copy of
`n-IA-hane/esphome-audio-stack`, commit
`31b576975cae32379df8a025826e03b58bdd1069`. The original MIT license is preserved
in `UPSTREAM_LICENSE`. The AEC processor (`esp_aec`) still comes from that same
pinned upstream commit.

Only `esp_audio_stack/audio_core_ring_buffer_caps.h` differs from that revision:

- Detect the native ESPHome ring-buffer interface: `handle_` in ESPHome 2026.9.0,
  or `handle_()` in the installed ESPHome 2026.10.1.
- Leave successful buffer destruction to the native base class, which owns the
  storage under both interfaces. Do not delete/free it a second time.
- Reject repeated installation and release failed allocations without leaving
  stale storage or a stale legacy handle.

The codec, AEC algorithm, audio routing and Radio settings are unchanged.
Do not copy the classic-ESP32 Luxe experimental component over this S3 backend.

## Verification

The full Radio build uses ESPHome 2026.10.1:

```sh
esphome compile radio.yaml
```

Host regression tests compile this header and the **installed ESPHome's actual
RingBuffer header and implementation**, with fake FreeRTOS and heap functions.
They exercise successful allocation, allocation/create failures, retry, single
destruction, byte buffers, no-split queues, reset and PSRAM fallback. These tests
do not measure real DMA, audio quality, wake-word detection or AEC performance.

```sh
python -m unittest discover -s tests -v
```

Use a Python environment containing ESPHome and a C++17 `g++` compiler.
To test another installed ESPHome implementation without changing environments:

```sh
RADIO_ESPHOME_SOURCE=/path/to/site-packages python -m unittest discover -s tests -v
```

FR : conserver `components/`, `images/` et `sounds/` avec `radio.yaml`.
Ce correctif permet la compilation avec l'interface de buffers d'ESPHome
2026.10.1 sans changer les fonctions de la Radio ni le partitionnement.
