# Ownweight GPU

Train your [Ownweight](https://ownweight-eight.vercel.app) models on a GPU you control: your own PC, a friend's,
or a GPU rented by the hour.

The app finds the GPU, installs the matching PyTorch build and training libraries, links the computer to your
Ownweight organisation with a one-time code, then takes training jobs. Ownweight never connects to the computer;
the app calls Ownweight for work. That means no open ports and nothing exposed to the internet, and training on
your own hardware costs nothing.

## Download

Get the newest version from **[Releases](https://github.com/Talha-2/ownweight-gpu/releases/latest)**:

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `Ownweight-GPU-<version>-win-x64.exe` |
| macOS (Apple Silicon) | `Ownweight-GPU-<version>-mac-arm64.dmg` |
| Linux (64-bit) | `Ownweight-GPU-<version>-linux-x86_64.AppImage` |

The builds aren't code-signed yet, so the system asks before opening them the first time:
- **Windows:** "Windows protected your PC" → **More info** → **Run anyway**.
- **macOS:** right-click the app → **Open** → **Open**.
- **Linux:** `chmod +x Ownweight-GPU-*.AppImage`, then run it.

## Connect a computer

1. In the Ownweight dashboard open **Settings → GPUs → Connect a GPU** and copy the link code.
2. Open Ownweight GPU and paste the code.
3. Leave it running. Closing the window keeps it in the tray, and it can open at login.

The first setup downloads Python and PyTorch, a few GB, once. Each base model downloads from Hugging Face the
first time it is trained.

**Prefer a terminal?** The dashboard also gives a one-line command for PowerShell or Linux/macOS that installs
the same runner without the app.

## What it can train

Rough GPU memory needed for LoRA fine-tuning in bf16:

| GPU memory | Largest base model |
|---|---|
| 8 GB | about 2.5B |
| 12 GB | about 4B |
| 16 GB | about 6B |
| 24 GB (RTX 3090/4090) | about 10B |
| 48 GB | about 21B |
| 80 GB (A100/H100) | about 36B |

You need an NVIDIA GPU with a current driver, or an Apple Silicon Mac, and about 30 GB of free disk. Without a
GPU it can still train models up to 1B on the CPU, slowly.

## What it installs, and where

- **The app:** on Windows in `%LOCALAPPDATA%\Programs\Ownweight GPU` (per user, no admin rights).
- **Python, PyTorch, the training libraries and job files:** in `~/.ownweight/runner`
  (`%USERPROFILE%\.ownweight\runner` on Windows). Delete that folder to remove everything it downloaded.

## Security

- The link gives the computer a token that can only take your organisation's training jobs and upload their
  results. **Disconnect** in the dashboard revokes it at once.
- Training data reaches the computer over HTTPS, only for the jobs it runs. Connect only machines you trust with
  that data.
- Checkpoints are deleted after a successful upload. Dataset files stay in the job folder until you delete them.

## Support

Problems or questions: [open an issue](https://github.com/Talha-2/ownweight-gpu/issues).

Ownweight GPU is free to use with an Ownweight account. Its source isn't published here.
