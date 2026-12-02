[[沁恒]] [[WCHLink]]

# 项目灵感

项目的一切源头来自于学院在大一开学发的纪念品——一个PCB键盘（项目地址：[Business Card - 立创开源硬件平台](https://oshwhub.com/loser20/business-card?jspm=hub.ss.lb.gc1&jlc_vid=RAVYAVFWEQIKU1EDQVNZAldSTgJcBAJTRVYLU1QCEgcxVlNfRlRbX1JfQFldUDtWKA4dDxMOAgNABAsL)）
与我当前的项目不同的是使用的主控芯片的CH582M，并且不具备NFC的功能且外围电路较为简单（着极有可能是我前面多次复刻没有成功的原因。）CH585M比CH582M有更高的运行频率和蓝牙速率，所以这是一个非常有价值的升级。

![IMG_20250916_211122.jpg](https://cosimo2233.oss-cn-guangzhou.aliyuncs.com/IMG_20250916_211122.jpg)
![IMG_20250916_200526.jpg](https://cosimo2233.oss-cn-guangzhou.aliyuncs.com/IMG_20250916_200526.jpg)
![IMG_20250916_200526.jpg](https://cosimo2233.oss-cn-guangzhou.aliyuncs.com/IMG_20250916_211122.jpg)
![IMG_20250916_191046.jpg](https://cosimo2233.oss-cn-guangzhou.aliyuncs.com/IMG_20250916_191046.jpg)
图示为焊接的图片。

# 电容触摸键盘的原理

[原项目网页]([PCB Bluetooth Keyboard - 立创开源硬件平台](https://oshwhub.com/zh_x/pcbbluetoothkeyboard?jlc_vid=RAVYAVFWEQIKU1EDQVNZAldSTgJcBAJTRVYLU1QCEgcxVlNfRlRbX1BfTlVeUztWKA4dDxMOAgNABAsL))
## 触摸按键电容产生原理

*在一般应用中，可用手指与触摸板的电容模型简化代替人体与触摸板的电容模型*![70b8e2bebc4d44ed9180bc865b151a2a.png](https://cosimo2233.oss-cn-guangzhou.aliyuncs.com/70b8e2bebc4d44ed9180bc865b151a2a.png)
PCB 上的触摸 pad（触摸按键）与附近的地构成寄生电容 CP。由于人体电容的存在，当手指触摸按键后，引入电容 CF 并上 CP，使得总电容增加，总电容 CX可以表示为：CX=CP+CF。引起的电容变化 ΔC=CF≈0.1∼5pF。触摸电容变化如图下所示:
![bbe33901601d418dbf80aef75f49d466.png](https://cosimo2233.oss-cn-guangzhou.aliyuncs.com/bbe33901601d418dbf80aef75f49d466.png)

沁恒微电子的触摸检测模块运用静电容检测技术，单片机的触摸通道连接PCB触摸pad，等效电容（包括感应电容和寄生电容）与芯片内部触摸模块相连。触摸功能启用后，该模块对等效电容进行充放电。无外部干扰（如手指接触）时，充电电压稳定；手指触摸pad会使等效电容增加，导致充电电压降低。通过单片机内部ADC在相同充电时间内采集触摸通道电压值，与未触摸时的值比较，依据设定阈值判断按键的按下与抬起状态。**

在此基础上，沁恒微电子还推出了主动屏蔽和密集模式两种增强功能，进一步提升触摸按键的稳定性，并赋予其防水性能。主动屏蔽技术主要应用于低功耗蓝牙系列CH58x/CH59x芯片、RISC-V通用系列CH32L103芯片以及CH32V006/CH32V007芯片，而密集模式则适用于青稞RISC-V通用系列、Cortex-M通用系列和低功耗蓝牙系列芯片。
# 项目开始的起源

[[A7A]]

A7A解锁需要一个键盘输入密码，但是若随身携带一个键盘未免太过于麻烦。于是我想到了这个制作一个小键盘，尺寸最好和校园卡的尺寸一样。在画原理图到一半的时候，我看到了这个项目，于是放弃了元年来制作实体按键键盘的项目，转而投向使用这种电容触摸式键盘。

## 焊接过程

第一张板子焊接完成后，单片机在显微镜下观察应该式没有虚焊和短路，但是上电之后无法呗电脑识别，并且WCHLink也无法正常烧录，显示固件无法更新。查资料得WCHLink无法给CH585M烧录，需要使用WCHLinkE。

## 电源排查

- GND和+5V是否短路
- 5V是否在除typec的其他地方出现，若没有则可能有虚焊存在
- 检查LDO的供电

## 发现的现象

- LDO没有正常输出3.3V，输出的引脚对地电压为零。
- 更换LDO后仍然无法正常输出电压

## 排查的结论

在查看原理图之后发现无论是否使用电池供电，开关都必须打开，但是这块板子的开概论部分村子啊问题，开关的一个引脚无法正常让电压过来，子在将开关拆掉用锡短接后即可正常烧录。

# 目前项目依旧存在的缺陷

键盘无论是在有线连接还是无线连接的时候，刚上电都是能正常运行，虽然按键很飘，会多次触发（着 应该可以在软件层面解决[[滤波]] ，减少采样次数），但更大的问题是键盘在使用大概一分钟之后就无法正常工作，按键按下没有任何反应。