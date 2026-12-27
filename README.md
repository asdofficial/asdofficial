# ASD Official

Independent software studio building lightweight Windows desktop utilities and web tools.

Website: [asdofficial.github.io](https://asdofficial.github.io/)  
Contact: [asdbusiness.official@gmail.com](mailto:asdbusiness.official@gmail.com)

## Projects

| Project | Description | Stack |
| --- | --- | --- |
| [AeroDisk](https://github.com/asdofficial/aerodisk) | Local-first Windows storage analyzer and safe cleanup manager | Tauri 2, Rust, React, TypeScript |
| [AeroCam](https://github.com/asdofficial/aerocam) | Wireless and USB phone webcam and mic bridge for Windows | Tauri 2, Rust, React, TypeScript |
| [AeroBoost](https://github.com/asdofficial/aeroboost) | Portable, reversible Windows game optimizer and ETW FPS HUD | Python, pywebview, Windows ETW |
| [AeroCast](https://github.com/asdofficial/aerocast) | Browser-based remote screen mirroring and control over LAN or tunnel | Python, FastAPI, React, TypeScript |
| [AeroNetwork](https://github.com/asdofficial/aeronetwork) | Local-first Windows Wi-Fi analyzer and layered network diagnostics | Node.js, Express, SQLite, PWA |
| [AeroLatency](https://github.com/asdofficial/aerolatency) | Portable Windows game ping, ISP, and network latency monitor | C#, WPF, .NET Framework |
| [AeroNote](https://github.com/asdofficial/AeroNote) | Background voice recorder with BYOK Gemini and Groq transcription | React Native, Expo, TypeScript |
| [AeroTrack](https://github.com/asdofficial/aerotrack) | Early beta cross-platform Find My tracking dashboard and PWA | Python, FastAPI, PWA |
| [Hamsterball-MP](https://github.com/asdofficial/hamsterball-mp) | Early beta native 32-bit C++ P2P multiplayer mod for Hamsterball | C++17, Win32, UDP |
| [asdofficial.github.io](https://github.com/asdofficial/asdofficial.github.io) | Official portal and release index for ASD Official tools | React, TypeScript, Vite, Tailwind CSS |

## Engineering approach

- Portable where possible: desktop tools ship as standalone executables with local settings and explicit cleanup or restore paths.
- Local-first and transparent: system utilities avoid unnecessary background services, telemetry, or invasive hooks.
- Reproducible releases: public tools publish version manifests, checksums, and automated builds on GitHub.
