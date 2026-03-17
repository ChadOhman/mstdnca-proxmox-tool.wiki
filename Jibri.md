# Jibri Recording & Streaming

Jibri (Jitsi Broadcasting Infrastructure) provides recording and live streaming capabilities for Jitsi Meet conferences. It joins a conference as a hidden participant using headless Chrome and records via FFmpeg, or streams to an RTMP endpoint.

Navigate to **Applications > Jib** to access all features. All operations require the `can_update` permission.

> **Prerequisite:** Jitsi Meet must be installed and configured before setting up Jib. See [[Jitsi Meet]].

## Architecture

Jibri runs on a **separate dedicated VM** from the Jitsi Meet server. This is required because:

- The `snd-aloop` (ALSA loopback) kernel module is needed for virtual audio capture
- Kernel modules cannot be loaded inside LXC containers
- Jibi is resource-intensive (headless Chrome + FFmpeg encoding)

Jibri connects to the Jitsi Meet server via XMPP (port 5222) on the server's internal IP.