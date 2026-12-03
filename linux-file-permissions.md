# Linux File Permissions

This exercise simulates a file access problem caused by incorrect Linux permissions.

## Create a test file

    mkdir ~/it-support-lab
    cd ~/it-support-lab
    echo "IT support test file" > test.txt
    ls -l test.txt

The file initially had permissions of 644 (-rw-r--r--).

## Simulate the problem

    chmod 000 test.txt
    cat test.txt

Output:

    cat: test.txt: Permission denied

Removing all permissions prevented the user from reading the file.

## Resolve the problem

    chmod 600 test.txt
    cat test.txt
    ls -l test.txt

Output:

    IT support test file

The new permissions were 600 (-rw-------), allowing only the owner to read and write the file under normal file permission checks.

## Result

Successfully identified and resolved a simulated file access problem by restoring the appropriate permissions.

The exercise was performed on a test file without modifying existing system files.
