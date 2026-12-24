# ID Document Recognition + Liveness: Setup on a New Windows PC

This guide starts from a freshly installed Windows and ends with a working, licensed server. You run the original files. No code changes are needed.

**The steps at a glance**

1. [Check the PC](#1-check-the-pc)
2. [Install the Visual C++ runtime](#2-install-the-visual-c-runtime)
3. [Install Python](#3-install-python)
4. [Copy the project and engine files](#4-copy-the-project-and-engine-files)
5. [Install the Python packages](#5-install-the-python-packages)
6. [Start the server for the first time](#6-start-the-server-for-the-first-time)
7. [Get the machine code](#7-get-the-machine-code)
8. [Request the license key](#8-request-the-license-key)
9. [Activate the license](#9-activate-the-license)
10. [Check the license](#10-check-the-license)
11. [Scan your first document](#11-scan-your-first-document)
12. [Start and stop it every day](#12-start-and-stop-it-every-day)
13. [Use it from your own app](#13-use-it-from-your-own-app)
14. [Fix problems](#14-fix-problems)

You need an internet connection for steps 2, 3 and 5. After setup, scanning and license checks run on the PC itself.

---

## 1. Check the PC

| Item | Minimum | Recommended |
|---|---|---|
| Windows | 64-bit Windows 10 | 64-bit Windows 11 |
| Processor | 2 cores | 4 cores |
| Memory | 4 GB | 8 GB |
| Free disk space | 4 GB | 8 GB |

To check, open **Settings > System > About**. **System type** must say **64-bit operating system, x64-based processor**.

On a new PC, run **Settings > Windows Update** first and restart if it asks.

### How to open Command Prompt

Most steps use Command Prompt:

1. Press the **Windows** key.
2. Type `cmd`.
3. Press **Enter**.

To run a command, copy it, right-click in the black window to paste it, and press **Enter**.

---

## 2. Install the Visual C++ runtime

The engine may need this Microsoft component, and a new Windows usually does not have it.

1. Download it from Microsoft: <https://aka.ms/vs/17/release/vc_redist.x64.exe>
2. Open the downloaded file.
3. Tick **I agree** and click **Install**.
4. Click **Close**. Restart the PC if it asks.

---

## 3. Install Python

1. Open Command Prompt.
2. Install the official Python install manager:

   ```bat
   winget install 9NQ7512CXL7T
   ```

   If it asks you to accept the terms, type `Y` and press **Enter**.

   If `winget` is not recognized, open **Microsoft Store**, search for **Python install manager**, and install it there.

3. **Close Command Prompt and open it again.** The new commands do not work in the old window.
4. Install Python 3.14:

   ```bat
   py install 3.14
   ```

   If it asks about adding a folder to PATH, type `Y`.

5. Check it:

   ```bat
   py -3.14 --version
   ```

   You should see `Python 3.14` followed by another number.

---

## 4. Copy the project and engine files

1. Create the folder `C:\liveness`.
2. Copy all the project files into it, so that `app.py` is directly inside `C:\liveness`.
3. Copy the engine files from MiniAiLive into `C:\liveness\lib\cpu`. If the engine came as a zip, unzip it first.

The result should look like this:

```text
C:\liveness\
├── app.py
├── sdk.py
├── license_ux.py
├── http_body.py
├── requirements.txt
├── requirements-demo.txt
├── assets\
├── demo\
└── lib\
    └── cpu\
        ├── MiniAiIDSDK.dll
        ├── miniai-eng.dll
        ├── miniai_idsdk.dat
        └── all the other engine files
```

4. Check it in Command Prompt:

   ```bat
   cd /d C:\liveness
   dir app.py lib\cpu\MiniAiIDSDK.dll lib\cpu\miniai-eng.dll lib\cpu\miniai_idsdk.dat
   ```

   All four files should be listed. If you see **File Not Found**, a file is missing or in the wrong folder. A common mistake is `lib\cpu\cpu\...`.

---

## 5. Install the Python packages

In the same window, run these one at a time:

```bat
cd /d C:\liveness
py -3.14 -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
python -m pip install -r requirements-demo.txt
```

- The second command creates a private Python for this project in the `.venv` folder.
- After the third command, the line starts with `(.venv)`. That means the private Python is active.
- The last command installs the test page. It is larger and can take a few minutes.

It worked if the end says **Successfully installed**.

---

## 6. Start the server for the first time

The server can start without a license. You need this to get the machine code.

1. In the same window, run:

   ```bat
   set MINIAI_BIND_HOST=127.0.0.1
   python app.py
   ```

   The first line keeps the server private to this PC.

2. You will see something like this:

   ```text
   Machine code (send this to MiniAiLive for your license key — info@miniai.live):
   MAIMC.eyJyZXYiOjIs...
   No license file yet.
   Interactive license entry (TTY).

   Paste your license key, then press Enter (attempt 1/3). Press Enter alone to skip.
   ```

3. You do not have a key yet, so press **Enter** to skip.
4. The server continues without a license and shows:

   ```text
   MiniAiLive IDSDK API listening on http://127.0.0.1:8082
   ```

5. **Keep this window open.** Closing it stops the server.

A line that says "This is a development server" is normal.

---

## 7. Get the machine code

The machine code identifies this PC. It is one long line that starts with `MAIMC.`

The safest way is to save it to a file, so no character is lost:

1. Leave the server window open.
2. Open a **second** Command Prompt.
3. Run:

   ```bat
   cd /d C:\liveness
   powershell -NoProfile -Command "(Invoke-RestMethod http://127.0.0.1:8082/api/machine_code).data.machine_code | Set-Content machine-code.txt"
   notepad machine-code.txt
   ```

4. Notepad opens with the machine code. Check that it starts with `MAIMC.`

You can also open <http://127.0.0.1:8082/api/machine_code> in a browser. Copy only the text between the quotation marks after `"machine_code":`.

> Each PC has its own machine code. Run this step on the PC where the server will be used, not on another one.

---

## 8. Request the license key

1. Send the machine code to MiniAiLive:
   - Email: info@miniai.live
   - WhatsApp: +1 916 270 2374
   - Telegram: @MiniAiLive
2. Send it as text or attach `machine-code.txt`. Do not send a screenshot, because the code cannot be copied from it.
3. Say which license you need:

| License | What it unlocks |
|---|---|
| Recognition | Reads the document: text, MRZ, barcodes and photos |
| Liveness | Checks whether the document is genuine |
| Recognition + Liveness | Everything |

Example message:

```text
Hello,

Please send me a license key for ID Document Recognition + Liveness (Windows).
License type: Recognition + Liveness

Machine code:
MAIMC.................

Thank you
```

You will receive a key that starts with `MAI1.` It is also one long line.

---

## 9. Activate the license

Use **one** of these methods. Method A is the easiest to get right.

### Method A: save the key in a file (recommended)

1. In the server window, press **Ctrl + C** to stop the server.
2. In the same window, run:

   ```bat
   notepad license.txt
   ```

3. Notepad asks whether to create a new file. Click **Yes**.
4. Paste the whole key. It must be one line that starts with `MAI1.`
5. Press **Ctrl + S** to save, then close Notepad.
6. Start the server again:

   ```bat
   python app.py
   ```

7. Wait for these lines:

   ```text
   Activating license.txt …
   License OK.
   Initializing SDK (first run may take up to a minute)…
   SDK ready.
   ```

**`SDK ready.`** means the license and the engine both work.

### Method B: paste the key when the server asks

1. Stop the server with **Ctrl + C**, then run `python app.py`.
2. When you see **Paste your license key**, right-click to paste the key and press **Enter**.
3. Wait for **`SDK ready.`** You have three tries. The server saves the key as `license.txt` for you.

### Method C: activate while the server is running

1. Save the key in a file named `mykey.txt` in `C:\liveness`.
2. In a second Command Prompt, run:

   ```bat
   cd /d C:\liveness
   curl.exe -X POST http://127.0.0.1:8082/api/activate --data-binary @mykey.txt
   ```

3. The answer should contain `"message": "Activated"`.

You activate only once. The server reads `license.txt` each time it starts. Keep a backup copy of the key.

---

## 10. Check the license

With the server running, open <http://127.0.0.1:8082/api/license_status> in a browser. For a full license, you should see:

```json
{
  "status": "ok",
  "code": 0,
  "message": "OK",
  "data": {
    "licensed": true,
    "level": 2,
    "levelName": "RECOGNITION_LIVENESS",
    "recognition": true,
    "authenticity": true,
    "label": "Recognition + Liveness"
  }
}
```

`"licensed": true` means the key is active. `authenticity` is the liveness feature.

---

## 11. Scan your first document

1. Keep the server window open.
2. Open a second Command Prompt and run:

   ```bat
   cd /d C:\liveness
   .venv\Scripts\activate.bat
   python demo
   ```

3. If Windows Firewall asks about access, click **Cancel**. The page still works on this PC.
4. Open <http://127.0.0.1:9082> in a browser.
5. Choose a sample, or add your own **Front** image, and the **Back** if the document has one.
6. Click **Recognize**.
7. Read the result:
   - **Fields:** the text read from the document
   - **Liveness:** the authenticity checks
   - **Images:** the portrait, signature and cropped document
   - **Raw JSON:** the full answer from the server

For good results, show all four corners, avoid blur and glare, and photograph the original document.

---

## 12. Start and stop it every day

**Start the server:**

```bat
cd /d C:\liveness
.venv\Scripts\activate.bat
set MINIAI_BIND_HOST=127.0.0.1
python app.py
```

Wait for `SDK ready.` You do not need the internet, the machine code or the key again.

**Start the test page (optional), in a second window:**

```bat
cd /d C:\liveness
.venv\Scripts\activate.bat
python demo
```

**Stop:** press **Ctrl + C** in each window.

The server does not start with Windows when you run it this way. Start it again after each restart.

---

## 13. Use it from your own app

Send images to the server and read the JSON answer.

| Address | What it returns |
|---|---|
| `POST /api/check_id_full` | Document data and liveness |
| `POST /api/check_id` | Document data only |
| `POST /api/check_id_liveness` | Liveness only |
| `POST /api/check_mrz` | MRZ and barcodes only |

Example, run in the folder that contains the images:

```bat
curl.exe -F image=@front.jpg -F image2=@back.jpg http://127.0.0.1:8082/api/check_id_full
```

`image` is the front. `image2` is the back and is optional.

In the answer, look at:

- `data.documentName`: the document type
- `data.ocr`: the text read from the document
- `data.authenticity.overall`: the liveness result (`success`, `fail` or `notChecked`)

`"status": "ok"` only means the request worked. It does not mean the document is genuine.

**Other computers:** the server has no password, so keep it private if you can. If other computers must connect, leave out the `set MINIAI_BIND_HOST=127.0.0.1` line, allow **Private networks** in the Windows Firewall message, and never open the port to the internet.

See `DOCUMENTATION.md` for every option and field.

---

## 14. Fix problems

### Installation

| Problem | What to do |
|---|---|
| `py` is not recognized | Close Command Prompt and open it again. If it still fails, repeat step 3 |
| `No module named flask` or `gradio` | Run `.venv\Scripts\activate.bat`, then repeat the `pip install` commands in step 5 |
| `can't open file ... app.py` | You are in the wrong folder. Run `cd /d C:\liveness` |

### Engine

| Problem | What to do |
|---|---|
| `missing ... MiniAiIDSDK.dll` | The engine files are not directly in `lib\cpu`. Repeat step 4 |
| `Could not find module` or `WinError 126` | An engine file or the Visual C++ runtime is missing. Repeat steps 2 and 4 |
| `SDK init failed.` | Check that every engine file was copied, that 4 GB of disk space is free, and close large programs. Then try again |
| Port 8082 is already in use | Another copy is running. Close it, or run `set PORT=8090` before `python app.py` and again before `python demo` |

### License

| Message | What to do |
|---|---|
| `That does not look like a license key` | Copy the whole key again, including `MAI1.` |
| `Activation failed (code 1)` | The key is not valid for this PC. Use Method C to see the exact reason |
| `Activation failed (code 2)` | The key has expired. Ask MiniAiLive for a new one |
| `LICENSE_INVALID_FORMAT` | Part of the key is missing. Paste the whole line |
| `LICENSE_INVALID_SIGNATURE` | The key was changed while copying. Copy it again |
| `LICENSE_MACHINE_MISMATCH` | The key is for another PC. Send this PC's machine code |
| `LICENSE_WRONG_PRODUCT` | The key is for another product. Ask for the ID Document product |
| `LICENSE_CLOCK_TAMPER` | Set the correct date and time in **Settings > Time & language**, then restart the server |
| `Not Activated.` when you scan | Finish step 9 first |
| `license.txt` is ignored | The file may be named `license.txt.txt`. Run `dir license*` to check |

If you still need help, send MiniAiLive the last lines from the server window and your machine code.
