## Microsoft Entra ID – IAM Lab

### 1. User provisioning and security groups

I created four test accounts and organized users into HR, Finance, Sales and IT security groups.

![Four security groups with assigned membership](screenshots/01-security-groups.png)

### 2. Role-based access control (RBAC)

I assigned Oliver Jensen the built-in Helpdesk Administrator role directly at the directory level.

![Oliver’s direct role assignment](screenshots/02-oliver-role.png)

### 3. Access control testing

On Emma Nielsen’s profile, **Add assignments** was disabled for Oliver. The Global Administrator could open the role picker. I left Emma’s roles unchanged.

| Helpdesk Administrator | Global Administrator |
| --- | --- |
| ![Disabled role assignment](screenshots/03-helpdesk-view.png) | ![Available directory roles](screenshots/04-global-admin-view.png) |

### 4. Audit log investigation

I traced the successful **Add member to role** event to Oliver and verified the role name in **Modified Properties**.

![Successful role assignment event](screenshots/05-audit-event.png)

![Helpdesk Administrator recorded as the new value](screenshots/06-role-change.png)
