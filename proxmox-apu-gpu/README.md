# Proxmox: an AMD APU iGPU → ~71 GB of VRAM for local AI (ROCm + Ollama)

Running a **33B model fully on an integrated GPU** by giving an AMD APU's iGPU a huge unified-memory pool —
under Proxmox, via an unprivileged LXC. On my box (Ryzen AI 9 HX 370 / Radeon 890M, 96 GB RAM) Ollama reports
**~71 GB usable VRAM** and runs a 27 GB quant at ~24.6 tok/s with 128K context — a model an 8 GB discrete card
can't hold. APUs are a **capacity** play, not a speed play.

📖 **Full narrative write-up:** <https://selfhostcompass.com/guides/apu-igpu-71gb-vram/>

The config-critical bits:

## 1. Free the iGPU from vfio → amdgpu (host), then REBOOT
Remove the iGPU's PCI id from `ids=` in `/etc/modprobe.d/vfio.conf`, remove the `blacklist amdgpu` line, then:
```bash
update-initramfs -u && reboot
```
⚠️ You **must** reboot — a runtime rebind won't cleanly initialise the iGPU. After the reboot you get
`/dev/dri/renderD128` + `/dev/kfd`, and `rocminfo` shows `gfx1150`. Reversible: put the id back in `vfio.conf`.

## 2. Pass the devices into an unprivileged LXC (not a VM)
```bash
pct set <ctid> -dev0 /dev/dri/renderD128,gid=993 -dev1 /dev/kfd,gid=993
```
A container shares the host kernel → near-bare-metal GPU, no VFIO/VM overhead, and it isn't RAM-capped
(which matters for a 71 GB pool).

## 3. Give Ollama a ROCm backend (the subtle one)
Stock Ollama ships CUDA + CPU only, so on an AMD box it **silently runs on CPU**. Add the ROCm backend:
- Download the version-matched `ollama-linux-amd64-rocm.tar.zst` and extract it **into the exact same
  directory as the other backends** (next to `libggml-cpu-*.so`) — not one level up, or it silently stays on
  CPU with no error message.
- Map the arch (gfx1150 has no rocBLAS kernels yet) with a systemd drop-in for the Ollama service:
  ```ini
  Environment="HSA_OVERRIDE_GFX_VERSION=11.0.0"
  ```
  This maps `gfx1150 → gfx1100`. Restart Ollama; the logs should read `library=ROCm compute=gfx1100 type=iGPU`.

It all persists across reboots — passthrough in the container config, `amdgpu` via the initramfs, the arch
override in the drop-in.
