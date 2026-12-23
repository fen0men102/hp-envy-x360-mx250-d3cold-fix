# HP ENVY x360 15-dr0001ur · GeForce MX250 boot recovery on Linux Mint

--- human zone start ---
WARNING! This page is COMPLETELY AI-generated, all the code, the formatting, etc! I am not proud of using an AI, but me myself wasn't able to fix this gpu issue for like two months, and for ChatGPT 6.3 Astra it took only one night to do the job. I am a complete linux and coding rookie and can't guarantee the safety of the provided scripts. PLEASE, proceed at your discretion!!!
--- human zone end ---

On this laptop, Linux detected the MX250 at boot, then lost access to it before the NVIDIA driver could attach. Cycling the GPU's PCIe port and rescanning its bus before login restored `nvidia-smi` and hardware rendering.

> [!WARNING]
> **Tested on one laptop.** This service runs as root and temporarily removes a PCI device from Linux. A failed rescan can leave the GPU missing until a reboot. Only consider this workaround if the hardware, PCI layout and failure below all match. Keep the Intel GPU driving the desktop. Never change the addresses or bypass the checks to force a match.

**AI disclosure.** The recovery script, service and documentation were AI-generated. The owner reports using ChatGPT 6.3 Astra at maximum reasoning, starting with a fresh chat and no previous chat history or prewritten prompt. The owner ran the recovery and verified the results on the physical laptop.

## What failed

```text
nvidia 0000:02:00.0: Unable to change power state from D3cold to D0, device inaccessible
NVRM: The NVIDIA GPU 0000:02:00.0 ... has fallen off the bus
```

Nouveau also failed to read the GPU and reported `unknown chipset (ffffffff)`. The NVIDIA driver was already installed. An isolated `nvidia-smi` failure or an idle GPU in D3cold is insufficient evidence for this workaround.

## Check the hardware first

| Item | Tested configuration |
| --- | --- |
| Model | HP ENVY x360 Convertible 15-dr0001ur, product `6PU81EA#ACB` |
| Firmware identifiers | Product name ends in `15-dr0xxx`, board `85E7`, BIOS `F.21` |
| Desktop | Linux Mint 22.3 Cinnamon, X11, LightDM, Intel UHD 620 driving the screen |
| Kernel and driver | `6.8.0-155-generic`, proprietary NVIDIA `580.196.07`, PRIME on-demand |
| PCIe port | `0000:00:1c.4`, `8086:9dbc`, ACPI `RP05` |
| Only device below that port | `0000:02:00.0`, GeForce MX250 4 GB, `10de:1d13`, subsystem `103c:85e7` before recovery |

These checks read the current configuration. Check the original failing boot before installing anything.

```bash
cat /sys/class/dmi/id/{product_name,product_sku,board_name,bios_version}
port=/sys/bus/pci/devices/0000:00:1c.4
cat "$port/firmware_node/path"
for dev in "$port" "$port"/????:??:??.?; do
    grep -E '^(PCI_SLOT_NAME|PCI_ID|PCI_SUBSYS_ID|DRIVER)=' "$dev/uevent"
done
modinfo -F version nvidia
command -v nvidia-smi
sudo journalctl -k -b --no-pager -g '02:00[.]0|fallen off the bus' | tail -n 25
```

Stop if the card is absent, another driver owns it, the NVIDIA module or utility is missing, or the port has other devices. If NVIDIA already works, leave the system alone. The helper does not install drivers or change BIOS, GRUB, Secure Boot or audio settings.

## What the service does

The service runs once at graphical startup, ordered after `gpu-manager.service` and before the display manager. It skips recovery if NVIDIA is already attached. For an unbound GPU it checks the IDs and layout, checks for a driver override, and looks for unreadable PCI configuration or a failed NVIDIA probe in the current boot log.

It temporarily blocks driver binding, removes the MX250 from the kernel's device list, lets RP05 suspend, wakes the port and rescans bus `0000:02`. It checks for driver attachment and restores the port's automatic power policy on exit. The service then runs `nvidia-smi`. The waits are fixed. The logged port states are observations, so recovery can fail if the hardware responds too slowly.

## Install on a matching system

Save work, make a recovery snapshot and read [how to disable the service](#disable-or-remove) first. Use a local copy of this repository. Review [the script](mx250-recover) and [the unit](mx250-recover.service) before granting root access.

From the repository directory, check both files against the hashes from the tested laptop. Both should report `OK`. These hashes check file contents. They do not authenticate the publisher.

```bash
sha256sum --check SHA256SUMS && bash -n mx250-recover
```

Only proceed after those checks pass. The following installs the files and enables the service for the **next boot**. Do not run the script manually during a desktop session.

```bash
helper=/usr/local/sbin/mx250-recover
unit=/etc/systemd/system/mx250-recover.service
if [ -e "$helper" ] || [ -L "$helper" ] || [ -e "$unit" ] || [ -L "$unit" ]; then
    echo "Existing installation found. No changes made."
else
    sudo install -o root -g root -m 0755 mx250-recover "$helper" &&
    sudo install -o root -g root -m 0644 mx250-recover.service "$unit" &&
    sudo systemctl daemon-reload &&
    sudo systemctl enable mx250-recover.service
fi
```

Reboot normally after successful installation. The observed recovery took about ten seconds before login.

## Verify after reboot

```bash
systemctl status mx250-recover.service --no-pager
journalctl -b -u mx250-recover.service --no-pager
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
```

A successful run normally shows `active (exited)`. On the test machine the port reached `D3cold suspended`, returned to `D0 active`, and NVIDIA attached. The GPU reported `4096 MiB`. After the rescan the subsystem ID sometimes read `0000:0000` even with NVIDIA working. This is why the script checks for an attached driver first.

With `glxinfo` installed, test rendering on the discrete GPU from the desktop.

```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia glxinfo -B
```

The owner verified MX250 rendering with `glxgears`. Audio stuttering disappeared on two subsequent reboots and sleep worked. The cause of the stuttering remains uncertain.

## Disable or remove

If the desktop is inaccessible, use a text console with **Ctrl+Alt+F3**. Alternatively, in GRUB press **e**, append `systemd.mask=mx250-recover.service` to the line starting with `linux` and press **Ctrl+X** to boot once with the service masked.

To prevent further runs, disable the service and reboot normally.

```bash
sudo systemctl disable mx250-recover.service
```

Once disabled, you can remove the two files if you installed them using the instructions above.

```bash
sudo rm -- /etc/systemd/system/mx250-recover.service /usr/local/sbin/mx250-recover
sudo systemctl daemon-reload
```

Disabling the service takes effect on future boots. It leaves the NVIDIA packages installed.

[Linux PCI device removal](https://docs.kernel.org/6.8/PCI/sysfs-pci.html) · [PCI bus rescan](https://docs.kernel.org/admin-guide/abi-testing.html) · [One-boot service masking](https://www.freedesktop.org/software/systemd/man/latest/systemd-debug-generator.html)
