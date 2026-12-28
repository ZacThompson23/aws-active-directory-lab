# AWS Resource Naming and Tagging Standards

## Purpose
Standardized resource naming and tagging conventions make it easier to identify the purpose of individual AWS resources. Consistent naming and tagging also improve infrastructure management, troubleshooting, cost tracking, security auditing, automation, and resource cleanup.

## Resource Naming Convention

AWS resources will follow the naming convention `project-environment-resource`.

Example: `ad-lab-vpc`

- `ad`: Identifies the Active Directory project
- `lab`: Identifies the lab environment.
- `vpc`: Identifies the resource type, Virtual Private Cloud.
## Resource Naming Table

| Resource | Resource Name |
|----------|---------------|
| Virtual Private Cloud | ad-lab-vpc |
| Subnet | ad-lab-subnet |
| Internet Gateway | ad-lab-igw |
| Route Table | ad-lab-rt |
| Domain controller EC2 | ad-lab-dc01 |
| Member server EC2 | ad-lab-ws01 |
| Domain Controller Security Group | ad-lab-dc-sg |
| Member server security group | ad-lab-ws-sg |
| EC2 IAM Role | ad-lab-ec2-role |

## Tagging Standards
| Tag Key | Example Value | Purpose |
|---------|---------------|---------|
| Name | ad-lab-dc01 | Identifies the individual resource. |
| Project | Active-Directory-Lab | Identifies the project the resource belongs to. |
| Environment | Lab | Identifies what type of environment the resource belongs to. |
| Owner | Zac | Identifies the owner of the resource. |
| Role | Domain-Controller | Identifies the operational function of the resource. |

## Security and Cost Management Considerations

Sensitive information should never be included in resource names or tags because it may be exposed through management consoles, billing reports, and diagnostic logs, potentially resulting in unauthorized access or data exposure.

Consistent resource tagging supports cost management by allowing project-related expenses to be tracked through activated AWS cost allocation tags. Tags also simplify resource identification during infrastructure teardown. Removing unnecessary resources helps prevent unexpected charges from accruing.