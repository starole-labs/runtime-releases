# llama.cpp for Windows

Windows builds of [llama.cpp](https://github.com/ggml-org/llama.cpp) compiled by **Starole Labs** for [StaroleStudio](https://studio.starole.com/). Each ZIP includes `llama-server.exe` and its backend libraries. You supply the GGUF model.

**[StaroleStudio for Windows · Download & release status](https://studio.starole.com/download)** · **[Download runtime ZIPs](https://github.com/starole-labs/runtime-releases/releases/latest)** · [Setup guide](https://studio.starole.com/docs#local)

## Meet StaroleStudio

Chat with a local model on your Windows PC, even offline. Import a GGUF file, load it in **Engine**, then pick the model in **Chat**. For a creative project, [browse the templates](https://studio.starole.com/templates), draft an image or video prompt locally, and choose a cloud model when you're ready to generate.

The [Windows download page](https://studio.starole.com/download) shows installer availability and release status. The ZIPs here contain only the inference engine.

## Choose a runtime

If you already use StaroleStudio, open **Engine → Runtime** to see compatible builds. Studio checks the signed catalog and verifies the ZIP before installation. For a manual setup, open the [latest release](https://github.com/starole-labs/runtime-releases/releases/latest) and match the filename to your Windows architecture and hardware.

| Hardware | Filename hint | When to choose it |
| --- | --- | --- |
| Windows x64, CPU only | `cpu-x64` | Run without GPU acceleration. |
| AMD, Intel or NVIDIA GPU | `vulkan-x64` or `vulkan-arm64` | Start here if your driver supports Vulkan. |
| AMD Radeon GPU | `rocm-gfx…-x64` | Match the GPU target. Radeon 8060S uses `gfx1151`. |
| NVIDIA GPU | `cuda-…-x64` or `cuda-…-arm64` | Match your architecture and the CUDA version supported by your driver. |

Check the channel beside each ZIP in the release notes. **Stable** builds have passed inference tests on matching hardware. **Beta** builds still need validation on their target devices.

## Verify a manual download

1. Download the ZIP and `SHA256SUMS.txt` from the **same release**. In PowerShell, compute the hash and compare it with the entry for that exact filename. This example uses the x64 Vulkan build.

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\llama.cpp-b13753-win-vulkan-x64.zip
   ```

2. If the hashes match, extract the entire ZIP. Keep the DLLs and subfolders beside the executable. For a GPU build, run the following in the extracted folder and check that your GPU appears.

   ```powershell
   .\llama-server.exe --list-devices
   ```

3. Select the extracted executable in **Engine**, then follow [Your first local chat](https://studio.starole.com/docs#local).

## About Starole

Visit [**starole.com**](https://starole.com/) to explore Starole FoldPC foldable Windows PCs, portable displays and accessories. For the desktop app, visit [**StaroleStudio**](https://studio.starole.com/).

Starole Labs maintains these builds independently. The upstream source, license and project documentation are available at [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp).
