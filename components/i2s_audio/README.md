# i2s_audio (LumiTone beta)

Used only by the beta firmware (`config/common/voice-base-beta.yaml`).

This is the `i2s_audio` component of ESPHome 2026.12.0b2, with one change for the
ReSpeaker Lite: its XMOS firmware sends 48 kHz audio, but wake word and Assist need
16 kHz. The microphone reads the I2S bus at the configured `sample_rate` (48000) and
keeps every third frame, so it publishes 16 kHz. All changes are marked `LumiTone`.

It replaces the `respeaker_microphone` branch of formatBCE/esphome, which is based on
ESPHome 2026.9.0 and does not compile with 2026.12.

When ESPHome changes `i2s_audio`, copy the new version here and apply the changes again.
