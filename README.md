# Keyline

> **A Project by W/ZE**  
> A password-security platform evolving into a secure, user-controlled password manager.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Keyline 1.0 — Password Lab](#keyline-10--password-lab)
3. [Keyline 2.0 — Password Manager](#keyline-20--password-manager)
4. [Keyline 2.1 — Local + Cloud Storage](#keyline-21--local--cloud-storage)
5. [Version Comparison](#version-comparison)
6. [The Evolution of Keyline](#the-evolution-of-keyline)

---

## Introduction

Keyline is a password-security project designed to help users understand password security, manage their credentials, and protect sensitive information.

The project started as a password-strength and hashing laboratory. Over time, it evolved into a password manager with encrypted storage, authentication, and security tools.

Its long-term goal is to provide users with a secure, simple, and flexible way to manage their passwords while maintaining control over where their data is stored.

---

## Keyline 1.0 — Password Lab

**Status:** Original Version

### Short Description

A password analysis and hashing tool that helps users understand password strength, security, entropy, and cryptographic hashing.

### Detailed Description

Keyline 1.0 was the original version of the project, designed as a standalone password-security laboratory.

It focused on educating users about password security through interactive tools and demonstrations.

### Main Features

- **Password Strength Checker:** Analyze password strength and identify potentially weak passwords.
- **Entropy Analysis:** Estimate password randomness and complexity.
- **Crack-Time Estimator:** Provide an educational estimate of how long a password might take to crack.
- **SHA-256 Hashing:** Generate SHA-256 hashes from user-provided text.
- **Hash Comparison:** Compare hashes and observe differences.
- **Salt Demonstration:** Understand how adding a salt changes password hashes.
- **Avalanche Effect:** Demonstrate how a small input change can produce a significantly different hash.

### Main Goal

Make password security easier to understand through practical, interactive demonstrations.

---

## Keyline 2.0 — Password Manager

**Status:** Implemented Starter Version

### Short Description

A cloud-based password manager that allows users to securely store, encrypt, organize, and manage their passwords while retaining the original Security Lab.

### Detailed Description

Keyline 2.0 transformed the project from a password-analysis website into a password-management application.

It introduced user authentication, a master password, encrypted vault storage, and tools for managing credentials.

### Main Features

#### 1. User Authentication
- Sign up and sign in using Supabase authentication.
- Individual user accounts.
- Account-based vault access.

#### 2. Master Password
- An additional password protecting the user's vault.
- Separate from the account login password.
- Used to derive the encryption key.

#### 3. Encrypted Password Vault
- AES-256-GCM encryption.
- Argon2id-based key derivation.
- Encryption performed in the browser before data is uploaded.
- Cloud storage through Supabase.

#### 4. Password Management
- Add new credentials.
- Edit existing credentials.
- Delete saved credentials.
- Search stored passwords.
- Copy credentials when needed.

#### 5. Password Generator
- Generate strong, random passwords.
- Create passwords suitable for different accounts.

#### 6. Security Lab
- Password-strength analysis.
- Entropy estimation.
- Educational crack-time estimation.
- SHA-256 hashing.
- Avalanche-effect demonstration.
- Salt demonstration.

#### 7. Additional Features
- Automatic vault locking.
- Encrypted vault backups.
- Settings and application information.

### Branding

The Settings → About section includes:

**A Project by W/ZE**

### Main Goal

Turn Keyline into a practical password manager without losing the educational security tools that made the original project unique.

---

## Keyline 2.1 — Local + Cloud Storage

**Status:** Planned

### Short Description

An upgraded password manager that allows users to choose whether their encrypted passwords are stored locally on their device or in the cloud.

### Detailed Description

Keyline 2.1 is planned to introduce user-controlled storage.

Instead of forcing everyone to use cloud storage, users will be able to choose the storage method that suits their needs.

### Main Features

#### 1. Storage Choice During Setup
Users can choose between:

- **Local Storage:** Keep the encrypted vault on their own device.
- **Cloud Storage:** Store the encrypted vault in the cloud and access it across supported devices.

#### 2. Local Vault
- Store encrypted passwords on the user's device.
- Work offline after setup.
- No cloud account required for local-only use.
- Protect stored data using the same encryption approach.

#### 3. Cloud Vault
- Store encrypted vault data using cloud infrastructure.
- Access the vault across supported devices.
- Synchronize changes through the cloud.
- Require an internet connection for cloud synchronization.

#### 4. Storage Preferences
- View the current storage method.
- Change storage preferences through Settings.
- Clearly identify whether the active vault is local or cloud-based.

#### 5. Safe Vault Migration
Allow users to move their vault between local and cloud storage.

Migration should:
- Require user confirmation.
- Preserve the original vault until migration succeeds.
- Verify that the destination vault has been saved correctly.
- Avoid silently deleting or overwriting existing data.

#### 6. Security and Encryption
Both storage options are intended to use:

- AES-256-GCM encryption.
- Argon2id key derivation.
- Browser-side encryption and decryption.

#### 7. Existing Features Retained
Keyline 2.1 will retain:
- Password management.
- Password generation.
- Security Lab.
- Hashing tools.
- Password-strength analysis.
- Encrypted backups.
- Automatic vault locking.
- W/ZE branding.

### Main Goal

Give users control over where their passwords are stored while maintaining strong encryption and a consistent user experience.

---

## Version Comparison

| Feature | Keyline 1.0 | Keyline 2.0 | Keyline 2.1 |
|---|:---:|:---:|:---:|
| Password analysis | Yes | Yes | Yes |
| Entropy analysis | Yes | Yes | Yes |
| Crack-time estimation | Yes | Yes | Yes |
| SHA-256 hashing | Yes | Yes | Yes |
| Salt demonstration | Yes | Yes | Yes |
| Avalanche effect | Yes | Yes | Yes |
| Password manager | No | Yes | Yes |
| User authentication | No | Yes | Yes |
| Master password | No | Yes | Yes |
| Encrypted vault | No | Yes | Yes |
| Password generator | No | Yes | Yes |
| Cloud storage | No | Yes | Yes |
| Local storage | No | No | Planned |
| Storage selection | No | No | Planned |
| Vault migration | No | No | Planned |
| Offline local access | No | No | Planned |
| Encrypted backups | No | Yes | Yes |

*Note: Keyline 2.0 refers to the implemented starter package. Keyline 2.1 features are planned and have not yet been released.*

---

## The Evolution of Keyline

Keyline has evolved through three major stages.

### 1.0 — Analyze

**Understand password security.**

The original version introduced password analysis, hashing, entropy, and interactive security demonstrations.

### 2.0 — Manage

**Store and manage passwords securely.**

The second version introduced user accounts, a master password, encrypted vaults, cloud storage, and password-management functionality.

### 2.1 — Choose

**Give users control over their storage.**

The planned version introduces local and cloud storage choices, allowing users to decide where their encrypted password vault lives.

### Evolution Summary

```text
KEYLINE 1.0
Password Security Lab
       |
       | From learning to managing
       v
KEYLINE 2.0
Encrypted Password Manager
       |
       | From cloud-only to user choice
       v
KEYLINE 2.1
Local + Cloud Password Manager
```

---

## Project Vision

Keyline aims to become more than just another password manager.

It combines password-security education with practical credential management, while giving users greater control over their data.

**The core idea behind Keyline:**

> Understand your security. Protect your credentials. Control your data.

---

**Keyline**  
*A Project by W/ZE*
