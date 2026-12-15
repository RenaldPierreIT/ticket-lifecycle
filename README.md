<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<div align="center">
<h1>Ticket Lifecycle: Intake Through Resolution</h1>
</div>

This tutorial outlines the lifecycle of a ticket from intake to resolution within the open-source help desk ticketing system osTicket.
<br>

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake
- Assignment and Communication
- Working the Issue
- Resolution

<h2>Lifecycle Stages</h2>

<div align="center">
<h3>Scenario 1: Mobile Banking Portal is Down</h3>
</div>

**As an End-User (Karen)**
1. Navigated to the end user's support ticketing page: [Support Center](http://localhost/osTicket)
2. Created a new ticket with the following details:

- **Subject**: Mobile Banking Portal is Down
- **Details**: (Briefly describe the problem)
 
> [!NOTE]
> This constitutes a high-impact outage affecting multiple users and requiring immediate escalation.

<img width="1881" height="1077" alt="Pic" src="https://github.com/user-attachments/assets/9adf64c5-5704-456b-9a27-a3b09c79b818" />

<img width="1881" height="1478" alt="Pic1" src="https://github.com/user-attachments/assets/c4faea71-bf6d-494a-b4c0-c98c450fd5ed" />

<img width="1881" height="1077" alt="Pic2" src="https://github.com/user-attachments/assets/58c75250-052c-4dd0-bd2a-cd2ddb921249" />

<br>
<br>

**As a Help Desk Agent (John) - Ticket Triage**
1. Navigated to the Admin/Analyst Login Page: [Admin Login](http://localhost/osTicket/scp/login.php)
2. Log in as "John"
3. Expand the newly created ticket to review its properties:
   - **Priority**
   - **Department**
   - **Assigned To**
   - **SLA Plan**

<img width="1882" height="931" alt="Pic3" src="https://github.com/user-attachments/assets/66d678b5-f3ee-4e97-b53f-919a8b62fd53" />

<br>
<br>

Observed that John has permission to view the ticket and add internal notes only.

<img width="946" height="436" alt="Screenshot 2026-02-27 213429" src="https://github.com/user-attachments/assets/ff1fe950-2759-4482-a9c5-c3369dcfef9c" />

<br>
<br>

**Set the ticket properties as follows**:
  - Priority → Sev-A (1 hour SLA)
  - Department → Online Banking Department

> [!IMPORTANT]
>- Sev-A is reserved for critical outages that significantly impact business operations.
>- Assigning the ticket to the appropriate department ensures that the issue is handled by the correct team.

<img width="640" height="260" alt="Screenshot 2026-02-27 212127" src="https://github.com/user-attachments/assets/36a84d49-3736-4a8e-856e-94215669488e" />
<img width="622" height="218" alt="Screenshot 2026-03-01 181306" src="https://github.com/user-attachments/assets/715bb78b-698c-4ba9-ab10-18d8b3be2d65" />

<br>
<br>

**Access Control Observation** 

After the ticket is reassigned to a different department, the original agent may lose access because osTicket uses department-based access controls. This means agents can only manage tickets assigned to departments they are authorized to access.

**As a Help Desk Agent (Jane) - Resolution**
1. Log in as "Jane."
2. Investigate and troubleshoot the issue
3. Provide updates to the user
4. Resolve and close the ticket

**Purpose**: Demonstrates the successful completion of the ticket lifecycle, including user communication, issue resolution, and ticket closure.

<img width="1881" height="931" alt="Pic4" src="https://github.com/user-attachments/assets/3ea75956-0ab3-4049-b331-560d7138e10e" />

<br>
<br>

The ticket was escalated to the SysAdmins team, which identified the root cause as a configuration issue that caused the online banking system to go down. After restarting the server, the service was successfully restored, allowing the workflow to resume.

<img width="971" height="268" alt="Screenshot 2026-02-27 220141" src="https://github.com/user-attachments/assets/fe362cf6-6018-4559-936b-90f90af81e9c" />

<br>
<br>

The fix was confirmed with the user, and the ticket was subsequently marked as resolved and closed.

<img width="805" height="324" alt="Screenshot 2026-02-27 220431" src="https://github.com/user-attachments/assets/5ac9b35d-5bfb-4bad-9c7a-06cd372b6143" />

<div align="center">
<h3>Scenario 2: Accounting Department – Adobe Upgrade Required (Application Not Working)</h3>
</div>

**As an End-User (Ken)**
1. Navigate to the end user's support ticketing page: [Support Center](http://localhost/osTicket)
2. Create a new ticket with the following details:
  - **Subject**: Adobe not opening invoices
  - **Details**: (Briefly describe the problem)

<img width="833" height="968" alt="Screenshot 2026-02-27 223047" src="https://github.com/user-attachments/assets/8cbea6f2-9e21-4b4c-b190-4f4163c254da" />

<br>

**As a Help Desk Agent (John)**
- Navigate to the Admin/Analyst Login Page: [Admin Login](http://localhost/osTicket/scp/login.php)
- Log in as "John."
- Expand the newly created ticket to review its properties:
  - **Priority**
  - **Department**
  - **Assigned To**
  - **SLA Plan**
 
<img width="1882" height="931" alt="Pic3 - John" src="https://github.com/user-attachments/assets/52c49a66-89ec-4022-829c-335cbc90678f" />

<img width="950" height="584" alt="Screenshot 2026-02-27 223255" src="https://github.com/user-attachments/assets/5c1c07ff-278b-416a-aefd-ab80735a1841" />

<br>
<br>

**Set the ticket properties as follows**:
- Priority → Sev-B (4 hours SLA)
- Department → Support Department

Adjusted the Service Level Agreement (SLA) to Sev-B based on the ticket's business impact. This ensures the issue is appropriately prioritized and addressed within the defined response and resolution timeframes.

<img width="801" height="398" alt="Screenshot 2026-02-27 223530" src="https://github.com/user-attachments/assets/12c374b0-fff5-4f37-93f5-0956ac357741" />

<br>
<br>

Acknowledged the user's issue and provided a preliminary assessment. Identified that the problem may be related to an outdated version of Adobe Acrobat and communicated the plan to verify the current version and perform the necessary update. Clear expectations were established to ensure accountability and reliability.

<img width="955" height="634" alt="Screenshot 2026-02-27 223804" src="https://github.com/user-attachments/assets/237711b3-8864-4e35-86df-9d4e2ab823a1" />

<br>

Once the issue was resolved, we confirmed that Adobe Acrobat had been successfully updated and tested. The end user was asked to verify its functionality to ensure the issue was fully resolved.

<img width="946" height="619" alt="Screenshot 2026-02-27 223852" src="https://github.com/user-attachments/assets/41f89637-2e96-4acf-b6a0-15d6d5e3609e" />

<br>

The ticket has been marked as resolved and is now officially closed.

<img width="803" height="316" alt="Screenshot 2026-02-27 224103" src="https://github.com/user-attachments/assets/1c62d1a2-82cd-4718-8bd4-04129c63c12a" />

<div align="center">
<h3>Scenario 3: CFO’s Laptop Will No Longer Power On</h3>
</div>

**As an End-User**
1. Navigated to the end user's support ticketing page: [Support Center](http://localhost/osTicket)
2. Create a new ticket with the following details:
  - **Subject**: CFO’s Laptop Will No Longer Turn On
  - **Details**: (Briefly describe the problem)

<img width="803" height="960" alt="Screenshot 2026-03-01 172716" src="https://github.com/user-attachments/assets/19b2d4ab-c6ca-452f-a7c6-8af68fab8c1e" />

<br>
<br>

**As a Help Desk Agent (John)**
1. Navigated to the Admin/Analyst Login Page: [Admin Login](http://localhost/osTicket/scp/login.php)
2. Log in as "John"
3. Expand the newly created ticket to review its properties:
    - **Priority**
    - **Department**
    - **Assigned To**
    - **SLA Plan**

 **Set the ticket properties as follows**:
  - **Priority** → Sev-B (or Sev-A depending on urgency)
  - **Department** → Support Department

**Reason**: Although the issue affects only one device, it belongs to a senior executive, making it potentially business-critical and requiring priority attention.

<img width="948" height="284" alt="Screenshot 2026-03-01 172814" src="https://github.com/user-attachments/assets/e924a27b-1fb6-47f0-a0e9-9984c6cd0551" />

<br>
<br>

The ticket's SLA was updated to Sev-B after a temporary replacement device was issued. This reflected the reduced business impact, as operations had been restored and no active outage remained.

<img width="909" height="443" alt="Screenshot 2026-03-01 173132" src="https://github.com/user-attachments/assets/2dceaaa1-469b-4cd1-8b72-ab2711716c8c" />

<br>
<br>

The help desk acknowledged the issue and communicated its urgency, recognizing the importance of the user's access to financial reports. The user was assured that troubleshooting was actively in progress.

<img width="982" height="431" alt="Screenshot 2026-03-01 173459" src="https://github.com/user-attachments/assets/028292b1-a61d-421c-8338-e0a25562e2c5" />

<br>
<br>

Performed power-related troubleshooting and determined that the device had experienced a hardware failure. A temporary replacement laptop was issued to restore business operations while the original device was sent for further diagnostics and repair.

<img width="960" height="781" alt="Screenshot 2026-03-01 175356" src="https://github.com/user-attachments/assets/dc09ccbe-9407-4a50-b033-fe6dce9dcc2b" />

<br>

The ticket is ready for closure after restoring the user's access and ensuring business continuity.

<img width="657" height="235" alt="Screenshot 2026-03-01 175625" src="https://github.com/user-attachments/assets/bcb9d58f-58de-4167-b7e1-7e82a5a86d87" />

<br>
<br>
This officially concludes the osTicket tutorial. 

<h2>Purpose</h2>

This repository demonstrates the lifecycle of a support ticket within the osTicket help desk system, highlighting how technical issues are managed in a structured IT support environment.

The project walks through the complete ticket management workflow, including ticket creation, categorization, assignment to support agents, communication with end users, troubleshooting, and final resolution.

This osTicket project serves as a hands-on learning exercise designed to simulate real-world help desk operations and provide practical experience with ticket management processes commonly used in IT support and infrastructure environments.
