# Linux Boot Entry Manager (BootUtil)

A robust Bash CLI utility designed to manage system bootloader entries (compliant with the Boot Loader Specification). Developed as a project for the **Operating Systems (IOS)** course at **FIT VUT**.

## 🚀 Overview
This tool automates the manipulation of bootloader configuration files (`.conf`), allowing administrators to list, duplicate, modify, and manage default kernel entries without manually editing configuration files. It relies heavily on standard POSIX tools and regex for text processing.

## 🛠 Key Features

### 1. Entry Management
* **List Entries:** Filter boot entries by kernel version (`-k`) or title (`-t`). Supports sorting.
* **Smart Duplication:** Create new boot entries based on existing ones. Ideal for A/B testing kernel parameters.
    * *Example:* Duplicate current entry but switch the kernel path and add a debug flag.
* **Removal:** Safely remove outdated entries based on regex patterns.

### 2. Default Kernel Control
* **Show Default:** Instantly identify which kernel is currently set to boot.
* **Make Default:** Atomically switch the default boot entry by modifying the `vutfit_default` attribute.

### 3. Validation & Safety
* **Path Sanitization:** Ensures operations are restricted to the target boot directory.
* **Error Handling:** Validates file existence, permissions, and format before execution.

## 💻 Usage Guide

The script can be executed directly. By default, it operates in `/boot/loader/entries`, but the working directory can be overridden using `-b <dir>`.

### 1. Listing Entries (`list`)
Filter and sort boot entries based on metadata.

```bash
# List all entries
./bootutil list

# List entries where the kernel version matches regex "5.14.*"
./bootutil list -k "5.14.*"

# List entries where the title matches regex "Fedora"
./bootutil list -t "Fedora"

# Sort entries alphabetically by filename (-f) or by internal sort-key (-s)
./bootutil list -f
./bootutil list -s
```
### 2. Managing Defaults (show-default, make-default)
Identify and switch the active boot entry.
```bash
# Display the content of the current default entry file
./bootutil show-default

# Display only the path of the current default entry file
./bootutil show-default -f

# Set a specific configuration file as the new default
./bootutil make-default entry-name.conf
```
### 3. Duplicating & Modifying (duplicate)
Create new entries based on existing ones. If no source file is specified, the current default is used.
```bash
# Simple copy of the default entry to a timestamped file
./bootutil duplicate

# Copy a specific entry to a new destination
./bootutil duplicate old-entry.conf -d new-entry.conf

# Create a modified copy with a new title, kernel, and initrd
./bootutil duplicate -t "Experimental Kernel" -k "/boot/vmlinuz-exp" -i "/boot/initramfs-exp"

# Modify kernel parameters: Add (-a) "debug" and remove (-r) "quiet"
./bootutil duplicate -a "debug" -r "quiet"

# Create a copy and immediately set it as the default boot option
./bootutil duplicate --make-default
```
### 4. Removing Entries (remove)
Batch delete entries matching a title pattern.
```bash
# Remove all entries containing "Old-Kernel" in their title
./bootutil remove "Old-Kernel"
```
### 5. Global Options
```bash
# Run operations in a custom directory (e.g., for testing)
./bootutil -b /mnt/test_boot/entries list
```
## ⚠️ Academic Integrity Disclaimer
This repository contains the source code for a university project. It is published for **educational and portfolio purposes only**.
Current students of FIT VUT are strongly advised **not to copy** any part of this code for their own assignments, as it may violate academic integrity policies and result in disciplinary action.
