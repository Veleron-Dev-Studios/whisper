# Veleron Voice Flow - Desktop Utility Design
**Complete Desktop App UI/UX for Tkinter**

**Version:** 1.0
**Date:** October 15, 2025
**Status:** Production-Ready
**Platform:** Windows/macOS/Linux (Tkinter)
**Application:** Veleron Voice Flow

---

## Table of Contents

1. [Window Specifications](#window-specifications)
2. [Tkinter Component Mapping](#tkinter-component-mapping)
3. [Layout Structure](#layout-structure)
4. [Recording Controls](#recording-controls)
5. [Transcription Display](#transcription-display)
6. [Model Selection Interface](#model-selection-interface)
7. [Status Indicators](#status-indicators)
8. [Progress Feedback](#progress-feedback)
9. [Error Handling UI](#error-handling-ui)
10. [Settings Panel](#settings-panel)
11. [Keyboard Shortcuts](#keyboard-shortcuts)
12. [System Tray Integration](#system-tray-integration)
13. [Theme Considerations](#theme-considerations)
14. [Complete Implementation Example](#complete-implementation-example)

---

## Window Specifications

### Window Dimensions

```python
# Default window size
DEFAULT_WIDTH = 900
DEFAULT_HEIGHT = 700

# Minimum window size (must be resizable)
MIN_WIDTH = 800
MIN_HEIGHT = 600

# Centered on launch
window.geometry(f"{DEFAULT_WIDTH}x{DEFAULT_HEIGHT}")
window.minsize(MIN_WIDTH, MIN_HEIGHT)

# Center on screen
screen_width = window.winfo_screenwidth()
screen_height = window.winfo_screenheight()
x = (screen_width - DEFAULT_WIDTH) // 2
y = (screen_height - DEFAULT_HEIGHT) // 2
window.geometry(f"{DEFAULT_WIDTH}x{DEFAULT_HEIGHT}+{x}+{y}")
```

### Window Title

```python
window.title("Veleron Voice Flow - AI Voice Transcription")
```

### Window Icon

```python
# Set application icon (Windows, Linux)
try:
    window.iconbitmap('assets/veleron_icon.ico')
except:
    pass  # Icon file not found, use default

# macOS alternative
try:
    from PIL import Image, ImageTk
    icon = Image.open('assets/veleron_icon.png')
    photo = ImageTk.PhotoImage(icon)
    window.iconphoto(False, photo)
except:
    pass
```

### Window Properties

```python
# Resizable
window.resizable(True, True)

# Always on top (optional, user preference)
# window.attributes('-topmost', True)

# Prevent window from being too small
window.update_idletasks()
window.minsize(window.winfo_width(), window.winfo_height())
```

---

## Tkinter Component Mapping

### Design System → Tkinter Translation

| Design System Element | Tkinter Component | Styling |
|----------------------|-------------------|---------|
| **Primary Button** | `ttk.Button` | `style='Primary.TButton'` |
| **Secondary Button** | `ttk.Button` | `style='Secondary.TButton'` |
| **Glass Card** | `ttk.LabelFrame` | Custom background, relief='flat' |
| **Text Input** | `ttk.Entry` | Standard styling with focus |
| **Text Area** | `scrolledtext.ScrolledText` | Custom font, colors |
| **Dropdown** | `ttk.Combobox` | `state='readonly'` |
| **Label** | `ttk.Label` | Font size, color |
| **Progress Bar** | `ttk.Progressbar` | `mode='indeterminate'` or `'determinate'` |
| **Separator** | `ttk.Separator` | Horizontal/vertical |

### Color Application

```python
import tkinter as tk
from tkinter import ttk

# Design System Colors (from DESIGN_SYSTEM.md)
COLORS = {
    'navy_900': '#111827',
    'navy_800': '#1f2937',
    'navy_700': '#374151',
    'navy_600': '#4b5563',
    'cream_50': '#fdfcfa',
    'cream_100': '#faf8f4',
    'cream_200': '#f5f1ea',
    'purple_600': '#7c3aed',
    'purple_500': '#8b5cf6',
    'purple_400': '#a78bfa',
    'success_600': '#059669',
    'warning_600': '#d97706',
    'error_600': '#dc2626',
    'info_600': '#2563eb'
}

# Apply to window
window.configure(bg=COLORS['navy_900'])
```

### Custom Styles

```python
style = ttk.Style()
style.theme_use('clam')  # Base theme

# Primary Button Style
style.configure(
    'Primary.TButton',
    font=('Inter', 11, 'bold'),
    foreground=COLORS['cream_50'],
    background=COLORS['purple_600'],
    borderwidth=0,
    focuscolor='none',
    padding=(24, 12)
)

style.map(
    'Primary.TButton',
    background=[('active', COLORS['purple_500']), ('pressed', COLORS['purple_600'])],
    foreground=[('disabled', COLORS['cream_200'])]
)

# Secondary Button Style
style.configure(
    'Secondary.TButton',
    font=('Inter', 10),
    foreground=COLORS['cream_50'],
    background=COLORS['navy_700'],
    borderwidth=1,
    padding=(16, 8)
)

# LabelFrame (Card) Style
style.configure(
    'Card.TLabelframe',
    background=COLORS['navy_800'],
    borderwidth=1,
    relief='flat'
)

style.configure(
    'Card.TLabelframe.Label',
    font=('Inter', 12, 'bold'),
    foreground=COLORS['cream_50'],
    background=COLORS['navy_800']
)
```

---

## Layout Structure

### Overall Layout (Grid-based)

```
┌─────────────────────────────────────────────────┐
│  TITLE BAR (20px padding)                       │ Row 0
├─────────────────────────────────────────────────┤
│  CONTROL PANEL (120px height)                   │ Row 1
│  - Recording controls                           │
│  - Model/Language selection                     │
│  - Microphone selection                         │
├─────────────────────────────────────────────────┤
│  TRANSCRIPTION AREA (flexible, expands)         │ Row 2
│  - Scrollable text display                      │
│  - Timestamps                                   │
│                                                 │
├─────────────────────────────────────────────────┤
│  ACTION BUTTONS (60px height)                   │ Row 3
│  - Clear, Copy, Export, etc.                    │
├─────────────────────────────────────────────────┤
│  STATUS BAR (32px height)                       │ Row 4
│  - Status text + Progress indicator             │
└─────────────────────────────────────────────────┘
```

### Implementation

```python
# Main container with padding
main_frame = ttk.Frame(window, padding="10")
main_frame.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))

# Configure grid weights (row 2 expands)
window.columnconfigure(0, weight=1)
window.rowconfigure(0, weight=1)
main_frame.columnconfigure(0, weight=1)
main_frame.rowconfigure(2, weight=1)  # Transcription area expands

# Row 0: Title
title_label = ttk.Label(
    main_frame,
    text="Veleron Voice Flow",
    font=("Inter", 20, "bold"),
    foreground=COLORS['cream_50'],
    background=COLORS['navy_900']
)
title_label.grid(row=0, column=0, pady=(0, 10))

# Row 1: Control Panel
control_frame = ttk.LabelFrame(
    main_frame,
    text="Controls",
    style='Card.TLabelframe',
    padding="10"
)
control_frame.grid(row=1, column=0, sticky=(tk.W, tk.E), pady=(0, 10))

# Row 2: Transcription Area
transcription_frame = ttk.LabelFrame(
    main_frame,
    text="Transcription",
    style='Card.TLabelframe',
    padding="10"
)
transcription_frame.grid(row=2, column=0, sticky=(tk.W, tk.E, tk.N, tk.S), pady=(0, 10))
transcription_frame.columnconfigure(0, weight=1)
transcription_frame.rowconfigure(0, weight=1)

# Row 3: Action Buttons
action_frame = ttk.Frame(main_frame)
action_frame.grid(row=3, column=0, sticky=(tk.W, tk.E), pady=(0, 10))

# Row 4: Status Bar
status_frame = ttk.Frame(main_frame)
status_frame.grid(row=4, column=0, sticky=(tk.W, tk.E))
status_frame.columnconfigure(0, weight=1)
```

---

## Recording Controls

### Start/Stop Button (Primary Action)

```python
# Recording state
is_recording = False

def toggle_recording():
    global is_recording
    if not is_recording:
        start_recording()
    else:
        stop_recording()

# Primary button with emoji
record_button = ttk.Button(
    control_frame,
    text="🎤 Start Recording",
    command=toggle_recording,
    style='Primary.TButton',
    width=20
)
record_button.grid(row=0, column=0, padx=5)

def start_recording():
    global is_recording
    is_recording = True
    record_button.config(text="⏹ Stop Recording")
    status_var.set("Recording... Speak now")
    # Start recording logic...

def stop_recording():
    global is_recording
    is_recording = False
    record_button.config(text="🎤 Start Recording")
    status_var.set("Processing audio...")
    # Stop recording logic...
```

### Transcribe File Button

```python
from tkinter import filedialog

def transcribe_file():
    file_path = filedialog.askopenfilename(
        title="Select Audio File",
        filetypes=[
            ("Audio Files", "*.mp3 *.wav *.m4a *.flac *.ogg"),
            ("All Files", "*.*")
        ]
    )
    if file_path:
        status_var.set(f"Transcribing {os.path.basename(file_path)}...")
        # Transcription logic...

transcribe_file_button = ttk.Button(
    control_frame,
    text="📁 Transcribe File",
    command=transcribe_file,
    style='Secondary.TButton',
    width=20
)
transcribe_file_button.grid(row=0, column=1, padx=5)
```

### Microphone Selection Dropdown

```python
# Get audio devices (from veleron_voice_flow.py implementation)
audio_devices = get_audio_devices()  # Returns list of device dicts

# Create dropdown
ttk.Label(
    control_frame,
    text="Microphone:",
    foreground=COLORS['cream_100'],
    background=COLORS['navy_800']
).grid(row=1, column=2, padx=(20, 5), pady=(10, 0), sticky=tk.W)

mic_var = tk.StringVar()
mic_combo = ttk.Combobox(
    control_frame,
    textvariable=mic_var,
    state='readonly',
    width=35
)
mic_combo.grid(row=1, column=3, padx=5, pady=(10, 0), sticky=tk.W)

# Populate with devices
mic_options = []
for device in audio_devices:
    api_name = device['hostapi_name']
    api_short = 'WASAPI' if 'WASAPI' in api_name else \
                'DirectSound' if 'DirectSound' in api_name else \
                'MME' if 'MME' in api_name else api_name
    name = device['name'][:30] + "..." if len(device['name']) > 30 else device['name']
    display_name = f"{device['id']}: {name} ({api_short})"
    mic_options.append(display_name)

mic_combo['values'] = mic_options
if mic_options:
    mic_combo.current(0)

# Refresh button
refresh_button = ttk.Button(
    control_frame,
    text="🔄 Refresh",
    command=refresh_devices,
    width=10
)
refresh_button.grid(row=1, column=4, padx=5, pady=(10, 0))
```

---

## Transcription Display

### Scrollable Text Area

```python
from tkinter import scrolledtext

# Create scrolled text widget
transcription_text = scrolledtext.ScrolledText(
    transcription_frame,
    wrap=tk.WORD,
    font=("Inter", 11),
    height=20,
    bg=COLORS['navy_700'],
    fg=COLORS['cream_50'],
    insertbackground=COLORS['purple_400'],  # Cursor color
    selectbackground=COLORS['purple_600'],
    selectforeground=COLORS['cream_50'],
    relief='flat',
    padx=10,
    pady=10
)
transcription_text.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))
```

### Display Transcription with Timestamp

```python
from datetime import datetime

def display_transcription(result):
    """Display transcription with timestamp and metadata"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    # Add separator
    transcription_text.insert(tk.END, "\n" + "="*60 + "\n")

    # Add timestamp and language
    transcription_text.insert(
        tk.END,
        f"[{timestamp}] Language: {result.get('language', 'unknown')}\n"
    )
    transcription_text.insert(tk.END, "="*60 + "\n\n")

    # Add transcription text
    text = result.get('text', '').strip()
    if text:
        transcription_text.insert(tk.END, text + "\n")
    else:
        transcription_text.insert(tk.END, "[No speech detected]\n")

    # Auto-scroll to end
    transcription_text.see(tk.END)

    status_var.set("Transcription complete")
```

### Syntax Highlighting for Timestamps (Optional)

```python
# Configure tag for timestamps
transcription_text.tag_configure(
    'timestamp',
    foreground=COLORS['purple_400'],
    font=('JetBrains Mono', 10)
)

# Apply tag
transcription_text.insert(tk.END, "[00:15]", 'timestamp')
transcription_text.insert(tk.END, " This is the transcription text.\n")
```

---

## Model Selection Interface

### Model Dropdown

```python
# Model selection label
ttk.Label(
    control_frame,
    text="Model:",
    foreground=COLORS['cream_100'],
    background=COLORS['navy_800']
).grid(row=0, column=2, padx=(20, 5))

# Model variable
model_var = tk.StringVar(value="base")

# Model dropdown
model_combo = ttk.Combobox(
    control_frame,
    textvariable=model_var,
    values=["tiny", "base", "small", "medium", "large", "turbo"],
    state='readonly',
    width=10
)
model_combo.grid(row=0, column=3, padx=5)

# Bind change event
def change_model(event=None):
    new_model = model_var.get()
    status_var.set(f"Loading {new_model} model...")
    # Load model in background thread
    threading.Thread(target=load_model, args=(new_model,), daemon=True).start()

model_combo.bind("<<ComboboxSelected>>", change_model)
```

### Language Selection

```python
# Language label
ttk.Label(
    control_frame,
    text="Language:",
    foreground=COLORS['cream_100'],
    background=COLORS['navy_800']
).grid(row=1, column=0, padx=5, pady=(10, 0), sticky=tk.W)

# Language variable
language_var = tk.StringVar(value="auto")

# Language dropdown
language_combo = ttk.Combobox(
    control_frame,
    textvariable=language_var,
    values=["auto", "en", "es", "fr", "de", "it", "pt", "nl", "ja", "ko", "zh"],
    state='readonly',
    width=10
)
language_combo.grid(row=1, column=1, padx=5, pady=(10, 0), sticky=tk.W)
```

---

## Status Indicators

### Recording Indicator (Pulsing Red Dot)

```python
# Create canvas for pulsing dot
recording_canvas = tk.Canvas(
    status_frame,
    width=16,
    height=16,
    bg=COLORS['navy_900'],
    highlightthickness=0
)
recording_canvas.grid(row=0, column=0, padx=(0, 5))

# Draw red dot
dot = recording_canvas.create_oval(2, 2, 14, 14, fill=COLORS['error_600'], outline='')

# Pulsing animation
def pulse_recording_dot():
    if is_recording:
        current_color = recording_canvas.itemcget(dot, 'fill')
        new_color = COLORS['error_600'] if current_color == '#8B0000' else '#8B0000'
        recording_canvas.itemconfig(dot, fill=new_color)
        window.after(750, pulse_recording_dot)  # Pulse every 750ms

# Start pulsing when recording
def start_recording():
    # ... existing code ...
    recording_canvas.itemconfig(dot, fill=COLORS['error_600'])
    pulse_recording_dot()
```

### Status Text

```python
status_var = tk.StringVar(value="Initializing...")

status_label = ttk.Label(
    status_frame,
    textvariable=status_var,
    relief=tk.SUNKEN,
    anchor=tk.W,
    foreground=COLORS['cream_100'],
    background=COLORS['navy_800'],
    padding=(8, 4)
)
status_label.grid(row=0, column=1, sticky=(tk.W, tk.E))

# Update status
status_var.set("Ready - Model: base")
```

### Ready/Processing/Error Icons

```python
# Status with icons
status_var.set("✓ Ready")              # Green checkmark
status_var.set("⚡ Processing...")     # Lightning bolt
status_var.set("🎤 Recording...")      # Microphone
status_var.set("⚠ Model loading...")   # Warning
status_var.set("✗ Error occurred")     # Red X
```

---

## Progress Feedback

### Indeterminate Progress Bar (Loading)

```python
# Create progress bar
progress = ttk.Progressbar(
    status_frame,
    mode='indeterminate',
    length=200
)
progress.grid(row=0, column=2, padx=(10, 0))

# Start animation when processing
def start_processing():
    status_var.set("Processing audio...")
    progress.start(10)  # Update every 10ms

# Stop animation when done
def processing_complete():
    status_var.set("Transcription complete")
    progress.stop()
```

### Determinate Progress Bar (File Transcription)

```python
# For file transcription with known progress
progress = ttk.Progressbar(
    status_frame,
    mode='determinate',
    length=200,
    maximum=100
)

# Update progress
def update_progress(percentage):
    progress['value'] = percentage
    window.update_idletasks()

# Example: Update during transcription
update_progress(25)  # 25% complete
update_progress(50)  # 50% complete
update_progress(100) # Complete
```

---

## Error Handling UI

### Inline Error Messages

```python
from tkinter import messagebox

def show_error(title, message, details=None):
    """Show error dialog with helpful suggestions"""
    full_message = message
    if details:
        full_message += f"\n\nDetails:\n{details}"

    messagebox.showerror(title, full_message)

# Usage examples
show_error(
    "Recording Error",
    "Microphone not found.\n\n" +
    "Try:\n" +
    "1. Click '🔄 Refresh' button\n" +
    "2. Check microphone connection\n" +
    "3. Select a different device"
)

show_error(
    "Model Error",
    "Failed to load Whisper model.\n\n" +
    "This may be due to insufficient memory or a corrupted model file.",
    details="Model: large-v2\nMemory: 4GB available"
)
```

### Retry Button in Error Dialog

```python
def show_error_with_retry(message, retry_callback):
    """Show error with retry option"""
    result = messagebox.askretrycancel("Error", message)
    if result:  # User clicked Retry
        retry_callback()

# Usage
show_error_with_retry(
    "Failed to transcribe audio. Try again?",
    retry_callback=lambda: transcribe_recording()
)
```

### View Logs Button

```python
def show_logs():
    """Show application logs in a new window"""
    log_window = tk.Toplevel(window)
    log_window.title("Application Logs")
    log_window.geometry("800x600")

    log_text = scrolledtext.ScrolledText(
        log_window,
        wrap=tk.WORD,
        font=("JetBrains Mono", 9),
        bg=COLORS['navy_900'],
        fg=COLORS['cream_50']
    )
    log_text.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)

    # Insert log messages
    for log_msg in log_messages:
        log_text.insert(tk.END, log_msg + "\n")

    log_text.see(tk.END)

# Add button to action frame
ttk.Button(
    action_frame,
    text="View Logs",
    command=show_logs
).grid(row=0, column=5, padx=5)
```

---

## Settings Panel

### Collapsible Settings (Expander)

```python
settings_visible = False

def toggle_settings():
    global settings_visible
    settings_visible = not settings_visible
    if settings_visible:
        settings_frame.grid()
        settings_button.config(text="▼ Hide Settings")
    else:
        settings_frame.grid_remove()
        settings_button.config(text="▶ Show Settings")

# Settings button
settings_button = ttk.Button(
    control_frame,
    text="▶ Show Settings",
    command=toggle_settings,
    style='Secondary.TButton'
)
settings_button.grid(row=2, column=0, padx=5, pady=(10, 0), sticky=tk.W)

# Settings frame (hidden by default)
settings_frame = ttk.LabelFrame(
    main_frame,
    text="Settings",
    style='Card.TLabelframe',
    padding="10"
)
settings_frame.grid(row=5, column=0, sticky=(tk.W, tk.E), pady=(10, 0))
settings_frame.grid_remove()  # Hide initially

# Settings content
ttk.Label(
    settings_frame,
    text="Audio Device:",
    foreground=COLORS['cream_100'],
    background=COLORS['navy_800']
).grid(row=0, column=0, sticky=tk.W, pady=5)

# ... more settings ...
```

### Keyboard Shortcuts Display

```python
# Show keyboard shortcuts in settings
shortcuts_text = """
Keyboard Shortcuts:

Ctrl+R   - Start/Stop Recording
Ctrl+S   - Save Transcription
Ctrl+C   - Copy to Clipboard
Ctrl+L   - Clear Transcription
F1       - Show Help
Esc      - Close Dialog
"""

ttk.Label(
    settings_frame,
    text=shortcuts_text,
    font=("JetBrains Mono", 9),
    foreground=COLORS['cream_100'],
    background=COLORS['navy_800'],
    justify=tk.LEFT
).grid(row=1, column=0, columnspan=2, pady=10, sticky=tk.W)
```

---

## Keyboard Shortcuts

### Global Keyboard Bindings

```python
# Bind keyboard shortcuts
window.bind('<Control-r>', lambda e: toggle_recording())
window.bind('<Control-s>', lambda e: export_transcription('txt'))
window.bind('<Control-c>', lambda e: copy_to_clipboard())
window.bind('<Control-l>', lambda e: clear_transcription())
window.bind('<F1>', lambda e: show_help())
window.bind('<Escape>', lambda e: close_dialog() if dialog_open else None)

def show_help():
    """Show help dialog"""
    help_text = """
Veleron Voice Flow - Help

Keyboard Shortcuts:
  Ctrl+R   Start/Stop Recording
  Ctrl+S   Save Transcription
  Ctrl+C   Copy to Clipboard
  Ctrl+L   Clear Transcription
  F1       Show this help

Models:
  tiny     - Fastest, least accurate
  base     - Good balance (recommended)
  small    - More accurate, slower
  medium   - Very accurate, slow
  large    - Best accuracy, slowest
  turbo    - Fast with good accuracy

For more help, visit: https://veleron.dev/docs
"""
    messagebox.showinfo("Help - Veleron Voice Flow", help_text)
```

---

## System Tray Integration

### Minimize to System Tray

```python
import pystray
from PIL import Image
from pystray import MenuItem as item

def create_tray_icon():
    """Create system tray icon"""
    # Load icon image
    icon_image = Image.open('assets/veleron_icon.png')

    # Define menu
    menu = (
        item('Restore', restore_window),
        item('Settings', open_settings),
        item('Exit', exit_app)
    )

    # Create tray icon
    tray_icon = pystray.Icon("Veleron", icon_image, "Veleron Voice Flow", menu)
    return tray_icon

def restore_window(icon, item):
    """Restore window from tray"""
    icon.stop()
    window.deiconify()

def minimize_to_tray():
    """Minimize to system tray"""
    window.withdraw()
    tray_icon = create_tray_icon()
    tray_icon.run()

def exit_app(icon=None, item=None):
    """Exit application"""
    if icon:
        icon.stop()
    window.quit()

# Bind minimize event
window.protocol('WM_DELETE_WINDOW', minimize_to_tray)

# Add tray menu item
ttk.Button(
    action_frame,
    text="Minimize to Tray",
    command=minimize_to_tray
).grid(row=0, column=6, padx=5)
```

### Right-Click Menu (Context Menu)

```python
def show_context_menu(event):
    """Show right-click context menu"""
    context_menu = tk.Menu(window, tearoff=0)
    context_menu.add_command(label="Copy", command=copy_to_clipboard)
    context_menu.add_command(label="Clear", command=clear_transcription)
    context_menu.add_separator()
    context_menu.add_command(label="Export as TXT", command=lambda: export_transcription('txt'))
    context_menu.add_command(label="Export as JSON", command=lambda: export_transcription('json'))

    try:
        context_menu.tk_popup(event.x_root, event.y_root)
    finally:
        context_menu.grab_release()

# Bind right-click
transcription_text.bind("<Button-3>", show_context_menu)  # Windows/Linux
transcription_text.bind("<Button-2>", show_context_menu)  # macOS
```

---

## Theme Considerations

### Dark Theme (Default)

```python
# Already implemented above with COLORS dict
# Navy background, Cream text, Purple accents
```

### Respect System Theme (Windows 10+)

```python
import sys

def get_system_theme():
    """Detect Windows 10/11 system theme"""
    if sys.platform == 'win32':
        try:
            import winreg
            registry = winreg.ConnectRegistry(None, winreg.HKEY_CURRENT_USER)
            key = winreg.OpenKey(registry, r'Software\Microsoft\Windows\CurrentVersion\Themes\Personalize')
            value, _ = winreg.QueryValueEx(key, 'AppsUseLightTheme')
            return 'light' if value == 1 else 'dark'
        except:
            return 'dark'  # Default to dark
    return 'dark'

# Apply theme on startup
current_theme = get_system_theme()
if current_theme == 'dark':
    apply_dark_theme()
else:
    apply_light_theme()
```

### Light Theme (Alternative)

```python
LIGHT_COLORS = {
    'background': '#ffffff',
    'surface': '#f5f5f5',
    'text': '#111827',
    'text_secondary': '#6b7280',
    'primary': '#7c3aed',
    'border': '#e5e7eb'
}

def apply_light_theme():
    """Apply light theme colors"""
    window.configure(bg=LIGHT_COLORS['background'])
    transcription_text.configure(
        bg=LIGHT_COLORS['surface'],
        fg=LIGHT_COLORS['text']
    )
    # Update other components...
```

### Custom Theme Option

```python
def show_theme_selector():
    """Show theme selection dialog"""
    theme_window = tk.Toplevel(window)
    theme_window.title("Select Theme")
    theme_window.geometry("300x200")

    tk.Label(theme_window, text="Choose Theme:", font=("Inter", 12, "bold")).pack(pady=10)

    def apply_theme(theme_name):
        if theme_name == 'dark':
            apply_dark_theme()
        elif theme_name == 'light':
            apply_light_theme()
        theme_window.destroy()

    ttk.Button(theme_window, text="Dark (Default)", command=lambda: apply_theme('dark')).pack(pady=5)
    ttk.Button(theme_window, text="Light", command=lambda: apply_theme('light')).pack(pady=5)
    ttk.Button(theme_window, text="System Default", command=lambda: apply_theme(get_system_theme())).pack(pady=5)
```

---

## Complete Implementation Example

### Full Veleron Voice Flow Window

```python
import tkinter as tk
from tkinter import ttk, scrolledtext, filedialog, messagebox
import threading

# Color scheme
COLORS = {
    'navy_900': '#111827',
    'navy_800': '#1f2937',
    'navy_700': '#374151',
    'cream_50': '#fdfcfa',
    'cream_100': '#faf8f4',
    'purple_600': '#7c3aed',
    'purple_500': '#8b5cf6',
    'success_600': '#059669',
    'error_600': '#dc2626'
}

class VeleronVoiceFlow:
    def __init__(self, root):
        self.root = root
        self.root.title("Veleron Voice Flow - AI Voice Transcription")
        self.root.geometry("900x700")
        self.root.minsize(800, 600)
        self.root.configure(bg=COLORS['navy_900'])

        # Center window
        self.center_window()

        # Application state
        self.is_recording = False

        # Setup UI
        self.setup_styles()
        self.setup_ui()

        # Load model (background)
        self.status_var.set("Loading Whisper model...")
        threading.Thread(target=self.load_model, daemon=True).start()

    def center_window(self):
        """Center window on screen"""
        self.root.update_idletasks()
        width = self.root.winfo_width()
        height = self.root.winfo_height()
        x = (self.root.winfo_screenwidth() // 2) - (width // 2)
        y = (self.root.winfo_screenheight() // 2) - (height // 2)
        self.root.geometry(f'{width}x{height}+{x}+{y}')

    def setup_styles(self):
        """Configure ttk styles"""
        style = ttk.Style()
        style.theme_use('clam')

        # Primary Button
        style.configure(
            'Primary.TButton',
            font=('Inter', 11, 'bold'),
            foreground=COLORS['cream_50'],
            background=COLORS['purple_600'],
            borderwidth=0,
            padding=(24, 12)
        )

        # Card LabelFrame
        style.configure(
            'Card.TLabelframe',
            background=COLORS['navy_800'],
            borderwidth=1,
            relief='flat'
        )
        style.configure(
            'Card.TLabelframe.Label',
            font=('Inter', 12, 'bold'),
            foreground=COLORS['cream_50'],
            background=COLORS['navy_800']
        )

    def setup_ui(self):
        """Create UI components"""
        # Main container
        main_frame = ttk.Frame(self.root, padding="10")
        main_frame.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))
        self.root.columnconfigure(0, weight=1)
        self.root.rowconfigure(0, weight=1)
        main_frame.columnconfigure(0, weight=1)
        main_frame.rowconfigure(2, weight=1)

        # Title
        title_label = ttk.Label(
            main_frame,
            text="Veleron Voice Flow",
            font=("Inter", 20, "bold"),
            foreground=COLORS['cream_50'],
            background=COLORS['navy_900']
        )
        title_label.grid(row=0, column=0, pady=(0, 10))

        # Control Panel
        control_frame = ttk.LabelFrame(main_frame, text="Controls", style='Card.TLabelframe', padding="10")
        control_frame.grid(row=1, column=0, sticky=(tk.W, tk.E), pady=(0, 10))
        control_frame.columnconfigure(4, weight=1)

        # Recording button
        self.record_button = ttk.Button(
            control_frame,
            text="🎤 Start Recording",
            command=self.toggle_recording,
            style='Primary.TButton',
            width=20
        )
        self.record_button.grid(row=0, column=0, padx=5)

        # Model selection
        ttk.Label(control_frame, text="Model:", foreground=COLORS['cream_100'], background=COLORS['navy_800']).grid(row=0, column=2, padx=(20, 5))
        self.model_var = tk.StringVar(value="base")
        model_combo = ttk.Combobox(
            control_frame,
            textvariable=self.model_var,
            values=["tiny", "base", "small", "medium", "large", "turbo"],
            state='readonly',
            width=10
        )
        model_combo.grid(row=0, column=3, padx=5)

        # Transcription Area
        transcription_frame = ttk.LabelFrame(main_frame, text="Transcription", style='Card.TLabelframe', padding="10")
        transcription_frame.grid(row=2, column=0, sticky=(tk.W, tk.E, tk.N, tk.S), pady=(0, 10))
        transcription_frame.columnconfigure(0, weight=1)
        transcription_frame.rowconfigure(0, weight=1)

        self.transcription_text = scrolledtext.ScrolledText(
            transcription_frame,
            wrap=tk.WORD,
            font=("Inter", 11),
            height=20,
            bg=COLORS['navy_700'],
            fg=COLORS['cream_50'],
            insertbackground=COLORS['purple_500'],
            selectbackground=COLORS['purple_600'],
            relief='flat',
            padx=10,
            pady=10
        )
        self.transcription_text.grid(row=0, column=0, sticky=(tk.W, tk.E, tk.N, tk.S))

        # Action Buttons
        action_frame = ttk.Frame(main_frame)
        action_frame.grid(row=3, column=0, sticky=(tk.W, tk.E), pady=(0, 10))

        ttk.Button(action_frame, text="Clear", command=self.clear_transcription).grid(row=0, column=0, padx=5)
        ttk.Button(action_frame, text="Copy to Clipboard", command=self.copy_to_clipboard).grid(row=0, column=1, padx=5)

        # Status Bar
        status_frame = ttk.Frame(main_frame)
        status_frame.grid(row=4, column=0, sticky=(tk.W, tk.E))
        status_frame.columnconfigure(0, weight=1)

        self.status_var = tk.StringVar(value="Initializing...")
        status_label = ttk.Label(
            status_frame,
            textvariable=self.status_var,
            relief=tk.SUNKEN,
            anchor=tk.W,
            foreground=COLORS['cream_100'],
            background=COLORS['navy_800'],
            padding=(8, 4)
        )
        status_label.grid(row=0, column=0, sticky=(tk.W, tk.E))

        self.progress = ttk.Progressbar(status_frame, mode='indeterminate', length=200)
        self.progress.grid(row=0, column=1, padx=(10, 0))

    def toggle_recording(self):
        """Start or stop recording"""
        if not self.is_recording:
            self.start_recording()
        else:
            self.stop_recording()

    def start_recording(self):
        """Start recording"""
        self.is_recording = True
        self.record_button.config(text="⏹ Stop Recording")
        self.status_var.set("🎤 Recording... Speak now")
        # Recording logic...

    def stop_recording(self):
        """Stop recording"""
        self.is_recording = False
        self.record_button.config(text="🎤 Start Recording")
        self.status_var.set("Processing audio...")
        self.progress.start()
        # Transcription logic...

    def load_model(self):
        """Load Whisper model"""
        # Model loading logic...
        self.status_var.set("Ready - Model: base")

    def clear_transcription(self):
        """Clear transcription text"""
        self.transcription_text.delete(1.0, tk.END)
        self.status_var.set("Cleared")

    def copy_to_clipboard(self):
        """Copy transcription to clipboard"""
        text = self.transcription_text.get(1.0, tk.END).strip()
        if text:
            self.root.clipboard_clear()
            self.root.clipboard_append(text)
            self.status_var.set("Copied to clipboard")

# Run application
if __name__ == "__main__":
    root = tk.Tk()
    app = VeleronVoiceFlow(root)
    root.mainloop()
```

---

## Success Criteria

### Usability
- [ ] Window opens centered on screen
- [ ] All controls accessible via mouse and keyboard
- [ ] Clear visual hierarchy (title → controls → content → actions → status)
- [ ] Recording status immediately visible
- [ ] Error messages helpful with actionable suggestions

### Performance
- [ ] UI remains responsive during transcription
- [ ] Model loading doesn't freeze UI (background thread)
- [ ] Smooth animations (progress bar, pulsing indicators)

### Accessibility
- [ ] Tab navigation works throughout interface
- [ ] Keyboard shortcuts for common actions
- [ ] Sufficient color contrast (WCAG AA)
- [ ] Focus indicators visible

### Polish
- [ ] Consistent spacing and alignment
- [ ] Professional appearance (navy/cream/purple palette)
- [ ] Clear status feedback at all times
- [ ] Smooth transitions between states

---

## Cross-References

- See [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) for color palette and spacing values
- See [ACCESSIBILITY_CHECKLIST.md](./ACCESSIBILITY_CHECKLIST.md) for keyboard navigation patterns
- See [BRAND_GUIDELINES.md](./BRAND_GUIDELINES.md) for logo usage and voice/tone
- See [MS_OFFICE_INTEGRATION_DESIGN.md](./MS_OFFICE_INTEGRATION_DESIGN.md) for Office integration UI

---

**Document Version:** 1.0
**Last Updated:** October 15, 2025
**Maintained by:** Veleron Design Team
**Status:** Production-Ready - Desktop App UI/UX Complete
