# ComfyUI Portable SageAttention Installer

This PowerShell script installs a CUDA 12.8 PyTorch stack and SageAttention 2.2 for the Windows portable version of ComfyUI.

It is intended to be run immediately after downloading and extracting ComfyUI portable, before launching ComfyUI for the first time.

## What it installs

The script installs the pinned PyTorch CUDA 12.8 stack first:

- `torch==2.8.0+cu128`
- `torchvision==0.23.0+cu128`
- `torchaudio==2.8.0+cu128`

It then installs:

- `triton-windows<3.4`
- `SageAttention 2.2` / SageAttention2++ wheel from `wildminder/AI-windows-whl`
- Optional extras when requested: FlashAttention, NATTEN, xFormers, and bitsandbytes

The script also creates a launcher:

```bat
run_nvidia_gpu_sageattention.bat
```

That launcher starts ComfyUI with:

```bat
--use-sage-attention
```

## Requirements

- Windows
- ComfyUI portable build
- PowerShell 7 or newer
- NVIDIA GPU
- Recent NVIDIA driver compatible with CUDA 12.8 PyTorch wheels
- Internet connection

The script must be run from the ComfyUI portable root folder. That folder should contain:

```text
ComfyUI\
python_embeded\
update\
run_nvidia_gpu.bat
```

The script specifically expects:

```text
.\ComfyUI\main.py
.\python_embeded\python.exe
```

## Recommended install steps

1. Download the Windows portable version of ComfyUI.
2. Extract it to the folder where you want to keep ComfyUI.
3. Copy this script into the ComfyUI portable root folder.
4. Open PowerShell 7 in that folder.
5. Run:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1
```

After installation finishes, start ComfyUI with:

```bat
.\run_nvidia_gpu_sageattention.bat
```

## Why PyTorch installs first

This script is designed for a fresh ComfyUI portable install. The first installer action removes any existing `torch`, `torchvision`, and `torchaudio` packages unless `-SkipUninstall` is used, then installs the pinned CUDA 12.8 PyTorch stack.

This is important because SageAttention wheels are matched against the installed PyTorch, CUDA, and Python versions. Installing PyTorch first makes the rest of the setup deterministic.

## Common commands

### Normal install

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1
```

### Dry run

Shows what the script would do without installing packages:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1 -DryRun
```

### Debug logging

Prints more detailed timing and command output:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1 -DebugLog
```

### Keep currently installed packages

Skips uninstalling the existing Torch and SageAttention packages before installing:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1 -SkipUninstall
```

Use this only when you know you want to preserve the current environment.

### Create a PowerShell launcher too

By default, the script creates a `.bat` launcher. To also create a PowerShell launcher:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1 -CreatePsRunner
```

This creates:

```text
Run-ComfyUI-Sage.ps1
```

### Install optional wheels

The script can install optional packages from the same wheel index when requested:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1 -AutoFetchFromAIWheels -InstallFlashAttention -InstallNATTEN -InstallXFormers -InstallBitsAndBytes
```

You can include only the optional switches you want.

## Files created by the script

The script may create the following files and folders:

```text
logs\Install-SageAttention-YYYYMMDD-HHMMSS.log
logs\requirements.before.txt
logs\requirements.after.txt
aiwheels_index.json
run_nvidia_gpu_sageattention.bat
Run-ComfyUI-Sage.ps1
```

`Run-ComfyUI-Sage.ps1` is only created when `-CreatePsRunner` is used.

## Verification

At the end, the script checks that Python can import:

- `torch`
- `sageattention`

It also reports the detected CUDA runtime and whether CUDA is available through PyTorch.

A successful run should show messages similar to:

```text
torch import OK
sageattention import OK
CUDA runtime: 12.8, available: True
Installation finished.
```

## Troubleshooting

### `python_embeded\python.exe not found`

You are not running the script from the ComfyUI portable root folder.

Move the script into the folder that contains `ComfyUI`, `python_embeded`, and `update`, then run it again.

### `ComfyUI\main.py not found`

The script is not in the correct folder, or the ComfyUI portable extraction is incomplete.

Run the script from the root of the extracted ComfyUI portable folder.

### CUDA is not available

If the script reports:

```text
CUDA runtime: 12.8, available: False
```

check that:

- You have an NVIDIA GPU.
- Your NVIDIA driver is installed correctly.
- `nvidia-smi` works from PowerShell.
- You are not using a CPU-only environment.

### SageAttention wheel not found

SageAttention wheels are selected from `wheels.json` using Python version, PyTorch version, CUDA tag, and package version.

If no wheel is found, your ComfyUI portable Python version may not have a matching SageAttention 2.2 wheel in the index.

The script includes a CUDA fallback from `cu129` to `cu128`, but this edited version is pinned to `cu128` by default.

### PowerShell script execution is blocked

Run with:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1
```

### Installation times out

The default pip timeout is 1800 seconds. You can increase it:

```powershell
pwsh -ExecutionPolicy Bypass -File .\Install-SageAttention-ComfyUI-PyTorch-2.8-cu128.ps1 -PipTimeoutSec 3600
```

## Parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `-TorchVersion` | `2.8.0+cu128` | PyTorch version to install |
| `-TorchVisionVersion` | `0.23.0+cu128` | torchvision version to install |
| `-TorchAudioVersion` | `2.8.0+cu128` | torchaudio version to install |
| `-CudaTag` | `cu128` | CUDA wheel tag |
| `-TritonConstraint` | `triton-windows<3.4` | Triton package constraint |
| `-DryRun` | off | Show intended actions without installing |
| `-SkipUninstall` | off | Do not uninstall existing Torch/SageAttention first |
| `-DebugLog` | off | Print detailed command output and timing |
| `-TraceScript` | off | Enables very verbose PowerShell tracing |
| `-CreateBatRunner` | on | Creates `run_nvidia_gpu_sageattention.bat` |
| `-CreatePsRunner` | off | Creates `Run-ComfyUI-Sage.ps1` |
| `-AutoFetchFromAIWheels` | off | Enables optional extra package installs |
| `-InstallFlashAttention` | off | Installs FlashAttention when auto-fetch is enabled |
| `-InstallNATTEN` | off | Installs NATTEN when auto-fetch is enabled |
| `-InstallXFormers` | off | Installs xFormers when auto-fetch is enabled |
| `-InstallBitsAndBytes` | off | Installs bitsandbytes when auto-fetch is enabled |
| `-SkipTritonPyDev` | off | Skips Python headers/libs setup for Triton |
| `-ForceTritonPyDev` | off | Forces Python headers/libs setup |

## Notes

- This script is for the Windows portable ComfyUI layout, not a regular Python virtual environment.
- It intentionally uses ComfyUI portable's embedded Python at `python_embeded\python.exe`.
- It does not modify `python_embeded\Lib` when installing Triton Python development files.
- It writes logs to the `logs` folder so failed installs can be reviewed later.
