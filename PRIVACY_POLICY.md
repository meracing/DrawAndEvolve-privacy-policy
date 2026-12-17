# Privacy Policy — Draw & Evolve 3D

**Package:** `com.drawandevolve.robotrace`  
**Effective Date:** December 2026  
**Contact:** scoremate.dev@gmail.com

**Draw & Evolve 3D** is an offline-first 3D AI physics robot builder, evolutionary trainer, and local multiplayer racing game. We do **not** collect personal information, run advertising networks, embed analytics SDKs, require accounts, or sell or share any user data.

## 1. Data Collected & Transmitted to External Servers
**None by default.** Draw & Evolve 3D operates completely offline out of the box. No crash trackers, telemetry beacons, advertising IDs, location APIs, contacts, camera, or microphone permissions are included in the app.

## 2. Local On-Device Storage (IndexedDB)
Your custom robot blueprints, evolved neural network weights, 25-level campaign progress, Boss Tower stars, graphics/refresh-rate settings, and local player nickname stay strictly on your Android device inside the app's private sandboxed IndexedDB storage (`android:allowBackup="false"`). You can permanently erase all saved progress anytime via **Settings -> Reset** or by uninstalling the app.

## 3. Local Wi-Fi & Hotspot LAN Multiplayer
When you open the Multiplayer Lounge and host or join a LAN room, the app uses Android's local service discovery (`NsdManager` service `_drawevolve._tcp.`) along with direct UDP/TCP sockets on your local Wi-Fi router or personal hotspot.
- **Android Permissions Used:** `ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE`, `CHANGE_WIFI_MULTICAST_STATE`, `NEARBY_WIFI_DEVICES` (`neverForLocation`), and `ACCESS_LOCAL_NETWORK` (Android 17+ forward compatibility).
- **Ephemeral Only:** Robot genome blueprints and 3D race poses stay inside your local network and are discarded as soon as the race ends.

## 4. Optional Custom Cloud Relay (Disabled by Default)
The Multiplayer Lounge includes an optional Cloud Relay mode where you can manually enter your own WebSocket relay server URL (for example, a self-hosted Cloudflare Durable Object room). If you choose to connect to an external relay URL, ephemeral room codes, robot JSON blueprints, and live race packets are transmitted solely to coordinate your chosen match with the players in that room.

## 5. Native Android Text-to-Speech & Haptics
The AI Comedy Announcer uses Android's built-in on-device `TextToSpeech` engine and device vibration motor (`VIBRATE`). Spoken announcer commentary is generated locally inside the app with zero cloud voice processing.

## 6. Children's & Family Privacy
Draw & Evolve 3D does not knowingly collect personal data from children under 13 (or the applicable age in your region), contains zero targeted ads, zero chat rooms, and zero in-app purchases.

## 7. Contact & Updates
If you have questions about this privacy policy or our app, contact **scoremate.dev@gmail.com**.
