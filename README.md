# Bay Label Generator — Standalone

A self-contained, client-side web application for printing bay labels on Zebra printers. Built for NZ store preparation ahead of Admin Portal and A&Z picking app rollout.

## Overview

- **No authentication** required
- **No server dependency** — ZPL labels are generated entirely in the browser
- **No build step** — single `index.html` file, ready to deploy anywhere
- **Direct printer connection** via HTTP to the Zebra printer's built-in web interface

## How It Works

1. **Scan Printer QR Code** (or manually enter the printer's IP address)
2. **Choose printing type** — Single label or Multi label (range)
3. **Enter details** — Aisle number, bay number(s), label type
4. **Print** — ZPL is generated client-side and sent directly to the printer

## Deployment

The app is a single HTML file. It can be hosted anywhere accessible to the store devices:

- **Google Sites / Department Hub** — Upload or embed, then bookmark
- **Azure Static Web App / Storage** — Host as a static file
- **Any web server** — Just serve `index.html`

### Quick Test

Open `index.html` directly in Chrome to test the UI flow.

## Printer Connection

The app sends ZPL data to the Zebra printer via HTTP POST to the printer's built-in `/pstprnt` endpoint. This is a standard Zebra printer interface for receiving print jobs over the network.

**Requirements:**

- The device must be on the **same Wi-Fi network** as the printer
- The printer must be a **network-connected Zebra label printer**
- The printer's IP address is obtained by **scanning the QR code** on the printer

## Label Format

Uses the current national Australian bay label format (ZPL template ported from `Wow.Printing.Service.Zebra.BayLabel`).

### Supported Label Types

| Type         | Center Display | Side Display | QR Code          |
| ------------ | -------------- | ------------ | ---------------- |
| **Standard** | Bay number     | Aisle number | `A{aisle}B{bay}` |
| **Promo**    | Aisle number   | Bay number   | `A{aisle}B{bay}` |

### Supported Printing Modes

| Mode       | Description                                                                |
| ---------- | -------------------------------------------------------------------------- |
| **Single** | Print one bay label                                                        |
| **Multi**  | Print a range of bay labels (From → To), with optional odd/even separation |

## Screens

1. **Printer Setup** — Scan QR code or enter IP manually
2. **Type Selection** — Single or Multi label
3. **Input** — Aisle & bay details (varies by type)
4. **Complete** — Print status with Reprint / Continue options

## Tech Stack

- Plain HTML5 + CSS3 + JavaScript (ES2017+)
- No frameworks, no build tools, no dependencies
- Material Design-inspired UI
- Responsive for RF device screens
