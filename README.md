# ThisIsSchoolAutoAnswerSpanish
**THIS IS 100% VIBE CODED! NOTHING HERE IS MADE BY HUMAN. FEEL FREE TO  OPEN IT UP AND CHECK. PROMPTS WERE MADE BY ME! THIS IS FOR EDUCATIONAL PURPOSES ONLY. DO NOT USE THIS FOR HARMFUL PURPOSES OR TO CHEAT👀. IVE GOTTEN ANNOYED WITH NOT SEEING ANY THISISSCHOOL HACK. BE WARE. TEACHER MIGHT BE ABLE TO SEE TIME ON ASSIGNMENTS SO USE AND CHANGE THE SETTINGS WISELY TO YOUR NEEDS.**

**USE THIS ANYWAY POSSIBLE I DONT CARE EXCEPT WHAT I DIRECTLY SAID PRIOR** 

**ONLY USED FOR SPANISH--> ENGLISH IM UNSURE IF IT WORKS WITH EVERYTHING ELSE MAYBE SO IDK I RLLY DONT CARE.**


**THE FOLLOWING README BELOW THIS IS AI SO LEMME3 JUST SAY HOW I DID IT**


**GET PYTHON--> MAKE PYTHON FILE--> GET tesseract --> OPEN IT UP --> MAKE SURE THE DIRECTORY IS SET ACCORDINGLY --> GO TO THIS IS SCHOOL WEBSITE --> OPEN UP ASSIGNMENT --> PUT IN ALL THE ENGLISH AND SPANISH WORDS EXACTLY AS COPIED FROM TO TO BOTTOM --> START LEVEL --> TURN ON--> FINISH THE FIRST PART -->  STOP --> GO AGAINST DEMON DANTE --> START AGAIN --> ETC***











Markdown
# Vocab Macro

A lightweight Python desktop macro with a clean Tkinter GUI that watches a selected region of your screen using OCR, matches English prompts against an editable Spanish/English word list, and automatically clicks the input box, enters the matching answer, and submits it.

## Features

- **Editable Word List:** Paste or edit alternating Spanish and English lines anytime and click **Save Word List** to update immediately.
- **Drag-to-Select Word Box:** Click **Draw Word Box** to open a fullscreen overlay and drag a rectangle directly over the on-screen prompt word.
- **Input Box Calibration:** Click **Set Input Box** to record the exact screen coordinates of the answer field.
- **Automatic Screen Watcher (`F8`):** Continuously scans the selected Word Box, detects matching prompts, submits answers, and loops back to read the next prompt after a configurable delay.
- **Smart Matching:** Handles minor OCR spacing issues (such as merged words) by comparing both standard and space-insensitive text.
- **Test Read Button:** Preview what OCR detects inside your Word Box and verify matches before starting the macro.
- **Always on Top:** Pin the window above your browser so you can monitor status updates while it runs.
- **Settings Menu:** Customize timing delays, clearing behavior, send method (`native_type`, `paste`, or `pyautogui_type`), and your Tesseract OCR executable path.
- **Safety Controls:** Press **F8** to start/stop anytime, or move your mouse quickly to the **top-left corner** of the screen to trigger PyAutoGUI's emergency abort.

## Prerequisites

1. **Python 3.10+**
   - Download from [python.org](https://www.python.org/).
   - On Windows, make sure to check **Add Python to PATH** during installation.
2. **Tesseract OCR** (required so `pytesseract` can read text from the screen)
   - **Windows:** Download and install from [UB-Mannheim Tesseract](https://github.com/UB-Mannheim/tesseract/wiki) using the default path (`C:\Program Files\Tesseract-OCR\tesseract.exe`).
   - **macOS:** Run `brew install tesseract` in Terminal.
   - **Linux (Debian/Ubuntu):** Run `sudo apt install tesseract-ocr`.

## Installation

1. Download or clone this repository and open a terminal or Command Prompt inside the project folder:

   ```bash
   cd path/to/vocab-macro
Install the required Python libraries:

Bash
pip install pyautogui pytesseract pillow pyperclip keyboard mss
(Note: On Linux, you may also need sudo apt install python3-tk if Tkinter is not pre-installed.)

How to Use
Run the app:

Bash
python vocab_macro.py
Load your word list:

Paste your vocabulary list into the text box using alternating lines: Spanish on odd lines, English on even lines.

Example format:

Plaintext
el sello
the stamp
el queso
the cheese
frito
fried
Click Save Word List.

Draw the Word Box:

Click Draw Word Box.

Click and drag a rectangle around the area where the English prompt word appears, then release the mouse (press Esc to cancel).

Click Test Read to confirm the OCR reads the word correctly and matches your list.

Set the Input Box:

Click Set Input Box.

Hover your mouse over the middle of the answer input field and wait 3 seconds until the coordinates are captured.

Start / Stop the Macro:

Click START AUTO (F8) or press F8 to begin watching your screen.

Press F8 again anytime to pause or stop.

Settings
Click Settings in the top-right corner of the app to configure:

Click Delay After Focus (sec): Pause after clicking the input box before clearing or typing so the field gains focus properly.

Delay Before Pressing Enter (sec): Pause after typing/pasting so the browser registers the full text before submitting.

Re-read Delay After Answer (sec): Wait time after pressing Enter before scanning the Word Box for the next prompt.

Scan Interval (sec): Time between OCR checks while waiting for a new word.

Send Method:

native_type: Sends native key events via keyboard.write (works reliably with many web apps).

paste: Copies to clipboard and sends Ctrl+V (best for preserving accented characters like á, é, í, ñ, ó, ú, ü).

pyautogui_type: Types via pyautogui.write.

Click input box before sending: Toggle automatic clicking of the saved Input Box position.

Clear box (Ctrl+A, Backspace) first: Clears any leftover text before entering the new answer.

Press Enter after sending: Toggle automatic submission after entering the answer.

Tesseract Path: Manually set the path to tesseract.exe if it is installed in a custom location.

Troubleshooting
tesseract is not installed or it's not in your PATH:

Make sure you actually ran the Tesseract installer (not just downloaded it).

Open Settings and verify the Tesseract Path points directly to tesseract.exe (for example, C:\Program Files\Tesseract-OCR\tesseract.exe).

OCR misreads words or merges spaces:

Redraw the Word Box cleanly around just the prompt text without overlapping borders, subtitles, or icons.

Use Test Read to check what text the app sees before starting.

Answer is marked incorrect or submitted too early:

Increase Click Delay After Focus (e.g., 0.12–0.20s) and Delay Before Pressing Enter (e.g., 0.12–0.20s).

Enable Clear box (Ctrl+A, Backspace) first.

Try switching Send Method between native_type and paste (paste is recommended for accented words).

Double-check whether the prompt expects an article (el/la) or a different word based on context hints shown on screen.

macOS / Linux permissions:

On macOS, grant Accessibility and Screen Recording permissions to your Terminal/Python app in System Settings, and swap ctrl+v / ctrl+a to command+v / command+a in the script if needed.

On Linux, global hotkeys and input injection may require appropriate display server/input permissions (X11 is generally more reliable than Wayland for screen capture and automation).

Disclaimer
This project is provided for educational and personal automation use. Only use it where automation is permitted.
