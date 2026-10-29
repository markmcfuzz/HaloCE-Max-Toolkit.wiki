# Receiving Updates from the `beta` Branch

In addition to the official `.exe` and `.zip` releases, there is a way to receive the latest changes automatically without manually downloading each update.

This method uses **Git** and the **`beta` branch**, and is intended for users who want to get updates as soon as they are pushed to the repository.

---

## Requirements

- Git installed and available in your terminal
- A terminal of your choice:
  - **Cmder** (highly recommended because it already has git integration)  
  - **CMD**
  - **PowerShell**
- Permission to create symbolic links  
    - (On Windows, this may require running the terminal as Administrator)
    - Alternative you can use [**Link Shell Extension**](https://schinagl.priv.at/nt/hardlinkshellext/HardLinkShellExt_X64.exe) to create symbolic links via right-click context menu.

---

## 1. Clone the repository

Choose a directory where you want to store the repository and run:

```bash
git clone --recursive https://github.com/markmcfuzz/HaloCE-Max-Toolkit
```

> [!IMPORTANT]
> Use `--recursive` so the [GlyphFX](GlyphFX-Shaders) shaders submodule is downloaded too. If you already cloned the repository without it, run:
> ```bash
> git submodule update --init --recursive
> ```
---
## 2. Switch to the beta branch

Enter the repository folder:

```bash
cd HaloCE-Max-Toolkit
```

Then switch to the `beta` branch:

```bash
git checkout beta
```
---

## 3. Create a symbolic link to your 3ds Max plugins folder

Create a symbolic link from the `HCEMaxToolkit` folder in the repository to your 3ds Max plugins folder:
`C:\Users\yourUserName\AppData\Roaming\Autodesk\ApplicationPlugins`

### Options to create the symbolic link
- **Using Command Line**  
    Run the following command in your terminal:

    ```bash
    mklink /d "%APPDATA%\Autodesk\ApplicationPlugins\HCEMaxToolkit" "C/D/E:\Path\To\HaloCE-Max-Toolkit\HCEMaxToolkit"
    ```
- **Using Link Shell Extension**  
    1. Open the `HaloCE-Max-Toolkit` folder in File Explorer.
    2. Right-click on the `HCEMaxToolkit` folder and select **"Pick Link Source"**.
    3. Navigate to your 3ds Max plugins folder: `%APPDATA%\Autodesk\ApplicationPlugins`
    4. Right-click in the folder and select **"Drop As" > "Symbolic Link"**.
---

## 4. Keeping the Toolkit Updated

To update the toolkit to the latest version from the `beta` branch, navigate to the `HaloCE-Max-Toolkit` directory in your terminal and run:

```bash
git pull
git submodule update --init --recursive
```
Thanks to the symbolic link, the plugin will update automatically.
Just stay tuned for the latest changes and updates as they are pushed to the `beta` branch, you will notice this when you see a new pre-release or commit in the repository.

---

## Advantages of this method

- No need to download `.zip` files manually.
- Always up to date with the latest beta changes.
- Ideal for testers and advanced users.
- No need to reinstall the plugin after each update.

---

## Notes

> May receive unstable or experimental changes. So this is only recommended for testers and anyone who wants to contribute to the development of the toolkit.

> Requires familiarity with Git and command-line operations.

> Symbolic links may not work properly on all systems, especially if permissions are not set correctly.