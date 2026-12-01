# 部署计划任务

## 应用场景

弹性伸缩（Auto Scaling，AS）是华为云提供的自动调整计算资源的服务，能够根据业务需求和策略自动调整弹性计算实例的数量。在实际业务中，除了基于监控指标的动态伸缩外，还经常需要在固定时间点（如每日业务高峰前、每周促销活动前）预先调整伸缩组内的实例数量，以保证业务高峰期的服务能力，同时避免低谷期的资源浪费。

本最佳实践将介绍如何使用Terraform自动化部署弹性伸缩计划任务，包括VPC网络、子网、安全组、密钥对、伸缩配置、弹性伸缩组以及计划任务的创建，通过定时策略在指定时间按计划调整伸缩组内的实例数量。

## 相关资源/数据源

本最佳实践涉及以下主要资源和数据源：

### 数据源

- [可用区列表（data.huaweicloud_availability_zones）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/availability_zones)
- [云服务器规格（data.huaweicloud_compute_flavors）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/compute_flavors)
- [镜像列表（data.huaweicloud_images_images）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/images_images)

### 资源

- [虚拟私有云（huaweicloud_vpc）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc)
- [子网（huaweicloud_vpc_subnet）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc_subnet)
- [安全组（huaweicloud_networking_secgroup）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/networking_secgroup)
- [密钥对（huaweicloud_kps_keypair）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/kps_keypair)
- [伸缩配置（huaweicloud_as_configuration）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_configuration)
- [弹性伸缩组（huaweicloud_as_group）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_group)
- [计划任务（huaweicloud_as_planned_task）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_planned_task)

### 资源/数据源依赖关系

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

## 操作步骤

### 1. 脚本准备

在指定工作空间中准备好用于编写当前最佳实践脚本的TF文件（如main.tf），确保其中（也可以是其他同级目录下的TF文件）包含部署资源所需的provider版本声明和华为云鉴权信息。
配置介绍参考[部署华为云资源前的准备工作](../../introductions/prepare_before_deploy.md)一文中的介绍。

### 2. 查询可用区、云服务器规格和镜像

在TF文件（如main.tf）中添加以下脚本以查询伸缩配置所需的可用区、云服务器规格和镜像信息：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下查询可用区、云服务器规格和镜像信息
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

**参数说明**：
- **instance_flavor_id**：伸缩实例的规格ID，为空时通过规格查询数据源自动获取
- **instance_flavor_performance_type**：伸缩实例规格的性能类型，通过引用输入变量 instance_flavor_performance_type 进行赋值
- **instance_flavor_cpu_core_count**：伸缩实例规格的CPU核数，通过引用输入变量 instance_flavor_cpu_core_count 进行赋值
- **instance_flavor_memory_size**：伸缩实例规格的内存大小，通过引用输入变量 instance_flavor_memory_size 进行赋值
- **instance_image_id**：伸缩实例的镜像ID，为空时通过镜像查询数据源自动获取
- **image_visibility**：镜像的可见性，通过引用输入变量 image_visibility 进行赋值
- **image_os**：镜像的操作系统类型，通过引用输入变量 image_os 进行赋值

### 3. 创建虚拟私有云和子网

在TF文件（如main.tf）中添加以下脚本以创建VPC和子网：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建虚拟私有云和子网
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

**参数说明**：
- **name**：VPC和子网的名称，通过引用输入变量 vpc_name 和 subnet_name 进行赋值
- **cidr**：VPC和子网的网段，通过引用输入变量 vpc_cidr 和 subnet_cidr 进行赋值，子网网段为空时自动从VPC网段中划分
- **gateway_ip**：子网的网关IP，通过引用输入变量 subnet_gateway_ip 进行赋值，为空时自动取子网网段的第一个地址

### 4. 创建安全组和密钥对

在TF文件（如main.tf）中添加以下脚本以创建安全组和密钥对：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建安全组和密钥对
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

**参数说明**：
- **name**：安全组和密钥对的名称，通过引用输入变量 security_group_name 和 keypair_name 进行赋值
- **delete_default_rules**：是否删除安全组默认规则，设置为 true 以便按需自定义规则
- **public_key**：密钥对的公钥，通过引用输入变量 keypair_public_key 进行赋值，为空时由系统自动生成密钥对

### 5. 创建伸缩配置

在TF文件（如main.tf）中添加以下脚本以创建伸缩配置：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建伸缩配置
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

**参数说明**：
- **scaling_configuration_name**：伸缩配置的名称，通过引用输入变量 configuration_name 进行赋值
- **image**：伸缩实例的镜像ID，优先使用输入变量 instance_image_id，为空时使用镜像查询数据源的结果
- **flavor**：伸缩实例的规格ID，优先使用输入变量 instance_flavor_id，为空时使用规格查询数据源的结果
- **key_name**：伸缩实例使用的密钥对名称，引用密钥对资源的ID进行赋值
- **disk**：伸缩实例的磁盘配置，通过引用输入变量 disk_configurations 进行赋值，其中必须包含且仅包含一个系统盘（disk_type 为 SYS）

### 6. 创建弹性伸缩组

在TF文件（如main.tf）中添加以下脚本以创建弹性伸缩组：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建弹性伸缩组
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

**参数说明**：
- **scaling_configuration_id**：伸缩组使用的伸缩配置ID，引用伸缩配置资源的ID进行赋值
- **vpc_id**：伸缩组所属的VPC ID，引用VPC资源的ID进行赋值
- **scaling_group_name**：伸缩组的名称，通过引用输入变量 group_name 进行赋值
- **desire_instance_number**：伸缩组的期望实例数，通过引用输入变量 desire_instance_number 进行赋值
- **min_instance_number**：伸缩组的最小实例数，通过引用输入变量 min_instance_number 进行赋值
- **max_instance_number**：伸缩组的最大实例数，通过引用输入变量 max_instance_number 进行赋值
- **delete_publicip**：删除伸缩组时是否删除实例的公网IP，通过引用输入变量 is_delete_publicip 进行赋值
- **delete_instances**：删除伸缩组时是否删除伸缩实例，通过引用输入变量 is_delete_instances 进行赋值
- **cool_down_time**：伸缩组的冷却时间（秒），通过引用输入变量 group_cool_down_time 进行赋值
- **description**：伸缩组的描述，通过引用输入变量 group_description 进行赋值
- **enterprise_project_id**：伸缩组所属的企业项目ID，通过引用输入变量 enterprise_project_id 进行赋值
- **tags**：伸缩组的标签，通过引用输入变量 group_tags 进行赋值
- **networks**：伸缩组的网络配置，引用子网资源的ID进行赋值
- **security_groups**：伸缩组的安全组配置，引用安全组资源的ID进行赋值

### 7. 创建计划任务

在TF文件（如main.tf）中添加以下脚本以创建计划任务：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建计划任务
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

**参数说明**：
- **scaling_group_id**：计划任务所属的伸缩组ID，引用弹性伸缩组资源的ID进行赋值
- **name**：计划任务的名称，通过引用输入变量 task_name 进行赋值
- **launch_time**：计划任务的执行时间，通过引用输入变量 task_execute_time 进行赋值
- **recurrence_type**：计划任务的触发类型，通过引用输入变量 task_type 进行赋值，支持 DAILY、WEEKLY、MONTHLY
- **recurrence_value**：计划任务的触发频率，通过引用输入变量 task_frequency 进行赋值，当触发类型为 WEEKLY 或 MONTHLY 时必填
- **start_time**：计划任务的生效开始时间，通过引用输入变量 task_start_time 进行赋值
- **end_time**：计划任务的生效结束时间，通过引用输入变量 task_end_time 进行赋值
- **instance_number**：计划任务触发时伸缩组的实例数配置，引用输入变量 min_instance_number、max_instance_number 和 desire_instance_number 进行赋值

### 8. 预设资源部署所需的入参（可选）

本实践中，部分资源、数据源使用了输入变量对配置内容进行赋值，这些输入参数在后续部署时需要手工输入。
同时，Terraform提供了通过`tfvars`文件预设这些配置的方法，可以避免每次执行时重复输入。

在工作目录下创建`terraform.tfvars`文件，示例内容如下：

```hcl
# 认证变量
region_name = "cn-north-4"
access_key  = "your_access_key"
secret_key  = "your_secret_key"

# 资源变量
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

**使用方法**：

1. 将上述内容保存为工作目录下的`terraform.tfvars`文件（该文件名可使用户在执行terraform命令时自动导入该`tfvars`文件中的内容，其他命名则需要在tfvars前补充`.auto`定义，如`variables.auto.tfvars`）
2. 根据实际需要修改参数值
3. 执行`terraform plan`或`terraform apply`时，Terraform会自动读取该文件中的变量值

除了使用`terraform.tfvars`文件外，还可以通过以下方式设置变量值：

1. 命令行参数：`terraform apply -var="vpc_name=my-vpc"`
2. 环境变量：`export TF_VAR_vpc_name=my-vpc`
3. 自定义命名的变量文件：`terraform apply -var-file="custom.tfvars"`

> 注意：如果同一个变量通过多种方式进行设置，Terraform会按照以下优先级使用变量值：命令行参数 > 变量文件 > 环境变量 > 默认值。

### 9. 初始化并应用Terraform配置

完成以上脚本配置后，执行以下步骤来创建资源：

1. 运行 `terraform init` 初始化环境
2. 运行 `terraform plan` 查看资源创建计划
3. 确认资源计划无误后，运行 `terraform apply` 开始创建计划任务
4. 运行 `terraform show` 查看已创建的计划任务

## 参考信息

- [华为云弹性伸缩产品文档](https://support.huaweicloud.com/as/index.html)
- [华为云Provider文档](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)
- [弹性伸缩计划任务最佳实践源码参考](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples/as/plan-task)
