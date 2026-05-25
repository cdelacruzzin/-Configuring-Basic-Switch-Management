# Lab 1 - Local User Authentication on a Switch 
````md
# Lab 1 — Local User Authentication on a Switch

## Objective

Learn how Cisco switches authenticate users locally using usernames and passwords for console and remote access.

This lab focuses on foundational management-plane security concepts including local user databases, login authentication, privilege levels, and remote access behavior.

---

## Topology

### Devices

- 1 Cisco switch
- 1 PC

### Logical Layout

```text
PC ───────── Switch
````

---

## Technologies and Concepts

* Local user accounts
* Console authentication
* VTY authentication
* `login local`
* Privilege levels
* User EXEC mode
* Privileged EXEC mode
* Remote authentication logic

---

## Lab Tasks

### 1. Configure the Switch Hostname

Assign a hostname to the switch for easier identification.

Example:

```cisco
hostname SW1
```

---

### 2. Create Local User Accounts

Create two local users:

* `admin`
* `tech`

Example:

```cisco
username admin privilege 15 secret Cisco123!
username tech privilege 1 secret Tech123!
```

---

### 3. Configure Console Authentication

Require users to authenticate before gaining console access.

Example:

```cisco
line console 0
 login local
```

---

### 4. Configure VTY Authentication

Configure remote access lines to use the local user database.

Example:

```cisco
line vty 0 4
 login local
 transport input telnet ssh
```

---

## Verification Steps

### Test Incorrect Credentials

Attempt login using invalid usernames or passwords.

Expected Result:

* Authentication failure
* Access denied

---

### Test Correct Credentials

Log in using valid credentials.

Expected Result:

* Successful authentication
* User gains CLI access

---

### Verify User EXEC Mode

Log in as the `tech` user.

Observe:

```text
SW1>
```

This indicates User EXEC mode with limited privileges.

---

### Verify Privileged EXEC Mode

Log in as the `admin` user or use the `enable` command if configured.

Observe:

```text
SW1#
```

This indicates Privileged EXEC mode.

---

### Test Logout and Reconnection

Disconnect the session and reconnect multiple times to verify:

* consistent authentication behavior
* proper login prompts
* local user database functionality

---

## Useful Verification Commands

### Display Configured Users

```cisco
show running-config | include username
```

### Display Active Line Configuration

```cisco
show running-config | section line
```

### Verify Current Privilege Level

```cisco
show privilege
```

---

## Expected Results

* Console access requires authentication
* VTY access requires authentication
* Incorrect passwords are rejected
* Valid users can successfully log in
* Different privilege levels provide different access capabilities

---

## Key Concepts Learned

### Shared Password vs Local User Authentication

Shared passwords:

* use one password for all users
* provide no accountability
* are less secure

Local authentication:

* assigns unique usernames/passwords
* improves accountability
* supports privilege separation

---

### Why Accountability Matters

Using individual user accounts allows administrators to:

* identify who accessed the device
* control privilege levels
* improve operational security

---

### Cisco IOS Authentication Logic

When `login local` is configured:

1. IOS prompts for a username
2. IOS checks the local user database
3. IOS validates the password
4. IOS assigns privilege access based on the user configuration

---

## Troubleshooting Notes

### Login Fails Even with Correct Credentials

Possible causes:

* `login local` not configured
* username misspelled
* incorrect password
* VTY lines not configured properly

---

### Cannot Access Privileged EXEC Mode

Possible causes:

* user privilege level not configured
* logged in with lower-privilege account

---

## Skills Demonstrated

* Cisco IOS user management
* Console and VTY configuration
* Local authentication deployment
* Privilege level administration
* Basic management-plane security
* Operational verification and testing

```
```
