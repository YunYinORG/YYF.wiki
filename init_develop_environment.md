开发环境自动化统一部署
=================

* ## windows 用户

  1. clone 代码（或者下载）
  2. 安装[vagrant](https://www.vagrantup.com/downloads.html) (国内用户如无法打开请搜索国内下载地址)
  3. 双击代码目录的`init.cmd`,会自动初始化配置和生成快速启动和快速关闭命令，下载过程能较长，然后会自动启动虚拟机和配置内部环境

* ## linux 用户
  1. clone 代码`git clone git@github.com:YunYinORG/YYF`
  2. 安装vagrant和virtualbox `sudo apt-get install -y virtualbox vagrant` (ubuntu apt为例也可以采用其他方式)
  3. 切换目录 `cd YYF`
  4. 运行初始化脚本`./init.sh`，正常情况下会生成快速启动和快速关闭命令，下载过程能较长，然后会自动启动虚拟机和配置内部环境

* ## Mac 用户
  1. 参照Linux 安装virtualbox，vagrant
  2. 然后运行初始化脚本`./init.sh`
 