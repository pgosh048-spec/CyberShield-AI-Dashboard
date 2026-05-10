# CyberShield AI — Threat Intelligence Dashboard

A single-file, fully interactive cybersecurity threat intelligence dashboard built with pure HTML, CSS, and JavaScript. No frameworks or external dependencies (except Google Fonts).

![CyberShield AI Dashboard](https://img.shields.io/badge/CyberShield-AI-00c864?style=for-the-badge&logo=shield&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-Single--File-ff2244?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-ffe200?style=for-the-badge)

## 🚀 Features

- **Real-Time Attack Arcs** — Animated SVG bezier arcs traveling from attacker cities to targets with burst impact effects
- **Live Threat Logging** — Color-coded real-time log panel (max 8 entries) with attack type, IP, and city routing
- **Interactive World Map** — SVG map with 7 continent shapes, 14 cities (attackers/targets/neutral) with hover tooltips
- **Dual Gauges** — Animated SVG ring gauges for Stability (78–86%) and Risk Level (68–82%)
- **Attack History Table** — Scrolling log of recent attacks with BLOCKED/PASSED status
- **Control Panel** — Pause/Resume, speed slider (5 levels), type filter, country filter, sound toggle
- **Critical Alert Popups** — Auto-triggers every 15th attack with 8-second cooldown
- **Web Audio API Beeps** — 880Hz sine wave beep on each attack impact
- **CRT Aesthetic** — Scanline overlay, vignette, Orbitron + Share Tech Mono fonts

## 🎨 Design

- **Width:** Fixed 680px
- **Background:** `#050d14` dark cyber theme
- **Accent Colors:** Green `#00c864`, Red `#ff2244`, Orange `#ff8800`, Blue `#00aaff`, Yellow `#ffe200`
- **Fonts:** [Orbitron](https://fonts.google.com/specimen/Orbitron) (display) + [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) (UI/logs)

## 🗺️ City Data

| City | Role | Country |
|------|------|---------|
| Moscow | Attacker | Russia |
| Beijing | Attacker | China |
| Tokyo | Attacker | Japan |
| Shanghai | Attacker | China |
| New York | Target | USA |
| Los Angeles | Target | USA |
| London | Target | UK |
| Paris | Neutral | France |
| Cairo | Neutral | Egypt |
| São Paulo | Neutral | Brazil |
| Mumbai | Neutral | India |
| Sydney | Neutral | Australia |

## ⚡ Attack Types

| Type | Color |
|------|-------|
| MALWARE DETECTED | 🔴 Red |
| BRUTE FORCE | 🔴 Red |
| DDoS ATTEMPT | 🟠 Orange |
| PHISHING ALERT | 🟡 Yellow |
| PORT SCAN | 🔵 Blue |
| UNAUTHORIZED ACCESS | 🔵 Blue |

## 🖥️ Usage

Simply open `index.html` in any modern browser — no build step, no server required.

```bash
# Clone the repo
git clone https://github.com/pgosh048-spec/CyberShield-AI-Dashboard.git

# Open in browser
open index.html
```

## 📁 Structure

```
CyberShield-AI-Dashboard/
└── index.html    # Complete dashboard (single file, ~26KB)
└── README.md
```

## 🛠️ Controls

| Control | Function |
|---------|----------|
| ⏸ PAUSE / ▶ RESUME | Stop/start attack simulation |
| SPD Slider | 5 speed levels (300ms – 1800ms intervals) |
| Type Filter | Filter by attack category |
| Country Filter | Filter attacker source city |
| 🔊 SOUND | Toggle 880Hz beep on impact |

## 📜 License

MIT License — free to use, modify, and distribute.
