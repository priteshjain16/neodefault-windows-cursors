# 🖱️ NeoDefault Windows Cursors

A custom Windows cursor theme featuring crisp static (`.cur`) and animated (`.ani`) pointers with a modern, sticker-inspired aesthetic.

![Cursor Preview](preview_sheet.png)

---

## 📁 Repository Structure

```text
neodefault-windows-cursors/
├── animated_images/      # Source frames/assets for animated cursors
├── cursor_files/         # Compiled .cur, .ani files and Windows installer script
│   ├── alternate.cur
│   ├── busy.ani
│   ├── diagonal1.cur
│   ├── diagonal2.cur
│   ├── handwriting.cur
│   ├── help.cur
│   ├── horizontal.cur
│   ├── install.inf       # Automated Windows installation script
│   ├── link.cur
│   ├── location.cur
│   ├── move.cur
│   ├── normal.cur
│   ├── person.cur
│   ├── precision.cur
│   ├── text.cur
│   ├── unavailable.cur
│   ├── vertical.cur
│   └── working.ani
├── still_images/         # Source assets for static cursors
└── preview_sheet.png     # Visual overview of the cursor set
```

---

## 🚀 Installation Guide (Windows 10 / 11)

1. **Download the repository:**
   - Click the green **`<> Code`** button at the top of this page and select **Download ZIP**, then extract the folder.
2. **Run the installer script:**
   - Open the `cursor_files` folder.
   - Right-click on **`install.inf`** and select **Install**. *(On Windows 11, click **Show more options** first if you don't see **Install**).*
   - Approve the User Account Control (UAC) prompt if asked.
3. **Apply the cursor scheme:**
   - Open **Settings** > **Bluetooth & devices** > **Mouse** > **Additional mouse settings** (or press `Win + R`, type `main.cpl`, and press **Enter**).
   - Switch to the **Pointers** tab.
   - Under **Scheme**, select **`NeoDefault Windows Cursors`** from the dropdown menu.
   - Click **Apply**, then **OK**.

---

## 🎨 Included Cursors (17 Total)

| Role | Filename | Type |
| :--- | :--- | :--- |
| Normal Select | `normal.cur` | Static |
| Help Select | `help.cur` | Static |
| Working in Background | `working.ani` | Animated |
| Busy | `busy.ani` | Animated |
| Precision Select | `precision.cur` | Static |
| Text Select | `text.cur` | Static |
| Handwriting | `handwriting.cur` | Static |
| Unavailable | `unavailable.cur` | Static |
| Vertical Resize | `vertical.cur` | Static |
| Horizontal Resize | `horizontal.cur` | Static |
| Diagonal Resize 1 | `diagonal1.cur` | Static |
| Diagonal Resize 2 | `diagonal2.cur` | Static |
| Move | `move.cur` | Static |
| Alternate Select | `alternate.cur` | Static |
| Link Select | `link.cur` | Static |
| Location Select | `location.cur` | Static |
| Person Select | `person.cur` | Static |

---

## 🗑️ Uninstallation

1. Open **Mouse Properties** (`main.cpl`) > **Pointers** tab.
2. Switch the scheme back to **Windows Default (system scheme)** and click **Apply**.
3. Delete the `CustomStickerCursors` folder located in `C:\Windows\Cursors\`.

---

## 📄 License

This project is open-source and available for personal and desktop customization use.
