# 什么是PAD

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fdb6c583-41ed-4beb-ba9f-781f0dfa344a" />

一个Verilog数字模块的顶层中会有一些输入输出端口，俗称Port或者IO。这些端口中的一部分要外接到芯片封装上的管脚PIN上，而焊盘PAD就是模块端口与封装管脚之间的连接器。

在流片后，封装厂能够在PAD和PIN之间打线，从而把芯片端口与外部电路连接到一起。

<img width="600" alt="github配图-第 5 页" src="https://github.com/user-attachments/assets/07c6afb0-a647-44bc-8a2c-e675e598e542" />

**因此所有需要和外界相连的IO端口都必须要加PAD，仅用于和片内其他模块通讯的端口不用加PAD**

# 数字PAD的结构

一个数字输入PAD的结构如下图所示，它主要由焊盘与电路两部分构成

<img width="500" alt="github配图-第 2 页" src="https://github.com/user-attachments/assets/dc61779e-a81b-48e5-bfe4-02afee38f2c1" />

焊盘是一个用于焊线的金属块，它的面积一般比较大，保证封装厂可以把引线稳定的焊在上面

电路部分包含一些电压转换、静电保护（ESD）电路

PAD的右上角突起是PAD模块与核心电路模块之间的连接点

PAD的左右两侧分别有两组供电。其中Pre Driver供电一般与核心电路的VDD与VSS相连，Post Driver供电是PAD Ring专属的供电，其电压一般高于或等于核心电压。

**举个例子：**

在180nm工艺下，数字核心的工作电压一般是1.8V，因此Pre Driver供电必须是1.8V，此时数字核心的输入输出电压也是1.8V。

但对于电路板上的其他元件而言3.3V、5V等电压才是常见的工作电压，1.8V电压是无法与其他芯片或元件兼容的。

此时需要在Post Driver上施加3.3V电压，数字PAD中的电压转换会将数字核心的输出电压转换成3.3V，或者将外部输入的电平信号转换成1.8V，从而实现1.8V与3.3V之间兼容。

# 数字PAD的分类

常见的数字PAD主要有三种：

### 1.输入输出PAD：

用于信号的输入和输出，一端连接核心电路，另一端用于封装打线

### 2.供电PAD：

供电PAD分为两种，分别用于Pre Driver与Post Driver的供电

在SimpleCase中，PVDD1R PVSS1R是Pre Driver的VDD与VSS，PVDD2R与PVSS2R是Post Driver的VDD与VSS。

可以看到PVDD1R与PVSS1R上各自有一个突起，这分别是给核心供电的VDD与VSS连接点，需要将它与数字核心的电源环接到一起，保证数字核心能被供上电。

<img width="800" alt="github配图-第 3 页" src="https://github.com/user-attachments/assets/80b1bbe3-dfe5-4947-bb72-c97cda554fed" />

### 3.FIll PAD：

FILL PAD是PAD之间的填充块

由于PAD的供电位于PAD的两侧，因此必须将两个PAD**严格紧密**地靠在一起才能保证两个PAD的电源回路连通。但受限于实际电路的尺寸要求，有时候会出现两个PAD之间有一定空隙但又插不下第三个PAD的情况，此时需要在这两个PAD之间填充FILL PAD

FILL PAD只是一个用于连通电源的金属块，因此它既没有内部电路也没有输入输出功能

<img width="1000" alt="github配图-第 4 页" src="https://github.com/user-attachments/assets/5064feb0-066a-47fa-8276-0f574dbd9a5f" />

FILL PAD有很多不同的宽度，图中展示了10um，20um与50um三种宽度，在PAD工艺库的文档中可以找到所有不同宽度的FILL PAD

除了条状FILL PAD以外还有一种弯折90°的FILL PAD，也就是图中的PCORNER，它可以把下边的PAD与右边的PAD连通起来

# 安装PAD的注意事项

### 1. 每组数字PAD必须紧密地贴靠在一起，并且每组贴在一起的PAD中必须至少包含一套供电PAD

### 2. 数字PAD和模拟PAD的供电结构不同，因此不能连在一起，数字PAD Ring与模拟PAD Ring之间必须空开一段距离或者用Cut Cell分割

# 手动加PAD

在写Verilog代码和制作数字版图时不需要特殊处理（例如使用SimpleCase中的top.v作为顶层，忽略掉pad.v与topWithPad.v）

在完成数字版图后将版图导入到Virtuoso中，手动添加并连接PAD

# 自动加PAD

如果PAD的数量比较多，手动添加PAD会非常繁琐，此时可以用综合与版图工具自动帮我们加PAD

自动加PAD需要在原本的Verilog顶层的基础上再加一个新的顶层，并在新的顶层中将PAD例化出来，以PIR这个PAD为例，它的`C`接口应当接到数字核心的Input端口上，`PAD`接口从新顶层的Input口接出去，这样综合工具在综合时就会自动在数字核心外围加上一圈PAD。

```verilog
module topWithPad (
    input           clk_p,        // 1KHz
    input           rstn_p,
    output [3:0]    led_p 
);
    wire clk,rstn;
    top dut(.clk(clk),.rstn(rstn),.led(led));
    PIR clk_pad(.C(clk),.PAD(clk_p));
    .......
endmodule
```

_代码中只需例化输入输出PAD即可、FILL PAD、CORNER以及电源PAD在版图工具中另行添加_

自动加PAD的DC综合流程与手动加PAD完全一致，只需确保顶层模块名、时钟与rst端口命名正确即可。



