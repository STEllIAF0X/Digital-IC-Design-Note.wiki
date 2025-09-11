# Virtuoso接入Calibre

将[.cdsinit](https://github.com/STEllIAF0X/Digital-IC-Design-Note/blob/e4a88331498fd3ecae6ff9303b17c9723cffda77/.cdsinit)放到Virtuoso启动文件夹下，然后启动Virtuoso

**不要修改 .cdsinit 的文件名**

如果Virtuoso启动后显示如下内容说明Calibre启动成功

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6a0dc36e-62f2-41d4-856e-ee16d4947363" />

在Virtuoso中打开Layout，可以看到工具栏中的Calibre选项

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7109d3cc-f157-4db9-a37c-a84f79112ad6" />

# Virtuoso导入数字版图

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bc144db0-c4b2-4c11-8111-ad6d64bb89c3" />

在virtuoso 终端中选择file-import-stream
填写如下设置，其中layermap一般在工艺库文件夹中，导入的目标library建议填写不存在的lib名称，会自动创建新lib

<img width="500" alt="image" src="https://github.com/user-attachments/assets/424a6936-18c7-4bab-8c6d-21e9bab7e1c2" />

随后打开more options，勾选如下两项。为了避免混乱，建议把所有导入virtuoso的数字模块方括号[]均转换为尖括号<>

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f6f5ee04-f039-46a2-98f9-9bcc3fe36d93" />

**Virtuoso 版图导入的一种BUG**
如果导入后没有提示error，但library manager中没有出现导入的版图，需要改变 storage 中的WriteMode 为rename，这可能会导致你导入的版图变成XXX_1，需要手动改名去掉_1

在virtuoso中打开导入成功的版图
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/afc47079-7159-41f3-bc20-1015ae7938ee" />

导入成功的数字版图应该类似这样，如果有一些模块没有显示出来，需要点击shift+f显示详情

<img width="500" alt="image" src="https://github.com/user-attachments/assets/dd61f258-7afb-4f92-ba88-afe2bc5889c6" />

Virtuoso 版图操作的快捷键：[Virtuoso快捷键](https://zhuanlan.zhihu.com/p/663562156)
