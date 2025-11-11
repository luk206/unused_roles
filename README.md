# IAM Role Cleanup Workflow

This repository contains a GitHub Actions workflow to identify, back up, and delete **inactive IAM roles** in AWS securely, with an optional manual approval step before deletion.

---

## 🔹 Features

1. **Inactive Role Identification**  
   - Evaluates IAM roles based on `LastUsedDate` and recent CloudTrail events.  
   - Filters roles that have not had activity in the last X days (configurable).  

2. **Automatic Backup**  
   - Saves the configuration of inactive roles to an S3 bucket.  
   - Includes attached and inline policies.  

3. **Manual Approval**  
   - Requires approval via `workflow_dispatch` before deleting any roles.  

4. **Safe Deletion**  
   - Only deletes roles that have been reviewed and approved manually.  

---

## 🔹 Configuration

### Prerequisites

- AWS CLI configured with sufficient permissions to:
  - `iam:ListRoles`, `iam:GetRole`, `iam:DeleteRole`
  - `iam:ListAttachedRolePolicies`, `iam:ListRolePolicies`
  - `s3:PutObject` on the backup bucket  
- GitHub Secrets configured:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
- S3 bucket for storing role backups.

---

### Parameters

- **INACTIVITY_DAYS**: Number of days without activity to consider a role inactive.  
- **BACKUP_BUCKET**: Name of the S3 bucket where role configurations will be stored.  
- **approve_delete**: Input for `workflow_dispatch`. Must be `true` to approve deletion of roles.  

---

## 🔹 Usage

1. Go to the **Actions** tab of the repository.  
2. Select the workflow `IAM Role Cleanup`.  
3. Click **Run workflow**.  
4. Set the input:
   - `approve_delete`: `true` if you want the workflow to delete the roles after backup.  
5. Click **Run workflow**.

> ⚠️ If `approve_delete` is set to `false`, the workflow will only identify and back up roles, without deleting them.  

---

## 🔹 Security Considerations

- The workflow ensures security by:
  - Backing up each role before deletion.  
  - Requiring manual approval before any role is deleted.  
- It is recommended to review the backups in S3 before approving deletion.  

---

## 🔹 Possible Improvements

- Add an automatic **grace period** before deletion.  
- Send notifications via Slack or Email before deletion.  
- Use AWS tags to filter only specific roles for cleanup.  
