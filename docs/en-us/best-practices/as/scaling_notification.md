# Deploy Scaling Notification

## Application Scenario

Auto Scaling (AS) automatically adjusts the number of Elastic Cloud Server instances based on business load. When a scaling group performs scaling up or scaling down actions, O&M personnel usually need to be informed of the scaling event results in time so that they can quickly respond to exceptions or confirm resource changes. A scaling notification associates a scaling group with a Simple Message Notification (SMN) topic and pushes notifications to subscribers when specified scaling events occur, helping you achieve automated awareness and an O&M closed loop for the scaling process.

This best practice will introduce how to use Terraform to automatically deploy a scaling notification, including the creation of VPC network, subnet, security group, key pair, SMN topic, AS configuration, AS group, and scaling notification.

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
- [SMN Topic (huaweicloud_smn_topic)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/smn_topic)
- [AS Configuration (huaweicloud_as_configuration)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_configuration)
- [AS Group (huaweicloud_as_group)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_group)
- [AS Notification (huaweicloud_as_notification)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_notification)

### Resource/Data Source Dependencies

```
data.huaweicloud_availability_zones
    └── data.huaweicloud_compute_flavors
        └── data.huaweicloud_images_images
            └── huaweicloud_as_configuration
                └── huaweicloud_as_group
                    └── huaweicloud_as_notification

huaweicloud_vpc
    └── huaweicloud_vpc_subnet
        └── huaweicloud_as_group

huaweicloud_networking_secgroup
    └── huaweicloud_as_group

huaweicloud_kps_keypair
    └── huaweicloud_as_configuration

huaweicloud_smn_topic
    └── huaweicloud_as_notification
```

## Operation Steps

### 1. Script Preparation

Prepare a TF file (such as main.tf) for writing the current best practice script in the specified workspace, and ensure that it (or other TF files in the same directory) contains the provider version declaration and Huawei Cloud authentication information required for deploying resources.
For the configuration introduction, refer to the [Preparation Before Deploying Huawei Cloud Resources](../../introductions/prepare_before_deploy.md) document.

### 2. Query Availability Zones, Compute Flavors, and Images

Add the following script to the TF file (such as main.tf):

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
- **instance_flavor_id**: The flavor ID of the AS instance. If it is empty, the flavor is automatically queried through the data source
- **instance_flavor_performance_type**: The performance type of the compute flavor, assigned by referencing the input variable instance_flavor_performance_type
- **instance_flavor_cpu_core_count**: The CPU core count of the compute flavor, assigned by referencing the input variable instance_flavor_cpu_core_count
- **instance_flavor_memory_size**: The memory size of the compute flavor, assigned by referencing the input variable instance_flavor_memory_size
- **instance_image_id**: The image ID of the AS instance. If it is empty, the image is automatically queried through the data source
- **image_visibility**: The visibility of the image, assigned by referencing the input variable image_visibility
- **image_os**: The OS type of the image, assigned by referencing the input variable image_os

### 3. Create a VPC and a Subnet

Add the following script to the TF file (such as main.tf):

```hcl
# Create a VPC and a subnet in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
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
- **name**: The name of the VPC and the subnet, assigned by referencing the input variables vpc_name and subnet_name
- **cidr**: The CIDR block of the VPC and the subnet, assigned by referencing the input variables vpc_cidr and subnet_cidr. If the subnet CIDR is empty, it is automatically divided based on the VPC CIDR
- **gateway_ip**: The gateway IP of the subnet, assigned by referencing the input variable subnet_gateway_ip. If it is empty, it is automatically calculated based on the subnet CIDR

### 4. Create a Security Group and a Key Pair

Add the following script to the TF file (such as main.tf):

```hcl
# Create a security group and a key pair in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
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
- **name**: The name of the security group and the key pair, assigned by referencing the input variables security_group_name and keypair_name
- **delete_default_rules**: Whether to delete the default rules of the security group, set to true
- **public_key**: The public key of the key pair, assigned by referencing the input variable keypair_public_key. If it is empty, the key pair is automatically generated by the system

### 5. Create an SMN Topic

Add the following script to the TF file (such as main.tf):

```hcl
# Create an SMN topic in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "topic_name" {
  description = "The name of the SMN topic"
  type        = string
}

resource "huaweicloud_smn_topic" "test" {
  name = var.topic_name
}
```

**Parameter Description**:
- **name**: The name of the SMN topic, assigned by referencing the input variable topic_name

### 6. Create an AS Configuration

Add the following script to the TF file (such as main.tf):

```hcl
# Create an AS configuration in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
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
- **scaling_configuration_name**: The name of the AS configuration, assigned by referencing the input variable configuration_name
- **image**: The image ID of the AS instance, assigned by referencing the input variable instance_image_id or the data source query result
- **flavor**: The flavor ID of the AS instance, assigned by referencing the input variable instance_flavor_id or the data source query result
- **key_name**: The name of the key pair used by the AS instance, assigned by referencing the key pair resource
- **disk**: The disk configurations of the AS instance, assigned by referencing the input variable disk_configurations. It must contain exactly one system disk (disk_type is SYS)

### 7. Create an AS Group

Add the following script to the TF file (such as main.tf):

```hcl
# Create an AS group in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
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
- **scaling_configuration_id**: The ID of the AS configuration used by the AS group, assigned by referencing the AS configuration resource
- **vpc_id**: The ID of the VPC to which the AS group belongs, assigned by referencing the VPC resource
- **scaling_group_name**: The name of the AS group, assigned by referencing the input variable group_name
- **desire_instance_number**, **min_instance_number**, **max_instance_number**: The desired, minimum, and maximum number of instances in the AS group, assigned by referencing the corresponding input variables
- **delete_publicip**, **delete_instances**: Whether to delete the public IP addresses and instances when the AS group is deleted, assigned by referencing the corresponding input variables
- **cool_down_time**: The cooling duration of the AS group, assigned by referencing the input variable group_cool_down_time
- **description**, **enterprise_project_id**, **tags**: The description, enterprise project ID, and tags of the AS group, assigned by referencing the corresponding input variables
- **networks**: The network configuration of the AS group, assigned by referencing the subnet resource
- **security_groups**: The security group configuration of the AS group, assigned by referencing the security group resource

### 8. Create a Scaling Notification

Add the following script to the TF file (such as main.tf):

```hcl
# Create a scaling notification in the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
variable "notification_events" {
  description = "The events of the AS notification"
  type        = list(string)
  default     = ["SCALING_UP", "SCALING_DOWN"]
}

resource "huaweicloud_as_notification" "test" {
  scaling_group_id = huaweicloud_as_group.test.id
  topic_urn        = huaweicloud_smn_topic.test.id
  events           = var.notification_events
}
```

**Parameter Description**:
- **scaling_group_id**: The ID of the AS group associated with the scaling notification, assigned by referencing the AS group resource
- **topic_urn**: The URN of the SMN topic used by the scaling notification, assigned by referencing the SMN topic resource
- **events**: The list of scaling events that trigger notifications, assigned by referencing the input variable notification_events. Supported values include SCALING_UP, SCALING_UP_FAIL, SCALING_DOWN, SCALING_DOWN_FAIL, and SCALING_GROUP_ABNORMAL

### 9. Preset Input Parameters Required for Resource Deployment (Optional)

In this practice, some resources and data sources use input variables to assign configuration content, and these input parameters need to be manually entered during subsequent deployment.
At the same time, Terraform provides a method to preset these configurations through `tfvars` files, which can avoid repeated input during each execution.

Create a `terraform.tfvars` file in the working directory with the following example content:

```hcl
vpc_name            = "tf_test_vpc"
subnet_name         = "tf_test_subnet"
security_group_name = "tf_test_security_group"
keypair_name        = "tf_test_keypair"
topic_name          = "tf_test_topic"
configuration_name  = "tf_test_configuration"

disk_configurations = [
  {
    disk_type   = "SYS"
    volume_type = "SSD"
    volume_size = 40
  }
]

group_name = "tf_test_group"
```

**Usage**:

1. Save the above content as a `terraform.tfvars` file in the working directory (this file name allows users to automatically import the content of this `tfvars` file when executing terraform commands; for other names, `.auto` needs to be added before tfvars, such as `variables.auto.tfvars`)
2. Modify parameter values as needed
3. When executing `terraform plan` or `terraform apply`, Terraform will automatically read the variable values from this file

In addition to using the `terraform.tfvars` file, you can also set variable values in the following ways:

1. Command line parameters: `terraform apply -var="vpc_name=my-vpc"`
2. Environment variables: `export TF_VAR_vpc_name=my-vpc`
3. Custom-named variable files: `terraform apply -var-file="custom.tfvars"`

> Note: If the same variable is set through multiple methods, Terraform will use variable values according to the following priority: command line parameters > variable files > environment variables > default values.

### 10. Initialize and Apply Terraform Configuration

After completing the above script configuration, execute the following steps to create resources:

1. Run `terraform init` to initialize the environment
2. Run `terraform plan` to view the resource creation plan
3. After confirming that the resource plan is correct, run `terraform apply` to start creating the scaling notification
4. Run `terraform show` to view the created scaling notification

## Reference Information

- [Huawei Cloud Auto Scaling Product Documentation](https://support.huaweicloud.com/as/index.html)
- [Huawei Cloud Provider Documentation](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)
- [Best Practice Source Code Reference For AS Scaling Notification](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples/as/scaling-notification)
