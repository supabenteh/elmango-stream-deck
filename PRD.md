# Product Requirements Document: "OpenDeck" (Free Stream Deck Alternative)

## 1. Product Vision
To build a free, fully customizable, local-network alternative to the Elgato Stream Deck mobile app. The solution will allow users to turn any smartphone or tablet into a powerful macro pad with an unlimited grid size, custom layouts, and deep OS integration—without any subscription fees or "Pro" paywalls.

## 2. Core Architecture
The system will be split into two main components:
1. **The Host Server (Desktop App)**: Runs on your Windows PC. It listens for commands from your mobile device and executes actions on your computer (e.g., pressing hotkeys, opening apps, controlling media).
2. **The Remote Client (Mobile App)**: A Progressive Web App (PWA) accessed via your phone's web browser. It connects to the Host Server over your local Wi-Fi and displays the interactive grid of buttons.

## 3. Key Features (MVP)
*   **Unlimited Grid Sizes**: Support for custom grid sizes beyond 6 keys, up to 8x8 (64 keys) or custom orientations.
*   **Local Network Control**: Zero-latency communication over local Wi-Fi via WebSockets. No cloud dependency.
*   **System Integrations**:
    *   Trigger complex keyboard shortcuts (Macros).
    *   Open applications, files, or websites.
    *   Media controls (Play/Pause, Next, Previous, Volume).
*   **Custom Styling**: Upload custom icons/images for buttons, change background colors, and set text labels.
*   **Configuration Dashboard**: A web-based UI running on the desktop to easily configure buttons, layouts, and profiles using a drag-and-drop interface.

## 4. Proposed Tech Stack
*   **Host Server**: Node.js
    *   `express`: To serve the configuration dashboard and the mobile web app.
    *   `socket.io`: For real-time, low-latency two-way communication between the phone and PC.
    *   `@nut-tree/nut-js` or `robotjs`: For native OS automation (simulating keystrokes, mouse movements).
*   **Frontend (Mobile PWA & Config Dashboard)**: React (via Vite)
    *   `Tailwind CSS`: For sleek, premium, responsive styling.
    *   `framer-motion`: For premium micro-animations and button press feedback.

## User Review Required

> [!WARNING]
> **Native Plugin Ecosystem**
> Because Elgato's plugin ecosystem is proprietary, we cannot directly install Elgato plugins (like official Elgato integrations) into this custom app. Instead, we will need to build our own integrations. 
> *For example: If you need OBS Studio control, we will implement it directly using `obs-websocket`.*

## Open Questions

> [!IMPORTANT]
> Please review the following questions so we can finalize the scope:
> 1. **Primary Actions**: What are the most common actions you want to trigger first? (e.g., Keyboard shortcuts, opening specific apps, OBS scene switching, Spotify control?)
> 2. **Network Setup**: This setup assumes your phone and PC are on the same local Wi-Fi network. Are you comfortable accessing the mobile app by typing your PC's local IP address into your phone's browser, or do you want a more automated discovery method?
> 3. **Desktop App format**: Are you okay with the host running as a background Node.js terminal process for now, or do you want a full desktop application with a system tray icon (using Electron/Tauri) right away?

## Proposed Implementation Phases

### Phase 1: Foundation & WebSocket Server
*   Set up a Node.js server in the `stream-deck` workspace.
*   Implement `socket.io` for real-time connection.
*   Integrate a library like `nut-js` to handle basic keyboard shortcut execution on Windows.

### Phase 2: Configuration Dashboard (Desktop)
*   Build a React app served by the Node server.
*   Create a UI to define grid sizes (e.g., 5x3).
*   Create a UI to map specific actions (like "Ctrl+Shift+M") to specific grid coordinates.

### Phase 3: Mobile Web App (PWA)
*   Build the mobile-first view that reads the grid configuration from the server.
*   Implement premium aesthetics (dark mode, glassmorphism, tap animations).
*   Ensure the web app can be added to the mobile home screen (PWA) to run fullscreen like a native app.

## Verification Plan
1. Start the Node.js server on the PC.
2. Access the configuration dashboard on the PC to create a 3x3 grid with test hotkeys.
3. Access the PWA on a mobile device on the same Wi-Fi network.
4. Press buttons on the mobile device and verify that the corresponding keystrokes/actions are executed instantaneously on the PC.