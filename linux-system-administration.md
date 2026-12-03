# Linux System Administration

I installed Ubuntu 26.04.1 LTS using WSL2 on Windows and performed basic system administration checks.

## System information

    cat /etc/os-release
    uname -r

Confirmed the Ubuntu version and the WSL2 Linux kernel.

## User and group information

    cd ~
    pwd
    whoami
    id

Checked the current user, home directory and group memberships. The user was a member of the sudo group.

## Memory usage

    free -h

- Total memory: 7.6 GiB
- Available memory: 7.1 GiB
- Swap: 2 GiB
- Swap usage: 0 B

## Disk usage

    df -h /

The virtual Linux filesystem reported 955 GiB of available space and 1% disk usage.

## Process monitoring

    ps aux --sort=-%mem | head -n 6

Displayed the five processes with the highest memory usage. These included system logging, network management, automatic updates and WSL services.

## Result

Successfully checked system information, user privileges, memory, disk usage and running processes in Ubuntu.

No system settings were changed during these checks.
