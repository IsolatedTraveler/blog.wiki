# C盘爆满
磁盘爆满，使用磁盘清理、系统清理、优化等系统自带工具清理后无明显变化，如下图所示：
![](https://img-blog.csdnimg.cn/20190109150221920.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NjUzODIy,size_16,color_FFFFFF,t_70)
遇到上述相同症状可考虑以下几个问题：

- 检查电脑是否开启睡眠模式，尝试清除睡眠文件
- 隐藏文件

## 睡眠模式

定期清理睡眠文件，解决办法：以管理员身份运行黑窗口执行："powercfg -h off" 命令

## 隐藏文件

查看/选项/查看/高级设置中取消如下选项
- 隐藏空的驱动器
- 隐藏受保护的操作系统文件
- 隐藏文件夹合并冲突

选中如下选择
- 显示隐藏的文件、文件夹和驱动器![](https://img-blog.csdnimg.cn/20190718095903738.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzMyNDYyOTAz,size_16,color_FFFFFF,t_70)

详述C盘各文件的作用，各位看官可根据需要自行选择删除/保留
- $Recycle.Bin 回收站  不可删除，清理方式，清空回收站即可
- $SysRest 系统恢复后留下的临时文件夹  可删除
- AppData 各程序的自定义设置和用户帐户的配置文件   清理方式：
  + C:\Users\用户名\AppData\Local\Temp里面是临时文件，可以删除
  + C:\Users\用户名\AppData\Local\Microsoft\Windows\Temporary Internet Files里面是IE缓存文件(默认是隐藏的)，也可以删除
  + C:\Users\用户名\AppData\Local\Microsoft\Windows\History里面是浏览器历史记录(默认是隐藏的)，也可以删除
- Documents and Settings 存放用户配置信息   不可删除
- found.000 存放“磁盘碎片整理程序”在整理磁盘后产生的丢失簇的恢复文件  可删除   删除方式：直接删除，如果删除失败，尝试以下方法
  + 按下Ctrl+Alt+Del快捷键，打开Windws任务管理器窗口的进程选项卡，选中并结束MDM.EXE进程
  + 打开C:WindowsSystem目录，将该目录下的MDM.EXE文件修改为MDM.BAK
  + 再在运行对话框中输入msconfig并按下回车键。禁用此启动项
  + 弹出的系统配置实用程序对话框的启动选项卡，取消勾选MDM启动选项并单击确定
  + 重启系统，就可以正常删除以前无法删除的Found.000文件夹了
- Intel 安装intel芯片组驱动留下来的log类文件夹 可删除
- MSOCache ffiece的本地安装源 可删除
- PerfLogs Vista的日志信息，如磁盘扫描、错误信息、测试信息等  不占用太多内存，不建议删除
- program FIles  不可删除
- program Files(x86)  不可删除
- programData  不可删除
- Recovery 系统备份文件 不建议删除
- System Volume Information 系统卷标信息   不可删除
- Temp 临时文件 可删除
- user  不可删除
- windows  不可删除
- 用户  不可删除

## 结论

经过以上步骤可以腾出一定的空间，如果在以上操作后，空间还是没有得到有效释放，尝试检查以下问题：

1. 是否开启自动更新，如果是，检查C:\Windows\SoftwareDistribution文件夹，该文件主要用于存放系统升级时的更新日志以及相关补丁下载的文件。建议关闭自动更新，并删除该文件，不过网上有人说删除该文件可能导致更新错误或无法开机得问题，建议谨慎操作，本人删除未遇到该问题（仅供参考）。
2.删除用户缓存数据，不建议操作，该文件数据随用户的使用而产生，即只要使用软件就会产生，文件路径C:\Users\wdgw\AppData\Roaming\kingsoft。删除过程中不要强制删除，遇到删除不了的跳过就好





