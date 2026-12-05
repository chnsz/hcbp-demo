# 部署伸缩通知

## 应用场景

弹性伸缩（Auto Scaling，AS）可根据业务负载自动调整弹性云服务器实例数量。在伸缩组执行扩容、缩容等动作时，运维人员往往需要及时获知伸缩事件的结果，以便快速响应异常或确认资源变化。伸缩通知通过将伸缩组与消息通知服务（SMN）主题关联，在指定伸缩事件发生时向订阅者推送通知，帮助您实现伸缩过程的自动化感知与运维闭环。

本最佳实践将介绍如何使用Terraform自动化部署伸缩通知，包括VPC网络、子网、安全组、密钥对、SMN主题、伸缩配置、弹性伸缩组以及伸缩通知的创建。

## 相关资源/数据源

本最佳实践涉及以下主要资源和数据源：

### 数据源

- [可用区列表（data.huaweicloud_availability_zones）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/availability_zones)
- [计算规格列表（data.huaweicloud_compute_flavors）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/compute_flavors)
- [镜像列表（data.huaweicloud_images_images）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/images_images)

### 资源

- [虚拟私有云（huaweicloud_vpc）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc)
- [子网（huaweicloud_vpc_subnet）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc_subnet)
- [安全组（huaweicloud_networking_secgroup）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/networking_secgroup)
- [密钥对（huaweicloud_kps_keypair）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/kps_keypair)
- [SMN主题（huaweicloud_smn_topic）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/smn_topic)
- [伸缩配置（huaweicloud_as_configuration）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_configuration)
- [弹性伸缩组（huaweicloud_as_group）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_group)
- [伸缩通知（huaweicloud_as_notification）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/as_notification)

### 资源/数据源依赖关系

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

## 操作步骤

### 1. 脚本准备

在指定工作空间中准备好用于编写当前最佳实践脚本的TF文件（如main.tf），确保其中（也可以是其他同级目录下的TF文件）包含部署资源所需的provider版本声明和华为云鉴权信息。
配置介绍参考[部署华为云资源前的准备工作](../../introductions/prepare_before_deploy.md)一文中的介绍。

### 2. 查询可用区、计算规格和镜像信息

在TF文件（如main.tf）中添加以下脚本：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下查询可用区、计算规格和镜像信息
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
- **instance_flavor_id**：伸缩实例的计算规格ID，为空时通过数据源自动查询
- **instance_flavor_performance_type**：计算规格的性能类型，通过引用输入变量 instance_flavor_performance_type 进行赋值
- **instance_flavor_cpu_core_count**：计算规格的CPU核数，通过引用输入变量 instance_flavor_cpu_core_count 进行赋值
- **instance_flavor_memory_size**：计算规格的内存大小，通过引用输入变量 instance_flavor_memory_size 进行赋值
- **instance_image_id**：伸缩实例的镜像ID，为空时通过数据源自动查询
- **image_visibility**：镜像的可见性，通过引用输入变量 image_visibility 进行赋值
- **image_os**：镜像的操作系统类型，通过引用输入变量 image_os 进行赋值

### 3. 创建VPC和子网

在TF文件（如main.tf）中添加以下脚本：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建VPC和子网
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
- **cidr**：VPC和子网的网段，通过引用输入变量 vpc_cidr 和 subnet_cidr 进行赋值；子网网段为空时基于VPC网段自动划分
- **gateway_ip**：子网的网关IP，通过引用输入变量 subnet_gateway_ip 进行赋值；为空时基于子网网段自动计算

### 4. 创建安全组和密钥对

在TF文件（如main.tf）中添加以下脚本：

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
- **delete_default_rules**：是否删除安全组默认规则，设置为 true
- **public_key**：密钥对的公钥，通过引用输入变量 keypair_public_key 进行赋值；为空时由系统自动生成密钥对

### 5. 创建SMN主题

在TF文件（如main.tf）中添加以下脚本：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建SMN主题
variable "topic_name" {
  description = "The name of the SMN topic"
  type        = string
}

resource "huaweicloud_smn_topic" "test" {
  name = var.topic_name
}
```

**参数说明**：
- **name**：SMN主题的名称，通过引用输入变量 topic_name 进行赋值

### 6. 创建伸缩配置

在TF文件（如main.tf）中添加以下脚本：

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
- **image**：伸缩实例的镜像ID，通过引用输入变量 instance_image_id 或数据源查询结果进行赋值
- **flavor**：伸缩实例的计算规格ID，通过引用输入变量 instance_flavor_id 或数据源查询结果进行赋值
- **key_name**：伸缩实例使用的密钥对名称，引用密钥对资源进行赋值
- **disk**：伸缩实例的磁盘配置，通过引用输入变量 disk_configurations 进行赋值，且必须包含且仅包含一个系统盘（disk_type 为 SYS）

### 7. 创建弹性伸缩组

在TF文件（如main.tf）中添加以下脚本：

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
- **scaling_configuration_id**：伸缩组使用的伸缩配置ID，引用伸缩配置资源进行赋值
- **vpc_id**：伸缩组所属的VPC ID，引用VPC资源进行赋值
- **scaling_group_name**：伸缩组的名称，通过引用输入变量 group_name 进行赋值
- **desire_instance_number**、**min_instance_number**、**max_instance_number**：伸缩组的期望、最小和最大实例数，通过引用对应输入变量进行赋值
- **delete_publicip**、**delete_instances**：删除伸缩组时是否删除公网IP和实例，通过引用对应输入变量进行赋值
- **cool_down_time**：伸缩组的冷却时间，通过引用输入变量 group_cool_down_time 进行赋值
- **description**、**enterprise_project_id**、**tags**：伸缩组的描述、企业项目ID和标签，通过引用对应输入变量进行赋值
- **networks**：伸缩组的网络配置，引用子网资源进行赋值
- **security_groups**：伸缩组的安全组配置，引用安全组资源进行赋值

### 8. 创建伸缩通知

在TF文件（如main.tf）中添加以下脚本：

```hcl
# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建伸缩通知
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

**参数说明**：
- **scaling_group_id**：伸缩通知关联的伸缩组ID，引用弹性伸缩组资源进行赋值
- **topic_urn**：伸缩通知使用的SMN主题URN，引用SMN主题资源进行赋值
- **events**：触发通知的伸缩事件列表，通过引用输入变量 notification_events 进行赋值，支持 SCALING_UP、SCALING_UP_FAIL、SCALING_DOWN、SCALING_DOWN_FAIL、SCALING_GROUP_ABNORMAL

### 9. 预设资源部署所需的入参（可选）

本实践中，部分资源、数据源使用了输入变量对配置内容进行赋值，这些输入参数在后续部署时需要手工输入。
同时，Terraform提供了通过`tfvars`文件预设这些配置的方法，可以避免每次执行时重复输入。

在工作目录下创建`terraform.tfvars`文件，示例内容如下：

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

**使用方法**：

1. 将上述内容保存为工作目录下的`terraform.tfvars`文件（该文件名可使用户在执行terraform命令时自动导入该`tfvars`文件中的内容，其他命名则需要在tfvars前补充`.auto`定义，如`variables.auto.tfvars`）
2. 根据实际需要修改参数值
3. 执行`terraform plan`或`terraform apply`时，Terraform会自动读取该文件中的变量值

除了使用`terraform.tfvars`文件外，还可以通过以下方式设置变量值：

1. 命令行参数：`terraform apply -var="vpc_name=my-vpc"`
2. 环境变量：`export TF_VAR_vpc_name=my-vpc`
3. 自定义命名的变量文件：`terraform apply -var-file="custom.tfvars"`

> 注意：如果同一个变量通过多种方式进行设置，Terraform会按照以下优先级使用变量值：命令行参数 > 变量文件 > 环境变量 > 默认值。

### 10. 初始化并应用Terraform配置

完成以上脚本配置后，执行以下步骤来创建资源：

1. 运行 `terraform init` 初始化环境
2. 运行 `terraform plan` 查看资源创建计划
3. 确认资源计划无误后，运行 `terraform apply` 开始创建伸缩通知
4. 运行 `terraform show` 查看已创建的伸缩通知

## 参考信息

- [华为云弹性伸缩产品文档](https://support.huaweicloud.com/as/index.html)
- [华为云Provider文档](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)
- [弹性伸缩通知最佳实践源码参考](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples/as/scaling-notification)
