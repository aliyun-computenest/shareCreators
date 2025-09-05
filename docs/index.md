# ShareCreators服务实例部署文档

## 概述

```
ShareCreators是专业的数字资产管理工具（DAM），通过智能化的AI功能和创新的技术解决方案，帮助企业高效管理数字资产，并促进内外部团队的协同合作
```

## 计费说明

```

ShareCreators在计算巢上的费用主要涉及：

- 所选vCPU与内存规格
- 系统盘类型及容量
- 公网带宽
- 软件使用费用

计费方式包括：
- 包年包月

目前提供如下实例：

预估费用在创建实例时可实时看到。
如需更多规格、其他服务（如集群高可用性要求、企业级支持服务等），请联系我们 [mailto:hr@sharecreators.com](mailto:hr@sharecreators.com)。

```

## 部署架构


## RAM账号所需权限

```
eg: 

ShareCreators服务需要对ECS、VPC等资源进行访问和创建操作，若您使用RAM用户创建服务实例，需要在创建服务实例前，对使用的RAM用户的账号添加相应资源的权限。添加RAM权限的详细操作，请参见[为RAM用户授权](https://help.aliyun.com/document_detail/121945.html)。所需权限如下表所示。


| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器服务（ECS）的权限 |

```

## 部署流程

### 部署步骤

```
eg:

1. 单击部署链接，进入服务实例部署界面，根据界面提示，填写参数完成部署。
2. 部署完成后，拿到控制台的licenseID，选择运维管理-->系统激活，根据提示填写参数，激活系统
```
### 部署参数说明



### 验证结果

```
1. 查看服务实例。服务实例创建成功后，部署时间大约需要4分钟。部署完成后，页面上可以看到对应的服务实例。 
2. 通过http://CentOS机器外网IP/ 访问 初始账号：admin@orange.com 初始密码：ShareCreators@888 请及时修改密码
```

### 使用ShareCreators

```
请访问ShareCreators官网了解如何使用：[使用文档](https://help.sharecreators.com/)
```

## 问题排查

```

请访问[ShareCreators的问题排查链接](https://help.sharecreators.com/)获取帮助。
```

## 联系我们

欢迎访问ShareCreators官网（[https://help.sharecreators.com/](https://help.sharecreators.com/)）了解更多信息。

联系邮箱：[https://www.aliyun.com](mailto:https://www.aliyun.com)
