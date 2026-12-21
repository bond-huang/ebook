# HuaWei-系统安装
使用比较少，记录下避免忘记。
## 远程虚拟光驱安装
以RH2288H V2-8S服务器为例安装RHEL7.8，步骤如下：
- 登录到服务器iMana，用户root
- 左侧菜单点击“远程控制”
- 点击最下面“远程虚拟控制台（独占模式）”
- 虚拟控制台启动后（需要java），点击上部菜单栏中的光驱选项
- 选择镜像文件夹，浏览对应的iso安装包，此处采用定制auto安装包
- 启动or重启系统
- 启动时候按F11进入boot manager
- 在boot选项中选择HUAWEI DVD-ROM VM 1.1.0
- 两个选项，Select CD-ROM Boot Type：1
- 选择AutoInstall（根据需求选择，此处测试是为了快速安装，没特别要求）
- Identify network Device显示出此机器的网络
- 设置网络，设置hostname，ip掩码网关等，DNS服务器根据需求配置，配置完成后会显示配置，并提示是否correct
- 设置磁盘，根据需求选择对应的磁盘，配置完成后会显示配置，并提示是否correct
- 确认后开始安装，安装成功后自动重启，等待系统引导完成
- 登录采用定制auto里面预设的用户密码登录即可。

## Raid管理
### raid配置
华为官方参考文档：
- [华为V2&V3服务器RAID控制卡用户指南](https://support.huawei.com/enterprise/zh/doc/EDOC1000004345/2eb8ef7a)
- [FAQ--RH2288 V3在线配置raid0](https://support.huawei.com/enterprise/zh/knowledge/KB1000649370/)

注意事项：
- 左侧菜单点击`Configuration Wizard`后有三个选项：
    - `Clear Configuration`：千万不要点，配置会丢失，很危险
    - `New Configuration`：千万不要点，配置会丢失，很危险
    - `Add Configuration`：新做raid配置和恢复raid都在这个选项里面

#### 进入raid卡管理页面
服务器型号：RH2288 V3，raid卡型号及版本：MegaRAID SAS2208 23.28.0-0023。进入RAID管理web：
- 第一次出现提示时候，提示`Press<CTRL><P> to pause`,根据提示按`CTRL+P`;
- 接着提示`Press <CTRL><C> to continue`，根据提示按`CTRL+C`；
- 接着显示磁盘信息，提示`Press <CTRL><P> to pause`,根据提示按`CTRL+P`;
- 接着显示raid信息，提示`Press <CTRL><Y> for Preboot CLI or Press <CTRL><R> for WebBIOS`，根据提示按按`CTRL+R`进入raid卡web管理界面

#### raid配置
&#8195;&#8195;华为服务器型号：RH2288 V3。raid卡型号及版本：MegaRAID SAS2208 23.28.0-0023。通过web管理界面全新配置raid1示例如下：
- 进入raid卡web管理界面首先选择raid卡，选择后点击`Start`；
- 左侧菜单点击`Configuration Wizard`开始配置；
- 选择`Add Configuration`选项，点击`Next`;
- 选择`Manual Configuration`选项，点击`Next`;
- 左侧鼠标选中需要做raid的盘，依次点击`Add to Array`，添加到右侧空的DG中，默认第一个是DG0：
    - Data protection默认是Disable，根据需求来确认选择；
    - 确认后点击`Accept DG`,系统自动生成一个空的DG，供下次添加；
    - 确认后点击`Next`;
- 进入`Span Ddfinition`菜单，左侧选择空间，点击`Add to SPAN`，添加到右侧后点击`Next`；
- 进入`Virtual Drive Ddfinition`菜单（选项说明参考官方文档）：
    - RAID Level：选择raid1或其他需求raid级别
    - Strip Site：默认是256KB，根据需求可以调整
    - Access Policy：默认是RW，根据需求可以调整
    - Read Policy：默认是Always Read Ahead，根据需求可以调整
    - Write Policy：默认是Write Through，根据需求可以调整
    - IO Policy：默认是Direct，根据需求可以调整
    - Drive Cache：默认是Unchanged，根据需求可以调整
    - Disable BGI：默认是No，就是如果选择初始化的话就进行后台初始化，新建建议默认
    - Select Size：如果只创建一个VD，直接点Updata Size自动默认全部Size，如果创建多个，手动填入大小
    - 确认参数配置无误后，点击`Accept`
    - 如果选择的是`Write Through`，会有丢失缓存数据的提示，点击`Yes`
    - 右侧会创建一个VD，左侧信息默认就行，做的raid1但是VD显示raid0是这样的
    - 确认配置后点击`Next`
- 确认配置无误，点击`Accept`，提示是否保持，点击`Yes`
- 提示`All data on the new Virtual Drives will be lost.Want to Initialize?`，新建的raid点击`Yes`

#### 配置恢复
&#8195;&#8195;服务器型号：RH2288 V3，raid卡型号及版本：MegaRAID SAS2208 23.28.0-0023，如果raid配置不小心删除了，恢复时候配置也原raid保持一致，最重要的是千万别进行初始化：
- `Virtual Drive Ddfinition`菜单（选项说明参考官方文档），里面配置要和原raid保持一致
- 提示`All data on the new Virtual Drives will be lost.Want to Initialize?`时候，一定要点击`No`，一定不要初始化，要不然数据就丢失了

## 待补充
