# Okta Identity & Access Management: Scoped Admins, Dynamic Groups, and App Governance

I designed and deployed a full IAM workflow in Okta that models real world access governance, least privilege, and application lifecycle controls.

## User profiles and attributes

I began by creating user profiles and enriching them with attributes such as *department* and *employmentType*.

![Okta user directory](images/01-users.png)

## Dynamic groups

Then implemented dynamic group rules to automatically place users into functional groups (Sales, HR, IT, and Contractors).

![Rule assigning Sales users to Sales_Team](images/02-dynamic-group-rule.png)

![Active group rules](images/03-dynamic-group-rules.png)

## Scoped administration

To demonstrate least privilege administration, I assigned Alice a Help Desk Administrator role that was restricted to managing only the Contractors group.

![Help Desk Administrator role scoped to one group](images/04-scoped-help-desk-admin.png)

I validated the RBAC model by logging in as Alice and confirming she could reset passwords, unlock accounts, and view profiles only for Contractor users while not being able to manage any other groups.

![Alice viewing a Contractor user](images/05-scoped-admin-view.png)

## Application assignments

I assigned applications to groups based on department and role, ensuring that users automatically received the correct access through Okta's dynamic group rules.

![Workday assigned to HR_Team](images/06-workday-hr-assignment.png)

![Office 365 assigned to Everyone](images/07-office365-everyone-assignment.png)

## Application governance

For application governance, I configured Salesforce as a test cloud application and assigned it exclusively to the Sales team. Maria could launch the app from Okta, but access was intentionally limited since no Salesforce tenant was configured.

![Maria launching Salesforce](images/08-salesforce-launch.png)

I verified that scoped admins and non-Sales users could not access the application, confirming proper separation of duties and least-privilege access boundaries.

![Henry's app dashboard, without Salesforce](images/09-non-sales-user-apps.png)

## Outcome

This project demonstrates how to implement secure access controls, dynamic provisioning, and delegated administration using Okta, aligning with zero trust principles and enterprise IAM best practices.
