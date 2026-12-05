# Introduction

## What is Auto Scaling (AS)

Auto Scaling is a service that automatically adjusts computing resources. It can automatically adjust the number of elastic computing instances based on business needs and policies, ensuring you have the right amount of computing resources to meet business requirements. Through Auto Scaling, you can dynamically adjust resources based on business load, reducing operational costs while ensuring service quality.

Auto Scaling supports automatic scaling based on multiple metrics, including CPU utilization, memory usage, bandwidth, etc., and is suitable for various scenarios such as website services, big data analysis, and gaming services. It provides intelligent resource scheduling and balancing capabilities, supports cross-availability zone deployment, and can seamlessly integrate with ELB to achieve traffic distribution and instance health checks.

## Best Practices Overview

This section provides best practice examples for using Terraform to automatically deploy and manage Huawei Cloud Auto Scaling (AS), helping you understand how to efficiently manage cloud Auto Scaling resources using Infrastructure as Code (IaC).

Through the best practices in this section, you can learn the main deployment processes for Auto Scaling resources. These best practices will help you quickly get started with automated Auto Scaling deployment and lay a solid foundation for subsequent scaling group, scaling policy management, and operation work.

## Best Practices List

This section contains the following best practices:

* [Deploy Alarm Policy](alarm_policy.md) - Introduces how to use Terraform to automatically deploy alarm policies, including the creation of VPC network, security groups, key pairs, AS configuration, AS group, SMN topic, CES alarm rules, and alarm policies.
* [Deploy Bandwidth Policy](bandwidth_policy.md) - Introduces how to use Terraform to automatically deploy a bandwidth policy, including the creation of a shared bandwidth, a CES alarm rule, and an AS bandwidth policy.
* [Deploy Planned Task](plan_task.md) - Introduces how to use Terraform to automatically deploy a planned task, including the creation of VPC network, subnet, security group, key pair, scaling configuration, scaling group, and the scheduled policy of the planned task.
* [Deploy Scaling Configuration](scaling_configuration.md) - Introduces how to use Terraform to automatically deploy a scaling configuration, including the creation of security groups, key pairs, and scaling configuration.
* [Deploy Scaling Group](scaling_group.md) - Introduces how to use Terraform to automatically deploy a scaling group, including querying availability zones, instance flavors, and images, as well as creating security groups, key pairs, AS configuration, VPC network, and scaling group.
* [Deploy Scaling Notification](scaling_notification.md) - Introduces how to use Terraform to automatically deploy a scaling notification, including the creation of VPC network, subnet, security group, key pair, SMN topic, AS configuration, AS group, and scaling notification.

## Reference Materials

- [Huawei Cloud Auto Scaling Product Documentation](https://support.huaweicloud.com/as/index.html)
- [Terraform Official Documentation](https://www.terraform.io/docs/index.html)
