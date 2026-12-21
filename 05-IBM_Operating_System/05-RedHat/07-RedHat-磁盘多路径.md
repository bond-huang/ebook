# RedHat-磁盘多路径
[RHEL9 配置设备映射器多路径](https://access.redhat.com/documentation/zh-cn/red_hat_enterprise_linux/9/html/configuring_device_mapper_multipath/index)

## 常用命令
### FC管理命令
查看所有光纤端口的wwpn：
```sh
cat /sys/class/fc_host/host*/port_name
```
查看所有光纤端口的状态：
```sh
cat /sys/class/fc_host/host*/port_state
```
## 待补充