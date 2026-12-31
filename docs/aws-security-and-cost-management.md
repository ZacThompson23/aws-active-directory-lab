# AWS Security and Cost Management

## Purpose

The purpose of this phase is to secure the AWS account and establish cost management controls before deploying cloud infrastructure.

This involves reviewing IAM identities, permissions, and access credentials to identify unnecessary privileges and reduce the attack surface. Security hardening measures include verifying multi-factor authentication (MFA) and deactivating unnecessary access keys to mitigate the risk of unauthorized access, malicious resource modification, and sensitive data exposure.

Cost monitoring and budget alerts are established to identify unexpected spending and minimize unnecessary expenses throughout the project.

## Root Account Security

The AWS root user is the original identity associated with an AWS account and has full administrative access to its resources, billing information, and IAM configuration.

Root user access should be strictly restricted and monitored because compromised root credentials could allow malicious actors to modify infrastructure, manipulate permissions, access sensitive data, and generate unauthorized expenses.

To assess root account security, I reviewed the existing security credentials and verified that two MFA devices were registered and no root access keys existed.

I confirmed that the root user's security configuration aligned with AWS security recommendations regarding MFA and root access keys.

## IAM User and Permissions Review

An IAM user is an identity within an AWS account that can be assigned permissions to access and manage AWS resources.

I reviewed an existing IAM user named `admin`, which is used for routine administrative operations to reduce the risk of root credential exposure and compromise.

I identified two permissions policies associated with the IAM user. The `AdministratorAccess` policy is inherited through membership in the `Admins` group, while the `IAMUserChangePassword` policy is attached directly to the user.

Group-based permission management simplifies administration by allowing permissions to be centrally managed and consistently applied across multiple users.

## Multi-Factor Authentication Recovery

I encountered an authentication issue while attempting to sign in to the IAM administrator account. Although the password was correct, authentication failed because the original MFA entry was no longer accessible in the authenticator application.

I resolved the issue by registering a new virtual MFA device through the AWS Management Console using the root user.

I verified successful authentication by signing in as the IAM administrator through an incognito browser session using the newly registered MFA device. Once authentication was confirmed, I removed the obsolete MFA registration to minimize the risk of account lockout during the recovery process.

## Access Key Audit

## AWS CloudTrail Investigation

## Billing Access Configuration

## AWS Budgets and Cost Monitoring

## Lessons Learned