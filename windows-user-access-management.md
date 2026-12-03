# Windows User Access Management

I examined local user accounts, security groups and administrator access on my Windows 11 laptop.

## Current user

    whoami

This command displayed the computer name and the current username.

## Local user accounts

    net user

The output listed eight local accounts, including built-in Windows accounts and the account I use.

## Security groups

    net localgroup

I identified several local security groups, including Administrators, Users, Guests and Remote Management Users.

## Administrator access

    net localgroup Administrators

The Administrators group contained two accounts, including my own user account.

## Result

I was able to identify local accounts, security groups and users with administrator privileges.

Checking administrator group membership is useful when reviewing access permissions and identifying unnecessary privileges.

No user accounts or permissions were modified during this exercise.
