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

# 数字DRC

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/bf3014ef-d4db-4757-b182-3db8b32578f7" />

打开DRC工具

选择rules与DRC运行路径，DRC的运行结果会存放到运行路径下，建议新建一个文件夹

rules在工艺库里面，有天线效应.ant和设计规则.drc两种， 需要都跑一遍

<img width="500" alt="image" src="https://github.com/user-attachments/assets/4d6c1871-5d5a-4aea-938d-cf5a620d38f6" />

设置好之后选择Run DRC

天线效应.ant不能有违例，如果有的话大概率是做版图的时候没选修复天线效应选项。

设计规则.drc可以有部分违例，运行后选择只看报错**Show Not Waived**

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/8f17ca7c-6f93-45c9-bd49-763a91d80d0b" />

其中density、BD报错可以忽略。双击报错发现报错位于PAD内部或其他IP核内部也可以忽略（例如SP018R PAD库的M2_10_V12违例等）

# 数字LVS

## 如果没有使用版图工具自动加PAD

打开setup中的verilog translator，勾选LVS options

<img width="500" alt="image" src="https://github.com/user-attachments/assets/54c59965-fb30-4c53-8198-47542d207d97" />

这里需要把标准单元库的spice模型，PAD库的spice模型（如果有），其他IP库的spice模型（如果有）都填进去。

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3f6c4a93-871a-4db3-bff2-f2549073d901" />

string这一页要填写这个，保证在verilog转换过程中把[]换成<>，确保virtuoso能识别

## 如果使用版图工具自动加PAD