# AWS Security and Cost Management

## Purpose

The purpose of this phase is to secure the AWS account and establish cost management controls before deploying cloud infrastructure.

This involves reviewing IAM identities, permissions, and access credentials to identify unnecessary privileges and reduce the attack surface. Security hardening measures include verifying multi-factor authentication (MFA) and deactivating unnecessary access keys to mitigate the risk of unauthorized access, malicious resource modification, and sensitive data exposure.

Cost monitoring and budget alerts are established to identify unexpected spending and minimize unnecessary expenses throughout the project.

## AWS Root User Security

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

I encountered an authentication issue while attempting to sign in to the IAM administrator account. Although the password was correct, authentication failed because the original MFA device was still registered in AWS IAM, but its corresponding entry was no longer available in my authenticator application.

I resolved the issue by registering a new virtual MFA device through the AWS Management Console using the root user.

To minimize the risk of account lockout, I verified successful authentication with the newly registered MFA device through an incognito browser session before removing the obsolete MFA registration.

Once authentication was confirmed, I removed the obsolete registration to reduce the attack surface and maintain accurate credential management.

## Access Key Audit

I conducted an audit of existing AWS access keys. AWS access keys consist of an access key ID and a secret access key, which are used to authenticate programmatic requests to AWS APIs through command-line tools, applications, and automation scripts.

During the audit, I identified an active access key associated with the IAM administrator user. Because this user had administrative privileges, anyone possessing both components of the access key could potentially perform unauthorized administrative operations.

This presented a significant security risk because MFA configured for console authentication does not automatically protect programmatic access through long-term access keys.

## AWS CloudTrail Investigation

AWS CloudTrail is an auditing service that records AWS account activity and API operations for security monitoring, troubleshooting, and compliance purposes.

I investigated the existing IAM administrator access key to determine whether any applications, scripts, or services depended on it before performing remediation.

Using CloudTrail Event history in the us-east-1 Region, I selected the AWS access key lookup attribute and filtered events using the associated access key ID.

The investigation returned no matching events. However, the 90-day management event history limitation prevented me from conclusively determining whether the access key was still in use.

I deactivated the access key instead of permanently deleting it to reduce the attack surface while preserving the ability to reactivate it if an unexpected dependency was discovered.

## Billing Access Configuration

I encountered an authorization issue when attempting to access the AWS Billing and Cost Management console using the IAM administrator account.

Despite having the AdministratorAccess policy, access was denied because IAM access to billing information was disabled at the AWS account level.

I resolved the issue by signing in as the root user and enabling IAM user and role access to billing information through the account settings.

I verified the resolution by accessing the AWS Billing and Cost Management console through the IAM administrator account and successfully reviewing the current billing charges.

## AWS Budgets and Cost Monitoring

I reviewed existing AWS charges before deploying infrastructure to establish a spending baseline and identify any unexpected expenses. The initial billing assessment revealed $0.00 in charges for the current billing period.

I verified an existing account-wide monthly budget of $25 with email notifications configured at spending thresholds of $10, $20, and $25. I also added a $5 notification threshold to provide an earlier warning of resource consumption.

I established a project spending target of $20 to maintain cost efficiency throughout the lab.

Multiple notification thresholds allow for proactive cost monitoring and timely corrective action. Budget notifications alone do not automatically stop resources or prevent additional charges from accruing.


## Lessons Learned

Throughout this phase, I strengthened my understanding of authentication and authorization by troubleshooting IAM sign-in and billing access issues.

I learned the importance of restricting root user access, securing administrative identities, and applying the principle of least privilege to minimize security risks.

Recovering MFA access reinforced the importance of validating replacement authentication methods before removing existing configurations to prevent account lockout.

Auditing administrative access keys demonstrated the importance of investigating potential dependencies and implementing reversible changes to minimize operational disruptions.

I gained practical experience using AWS CloudTrail to investigate account activity and learned how audit logs support security monitoring, troubleshooting, and incident response.

Finally, I learned the importance of establishing spending baselines, configuring budget alerts, and proactively monitoring cloud expenses to reduce unnecessary costs.