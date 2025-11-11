# Exercise 12: Automate an Unattended Robot using Orchestrator

## Objective
To automate an unattended Robot process in UiPath using **Orchestrator**, allowing the workflow to execute without human intervention.

---

## Overview
An **unattended robot** runs processes independently on a virtual machine or physical computer, managed remotely through **UiPath Orchestrator**.  
This exercise demonstrates how to connect UiPath Studio, Orchestrator, and a Robot to automate and schedule processes.

---

## Step-by-Step Instructions

### 1. Create a Process in UiPath Studio
- Open **UiPath Studio**.
- Create a new **Process** (e.g., `UnattendedAutomation`).
- Build a simple workflow (e.g., display a message using **Message Box** or write to a log file).
- Save and publish the workflow to **Orchestrator**:
  - Go to **Home → Publish**.
  - Choose **Orchestrator Tenant Process Feed** as the destination.

---

### 2. Access Orchestrator
- Log in to **UiPath Orchestrator** (`https://cloud.uipath.com`).
- Navigate to your **Tenant** and open the **Orchestrator** service.

---

### 3. Create a Machine
- Go to **Management → Machines**.
- Click **Add Machine** → choose **Standard Machine**.
- Enter the machine name (same as your PC name in UiPath Assistant).
- Copy the **Machine Key** for later use.

---

### 4. Connect Robot to Orchestrator
- Open **UiPath Assistant** on your system.
- Click the **Orchestrator Settings** icon.
- Enter the **Orchestrator URL** and **Machine Key** obtained from Orchestrator.
- Click **Connect** to establish the connection.

---

### 5. Create an Environment and Robot
- In Orchestrator, navigate to **Management → Robots**.
- Click **Add Robot**:
  - Choose **Unattended** as the robot type.
  - Assign the Machine and a user account (Domain\Username).
- Create an **Environment** and add the Robot to it.

---

### 6. Create and Assign a Process
- Go to **Automation → Processes**.
- Click **Add Process** and select the published package (`UnattendedAutomation`).
- Assign the Environment and click **Create**.

---

### 7. Create and Schedule a Job
- Go to **Monitoring → Jobs** → **Start Job**.
- Select the **Process** and **Robot**, then click **Start**.
- For scheduling, go to **Triggers → Add Trigger** to run the job automatically at a specified time.

---

## Expected Output
- The unattended robot executes the workflow automatically, even without user login.
- The results (e.g., message box, log entry, or file update) confirm successful automation.

---

## Key Points
- **Unattended Robots** operate without manual initiation.
- **Orchestrator** manages deployment, scheduling, and monitoring.
- **Machine Key** ensures secure connection between UiPath Assistant and Orchestrator.

---

## Output

<img width="1919" height="1137" alt="Screenshot 2025-11-11 085706" src="https://github.com/user-attachments/assets/26413846-47d1-4404-a24f-79285661da43" />

## Result
An unattended robot was successfully configured and executed using **UiPath Orchestrator**, demonstrating end-to-end remote automation.

