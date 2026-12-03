# Windows Security Checks

I used PowerShell to check the security settings on my Windows 11 laptop.

## Antivirus protection

    Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureLastUpdated

Microsoft Defender Antivirus and real-time protection were enabled. The antivirus signatures were updated on the day of testing.

## Firewall

    Get-NetFirewallProfile | Select-Object Name, Enabled

All three firewall profiles were enabled.

- Domain: Enabled
- Private: Enabled
- Public: Enabled

## Drive encryption

    manage-bde -status C:

The encryption check identified a potential security weakness related to data protection at rest.

Without drive encryption, stored data may be accessible if someone gains physical access to the device.

## Result

Antivirus and firewall protection were enabled. Drive encryption was identified as an area for security improvement.

No security settings were changed during this exercise.
