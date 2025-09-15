# Design Compiler数字综合

## DC工作环境

创建一个工作文件夹，并在其中创建两个子文件夹

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0a99f708-d1d3-4533-b8a1-72fc9a25faa7" />

其中rtl文件夹用于存储源代码，tcl用于存储运行脚本

在工作文件夹下打开终端，输入`dc_shell -gui`启动DC

DC启动成功后会显示如下界面

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/deeb074d-e38e-4ba2-b5c4-f3409917dadd" />

## DC运行脚本

为了简便的使用DC，我们需要把DC的运行指令写成一个脚本，一个简单的例子如下

例子源文件：[示例设计](https://github.com/STEllIAF0X/Digital-IC-Design-Note/tree/main/SimpleCase)

```shell
file mkdir work
file mkdir result
file mkdir report
file mkdir log

define_design_lib work -path work

# The following lines create a cmd and log file in the logs directory
set  sh_command_log_file    "./log/dc_commang.log"
set  sh_output_log_file     "./log/dc_output.log"



set RTL_PATH ./rtl
set RESULT_PATH ./result
set REPORT_PATH ./report

# Set DC_PATH & LIB_PATH
set DC_PATH  /opt/synopsys/dc

set STD_LIB_PATH /home/host/Desktop/PDK/SMIC180CMOS/SCC018UG_HD_RVT_V0p3a/liberty/1.8v
set SYMBOL_PATH /home/host/Desktop/PDK/SMIC180CMOS/SCC018UG_HD_RVT_V0p3a/symbol
set PAD_LIB_PATH /home/host/Desktop/PDK/SMIC180CMOS/SP018R_V1p1a/syn/1p8v

# Set search_path
set_app_var search_path [list . $search_path $RTL_PATH $STD_LIB_PATH $SYMBOL_PATH $PAD_LIB_PATH]
# Set verilog Files (don't include testbench)
set myFiles [list topWithPad.v top.v pad.v]

#Set Top module & Clk
set top_module topWithPad
set clk1 clk_p
set rstn1 rstn_p
set myPeriod_ns  1000000
set mindelay 5
set maxdelay 500000
set runname synth



# set library
set_app_var synthetic_library   [list dw_foundation.sldb]

set_app_var target_library      [list \
scc018ug_hd_rvt_ss_v1p62_125c_basic.db \
SP018R_V1p1_typ.db \
]

set_app_var link_library        [list * \
scc018ug_hd_rvt_ss_v1p62_125c_basic.db \
SP018R_V1p1_typ.db \
dw_foundation.sldb]

set_app_var symbol_library      [list scc018ug_hd_rvt.sdb ]

set_units -time ns -resistance kOhm -capacitance pF -voltage V -current mA

# Analyze and Elaborate the HDL files
analyze -f verilog -library work ${myFiles}
elaborate $top_module
current_design $top_module
link
uniquify
check_design
check_timing

check_design > ./report/design.rpt  
# set hyper thread
set_host_options -max_cores 4

# Apply Constraints and generate clocks
create_clock [get_ports ${clk1}]  -period ${myPeriod_ns} -name clk1

set_input_delay     -clock clk1 -min $mindelay -max $maxdelay  [all_inputs]
set_output_delay    -clock clk1 -min $mindelay -max $maxdelay  [all_outputs]

remove_input_delay -clock  clk1 [get_ports ${clk1}]


# Set external pin cap
set_load -wire_load 0.5 [all_outputs]

compile
# compile_ultra


# write report
report_timing > ./report/${top_module}_timing.rpt
report_area -h > ./report/${top_module}_area.rpt
report_power > ./report/${top_module}_power.rpts
# write result

write -f ddc -h ${top_module} -o ${RESULT_PATH}/${top_module}.ddc
write -f verilog -h ${top_module} -o ${RESULT_PATH}/${top_module}.v
write_sdc  ${RESULT_PATH}/${top_module}.sdc

```

其中，这一段代码用于设置工艺库文件夹以及DC软件的路径，在设定成功后DC会从如下路径里寻找各种文件

```shell
# Set DC_PATH & LIB_PATH
set DC_PATH  /opt/synopsys/dc

set STD_LIB_PATH /home/host/Desktop/PDK/SMIC180CMOS/SCC018UG_HD_RVT_V0p3a/liberty/1.8v
set SYMBOL_PATH /home/host/Desktop/PDK/SMIC180CMOS/SCC018UG_HD_RVT_V0p3a/symbol
set PAD_LIB_PATH /home/host/Desktop/PDK/SMIC180CMOS/SP018R_V1p1a/syn/1p8v

# Set search_path
set_app_var search_path [list . $search_path $RTL_PATH $STD_LIB_PATH $SYMBOL_PATH $PAD_LIB_PATH]
```

此处用于设置RTL代码，**建议把顶层文件放在最前**

```shell
# Set verilog Files (don't include testbench)
set myFiles [list topWithPad.v top.v pad.v]
```

此处用于设置数字电路的顶层文件以及时钟周期等，例如`clk_p rstn_p`是数字顶层时钟与复位的端口名，`top_module`是顶层模块名

`myPeriod_ns`是时钟周期`mindelay与maxdelay`是输入输出延迟，单位均为ns。`maxdelay `一般取二分之一时钟周期

```shell
#Set Top module & Clk
set top_module topWithPad
set clk1 clk_p
set rstn1 rstn_p
set myPeriod_ns  1000000
set mindelay 5
set maxdelay 500000
set runname synth
```

此处用于配置工艺库文件，如果一行内容太长在行末加`空格 \`分行

**注意：** link_library不能丢掉`*`

**注意：** DC只会在上面设定的search_path下寻找文件，如果你的DC无法找到你设置的库文件，建议检查search_path是否设置正确，或者把库文件路径都改用绝对路径。


其中`dw_foundation.sldb`是有DC提供的designware库，必须要加在synthetic_library中

`scc018ug_hd_rvt_ss_v1p62_125c_basic.db`是标准单元库，必须要加在target_library中。`SP018R_V1p1_typ.db`是PAD库，如果有用到的话需要加入target_library。同理，如果还用到了其他IP库也都需要将路径加进来。

link_library中需要加上*以及上述加入的所有库文件（.sdb不加）

symbol_library是符号库，它只用来显示电路元件对应的符号，因此这种库可以选择不加。符号库的文件类型通常为.sdb

```shell
# set library
set_app_var synthetic_library   [list dw_foundation.sldb]

set_app_var target_library      [list \
scc018ug_hd_rvt_ss_v1p62_125c_basic.db \
SP018R_V1p1_typ.db \
]

set_app_var link_library        [list * \
scc018ug_hd_rvt_ss_v1p62_125c_basic.db \
SP018R_V1p1_typ.db \
dw_foundation.sldb]

set_app_var symbol_library      [list scc018ug_hd_rvt.sdb ]
```

以下代码会根据先前的变量设定为芯片的时钟周期，输入输出延迟，负载电容大小添加约束

```shell
# Apply Constraints and generate clocks
create_clock [get_ports ${clk1}]  -period ${myPeriod_ns} -name clk1

set_input_delay     -clock clk1 -min $mindelay -max $maxdelay  [all_inputs]
set_output_delay    -clock clk1 -min $mindelay -max $maxdelay  [all_outputs]

remove_input_delay -clock  clk1 [get_ports ${clk1}]

# Set external pin cap
set_load -wire_load 0.5 [all_outputs]
```

## 综合与综合后检查

在DC输入`source tcl/run.tcl `运行脚本，`run.tcl`是你编写好的脚本名

综合完成后需要在DC命令行输入`link`验证综合是否正确，正确时DC会输出1

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/7fec6c49-b19e-4198-9a70-931c4ea117bf" />

DC的运行日志存储在log文件夹下，运行报告存储在report文件夹下，运行结果存储在result文件夹下

需要着重检查report/xxx_timing.rpt，确保时序报告显示MET并且slack≥0

<img width="500" alt="image" src="https://github.com/user-attachments/assets/cf18c690-0df5-4d31-b850-ccc6ce726426" />

由于示例设计非常简单，并且频率很慢因此slack非常大，在实际设计中slack可能会很小，但只要不是负数就是正常的

在DC中，可以选中某一个模块，并电极create schematic来显示它的原理图

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cb12cd7b-6502-4b09-b2b6-8ee2c386a0c6" />

