# Windows Process and Service Management

I used Command Prompt to examine running processes and Windows services.

## Running processes

    tasklist

This command displayed running processes, process IDs and memory usage.

## Identifying services

    tasklist /svc

I used this command to identify which services were associated with running processes.

Some examples from my system:

| Process | Service |
| --- | --- |
| svchost.exe | DHCP, DNS Client |
| spoolsv.exe | Print Spooler |
| MsMpEng.exe | Windows Defender |

## Checking service status

    sc query wuauserv
    sc query Spooler

The Windows Update service was stopped, while the Print Spooler service was running. Both reported an exit code of 0.

A stopped service does not necessarily indicate a fault. Some services only run when needed.

## Result

I was able to identify running processes, check memory usage and determine the status of individual Windows services.

No processes or services were stopped or modified during this exercise.
