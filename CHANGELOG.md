# Unreleased

- A live view opened before the camera is started now waits up to 90 s for the
  first frame instead of answering 503 at once. The frontend does not retry an
  MJPEG stream that failed, so the view stayed broken. It never starts the camera.
- A started camera waits 60 s (was 30 s) for its first viewer before it stops.
- Debug logs name the stage where a start failed and the transport that failed,
  with the exception type only (no SDK texts, URLs or tokens).

# 0.3.1

- Complete LAN startup with the native SDK's separate start-play request after
  the typed connection start. A repeated typed start is not equivalent.
- Fix connections that authenticate and acknowledge startup but deliver no video.
- Keep automatic relay fallback, session limits, existing settings and entity IDs.
- Restart Home Assistant after installing this update.

# 0.3.0

- Prefer direct LAN video and automatically try the cloud relay if LAN signaling,
  media or decoding fails, including a connection that produces no first frame.
- Close the failed receiver and decoder before switching transports. Retain the
  original session limit, viewer cleanup and protection of a phone-owned session.
- Report `cloud_relay`, relay byte counts and a safe fallback reason in camera
  attributes. Signed URLs, PINs and video are never logged or saved.
- Restart Home Assistant after installing this update. Existing settings and
  entity IDs are preserved.

# 0.2.1

- Fix shutdown cleanup running on the wrong thread by registering an async Home Assistant stop listener.
- Await the existing camera cleanup without starting a camera session or changing entity IDs.
- Restart Home Assistant after installing this update. Existing settings are preserved.
