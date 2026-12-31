# Day 23 — AWS (Cloud)

### Objectives:
- Enumerate IAM users, policies, and roles from the AWS Console
- Understand what IAM role assumption ("Switch Role") does and perform it
- Read objects out of an S3 bucket
- Use the Lambda console Test feature to run a function
### Commands

### Observations
- 

---
### What I learned

- An IAM user is an identity in an AWS account, something a real person can sign in as. Every user can have permissions attached directly or through a group.

- In the users list, click the entry matching the provided user. Open the Permissions tab, then expand the attached lab policy. Look for the sts:AssumeRole entry and note down the role name.

- A role is an identity with its own permissions, but no password or login of its own. Instead, its trust policy lists exactly who is allowed to "become" it: a user, another role, or an AWS service. That's the key difference from a user: a role always has to be handed to you by something that trusts you.

- Switch Role (the console version of sts:AssumeRole) temporarily swaps your active permissions for a role's, without logging out. Everything you do next happens as the role instead, until you switch back or the session expires.

- The S3 service stores files as objects inside buckets. If a role's permissions allow it, you can open a bucket in the console the same way you'd browse a folder, and download or preview any object inside it.

- 

<ins>**Advanced Commands**</ins>
1. ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
2. aws iam list-users
3. aws iam list-groups-for-user --user-name $ACCOUNT_ID
4. aws iam get-policy --policy-arn arn:aws:iam::$ACCOUNT_ID:policy/TempUserPolicy
5. aws iam get-policy-version --policy-arn arn:aws:iam::$ACCOUNT_ID:policy/TempUserPolicy --version-id v1
6. ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
7. aws iam list-roles --query "Roles[?starts_with(RoleName,'PowerPlant')].RoleName" --output table
8. aws iam get-role --role-name [REDACTED]


   




-----
### Things to revisit
- AWS IAM
