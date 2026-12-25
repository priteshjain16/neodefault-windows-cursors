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

First, download the repository by clicking the green **`<> Code`** button at the top of this page, selecting **Download ZIP**, and extracting the folder. Then follow either method below:

### Option 1: Automatic Install (Recommended)
1. Open the extracted **`cursor_files`** folder.
2. Right-click on **`install.inf`** and select **Install**.  
   *(On Windows 11, click **Show more options** first if you don't see **Install**).*
3. Approve the User Account Control (UAC) prompt if asked.
4. Open **Mouse Properties**: press `Win + R`, type `main.cpl`, and press **Enter**.
5. Go to the **Pointers** tab, select **`NeoDefault Windows Cursors`** from the **Scheme** dropdown menu, and click **Apply** > **OK**.

### Option 2: Manual Install
Use this method if `install.inf` is blocked by system permissions or if you prefer setting pointers individually:
1. Copy the **`cursor_files`** folder (or rename it to `NeoDefaultWindowsCursors`) into `C:\Windows\Cursors\` *(Administrator permission required)*.
2. Press `Win + R`, type `main.cpl`, and press **Enter** to open **Mouse Properties**.
3. Switch to the **Pointers** tab.
4. Under **Customize**, select each pointer role one by one, click **Browse...**, and pick the matching `.cur` or `.ani` file from `C:\Windows\Cursors\NeoDefaultWindowsCursors` (refer to the table below).
5. Click **Save As...**, name your scheme **`NeoDefault Windows Cursors`**, and click **OK**.
6. Click **Apply** > **OK**.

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
2. Switch the scheme back to **Windows Default (system scheme)** (or select your custom scheme and click **Delete**) and click **Apply**.
3. Delete the `NeoDefaultWindowsCursors` folder from `C:\Windows\Cursors\`.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
