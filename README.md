# IAM Role-Based Access Control (RBAC) Lab

## Project Overview

This project demonstrates a hybrid Identity and Access Management (IAM) implementation using Active Directory Domain Services (AD DS), Windows file-server permissions, and Microsoft Entra ID.

I created HR security groups in Active Directory, configured a shared folder for the Human Resources (HR) department, and applied role-based file permissions: the HR manager can modify files in the folder, while HR staff have read-only access. The on-premises directory was then synchronized with Microsoft Entra ID to extend identity management to the cloud.

The project shows how centralized identity management, group-based access control, and directory synchronization support least privilege.

## Objectives

- Configure Active Directory Domain Services for centralized identity management
- Create HR security groups in Active Directory
- Configure a shared folder for HR departmental resources
- Apply access permissions based on job responsibilities
- Grant the HR manager permission to modify files
- Restrict HR staff to read-only access
- Synchronize on-premises identities with Microsoft Entra ID
- Validate permissions and document the results

## Tools and Technologies

- Windows Server
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers
- Windows file sharing (SMB) and NTFS permissions
- Microsoft Entra ID
- Microsoft Entra directory synchronization
- Windows File Explorer for access testing

---

## Implementation

### 1. Active Directory Groups

I created security groups in Active Directory to manage access to HR resources. The groups give a central way to organize users and assign access according to their responsibilities.

<img width="1920" height="1012" alt="Security groups" src="https://github.com/user-attachments/assets/43bcdf51-5785-46db-98c6-23fec33342b5" />

*HR security groups in Active Directory Users and Computers.*

<img width="1920" height="1012" alt="Manager group members" src="https://github.com/user-attachments/assets/3a08604a-b192-4dc8-965f-96ee434aea51" />

*Members of the HR manager group.*

<img width="1920" height="1012" alt="HR group members" src="https://github.com/user-attachments/assets/e9ced0f4-5ef5-4a1b-b5cf-2da0af4550d1" />

*Members of the HR staff group.*

### 2. HR Shared Folder

I created a shared folder dedicated to the HR department as the central location for HR documents on the local network.

<img width="1920" height="1012" alt="HR shared folder" src="https://github.com/user-attachments/assets/a63cf345-721b-444e-8dee-18f0624cea2a" />

### 3. Role-Based Access Model

| User / Role | Access level | Allowed activities |
|---|---|---|
| HR Manager | Read and Modify | View, create, edit, and delete files |
| HR Staff | Read-only | View and open files |
| Unauthorized users | No access | Access denied |

Access was assigned according to job responsibilities to avoid unnecessary permissions and support the principle of least privilege.

### 4. Permission Configuration

I configured share and NTFS permissions on the HR folder. Effective access is the more restrictive combination of the SMB share permissions and the NTFS permissions, so both were set to match the access model above.

<img width="1920" height="1012" alt="HR folder permissions" src="https://github.com/user-attachments/assets/a7232392-1882-4dfd-99c9-1e3470af67c6" />

<img width="1920" height="1012" alt="HR folder permission entries" src="https://github.com/user-attachments/assets/4ea97c6c-3033-4d3f-a2a4-a5954e6b20ff" />

### 5. Microsoft Entra ID Synchronization

The on-premises users and groups were synchronized to Microsoft Entra ID, so the same identities can be used for cloud resources.

<img width="953" height="422" alt="Entra sync status" src="https://github.com/user-attachments/assets/e84fbcf8-f13e-45b6-956c-321da2e52349" />

<img width="948" height="434" alt="Entra sync configuration" src="https://github.com/user-attachments/assets/a703c139-52a7-457c-bb29-7d5c3c699f35" />

<img width="949" height="311" alt="Synchronized identities" src="https://github.com/user-attachments/assets/df468a33-e8dc-4c39-9d1e-323eb505d839" />

<img width="955" height="416" alt="Synchronized users in Entra ID" src="https://github.com/user-attachments/assets/1e32fd68-6a8c-4bf4-b428-bc6ba4021186" />

---

## Testing and Validation

| Test | Expected result |
|---|---|
| HR manager edits a file in the HR folder | Allowed |
| HR staff member opens a file | Allowed |
| HR staff member tries to edit or save a file | Denied |
| User outside the HR groups opens the folder | Denied |

<img width="1920" height="1012" alt="Manager test" src="https://github.com/user-attachments/assets/d3c96cb6-1f06-46ed-b49d-cf7b88f71dc0" />

*HR manager permission test.*

<img width="1920" height="1012" alt="HR user permission testing" src="https://github.com/user-attachments/assets/feba3617-3cb0-4389-9870-6856aa0b8cef" />

*HR staff permission test.*

---

## Skills Demonstrated

Active Directory administration · Security groups · RBAC · NTFS and share permissions · Least privilege · Hybrid identity · Microsoft Entra ID · Access testing

## Related Projects

This lab continues in my [Hybrid IAM, PIM & Sentinel Identity Monitoring Lab](https://github.com/Tigerlove101/Microsoft-Entra-ID-PIM-PAM-Hands-On-Lab), which adds delegated administration, Entra PIM just-in-time access, MFA, and Sentinel monitoring.
