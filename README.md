# unlocking-accounts

<h1>Unlocking Accounts & Resetting Passwords</h1>
In this tutorial, I create user accounts while unlocking them and resetting passwords. This is a great demonstration of what happens in the real-world environment. It's good module to apply real-world skills.

<h2>Environments and Technologies Used</h2>

    Microsoft Azure (Virtual Machines/Compute)
    Remote Desktop
    Active Directory Domain Services
    PowerShell

<h2>Operating Systems Used</h2>

    Windows Server 2022
    Windows 11 Pro (21H2)

<h3>Dealing with Account Lockouts</h3>

1. Get logged into dc-1

2. Pick a random user account you created previously

3. Attempt to log in with it 10 times with a bad password

* Configure Group Policy to Lockout the account after 5 attempts:

* Attempt to log in with it 6 times with a bad password

Observe that the account has been locked out within Active Directory


<img src="users-5.png" alt="osTicket logo"/>

<img src="users-4.png" alt="osTicket logo"/>

<img src="users-1.png" alt="osTicket logo"/>

1. Unlock the account

2. Reset the password

3. Attempt to login with it


<img src="users-3.png" alt="osTicket logo"/>


<img src="users-2.png" alt="osTicket logo"/>

<h3>Enabling & Disabling Accounts</h3>

1. Disable the same account in Active Directory

2. Attempt to login with it, observe the error message

3. Re-enable the account and attempt to login with it.

<h3>Observing Logs</h3>

1. Observe the logs in the Domain Controller

2. Observe the logs on the client Machine

End Of Lab
