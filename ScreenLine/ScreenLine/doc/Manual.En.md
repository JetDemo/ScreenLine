# ScreenLine Manual (v2.6.0)
## Overview
ScreenLine is a lightweight, non-intrusive screen crosshair overlay tool. Built on a single-threaded GUI model with Direct2D rendering, it supports high DPI and multi-monitor environments. It is specifically designed for precise screen positioning, UI design alignment, and presentation assistance.
## Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Alt + L` | **Show / Hide** the crosshair. |
| `Ctrl + Alt + F` | **Freeze / Unfreeze** the crosshair position (stops following the mouse when frozen). |
| `Ctrl + Alt + C` | **Cycle Color** (Sequence: Red, Green, Blue, Yellow, White, Cyan). |
| `Ctrl + Alt + Mouse Wheel` | **Adjust Line Width** (Range: 1 - 20 pixels). |
| `Ctrl + Shift + Mouse Wheel` | **Adjust Opacity** (Range: 50 - 255). |
*Note: Standard mouse wheel events are passed through completely and will not be intercepted, ensuring normal scrolling in active applications (e.g., browsers, PDF readers).*
## System Tray Menu
The application resides in the system tray upon launch:
*   **Left-click**: Quickly show / hide the crosshair.
*   **Right-click**: Open the main context menu.
    *   Top section displays current parameters (e.g., `Width: 2  Alpha: 255`).
    *   `Show/Hide Lines`: Equivalent to `Ctrl+Alt+L`.
    *   `Freeze/Unfreeze`: Equivalent to `Ctrl+Alt+F`.
    *   `Exit`: Close the application.
## Core Features
1.  **Configuration Persistence**: Line width, opacity, and color index are automatically saved to the Windows Registry (`HKCU\Software\Jzl\ScreenLine`) upon exit, and automatically restored on the next launch.
2.  **OSD Status Indicator**: When adjusting parameters (width, opacity, color), a semi-transparent text prompt will appear in the top-left corner of the screen for 1 second, allowing you to confirm current values without freezing the crosshair.
3.  **Input Conflict Management**: Strictly adheres to a "do not disturb by default" principle. The tool only intercepts wheel events when specific modifier keys (`Ctrl+Alt` or `Ctrl+Shift`) are pressed.
4.  **Robust Tracking**: To handle hook blocking or modal windows (e.g., Chrome pop-ups), a built-in 64Hz high-frequency timer forcefully polls the mouse position, ensuring the crosshair never loses tracking.
5.  **Environment Adaptability**: Features Per-Monitor V2 DPI awareness. Automatically rebuilds rendering buffers upon display resolution or scaling changes, ensuring a seamless transition.
