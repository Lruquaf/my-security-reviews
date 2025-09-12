<!-- ---
title: Puppy Raffle Audit Report
author: Lruquaf
date: September 12, 2025
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.pdf} 
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Puppy Raffle Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Lruquaf\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle -->


<div align="center">

<img src="logo.png" alt="Logo" width="220">

# Puppy Raffle Audit Report

**Version 1.0**  
*Lruquaf*  
September 11, 2025

---

</div>

<!-- Your report starts here! -->

Prepared by: [Lruquaf](https://github.com/Lruquaf)
Lead Auditors: 
- Lruquaf

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
  - [High](#high)
    - [\[H-1\] Storing the password on-chain makes it visible to anyone and no longer private](#h-1-storing-the-password-on-chain-makes-it-visible-to-anyone-and-no-longer-private)
    - [\[H-2\] `PasswordStore::setPassword` has no access controls, meaning a non-owner could change the password](#h-2-passwordstoresetpassword-has-no-access-controls-meaning-a-non-owner-could-change-the-password)
  - [Informational](#informational)
    - [\[I-1\] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist, causing the natspec to be incorrect](#i-1-the-passwordstoregetpassword-natspec-indicates-a-parameter-that-doesnt-exist-causing-the-natspec-to-be-incorrect)
    - [\[I-2\] `PasswordStore::SetNetPassword()` event name is likely a typo and misleading](#i-2-passwordstoresetnetpassword-event-name-is-likely-a-typo-and-misleading)

# Protocol Summary

A smart contract application for storing a password. Users should be able to store a password and then retrieve it later. Others should not be able to access the password. 

# Disclaimer

The Lruquaf makes all effort to find as many vulnerabilities in the code in the given time period, but holds no responsibilities for the findings provided in this document. A security audit by the team is not an endorsement of the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

We use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details 
Here is the commit hash that is audited:
```
2e8f81e263b3a9d18fab4fb5c46805ffc10a9990
```

## Scope 
```
./src/
#-- PasswordStore.sol
```

## Roles
Owner: The user who can set the password and read the password.
Outsiders: No one else should be able to set or read the password.

# Executive Summary
This security audit was conducted to assess the correctness, safety, and resilience of the PasswordStore smart contract. The review followed a manual, methodical approach combined with automated tooling to ensure comprehensive coverage.

The audit process took place over 1 week, during which both static analysis and dynamic testing were performed.

Key steps included:

- Manual code review for logic, access control, and storage flaws

- Testing of business logic using Foundry (forge, cast)

- On-chain storage inspection using anvil and cast storage

- Markdown-based documentation and report generation

All findings are categorized based on severity and potential impact. Recommendations are provided to help improve the contract’s security posture and reliability. 

## Issues found
| Severity | Issues Found |
| -------- | ------------ |
| High     | 2            |
| Medium   | 0            |
| Low      | 0            |
| Info     | 2            |
| Total    | 4            |

# Findings

## High

### [H-1] Storing the password on-chain makes it visible to anyone and no longer private

**Description:** All data stored on chain is public and visible to anyone. The `PasswordStore::s_password` variable is intended to be hidden and only accessible by the owner through the `PasswordStore::getPassword` function.
​
I show one such method of reading any data off chain below.

**Impact:** Anyone is able to read the private password, severely breaking the functionality of the protocol.

**Proof of Concept:**

Create a locally running chain:
```bash
make anvil
```

Deploy the contract to the chain:
```bash
make deploy
```

Run the storage tool:
(We use 1 because that's the storage slot of `PasswordStore::s_password` in the contract.)

```bash
cast storage <ADDRESS_HERE> 1 --rpc-url http://127.0.0.1:8545
```

You'll get an output that looks like this:
```bash
0x6d7950617373776f726400000000000000000000000000000000000000000014
```

You can then parse that hex to a string with:
```bash
cast parse-bytes32-string 0x6d7950617373776f726400000000000000000000000000000000000000000014
```
And get an output of:

```bash
myPassword
```


**Recommended Mitigation:** Due to this, the overall architecture of the contract should be rethought. One could encrypt the password off-chain, and then store the encrypted password on-chain. This would require the user to remember another password off-chain to decrypt the stored password. However, you're also likely want to remove the view function as you wouldn't want the user to accidentally send a transaction with this decryption key.


### [H-2] `PasswordStore::setPassword` has no access controls, meaning a non-owner could change the password

**Description:** The `PasswordStore::setPassword` function is set to be an external function, however the purpose of the smart contract and function's natspec indicate that `This function allows only the owner to set a new password.`

```javascript
    /*
     * @notice This function allows only the owner to set a new password.
     * @param newPassword The new password to set.
     */
    function setPassword(string memory newPassword) external {
        // @audit - there are no access controls.
        s_password = newPassword;
        emit SetNetPassword();
    }
```
**Impact:** Anyone can set/change the stored password, severely breaking the contract's intended functionality.

**Proof of Concept:** Add the following to the `PasswordStore.t.sol` test file:

<details>
<summary>Code</summary>

```javascript
    function test_anyone_can_set_password(address randomAddress) public {
        vm.assume(randomAddress != owner);
        vm.startPrank(randomAddress);
        string memory expectedPassword = "myNewPassword";
        passwordStore.setPassword(expectedPassword);
        vm.startPrank(owner);
        string memory actualPassword = passwordStore.getPassword();
        assertEq(actualPassword, expectedPassword);
    }
```
</details>

**Recommended Mitigation:** Add an access control conditional to `PasswordStore::setPassword`.
​
```javascript
    if(msg.sender != s_owner){
        revert PasswordStore__NotOwner();
    }
```

## Informational

### [I-1] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist, causing the natspec to be incorrect

**Description:**
```javascript
    /*
     * @notice This allows only the owner to retrieve the password.
@>   * @param newPassword The new password to set.
     */
    function getPassword() external view returns (string memory) {}
```

The `PasswordStore::getPassword` function signature is `getPassword()` while the natspec says it should be `getPassword(string)`.

**Impact** The natspec is incorrect.

**Recommended Mitigation:** Remove the incorrect natspec line:
```diff
    /*
     * @notice This allows only the owner to retrieve the password.
-    * @param newPassword The new password to set.
     */
```

### [I-2] `PasswordStore::SetNetPassword()` event name is likely a typo and misleading

**Description:** 
The smart contract defines the following event:

```javascript
    event SetNetPassword();
```
The `Passwordstore::SetNetPassword()` appears to be a typo or misnaming.

**Impact:** This incorrect naming is confusing. It affects code readiness.

**Recommended Mitigation:** Rename the event to reflect its purpose clearly:

```diff
- event SetNetPassword();
+ event SetNewPassword();
```
