# unlocking-accounts

<h1>Unlocking Accounts & Resetting Passwords</h1>
In this tutorial, I create user accounts while unlocking them and resetting passwords. This is a great demonstration of what happens in the real-world environment. It's good module to apply real-world skills.

<h2>Environments and Technologies Used</h2>

    Microsoft Azure (Virtual Machines/Compute)
    Remote Desktop
    Active Directory Domain Services
    PowerShell

<h2>Operating Systems Used</h2>h2>

    Windows Server 2022
    Windows 11 Pro (21H2)

Dealing with Account Lockouts

1. Get logged into dc-1

2. Pick a random user account you created previously

3. Attempt to log in with it 10 times with a bad password

Configure Group Policy to Lockout the account after 5 attempts:

Attempt to log in with it 6 times with a bad password

Observe that the account has been locked out within Active Directory
Unlock the account
Reset the password
Attempt to login with it

Enabling and Disabling Accounts
Disable the same account in Active Directory
Attempt to login with it, observe the error message
Re-enable the account and attempt to login with it.

Observing Logs
Observe the logs in the Domain Controller
Observe the logs on the client Machine

