# Veleron Dictation - MS Office Integration Design
**Complete Office Add-in UI/UX Specifications**

**Version:** 1.0
**Date:** October 15, 2025
**Status:** Production-Ready
**Platforms:** Word, PowerPoint, Excel, Outlook
**Integration:** Veleron Dictation for Microsoft Office

---

## Table of Contents

1. [Task Pane Design](#task-pane-design)
2. [Ribbon Integration](#ribbon-integration)
3. [Dictation Controls](#dictation-controls)
4. [Document Insertion Patterns](#document-insertion-patterns)
5. [Status Indicators](#status-indicators)
6. [Error Handling](#error-handling)
7. [Office Fluent UI Compliance](#office-fluent-ui-compliance)
8. [Light/Dark Theme Support](#lightdark-theme-support)
9. [Installation Wizard](#installation-wizard)
10. [Keyboard Shortcuts in Office](#keyboard-shortcuts-in-office)
11. [Add-in Manifest Configuration](#add-in-manifest-configuration)
12. [Responsive Task Pane](#responsive-task-pane)
13. [Integration Patterns](#integration-patterns)
14. [User Feedback](#user-feedback)
15. [Cross-Platform Considerations](#cross-platform-considerations)

---

## Task Pane Design

### Task Pane Specifications

**Office Constraint:** Fixed width, user cannot resize horizontally
**Default Width:** 320px (Office standard)
**Height:** Variable (scrollable)
**Position:** Right side of Office window

```
┌─────────────────────────────────────┐
│  VELERON DICTATION         [×]      │ Header (48px)
├─────────────────────────────────────┤
│                                     │
│  [Large Start/Stop Button]          │ Primary Action (80px)
│                                     │
├─────────────────────────────────────┤
│  Status: Ready                      │ Status Bar (40px)
│  ●○○○○○○○○○                        │ Level indicator
├─────────────────────────────────────┤
│  Model: [Base ▼]                    │
│  Language: [Auto ▼]                 │ Settings (120px)
│  Microphone: [Device ▼]             │
├─────────────────────────────────────┤
│                                     │
│  Recent Transcriptions:             │ Content Area
│  • "This is a test..." (2 min ago)  │ (Scrollable)
│  • "Another transcription..."       │
│                                     │
│                                     │
├─────────────────────────────────────┤
│  [Help] [Settings] [Feedback]       │ Footer (40px)
└─────────────────────────────────────┘
```

### HTML/CSS Structure

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Veleron Dictation</title>
    <link rel="stylesheet" href="taskpane.css">
</head>
<body>
    <div class="task-pane">
        <!-- Header -->
        <header class="pane-header">
            <img src="assets/veleron-icon.png" alt="Veleron" class="app-icon">
            <h1 class="app-title">Veleron Dictation</h1>
        </header>

        <!-- Primary Action -->
        <section class="primary-action">
            <button id="dictate-button" class="btn-dictate">
                <span class="icon">🎤</span>
                <span class="text">Start Dictation</span>
            </button>
        </section>

        <!-- Status Bar -->
        <section class="status-bar">
            <div class="status-text">
                <span class="status-label">Status:</span>
                <span id="status-value">Ready</span>
            </div>
            <div class="audio-level">
                <div class="level-bar" id="level-indicator"></div>
            </div>
        </section>

        <!-- Settings -->
        <section class="settings-panel">
            <div class="setting-group">
                <label for="model-select">Model:</label>
                <select id="model-select" class="setting-control">
                    <option value="tiny">Tiny (Fast)</option>
                    <option value="base" selected>Base (Balanced)</option>
                    <option value="small">Small (Accurate)</option>
                    <option value="medium">Medium (Very Accurate)</option>
                </select>
            </div>

            <div class="setting-group">
                <label for="language-select">Language:</label>
                <select id="language-select" class="setting-control">
                    <option value="auto" selected>Auto-detect</option>
                    <option value="en">English</option>
                    <option value="es">Spanish</option>
                    <!-- More languages -->
                </select>
            </div>

            <div class="setting-group">
                <label for="mic-select">Microphone:</label>
                <select id="mic-select" class="setting-control">
                    <option>Default Microphone</option>
                </select>
                <button id="refresh-devices" class="btn-icon" title="Refresh devices">🔄</button>
            </div>
        </section>

        <!-- Recent Transcriptions -->
        <section class="recent-transcriptions">
            <h2 class="section-title">Recent Transcriptions</h2>
            <div id="transcription-list" class="transcription-list">
                <!-- Dynamically populated -->
            </div>
        </section>

        <!-- Footer -->
        <footer class="pane-footer">
            <button class="btn-footer" id="help-button">Help</button>
            <button class="btn-footer" id="settings-button">Settings</button>
            <button class="btn-footer" id="feedback-button">Feedback</button>
        </footer>
    </div>

    <script src="taskpane.js"></script>
</body>
</html>
```

### CSS Styling (Office Fluent UI)

```css
/* taskpane.css */

:root {
    /* Veleron Colors (adapted for Office) */
    --navy-900: #111827;
    --navy-800: #1f2937;
    --navy-700: #374151;
    --cream-50: #fdfcfa;
    --cream-100: #faf8f4;
    --purple-600: #7c3aed;
    --purple-500: #8b5cf6;
    --success-600: #059669;
    --error-600: #dc2626;

    /* Office Neutral Colors (will adapt to theme) */
    --office-bg: #ffffff;
    --office-text: #323130;
    --office-border: #edebe9;
    --office-hover: #f3f2f1;
}

/* Dark theme override */
[data-theme="dark"] {
    --office-bg: #1f1f1f;
    --office-text: #ffffff;
    --office-border: #3b3b3b;
    --office-hover: #292929;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, sans-serif;
    font-size: 14px;
    color: var(--office-text);
    background: var(--office-bg);
    overflow-x: hidden;
}

.task-pane {
    width: 320px;
    height: 100vh;
    display: flex;
    flex-direction: column;
}

/* Header */
.pane-header {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    background: var(--purple-600);
    color: var(--cream-50);
}

.app-icon {
    width: 24px;
    height: 24px;
}

.app-title {
    font-size: 16px;
    font-weight: 600;
    margin: 0;
}

/* Primary Action */
.primary-action {
    padding: 20px 16px;
    background: var(--office-bg);
    border-bottom: 1px solid var(--office-border);
}

.btn-dictate {
    width: 100%;
    height: 80px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 8px;
    background: var(--purple-600);
    color: var(--cream-50);
    border: none;
    border-radius: 8px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.15s ease, transform 0.15s ease;
}

.btn-dictate:hover {
    background: var(--purple-500);
    transform: translateY(-2px);
}

.btn-dictate:active {
    transform: translateY(0);
}

.btn-dictate .icon {
    font-size: 32px;
}

.btn-dictate.recording {
    background: var(--error-600);
    animation: pulse 1.5s infinite;
}

@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.8; }
}

/* Status Bar */
.status-bar {
    padding: 12px 16px;
    background: var(--office-bg);
    border-bottom: 1px solid var(--office-border);
}

.status-text {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    margin-bottom: 8px;
}

.status-label {
    font-weight: 600;
    color: var(--office-text);
}

#status-value {
    color: var(--success-600);
}

.audio-level {
    width: 100%;
    height: 4px;
    background: var(--office-border);
    border-radius: 2px;
    overflow: hidden;
}

.level-bar {
    height: 100%;
    background: var(--success-600);
    width: 0%;
    transition: width 0.1s ease;
}

/* Settings Panel */
.settings-panel {
    padding: 16px;
    background: var(--office-bg);
    border-bottom: 1px solid var(--office-border);
}

.setting-group {
    margin-bottom: 16px;
    display: flex;
    flex-direction: column;
    gap: 6px;
}

.setting-group:last-child {
    margin-bottom: 0;
}

.setting-group label {
    font-size: 12px;
    font-weight: 600;
    color: var(--office-text);
}

.setting-control {
    width: 100%;
    height: 32px;
    padding: 0 8px;
    background: var(--office-bg);
    border: 1px solid var(--office-border);
    border-radius: 4px;
    font-size: 13px;
    color: var(--office-text);
}

.setting-control:focus {
    outline: 2px solid var(--purple-600);
    outline-offset: 0;
}

.btn-icon {
    width: 32px;
    height: 32px;
    background: var(--office-bg);
    border: 1px solid var(--office-border);
    border-radius: 4px;
    cursor: pointer;
    margin-left: 8px;
}

.btn-icon:hover {
    background: var(--office-hover);
}

/* Recent Transcriptions */
.recent-transcriptions {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
    background: var(--office-bg);
}

.section-title {
    font-size: 14px;
    font-weight: 600;
    margin-bottom: 12px;
    color: var(--office-text);
}

.transcription-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.transcription-item {
    padding: 12px;
    background: var(--office-hover);
    border: 1px solid var(--office-border);
    border-radius: 6px;
    font-size: 13px;
    cursor: pointer;
    transition: background 0.15s ease;
}

.transcription-item:hover {
    background: var(--office-border);
}

/* Footer */
.pane-footer {
    display: flex;
    justify-content: space-around;
    padding: 12px 16px;
    background: var(--office-bg);
    border-top: 1px solid var(--office-border);
}

.btn-footer {
    background: none;
    border: none;
    color: var(--purple-600);
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    padding: 8px 12px;
    border-radius: 4px;
}

.btn-footer:hover {
    background: var(--office-hover);
}

/* Scrollbar styling */
::-webkit-scrollbar {
    width: 8px;
}

::-webkit-scrollbar-track {
    background: var(--office-bg);
}

::-webkit-scrollbar-thumb {
    background: var(--office-border);
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--office-hover);
}
```

---

## Ribbon Integration

### Veleron Tab in Office Ribbon

```xml
<!-- CustomUI XML for Ribbon -->
<customUI xmlns="http://schemas.microsoft.com/office/2009/07/customui">
  <ribbon>
    <tabs>
      <tab id="VeleronTab" label="Veleron">
        <group id="VeleronDictationGroup" label="Dictation">
          <!-- Large Dictate Button -->
          <button
            id="DictateButton"
            label="Dictate"
            size="large"
            imageMso="MicrophoneInsert"
            onAction="OnDictateClicked"
            screentip="Start/Stop Dictation"
            supertip="Click to start or stop voice dictation into your document."
          />
        </group>

        <group id="VeleronSettingsGroup" label="Settings">
          <!-- Small Settings Button -->
          <button
            id="SettingsButton"
            label="Settings"
            size="normal"
            imageMso="Settings"
            onAction="OnSettingsClicked"
            screentip="Veleron Settings"
            supertip="Configure microphone, model, and language settings."
          />

          <!-- Small Help Button -->
          <button
            id="HelpButton"
            label="Help"
            size="normal"
            imageMso="Help"
            onAction="OnHelpClicked"
            screentip="Veleron Help"
            supertip="Get help with Veleron Dictation."
          />
        </group>

        <group id="VeleronTaskPaneGroup" label="Task Pane">
          <button
            id="ShowTaskPaneButton"
            label="Show Task Pane"
            size="normal"
            imageMso="TaskPaneWord"
            onAction="OnShowTaskPaneClicked"
            screentip="Show Veleron Task Pane"
            supertip="Open the Veleron Dictation task pane."
          />
        </group>
      </tab>
    </tabs>
  </ribbon>
</customUI>
```

### Button Actions (VBA/JavaScript)

```vb
' VBA Implementation (for COM Add-in)
Sub OnDictateClicked(control As IRibbonControl)
    ' Toggle dictation on/off
    If VeleronAddIn.IsDictating Then
        VeleronAddIn.StopDictation
    Else
        VeleronAddIn.StartDictation
    End If
End Sub

Sub OnSettingsClicked(control As IRibbonControl)
    ' Show settings dialog
    VeleronAddIn.ShowSettings
End Sub

Sub OnHelpClicked(control As IRibbonControl)
    ' Open help documentation
    Shell "explorer https://veleron.dev/docs/office", vbNormalFocus
End Sub

Sub OnShowTaskPaneClicked(control As IRibbonControl)
    ' Show/hide task pane
    VeleronAddIn.ToggleTaskPane
End Sub
```

---

## Dictation Controls

### Large Start/Stop Button States

```javascript
// taskpane.js

const dictateButton = document.getElementById('dictate-button');
const statusValue = document.getElementById('status-value');
const levelIndicator = document.getElementById('level-indicator');

let isDictating = false;

dictateButton.addEventListener('click', toggleDictation);

function toggleDictation() {
    if (!isDictating) {
        startDictation();
    } else {
        stopDictation();
    }
}

function startDictation() {
    isDictating = true;
    dictateButton.classList.add('recording');
    dictateButton.querySelector('.text').textContent = 'Stop Dictation';
    statusValue.textContent = 'Listening...';
    statusValue.style.color = 'var(--error-600)';

    // Call Office.js to start dictation
    Office.context.document.startDictation();

    // Start audio level animation
    animateAudioLevel();
}

function stopDictation() {
    isDictating = false;
    dictateButton.classList.remove('recording');
    dictateButton.querySelector('.text').textContent = 'Start Dictation';
    statusValue.textContent = 'Processing...';
    statusValue.style.color = 'var(--office-text)';

    // Call Office.js to stop dictation
    Office.context.document.stopDictation();

    // Stop audio level animation
    levelIndicator.style.width = '0%';
}

function animateAudioLevel() {
    if (!isDictating) return;

    // Simulate audio level (replace with actual audio level from mic)
    const level = Math.random() * 100;
    levelIndicator.style.width = level + '%';

    requestAnimationFrame(animateAudioLevel);
}
```

### Model Selection

```html
<div class="setting-group">
    <label for="model-select">Model:</label>
    <select id="model-select" class="setting-control">
        <option value="tiny">Tiny (Fastest, less accurate)</option>
        <option value="base" selected>Base (Balanced - Recommended)</option>
        <option value="small">Small (More accurate, slower)</option>
        <option value="medium">Medium (Most accurate, slowest)</option>
    </select>
    <span class="help-text">Larger models provide better accuracy but take longer to process.</span>
</div>
```

```javascript
const modelSelect = document.getElementById('model-select');

modelSelect.addEventListener('change', (e) => {
    const selectedModel = e.target.value;
    statusValue.textContent = `Loading ${selectedModel} model...`;

    // Call backend to load model
    Office.context.document.loadModel(selectedModel)
        .then(() => {
            statusValue.textContent = 'Ready';
        })
        .catch((error) => {
            statusValue.textContent = 'Error loading model';
            showError('Failed to load model: ' + error.message);
        });
});
```

---

## Document Insertion Patterns

### Word - Insert at Cursor Position

```javascript
// Insert transcribed text at cursor position
function insertTextInWord(text) {
    Word.run(async (context) => {
        // Get the current selection
        const selection = context.document.getSelection();

        // Insert text at selection
        selection.insertText(text, Word.InsertLocation.replace);

        // Sync to apply changes
        await context.sync();

        console.log('Text inserted at cursor position');
    }).catch((error) => {
        console.error('Error inserting text:', error);
        showError('Failed to insert text into document');
    });
}

// Insert text as new paragraph
function insertParagraphInWord(text) {
    Word.run(async (context) => {
        const body = context.document.body;
        body.insertParagraph(text, Word.InsertLocation.end);

        await context.sync();

        console.log('Paragraph inserted at end of document');
    }).catch((error) => {
        console.error('Error inserting paragraph:', error);
    });
}
```

### PowerPoint - Insert in Active Text Box

```javascript
// Insert text in active text box or create new text box
function insertTextInPowerPoint(text) {
    PowerPoint.run(async (context) => {
        // Get active slide
        const slide = context.presentation.getSelectedSlides().getItemAt(0);

        // Get active text box (if any)
        const shapes = slide.shapes;
        shapes.load('items');
        await context.sync();

        // Find active text box or create new one
        let textBox = null;
        for (let shape of shapes.items) {
            if (shape.type === PowerPoint.ShapeType.textBox) {
                textBox = shape;
                break;
            }
        }

        if (!textBox) {
            // Create new text box if none exists
            textBox = slide.shapes.addTextBox(text, {
                left: 50,
                top: 50,
                width: 600,
                height: 400
            });
        } else {
            // Append to existing text box
            const textFrame = textBox.textFrame;
            textFrame.textRange.insertText(text, PowerPoint.InsertLocation.end);
        }

        await context.sync();

        console.log('Text inserted in PowerPoint');
    }).catch((error) => {
        console.error('Error inserting text in PowerPoint:', error);
        showError('Failed to insert text into slide');
    });
}
```

### Excel - Insert in Active Cell

```javascript
// Insert text in active cell
function insertTextInExcel(text) {
    Excel.run(async (context) => {
        // Get active cell
        const range = context.workbook.getSelectedRange();

        // Set value
        range.values = [[text]];

        // Auto-resize column
        range.format.autofitColumns();

        await context.sync();

        console.log('Text inserted in Excel cell');
    }).catch((error) => {
        console.error('Error inserting text in Excel:', error);
        showError('Failed to insert text into cell');
    });
}
```

### Outlook - Insert in Email Body

```javascript
// Insert text in email body (compose mode)
function insertTextInOutlook(text) {
    Office.context.mailbox.item.body.setSelectedDataAsync(
        text,
        { coercionType: Office.CoercionType.Text },
        (asyncResult) => {
            if (asyncResult.status === Office.AsyncResultStatus.Failed) {
                console.error('Error inserting text in Outlook:', asyncResult.error);
                showError('Failed to insert text into email');
            } else {
                console.log('Text inserted in Outlook');
            }
        }
    );
}
```

---

## Status Indicators

### Status Text with Icons

```javascript
function updateStatus(status, type = 'info') {
    const statusValue = document.getElementById('status-value');

    const icons = {
        'ready': '✓',
        'listening': '🎤',
        'processing': '⚡',
        'error': '⚠',
        'success': '✓'
    };

    const colors = {
        'ready': 'var(--success-600)',
        'listening': 'var(--error-600)',
        'processing': 'var(--purple-600)',
        'error': 'var(--error-600)',
        'success': 'var(--success-600)'
    };

    statusValue.textContent = `${icons[type] || ''} ${status}`;
    statusValue.style.color = colors[type] || 'var(--office-text)';
}

// Usage
updateStatus('Ready', 'ready');
updateStatus('Listening...', 'listening');
updateStatus('Processing transcription...', 'processing');
updateStatus('Error: Microphone not found', 'error');
updateStatus('Transcription complete', 'success');
```

### Audio Level Indicator

```javascript
// Real-time audio level visualization
function updateAudioLevel(level) {
    // level: 0-100
    const levelIndicator = document.getElementById('level-indicator');
    levelIndicator.style.width = level + '%';

    // Change color based on level
    if (level < 30) {
        levelIndicator.style.background = 'var(--success-600)';
    } else if (level < 70) {
        levelIndicator.style.background = 'var(--purple-600)';
    } else {
        levelIndicator.style.background = 'var(--error-600)'; // Too loud
    }
}

// Get audio level from microphone
navigator.mediaDevices.getUserMedia({ audio: true })
    .then((stream) => {
        const audioContext = new AudioContext();
        const analyser = audioContext.createAnalyser();
        const microphone = audioContext.createMediaStreamSource(stream);
        microphone.connect(analyser);

        analyser.fftSize = 256;
        const dataArray = new Uint8Array(analyser.frequencyBinCount);

        function detectLevel() {
            analyser.getByteFrequencyData(dataArray);
            const average = dataArray.reduce((a, b) => a + b) / dataArray.length;
            const level = (average / 255) * 100;
            updateAudioLevel(level);
            requestAnimationFrame(detectLevel);
        }

        detectLevel();
    })
    .catch((error) => {
        console.error('Microphone access denied:', error);
    });
```

---

## Error Handling

### Office-Style Error Dialogs

```javascript
function showError(message, details = null) {
    // Create error dialog
    Office.context.ui.displayDialogAsync(
        'https://veleron.dev/office-error.html?message=' + encodeURIComponent(message),
        { height: 30, width: 20 },
        (asyncResult) => {
            if (asyncResult.status === Office.AsyncResultStatus.Failed) {
                console.error('Error showing dialog:', asyncResult.error);
            }
        }
    );

    // Also update status
    updateStatus(message, 'error');

    // Log error
    console.error('Veleron Error:', message, details);
}
```

### Inline Error Messages

```html
<div class="error-message" id="error-container" style="display: none;">
    <span class="error-icon">⚠</span>
    <div class="error-content">
        <p class="error-title" id="error-title">Error</p>
        <p class="error-description" id="error-description"></p>
        <button class="btn-retry" id="retry-button">Retry</button>
    </div>
</div>
```

```css
.error-message {
    padding: 12px;
    background: #fef2f2;
    border: 1px solid var(--error-600);
    border-radius: 6px;
    margin: 16px;
    display: flex;
    gap: 12px;
}

.error-icon {
    font-size: 24px;
    color: var(--error-600);
}

.error-content {
    flex: 1;
}

.error-title {
    font-weight: 600;
    color: var(--error-600);
    margin-bottom: 4px;
}

.error-description {
    font-size: 13px;
    color: #991b1b;
    margin-bottom: 8px;
}

.btn-retry {
    background: var(--error-600);
    color: white;
    border: none;
    padding: 6px 12px;
    border-radius: 4px;
    font-size: 12px;
    cursor: pointer;
}
```

### Retry Mechanisms

```javascript
let retryCount = 0;
const MAX_RETRIES = 3;

function transcribeWithRetry(audioData) {
    transcribe(audioData)
        .then((result) => {
            insertText(result.text);
            retryCount = 0; // Reset on success
        })
        .catch((error) => {
            if (retryCount < MAX_RETRIES) {
                retryCount++;
                showInlineError(
                    `Transcription failed (Attempt ${retryCount}/${MAX_RETRIES})`,
                    error.message
                );
                setTimeout(() => transcribeWithRetry(audioData), 2000); // Retry after 2s
            } else {
                showError('Transcription failed after 3 attempts', error.message);
                retryCount = 0;
            }
        });
}
```

---

## Office Fluent UI Compliance

### Microsoft Design Language

**Principles:**
1. **Clean and Simple** - Minimize visual clutter
2. **Fast and Fluid** - Smooth animations, responsive
3. **Delightful** - Polished, professional
4. **Personal** - Adapts to user preferences (theme)

### Office UI Elements

```html
<!-- Office-style button -->
<button class="ms-Button ms-Button--primary">
    <span class="ms-Button-label">Primary Action</span>
</button>

<!-- Office-style dropdown -->
<div class="ms-Dropdown">
    <select class="ms-Dropdown-select">
        <option>Option 1</option>
        <option>Option 2</option>
    </select>
</div>

<!-- Office-style text field -->
<div class="ms-TextField">
    <label class="ms-Label">Label</label>
    <input class="ms-TextField-field" type="text">
</div>
```

### Fabric UI Icons (Office Icons)

```html
<!-- Use Office Fabric UI icons -->
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/11.0.0/css/fabric.min.css">

<!-- Icon examples -->
<i class="ms-Icon ms-Icon--Microphone" aria-hidden="true"></i>
<i class="ms-Icon ms-Icon--Settings" aria-hidden="true"></i>
<i class="ms-Icon ms-Icon--Help" aria-hidden="true"></i>
<i class="ms-Icon ms-Icon--ChevronDown" aria-hidden="true"></i>
```

---

## Light/Dark Theme Support

### Auto-Detect Office Theme

```javascript
// Detect Office theme
Office.onReady((info) => {
    if (info.host === Office.HostType.Word ||
        info.host === Office.HostType.Excel ||
        info.host === Office.HostType.PowerPoint) {

        // Get Office theme
        Office.context.officeTheme.bodyBackgroundColor; // e.g., "#FFFFFF" or "#1F1F1F"

        // Apply theme
        applyTheme(Office.context.officeTheme);

        // Listen for theme changes
        Office.context.document.settings.addHandlerAsync(
            Office.EventType.SettingsChanged,
            onThemeChanged
        );
    }
});

function applyTheme(theme) {
    const isDark = isColorDark(theme.bodyBackgroundColor);

    if (isDark) {
        document.body.setAttribute('data-theme', 'dark');
    } else {
        document.body.setAttribute('data-theme', 'light');
    }
}

function isColorDark(color) {
    // Convert hex to RGB
    const hex = color.replace('#', '');
    const r = parseInt(hex.substr(0, 2), 16);
    const g = parseInt(hex.substr(2, 2), 16);
    const b = parseInt(hex.substr(4, 2), 16);

    // Calculate luminance
    const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255;

    return luminance < 0.5;
}
```

### Theme-Specific CSS Variables

```css
/* Light theme (default) */
:root {
    --bg-primary: #ffffff;
    --bg-secondary: #f3f2f1;
    --text-primary: #323130;
    --text-secondary: #605e5c;
    --border-color: #edebe9;
}

/* Dark theme */
[data-theme="dark"] {
    --bg-primary: #1f1f1f;
    --bg-secondary: #292929;
    --text-primary: #ffffff;
    --text-secondary: #c8c6c4;
    --border-color: #3b3b3b;
}

/* Apply variables */
body {
    background: var(--bg-primary);
    color: var(--text-primary);
}

.setting-control {
    background: var(--bg-primary);
    border-color: var(--border-color);
    color: var(--text-primary);
}
```

---

## Installation Wizard

### Step-by-Step Setup UI

```html
<!-- Installation Wizard (Separate Window) -->
<div class="wizard">
    <div class="wizard-progress">
        <div class="step active" data-step="1">
            <div class="step-number">1</div>
            <div class="step-label">Welcome</div>
        </div>
        <div class="step" data-step="2">
            <div class="step-number">2</div>
            <div class="step-label">Permissions</div>
        </div>
        <div class="step" data-step="3">
            <div class="step-number">3</div>
            <div class="step-label">Test Recording</div>
        </div>
        <div class="step" data-step="4">
            <div class="step-number">4</div>
            <div class="step-label">Shortcuts</div>
        </div>
        <div class="step" data-step="5">
            <div class="step-number">5</div>
            <div class="step-label">Complete</div>
        </div>
    </div>

    <div class="wizard-content">
        <!-- Step 1: Welcome -->
        <div class="wizard-step" id="step-1">
            <h2>Welcome to Veleron Dictation</h2>
            <p>Transform your voice into text across Microsoft Office applications.</p>
            <ul>
                <li>✓ AI-powered transcription</li>
                <li>✓ 100% local processing</li>
                <li>✓ Works in Word, PowerPoint, Excel, and Outlook</li>
            </ul>
            <button class="btn-next" onclick="nextStep()">Get Started</button>
        </div>

        <!-- Step 2: Permissions -->
        <div class="wizard-step" id="step-2" style="display: none;">
            <h2>Microphone Access</h2>
            <p>Veleron needs access to your microphone to transcribe your voice.</p>
            <button class="btn-grant" onclick="requestMicrophoneAccess()">Grant Microphone Access</button>
            <p class="help-text">This is required for voice dictation to work.</p>
        </div>

        <!-- Step 3: Test Recording -->
        <div class="wizard-step" id="step-3" style="display: none;">
            <h2>Test Your Setup</h2>
            <p>Let's make sure everything is working correctly.</p>
            <button class="btn-test" onclick="testRecording()">🎤 Start Test Recording</button>
            <div id="test-result"></div>
        </div>

        <!-- Step 4: Keyboard Shortcuts -->
        <div class="wizard-step" id="step-4" style="display: none;">
            <h2>Keyboard Shortcuts</h2>
            <p>Use these shortcuts to dictate quickly:</p>
            <table class="shortcuts-table">
                <tr>
                    <td><kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd></td>
                    <td>Start/Stop Dictation</td>
                </tr>
                <tr>
                    <td><kbd>Alt</kbd> + <kbd>V</kbd> + <kbd>D</kbd></td>
                    <td>Open Veleron Dictation</td>
                </tr>
            </table>
            <button class="btn-next" onclick="nextStep()">Continue</button>
        </div>

        <!-- Step 5: Complete -->
        <div class="wizard-step" id="step-5" style="display: none;">
            <h2>🎉 Setup Complete!</h2>
            <p>You're all set to start dictating.</p>
            <p>Find the Veleron tab in your Office ribbon to get started.</p>
            <button class="btn-finish" onclick="closeWizard()">Finish</button>
        </div>
    </div>
</div>
```

---

## Keyboard Shortcuts in Office

### Global Dictation Trigger

```javascript
// Register global keyboard shortcut: Ctrl+Shift+Space
Office.onReady(() => {
    Office.actions.associate("StartDictation", () => {
        toggleDictation();
    });
});

// In manifest.xml:
// <Action xsi:type="ExecuteFunction">
//   <FunctionName>StartDictation</FunctionName>
//   <Shortcut>Ctrl+Shift+Space</Shortcut>
// </Action>
```

### Veleron Menu Shortcut

Alt+V+D (Veleron → Dictation)

---

## Add-in Manifest Configuration

### manifest.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OfficeApp
  xmlns="http://schemas.microsoft.com/office/appforoffice/1.1"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:type="TaskPaneApp">

  <Id>12345678-1234-1234-1234-123456789abc</Id>
  <Version>1.0.0.0</Version>
  <ProviderName>Veleron Dev Studios</ProviderName>
  <DefaultLocale>en-US</DefaultLocale>
  <DisplayName DefaultValue="Veleron Dictation" />
  <Description DefaultValue="AI-powered voice-to-text for Microsoft Office" />

  <!-- Icon URLs -->
  <IconUrl DefaultValue="https://veleron.dev/assets/icon-32.png" />
  <HighResolutionIconUrl DefaultValue="https://veleron.dev/assets/icon-64.png" />

  <!-- Supported Hosts -->
  <Hosts>
    <Host Name="Document" />  <!-- Word -->
    <Host Name="Presentation" />  <!-- PowerPoint -->
    <Host Name="Workbook" />  <!-- Excel -->
    <Host Name="Mailbox" />  <!-- Outlook -->
  </Hosts>

  <!-- Requirements -->
  <Requirements>
    <Sets>
      <Set Name="Mailbox" MinVersion="1.1" />
    </Sets>
  </Requirements>

  <!-- Default Settings -->
  <DefaultSettings>
    <SourceLocation DefaultValue="https://veleron.dev/office/taskpane.html" />
  </DefaultSettings>

  <!-- Permissions -->
  <Permissions>ReadWriteDocument</Permissions>

  <!-- Version Overrides (Ribbon) -->
  <VersionOverrides xmlns="http://schemas.microsoft.com/office/taskpaneappversionoverrides" xsi:type="VersionOverridesV1_0">
    <Hosts>
      <Host xsi:type="Document">
        <DesktopFormFactor>
          <!-- Ribbon Tab -->
          <ExtensionPoint xsi:type="PrimaryCommandSurface">
            <OfficeTab id="TabHome">
              <Group id="VeleronGroup">
                <Label resid="VeleronGroupLabel" />
                <Icon>
                  <bt:Image size="16" resid="Icon.16x16" />
                  <bt:Image size="32" resid="Icon.32x32" />
                  <bt:Image size="80" resid="Icon.80x80" />
                </Icon>
                <Control xsi:type="Button" id="DictateButton">
                  <Label resid="DictateButton.Label" />
                  <Supertip>
                    <Title resid="DictateButton.Label" />
                    <Description resid="DictateButton.Tooltip" />
                  </Supertip>
                  <Icon>
                    <bt:Image size="16" resid="Icon.16x16" />
                    <bt:Image size="32" resid="Icon.32x32" />
                    <bt:Image size="80" resid="Icon.80x80" />
                  </Icon>
                  <Action xsi:type="ExecuteFunction">
                    <FunctionName>toggleDictation</FunctionName>
                  </Action>
                </Control>
              </Group>
            </OfficeTab>
          </ExtensionPoint>

          <!-- Task Pane -->
          <ExtensionPoint xsi:type="PrimaryCommandSurface">
            <OfficeTab id="TabHome">
              <Group id="VeleronGroup">
                <Control xsi:type="Button" id="TaskPaneButton">
                  <Label resid="TaskPaneButton.Label" />
                  <Supertip>
                    <Title resid="TaskPaneButton.Label" />
                    <Description resid="TaskPaneButton.Tooltip" />
                  </Supertip>
                  <Icon>
                    <bt:Image size="16" resid="Icon.16x16" />
                    <bt:Image size="32" resid="Icon.32x32" />
                    <bt:Image size="80" resid="Icon.80x80" />
                  </Icon>
                  <Action xsi:type="ShowTaskpane">
                    <TaskpaneId>ButtonId1</TaskpaneId>
                    <SourceLocation resid="Taskpane.Url" />
                  </Action>
                </Control>
              </Group>
            </OfficeTab>
          </ExtensionPoint>
        </DesktopFormFactor>
      </Host>
    </Hosts>

    <!-- Resources -->
    <Resources>
      <bt:Images>
        <bt:Image id="Icon.16x16" DefaultValue="https://veleron.dev/assets/icon-16.png" />
        <bt:Image id="Icon.32x32" DefaultValue="https://veleron.dev/assets/icon-32.png" />
        <bt:Image id="Icon.80x80" DefaultValue="https://veleron.dev/assets/icon-80.png" />
      </bt:Images>
      <bt:Urls>
        <bt:Url id="Taskpane.Url" DefaultValue="https://veleron.dev/office/taskpane.html" />
      </bt:Urls>
      <bt:ShortStrings>
        <bt:String id="VeleronGroupLabel" DefaultValue="Veleron" />
        <bt:String id="DictateButton.Label" DefaultValue="Dictate" />
        <bt:String id="TaskPaneButton.Label" DefaultValue="Show Task Pane" />
      </bt:ShortStrings>
      <bt:LongStrings>
        <bt:String id="DictateButton.Tooltip" DefaultValue="Start/stop voice dictation" />
        <bt:String id="TaskPaneButton.Tooltip" DefaultValue="Open Veleron Dictation task pane" />
      </bt:LongStrings>
    </Resources>
  </VersionOverrides>
</OfficeApp>
```

---

## Success Criteria

### Functionality
- [ ] Task pane opens in all Office apps (Word, PowerPoint, Excel, Outlook)
- [ ] Dictation starts/stops reliably
- [ ] Text inserts at correct location
- [ ] Error handling provides clear feedback

### Usability
- [ ] 320px task pane width respected
- [ ] Scrollable content doesn't cause horizontal scroll
- [ ] Buttons easily clickable (min 32×32px)
- [ ] Status always visible and informative

### Office Compliance
- [ ] Follows Fluent UI design language
- [ ] Respects Office light/dark theme
- [ ] Ribbon buttons use Office-standard icons
- [ ] Keyboard shortcuts don't conflict with Office

### Performance
- [ ] Task pane loads in < 2s
- [ ] No lag during dictation
- [ ] Audio level updates at 60fps
- [ ] Model switching smooth (background loading)

---

## Cross-References

- See [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) for color palette
- See [DESKTOP_UTILITY_DESIGN.md](./DESKTOP_UTILITY_DESIGN.md) for desktop app UI patterns
- See [ACCESSIBILITY_CHECKLIST.md](./ACCESSIBILITY_CHECKLIST.md) for keyboard navigation
- See [BRAND_GUIDELINES.md](./BRAND_GUIDELINES.md) for voice/tone in UI copy

---

**Document Version:** 1.0
**Last Updated:** October 15, 2025
**Maintained by:** Veleron Design Team
**Status:** Production-Ready - MS Office Integration Complete
