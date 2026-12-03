# Windows System Diagnostics

I used my Windows 11 laptop to check system information and investigate possible system corruption.

## System information

    systeminfo

This command displayed the Windows version, installed RAM, network adapters and installed updates.

## System file check

    sfc /verifyonly

Windows reported no integrity violations.

## Component store check

    DISM /Online /Cleanup-Image /CheckHealth
    DISM /Online /Cleanup-Image /ScanHealth

Both commands reported that the component store was repairable.

## Repair attempt

    DISM /Online /Cleanup-Image /RestoreHealth

The repair failed with error 0x800f0915. DISM could not find the required repair files.

I checked Windows Update and found no pending updates. I also tried running the Windows Update troubleshooter, but it did not open.

## Result

The protected system files passed the integrity check, but the component store still requires repair. I decided not to reinstall Windows because this is my main computer.

This exercise helped me understand the difference between SFC and DISM and how to investigate Windows repair errors.
