# Windows 11 booted with ten logical processors after failing with eight

**A Lenovo IdeaPad Gaming 3 15ARH7 case study** · AMD Ryzen 5 6600H · 16 GB RAM · BIOS JNCN52WW (V2.12)

The day before a hackathon, I had a laptop that could boot Windows with four logical processors. With six or eight, it hung or restarted. The most useful question turned out to be *which processors does Windows see when it starts?*

I eventually got Windows 11 running with **five cores and ten logical processors**. I used a standalone GRUB loader to change the processor information Windows received at boot. I kept the existing Windows installation, both SSDs and the motherboard.

![Windows boot tests on one Ryzen 5 6600H. Four logical processors worked. Six, eight and the original twelve failed in the reported tests. With APIC IDs 4 and 5 excluded, ten worked.](Ryzen-6600H-boot-results.svg)

> **Scope and risk**  
> This is a report from one machine. I disabled Secure Boot for the unsigned loader, which reduces boot protection. A bad table can prevent startup. Firmware changes can invalidate the mapping, and boot changes can trigger BitLocker recovery. I am withholding the executable, device-specific tables, BCD exports and crash dumps. The ID pair below applies only to this laptop.

## What I observed

| Configuration | Observation |
| --- | --- |
| Original Windows startup, 12 logical processors | Boot loops, freezes or blue screens, sometimes during Automatic Repair |
| Separate Windows entries with a limit of 2 or 4 | Reached the desktop. With 4, Task Manager showed 2 cores and 4 logical processors. |
| Separate entries with a limit of 6 or 8 | Could not reliably reach the desktop |
| Ubuntu live session with logical CPUs 0–3 and 6–11 online | Ten online. Bringing the excluded CPUs online was associated with freezes. |
| Modified table with the Windows four-processor limit still selected | Modified table visible, only four logical processors available |
| Modified table with the original unrestricted Windows entry | Successful boots with 5 cores and 10 logical processors, including from the SSD without USB media |

I also saw a blue screen during an intermediate boot attempt. I couldn't recover that stop code or confirm which table was active when it crashed. These observations don't establish a success rate.

## How I narrowed it down

Earlier Windows logs included bug checks 0x1E, 0x133 and 0x7F. A file check on `ntoskrnl.exe` passed. Some later crashes failed to produce a dump. Neither a kernel filename nor a missing dump identified a faulty component.

Windows' `numproc` setting let me test a count. It didn't give me a way to name the two IDs to exclude. In the Ubuntu live session I started with one logical CPU, then brought others online individually. I checked the online set using `lscpu` and compared Linux CPU firmware identifiers against this machine's ACPI records.

The gap in the working set was the clue. The Linux logical CPU numbers, Windows processor indices and APIC IDs must be checked separately. I would never assume a matching order on another machine. Even here, the offline rows in `lscpu` lacked core IDs. The final count is consistent with excluding both hardware threads of one core. It doesn't prove physical damage.

## What changed in the boot path

1. **Capture.** I read the original 322-byte Multiple APIC Description Table (MADT) using Windows' `GetSystemFirmwareTable`. The table signature is `APIC`.
2. **Compare.** In a copy, I cleared the enabled flags in the two Processor Local APIC entries with APIC IDs 4 and 5. I recalculated the checksum. I left the other processor entries and the separate NMI records alone. The checksum byte changed from `0x47` to `0x49`.
3. **Test over USB.** I used GRUB's ACPI override to supply the replacement table in memory, inspected the Local APIC flags and chainloaded the original Microsoft Windows Boot Manager. The BIOS firmware and Microsoft's EFI executable remained intact.
4. **Verify two independent things.** I compared the SHA-256 hash of the live APIC table in Windows with the modified file. Then I checked the logical processor count. Seeing a matching hash with only four processors was useful evidence that the Windows boot limit still applied.
5. **Move to the SSD.** I built a standalone x64 GRUB EFI application with the table and configuration embedded. I verified the copy in its own EFI directory, registered a separate UEFI entry and tried it for one boot before moving it first in the firmware order. No USB drive was needed for the successful internal boots.
6. **Keep a recovery choice.** Windows Boot Manager still has the four-processor entry. I made the unrestricted entry the default with a ten-second menu. On the reported restart I picked Windows 11 manually. I haven't verified an untouched countdown or long-term stability.

### Why two boot menus matter

**UEFI** decides whether the standalone loader runs. **Windows Boot Manager** then chooses the Windows configuration. Both routes lead to the same Windows menu on this laptop. Going straight to the original Windows Boot Manager skips the override and can leave all twelve processors visible. My fallback requires actively selecting the four-processor entry. It is not automatic failover.

```mermaid
flowchart TD
    U[UEFI] -->|First boot option| G[Standalone GRUB on SSD]
    G --> A[Modified MADT in memory]
    A --> W[Windows Boot Manager]
    U -->|Direct boot skips override| W
    W -->|Manual fallback| F[4 logical processors]
    W -->|Default Windows entry| D{Modified MADT active?}
    D -->|Yes| T[10 logical processors observed]
    D -->|No| R[All 12 visible, startup may fail]
```

## What I would like to learn

- Is there a supported Windows diagnostic option to exclude individual processor IDs before the kernel starts them?
- What evidence would distinguish a CPU fault from firmware initialization, motherboard power delivery or another shared resource?
- Does Lenovo have a service diagnostic for this pattern on the 15ARH7?

If you have a comparable case, please include model, firmware version, the configurations that worked and how you verified the mapping. Leave out serial numbers, device UUIDs, recovery keys, boot binaries and raw dumps.

## References

- [Microsoft Learn • BCDEdit processor settings](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit--set)
- [Linux kernel • CPU hotplug](https://docs.kernel.org/core-api/cpu_hotplug.html)
- [UEFI Forum • ACPI 6.5 specification, Multiple APIC Description Table](https://uefi.org/sites/default/files/resources/ACPI_Spec_6_5_Aug29.pdf)
- [GNU GRUB manual • acpi and chainloader](https://www.gnu.org/software/grub/manual/grub/grub.pdf)
- [Microsoft Learn • GetSystemFirmwareTable](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getsystemfirmwaretable)
- [Microsoft Learn • BitLocker recovery](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/faq)

I ran the tests on my own laptop. ChatGPT helped me plan the experiments, prepare the boot configuration and edit this report.
