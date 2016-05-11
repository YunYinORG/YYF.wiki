YYF
============
Yunyin Yaf FrameworK

一个简单、安全、高效，基于Yaf扩展的RESTful框架

## 环境配置

PHP (with YAF) + MySQL

1. 开发环境

 | 系统   |PHP版本和扩展|Apache版本|数据库版本|
 |--------|-----------|----------|---------|
 |cenos7.1 |PHP7.05+YAF3.0.2|Apache2.4|MariadDB5.5|
 
 * 提供vagrant 虚拟机环境(镜像体积约410M)可自动部署和安装
 * 方便团队和个人在不同操作系统下快速部署和开发，并提供一致的服务环境
 * 安装和配置方式 [init_develop_environment](init_develop_environment)



2. 生成环境
 生产环境支持独立主机和SAE
 * 独立主机
 
 | 系统   |PHP版本和扩展|WEB 服务|数据库版本|
 |--------|-----------|----------|---------|
 |无要求 |PHP>5.4+with YAF|Apache或Nginx或IIS均可|Mysql系列|
  
 推荐使用centos 7.x 参照[init_environment_in_centos7](init_environment_in_centos7)脚本配置系统
 
 * SAE

  将product配置中的的相关参数设成SAE即可

