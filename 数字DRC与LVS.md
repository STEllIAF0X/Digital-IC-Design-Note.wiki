# Virtuoso接入Calibre

将[.cdsinit](https://github.com/STEllIAF0X/Digital-IC-Design-Note/blob/e4a88331498fd3ecae6ff9303b17c9723cffda77/.cdsinit)放到Virtuoso启动文件夹下，然后启动Virtuoso

**不要把 .cdsinit 重命名成其他文件**，由于.开头文件代表linux系统的隐藏文件，因此无法在文件夹中直接看到。可以在终端中使用`ls -a`指令显示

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

之后关掉verilog translator，填写LVS规则与运行目录，rules在工艺库中的Calibre/lvs文件夹中

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/8a426fba-ed50-4783-af68-08ebfd11a09b" />

Input中的netlist这栏选择format：verilog，不要勾选export from schematic，在Verilog Files中填写lvs网表文件（如果使用版图工具自动加PAD，可能需要按照下文手动修改网表）

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/cf9dfa6d-fe93-4e51-ad82-6acc42a72776" />

Input中的Hcell一项建议选择自动匹配

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/97c1c2b1-d0bf-433e-a3de-82cd965ac0a0" />

在左边切换到LVS options，勾上include rule...，然后添加如下两条规则，确保LVS工具对大小写敏感。

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a44622f6-496a-4d48-8c42-7ddc682f56e6" />

如果不希望某个模块参与LVS，可以加上这条rule将其屏蔽：`LVS BOX XXX（模块名）`

运行LVS，如果LVS验证通过会显示绿色笑脸

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c0ffcf26-6ef9-4936-9000-c82b96addf4e" />

Export Result一栏中可能出现一些warning，如果warning只存在于SP018R等PAD中的话可以不用管

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fb4d21dd-3d8d-4702-b852-1d72e6ef3716" />

## 保存数字电路的spice网表

如果LVS运行成功且结果正确的话，在你运行LVS的目录下（在LVS中rules那一页可以自行设置）应该会出现一个类似这样的.sp文件，它很重要，需要把它复制到一个能够找到的地方。

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/206f312d-2c28-4c3a-b80d-ab2add996bbb" />

## 如果使用版图工具自动加PAD

**此时可能需要根据PAD库的定义，修改用于LVS的网表XXX.lvs.v，以下以SP018R库为例**

由于SP018R没有在Verilog库中定义供电PAD的Post Driver连线，因此尽管这部分连线实际上已经在版图里连接好了，但是在网表里并没有连接，在LVS后会产生大量报错

为了解决这种问题，建议手动修改网表。打开网表XXX.lvs.v，找到例化PAD的位置，没修改过的网表中PAD的例化类似：

```verilog

   PVSS2R PVSS2R_1 (
   );
   PVDD2R PVDD2R_1 (
   );
   PVSS1R PVSS1R_1 (
	.VSS(gndd));
   PVDD1R PVDD1R_1 (
	.VDD(vddd));
   PIR i_clk_pad (
	.PAD(i_clk),
	.C(clk));
   PIR i_rst_n_pad (
	.PAD(i_rst_n),
	.C(rst_n));
```

可以看到所有的PAD，例如PVDD、PIR、POR之类的都没有连接电源，我们需要**全部**手动补上。

修改完成后的网表类似这样，其中Post Driver供电需要手动定义：`wire VDD33，VSSD`，变量名任意

Pre Driver命名要和版图中的命名一致，以下以vddd和gndd为例。如果版图制作结束时在工具中加了vddd与gndd端口的话，在网表顶层应该可以找到inout vddd与inout gndd端口

```verilog
module top (
	i_clk, 
        ....,
	vddd, 
	gndd);

	wire VDD33,VSSD;
        ....

   PVSS2R PVSS2R_1 (
	.VDD(vddd),
	.VSS(gndd),
	.VDD33(VDD33),
	.VSSD(VSSD)
);
   PVDD2R PVDD2R_1 (
	.VDD(vddd),
	.VSS(gndd),
	.VDD33(VDD33),
	.VSSD(VSSD)
);
   PVSS1R PVSS1R_1 (
	.VDD(vddd),
	.VSS(gndd),
	.VDD33(VDD33),
	.VSSD(VSSD)
);
   PVDD1R PVDD1R_1 (
	.VDD(vddd),
	.VSS(gndd),
	.VDD33(VDD33),
	.VSSD(VSSD)
);
   PIR i_clk_pad (
	.PAD(i_clk),
	.C(clk),
	.VDD(vddd),
	.VSS(gndd),
	.VDD33(VDD33),
	.VSSD(VSSD)
);
```

**注意**
`gndd，vddd`是在制作版图中自己定义的电源以及地线名称，需要如果在做版图时不叫这个名字，需要自己调整.
`wire VDD33，VSSD；`需要自己在顶层最前面手动定义

`VDD、VSS、VDD33、VSSD`是供电PAD上的电源接口名，如果用的不是SP018R库，需要自行打开PAD的版图查看这些端口叫什么名字

**运行LVS，剩余步骤与不带PAD的LVS相同**


