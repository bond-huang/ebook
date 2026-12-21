# BladeCenter-常用命令

## 刀箱管理命令
### 刀片管理命令
通过SOL进入刀片的系统，示例ID为3的刀片：
```sh
console -o -T blade[3]
```
查看刀片信息：
```sh
info -T blade[3]
```
查看刀片的SOL状态：
```sh
sol -T blade[3]
```
### 网络交换机管理命令
查看bay1交换机的信息：
```sh
info -T system:switch[1]
```
查看bay1交换机的网络信息：
```sh
ifconfig -T switch[1]
```
#### 网络交换机管理菜单
交换机管理菜单示例：
```sh
[Main Menu]
info    - Information Menu
stats   - Statistics Menu
cfg     - Configuration Menu
oper    - Operations Command Menu
boot    - Boot Options Menu
maint   - Maintenance Menu
diff    - Show pending config changes
apply   - Apply pending config changes
save    - Save updated config to FLASH
revert  - Revert pending or applied changes
exit    - Exit
```
查看交换机配置：
```sh
Main# /cfg/dump
```
查看端口状态：
```sh
Main# /info/port
```
常用操作：
```sh
apply   # 应用配置
save    # 保存到flash，重要！
exit    # 返回上一级菜单
```
## 待补充