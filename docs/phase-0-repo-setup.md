# Phase 0 — GitHub Repository Setup

## Project Goal
Build a hybrid Security Operations Center (SOC) home lab
using Splunk Enterprise and Microsoft Sentinel.

## What I Completed
- Installed Git for Windows.
- Configured Git username and email.
- Created a public GitHub repository.
- Cloned the repository to my computer.
- Created the project directory structure.
- Created a .gitignore file to prevent accidental uploads
  of credentials, virtual machine files and logs.
- Verified the GitHub remote connection.

## Project Directory Structure

- docs/
- screenshots/
- configs/sysmon/
- configs/splunk/
- detections/splunk/
- detections/sentinel/
- reports/

## Why This Matters
Git and GitHub provide version control and documentation
for the project. The repository will contain configurations,
detection rules, screenshots and incident reports.

## Hardware Information
- CPU: Pending
- RAM: Pending
- Virtualization: Pending
- Available storage: Pending

## Problems and Solutions
- Initial folder creation errors caused by incorrect
  folder names and spacing.
- Corrected the folder structure using mkdir -p.

## Current Status
GitHub repository created successfully.
Project folders created successfully.
.gitignore created and verified.

## Next Phase
Phase 1 — Install VirtualBox and create the isolated
SOC-LAB virtual network.
