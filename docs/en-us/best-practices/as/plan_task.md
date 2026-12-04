# Deploy Planned Task

## Application Scenario

Auto Scaling (AS) is a service provided by Huawei Cloud that automatically adjusts computing resources. It can automatically adjust the number of elastic computing instances based on business requirements and policies. In real-world business scenarios, in addition to dynamic scaling based on monitoring metrics, it is often necessary to pre-adjust the number of instances in a scaling group at fixed time points (such as before daily business peaks or weekly promotions) to ensure service capacity during peak periods while avoiding resource waste during off-peak periods.

This best practice will introduce how to use Terraform to automatically deploy an Auto Scaling planned task, including the creation of a VPC network, subnet, security group, key pair, scaling configuration, scaling group, and planned task, so that the number of instances in the scaling group can be adjusted on schedule through a scheduled policy.

## Related Resources/Data Sources

This best practice involves the following main resources and data sources:

### Data Sources

- [Availability Zones (data.huaweicloud_availability_zones)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/availability_zones)
- [Compute Flavors (data.huaweicloud_compute_flavors)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/compute_flavors)
- [Images (data.huaweicloud_images_images)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/images_images)

### Resources

- [Virtual Private Cloud (huaweicloud_vpc)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc)
- [Subnet (huaweicloud_vpc_subnet)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc_subnet)
- [Security Group (huaweicloud_networking_secgroup)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/networking_secgroup)
- [Key Pair (huaweicloud_kps_keypair)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/kps_keypair)
- [Scaling Configuration (huaweicloud_as_configuration)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_configuration)
- [Scaling Group (huaweicloud_as_group)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_group)
- [Planned Task (huaweicloud_as_planned_task)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_planned_task)

### Resource/Data Source Dependencies

```
data.huaweicloud_availability_zones
    └── data.huaweicloud_compute_flavors
        └── data.huaweicloud_images_images
            └── huaweicloud_as_configuration

data.huaweicloud_availability_zones
    └── huaweicloud_vpc
        └── huaweicloud_vpc_subnet
            └── huaweicloud_as_group

huaweicloud_networking_secgroup
    └── huaweicloud_as_group

huaweicloud_kps_keypair
    └── huaweicloud_as_configuration

huaweicloud_as_configuration
    └── huaweicloud_as_group
        └── huaweicloud_as_planned_task
```

## Operation Steps

### 1. Script Preparation

Prepare a TF file (such as main.tf) in the specified workspace for writing the current best practice script. Ensure that it (or other TF files in the same directory) contains the provider version declaration and Huawei Cloud authentication information required for deploying resources.
For configuration introduction, refer to the article [Preparation Before Deploying Huawei Cloud Resources](../../introductions/prepare_before_deploy.md).

### 2. Query Availability Zones, Compute Flavors, and Images

Add the following script to the TF file (such as main.tf) to query the availability zones, compute flavors, and images required by the scaling configuration:

```hcl
# Query availability zones, compute flavors, and images in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "instance_flavor_id" {
  description = "The flavor ID of the AS instance"
  type        = string
  default     = ""
}

variable "instance_flavor_performance_type" {
  description = "The performance type of the AS instance flavor"
  type        = string
  default     = "normal"
}

variable "instance_flavor_cpu_core_count" {
  description = "The CPU core count of the AS instance flavor"
  type        = number
  default     = 2
}

variable "instance_flavor_memory_size" {
  description = "The memory size of the AS instance flavor"
  type        = number
  default     = 4
}

variable "instance_image_id" {
  description = "The image ID of the AS instance"
  type        = string
  default     = ""
}

variable "image_visibility" {
  description = "The visibility of the image"
  type        = string
  default     = "public"
}

variable "image_os" {
  description = "The image OS type"
  type        = string
  default     = "Ubuntu"
}

data "huaweicloud_availability_zones" "test" {}

data "huaweicloud_compute_flavors" "test" {
  count = var.instance_flavor_id == "" ? 1 : 0

  availability_zone = try(data.huaweicloud_availability_zones.test.names[0], null)
  performance_type  = var.instance_flavor_performance_type
  cpu_core_count    = var.instance_flavor_cpu_core_count
  memory_size       = var.instance_flavor_memory_size
}

data "huaweicloud_images_images" "test" {
  count = var.instance_image_id == "" ? 1 : 0

  flavor_id  = var.instance_flavor_id != "" ? var.instance_flavor_id : try(data.huaweicloud_compute_flavors.test[0].ids[0], null)
  visibility = var.image_visibility
  os         = var.image_os
}
```

**Parameter Description**:
- **instance_flavor_id**: The flavor ID of the AS instance. If empty, it is automatically obtained through the flavor query data source
- **instance_flavor_performance_type**: The performance type of the AS instance flavor, assigned by referencing the input variable instance_flavor_performance_type
- **instance_flavor_cpu_core_count**: The CPU core count of the AS instance flavor, assigned by referencing the input variable instance_flavor_cpu_core_count
- **instance_flavor_memory_size**: The memory size of the AS instance flavor, assigned by referencing the input variable instance_flavor_memory_size
- **instance_image_id**: The image ID of the AS instance. If empty, it is automatically obtained through the image query data source
- **image_visibility**: The visibility of the image, assigned by referencing the input variable image_visibility
- **image_os**: The OS type of the image, assigned by referencing the input variable image_os

### 3. Create a VPC and Subnet

Add the following script to the TF file (such as main.tf) to create a VPC and subnet:

```hcl
# Create a VPC and subnet in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "vpc_name" {
  description = "The name of the VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "The CIDR block of the VPC"
  type        = string
  default     = "192.168.0.0/16"
}

variable "subnet_name" {
  description = "The name of the subnet"
  type        = string
}

variable "subnet_cidr" {
  description = "The CIDR block of the subnet"
  type        = string
  default     = ""
}

variable "subnet_gateway_ip" {
  description = "The gateway IP of the subnet"
  type        = string
  default     = ""
}

resource "huaweicloud_vpc" "test" {
  name = var.vpc_name
  cidr = var.vpc_cidr
}

resource "huaweicloud_vpc_subnet" "test" {
  vpc_id     = huaweicloud_vpc.test.id
  name       = var.subnet_name
  cidr       = var.subnet_cidr != "" ? var.subnet_cidr : cidrsubnet(huaweicloud_vpc.test.cidr, 8, 0)
  gateway_ip = var.subnet_gateway_ip != "" ? var.subnet_gateway_ip : cidrhost(cidrsubnet(huaweicloud_vpc.test.cidr, 8, 0), 1)
}
```

**Parameter Description**:
- **name**: The names of the VPC and subnet, assigned by referencing the input variables vpc_name and subnet_name
- **cidr**: The CIDR blocks of the VPC and subnet, assigned by referencing the input variables vpc_cidr and subnet_cidr. If the subnet CIDR is empty, it is automatically divided from the VPC CIDR
- **gateway_ip**: The gateway IP of the subnet, assigned by referencing the input variable subnet_gateway_ip. If empty, the first address of the subnet CIDR is used

### 4. Create a Security Group and Key Pair

Add the following script to the TF file (such as main.tf) to create a security group and key pair:

```hcl
# Create a security group and key pair in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "security_group_name" {
  description = "The name of the security group"
  type        = string
}

variable "keypair_name" {
  description = "The name of the key pair that is used to access the AS instance"
  type        = string
}

variable "keypair_public_key" {
  description = "The public key of the key pair that is used to access the AS instance"
  type        = string
  default     = ""
}

resource "huaweicloud_networking_secgroup" "test" {
  name                 = var.security_group_name
  delete_default_rules = true
}

resource "huaweicloud_kps_keypair" "test" {
  name       = var.keypair_name
  public_key = var.keypair_public_key != "" ? var.keypair_public_key : null
}
```

**Parameter Description**:
- **name**: The names of the security group and key pair, assigned by referencing the input variables security_group_name and keypair_name
- **delete_default_rules**: Whether to delete the default rules of the security group. Set to true so that rules can be customized as needed
- **public_key**: The public key of the key pair, assigned by referencing the input variable keypair_public_key. If empty, the key pair is automatically generated by the system

### 5. Create a Scaling Configuration

Add the following script to the TF file (such as main.tf) to create a scaling configuration:

```hcl
# Create a scaling configuration in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "configuration_name" {
  description = "The name of the AS configuration"
  type        = string
}

variable "disk_configurations" {
  description = "The disk configurations for the AS instance"
  type        = list(object({
    disk_type   = string
    volume_type = string
    volume_size = number
  }))

  nullable = false
}

resource "huaweicloud_as_configuration" "test" {
  scaling_configuration_name = var.configuration_name

  instance_config {
    image    = var.instance_image_id != "" ? var.instance_image_id : try(data.huaweicloud_images_images.test[0].images[0].id, null)
    flavor   = var.instance_flavor_id != "" ? var.instance_flavor_id : try(data.huaweicloud_compute_flavors.test[0].flavors[0].id, null)
    key_name = huaweicloud_kps_keypair.test.id

    dynamic "disk" {
      for_each = var.disk_configurations

      content {
        disk_type   = disk.value.disk_type
        volume_type = disk.value.volume_type
        size        = disk.value.volume_size
      }
    }
  }
}
```

**Parameter Description**:
- **scaling_configuration_name**: The name of the scaling configuration, assigned by referencing the input variable configuration_name
- **image**: The image ID of the AS instance. The input variable instance_image_id takes precedence; if empty, the result of the image query data source is used
- **flavor**: The flavor ID of the AS instance. The input variable instance_flavor_id takes precedence; if empty, the result of the flavor query data source is used
- **key_name**: The name of the key pair used by the AS instance, assigned by referencing the ID of the key pair resource
- **disk**: The disk configurations of the AS instance, assigned by referencing the input variable disk_configurations. It must contain exactly one system disk (disk_type is SYS)

### 6. Create a Scaling Group

Add the following script to the TF file (such as main.tf) to create a scaling group:

```hcl
# Create a scaling group in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "group_name" {
  description = "The name of the AS group"
  type        = string
}

variable "desire_instance_number" {
  description = "The desired number of scaling instances in the AS group"
  type        = number
  default     = 1
}

variable "min_instance_number" {
  description = "The minimum number of scaling instances in the AS group"
  type        = number
  default     = 0
}

variable "max_instance_number" {
  description = "The maximum number of scaling instances in the AS group"
  type        = number
  default     = 5
}

variable "is_delete_publicip" {
  description = "Whether to delete the public IP address of the scaling instances when the AS group is deleted"
  type        = bool
  default     = true
}

variable "is_delete_instances" {
  description = "Whether to delete the scaling instances when the AS group is deleted"
  type        = bool
  default     = true
}

variable "group_cool_down_time" {
  description = "The cooling duration in seconds"
  type        = number
  default     = 300
}

variable "group_description" {
  description = "The description of the AS group"
  type        = string
  default     = ""
}

variable "enterprise_project_id" {
  description = "The enterprise project ID"
  type        = string
  default     = null
}

variable "group_tags" {
  description = "The tags of the AS group"
  type        = map(string)
  default     = {}
}

resource "huaweicloud_as_group" "test" {
  scaling_configuration_id = huaweicloud_as_configuration.test.id
  vpc_id                   = huaweicloud_vpc.test.id
  scaling_group_name       = var.group_name
  desire_instance_number   = var.desire_instance_number
  min_instance_number      = var.min_instance_number
  max_instance_number      = var.max_instance_number
  delete_publicip          = var.is_delete_publicip
  delete_instances         = var.is_delete_instances ? "yes" : "no"
  cool_down_time           = var.group_cool_down_time
  description              = var.group_description
  enterprise_project_id    = var.enterprise_project_id
  tags                     = var.group_tags

  networks {
    id = huaweicloud_vpc_subnet.test.id
  }

  security_groups {
    id = huaweicloud_networking_secgroup.test.id
  }
}
```

**Parameter Description**:
- **scaling_configuration_id**: The ID of the scaling configuration used by the scaling group, assigned by referencing the ID of the scaling configuration resource
- **vpc_id**: The ID of the VPC to which the scaling group belongs, assigned by referencing the ID of the VPC resource
- **scaling_group_name**: The name of the scaling group, assigned by referencing the input variable group_name
- **desire_instance_number**: The desired number of instances in the scaling group, assigned by referencing the input variable desire_instance_number
- **min_instance_number**: The minimum number of instances in the scaling group, assigned by referencing the input variable min_instance_number
- **max_instance_number**: The maximum number of instances in the scaling group, assigned by referencing the input variable max_instance_number
- **delete_publicip**: Whether to delete the public IP addresses of the instances when the scaling group is deleted, assigned by referencing the input variable is_delete_publicip
- **delete_instances**: Whether to delete the scaling instances when the scaling group is deleted, assigned by referencing the input variable is_delete_instances
- **cool_down_time**: The cooling duration (in seconds) of the scaling group, assigned by referencing the input variable group_cool_down_time
- **description**: The description of the scaling group, assigned by referencing the input variable group_description
- **enterprise_project_id**: The ID of the enterprise project to which the scaling group belongs, assigned by referencing the input variable enterprise_project_id
- **tags**: The tags of the scaling group, assigned by referencing the input variable group_tags
- **networks**: The network configuration of the scaling group, assigned by referencing the ID of the subnet resource
- **security_groups**: The security group configuration of the scaling group, assigned by referencing the ID of the security group resource

### 7. Create a Planned Task

Add the following script to the TF file (such as main.tf) to create a planned task:

```hcl
# Create a planned task in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "task_name" {
  description = "The name of the AS plan task"
  type        = string
}

variable "task_execute_time" {
  description = "The execution time of the AS planned task"
  type        = string
  default     = "12:00"
}

variable "task_type" {
  description = "The triggering type of AS planned task"
  type        = string
  default     = "WEEKLY"
}

variable "task_frequency" {
  description = "The frequency at which planned task are triggered"
  type        = string
  default     = "3"
}

variable "task_start_time" {
  description = "The effective start time of the planned task"
  type        = string
  default     = "2026-09-30T12:00Z"
}

variable "task_end_time" {
  description = "The effective end time of the planned task"
  type        = string
  default     = "2026-12-30T12:00Z"
}

resource "huaweicloud_as_planned_task" "test" {
  scaling_group_id = huaweicloud_as_group.test.id
  name             = var.task_name

  scheduled_policy {
    launch_time      = var.task_execute_time
    recurrence_type  = var.task_type
    recurrence_value = var.task_frequency
    start_time       = var.task_start_time
    end_time         = var.task_end_time
  }

  instance_number {
    min    = var.min_instance_number
    max    = var.max_instance_number
    desire = var.desire_instance_number
  }
}
```

**Parameter Description**:
- **scaling_group_id**: The ID of the scaling group to which the planned task belongs, assigned by referencing the ID of the scaling group resource
- **name**: The name of the planned task, assigned by referencing the input variable task_name
- **launch_time**: The execution time of the planned task, assigned by referencing the input variable task_execute_time
- **recurrence_type**: The triggering type of the planned task, assigned by referencing the input variable task_type. DAILY, WEEKLY, and MONTHLY are supported
- **recurrence_value**: The triggering frequency of the planned task, assigned by referencing the input variable task_frequency. It is required when the triggering type is WEEKLY or MONTHLY
- **start_time**: The effective start time of the planned task, assigned by referencing the input variable task_start_time
- **end_time**: The effective end time of the planned task, assigned by referencing the input variable task_end_time
- **instance_number**: The instance number configuration of the scaling group when the planned task is triggered, assigned by referencing the input variables min_instance_number, max_instance_number, and desire_instance_number

### 8. Preset Input Parameters Required for Resource Deployment (Optional)

In this practice, some resources and data sources use input variables to assign configuration content. These input parameters need to be manually entered during subsequent deployment.
Terraform also provides a method to preset these configurations through a `tfvars` file, which can avoid repeated input during each execution.

Create a `terraform.tfvars` file in the working directory with the following example content:

```hcl
# Authentication variables
region_name = "cn-north-4"
access_key  = "your_access_key"
secret_key  = "your_secret_key"

# Resource variables
vpc_name            = "tf_test_vpc"
subnet_name         = "tf_test_subnet"
security_group_name = "tf_test_security_group"
keypair_name        = "tf_test_keypair"
configuration_name  = "tf_test_configuration"

disk_configurations = [
  {
    disk_type   = "SYS"
    volume_type = "SSD"
    volume_size = 40
  }
]

group_name = "tf_test_group"
task_name  = "tf_test_task"
```

**Usage**:

1. Save the above content as a `terraform.tfvars` file in the working directory (this file name allows Terraform to automatically import the content of the `tfvars` file when executing terraform commands; for other names, you need to add `.auto` before tfvars, such as `variables.auto.tfvars`)
2. Modify parameter values as needed
3. When executing `terraform plan` or `terraform apply`, Terraform will automatically read the variable values from this file

In addition to using the `terraform.tfvars` file, you can also set variable values in the following ways:

1. Command line parameters: `terraform apply -var="vpc_name=my-vpc"`
2. Environment variables: `export TF_VAR_vpc_name=my-vpc`
3. Custom-named variable files: `terraform apply -var-file="custom.tfvars"`

> Note: If the same variable is set through multiple methods, Terraform will use variable values according to the following priority: command line parameters > variable files > environment variables > default values.

### 9. Initialize and Apply Terraform Configuration

After completing the above script configuration, execute the following steps to create resources:

1. Run `terraform init` to initialize the environment
2. Run `terraform plan` to view the resource creation plan
3. After confirming that the resource plan is correct, run `terraform apply` to start creating the planned task
4. Run `terraform show` to view the created planned task

## Reference Information

- [Huawei Cloud Auto Scaling Product Documentation](https://support.huaweicloud.com/as/index.html)
- [Huawei Cloud Provider Documentation](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)
- [Best Practice Source Code Reference For AS Planned Task](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples/as/plan-task)
