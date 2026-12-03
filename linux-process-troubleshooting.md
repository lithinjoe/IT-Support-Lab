# Linux Process Troubleshooting

This exercise simulates identifying and stopping an unnecessary background process in Ubuntu.

## Start a test process

    sleep 600 &

The command started a background process with PID 801.

## Identify the process

    pgrep -a -x sleep

Output:

    801 sleep 600

The command displayed the process ID and command name.

## Stop the process

    kill $!

The command sent a termination signal to the most recently started background process.

## Verify the result

    pgrep -a -x sleep

No matching processes were returned. The terminal also confirmed that the test process had terminated.

## Result

Successfully identified, stopped and verified the termination of a background process.

No existing system services or settings were modified.
