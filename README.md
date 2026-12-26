# IoT Security All-in-One

IoT / 固件 / 硬件 / 底层安全研究资料库。只收**有研究价值**的内容：**攻击角度新颖**，或**利用难度极高**。
每周自动更新，正文快照归档在 [articles/INDEX.md](articles/INDEX.md)。

## 索引

<!-- INDEX:START -->

**设备与场景**

| 板块 | 篇 | 板块 | 篇 | 板块 | 篇 |
|:--|--:|:--|--:|:--|--:|
| [Openwrt](#openwrt) | 13 | [摄像头](#摄像头) | 13 | [无人机](#无人机) | 22 |
| [车机](#车机) | 24 | [充电桩](#充电桩) | 10 | [基站](#基站) | 14 |
| [防火墙](#防火墙) | 28 | [卫星安全](#卫星安全) | 16 | [打印机](#打印机) | 9 |
| [智能家居](#智能家居) | 21 | [机器人](#机器人) | 14 | [医疗设备](#医疗设备) | 8 |
| [工业控制](#工业控制) | 13 | [芯片安全](#芯片安全) | 57 | [RFID](#rfid) | 18 |
| [WIFI安全](#wifi安全) | 5 | [协议安全](#协议安全) | 25 | [硬件钱包](#硬件钱包) | 15 |
| [FUZZ](#fuzz) | 6 | | | | |

**技术专题**

| 板块 | 篇 | 板块 | 篇 |
|:--|--:|:--|--:|
| [安全启动](#安全启动) | 27 | [固件解密](#固件解密) | 38 |
| [故障注入](#故障注入) | 40 | [绕过ASLR](#绕过aslr) | 5 |

**资源与归档**

| 板块 | 篇 | 板块 | 篇 | 板块 | 篇 |
|:--|--:|:--|--:|:--|--:|
| [固件下载](#固件下载) | 18 | [虚拟机镜像](#虚拟机镜像) | 8 | [杂项](#杂项) | 38 |
| [文章快照](articles/INDEX.md) | 433 | [更新日志](#更新日志) | - | [收录标准](#收录标准) | - |

<!-- INDEX:END -->

## 学习路径

> 按依赖关系排的七步：**先能拆机读固件 → 再做静态分析/仿真 → 上靶场练手 → 挖 Web/协议 → 破加密拿密钥 → 做物理攻击 → 最后啃信任根**。
> 全部链接指向仓库内的本地快照，可直接读。

### ① 工程底子：拆机与固件接触

- [Brushing Up on Hardware Hacking Part 1：从设备识别到调试接口](articles/杂项/2019-01-01-Brushing-Up-on-Hardware-Hacking-Part-1-从设备识别到调试接口.md) —— 拆机、找测试点、定位 UART/JTAG
- [Brushing Up on Hardware Hacking Part 2：SPI、UART、PulseView 与 Flashrom](articles/杂项/2020-01-01-Brushing-Up-on-Hardware-Hacking-Part-2-SPI-UART-PulseView-与.md) —— SPI 抓包、UART shell、Flashrom 读固件
- [Brushing Up on Hardware Hacking Part 3：从固件提取到漏洞发现](articles/杂项/2021-01-01-Brushing-Up-on-Hardware-Hacking-Part-3-从固件提取到漏洞发现.md) —— 从固件提取走到漏洞发现
- [Reverse Engineering of Embedded Devices：拆解市售 SOHO 路由（24C3 经典）](articles/固件解密/2007-12-29-Reverse-Engineering-of-Embedded-Devices-拆解市售-SOHO-路由-24C3-经典.md) —— SOHO 路由拆解与固件逆向的标准流程

### ② 固件解包、分析与仿真

- [unblob：新一代固件解包器，处理嵌套与未知格式](articles/固件解密/2022-06-01-unblob-新一代固件解包器-处理嵌套与未知格式.md) —— 新一代解包器，处理嵌套与私有头
- [Binwalk：固件逆向与文件系统提取的事实标准工具](articles/固件解密/2023-06-01-Binwalk-固件逆向与文件系统提取的事实标准工具.md) —— 固件分析的事实标准入口
- [Firmware Fat Camp：给固件“减肥”，删掉多余组件缩小攻击面](articles/固件解密/2013-12-27-Firmware-Fat-Camp-给固件-减肥-删掉多余组件缩小攻击面.md) —— 裁剪固件、缩小攻击面
- [EMBA：面向固件安全分析的自动化流水线](articles/固件解密/2021-06-01-EMBA-面向固件安全分析的自动化流水线.md) —— 端到端固件审计流水线
- [FirmAE：给固件仿真打进“可执行”补丁的自动化框架（USENIX Sec 2020）](articles/虚拟机镜像/2020-08-12-FirmAE-给固件仿真打进-可执行-补丁的自动化框架-USENIX-Sec-2020.md) —— 把跑不起来的固件自动修到可执行
- [Firmadyne：全系统固件仿真的奠基性框架](articles/虚拟机镜像/2016-08-01-Firmadyne-全系统固件仿真的奠基性框架.md) —— 全系统仿真奠基框架

### ③ 靶场与复现环境

- [OWASP IoTGoat：故意留洞的 IoT 固件靶场](articles/虚拟机镜像/2018-10-01-OWASP-IoTGoat-故意留洞的-IoT-固件靶场.md) —— 故意留洞的固件靶场
- [RHme2 / RHme3 故障注入挑战解题合集（Riscure CTF）](articles/故障注入/2018-01-01-RHme2-RHme3-故障注入挑战解题合集-Riscure-CTF.md) —— 故障注入/侧信道 CTF 题集
- [Halucinator：不用 QEMU 全系统，也能把固件跑起来（固件重宿主）](articles/虚拟机镜像/2019-08-01-Halucinator-不用-QEMU-全系统-也能把固件跑起来-固件重宿主.md) —— MCU 固件重宿主
- [Firmware Analysis Toolkit (FAT)：把固件分析与仿真串成一条命令](articles/虚拟机镜像/2017-06-01-Firmware-Analysis-Toolkit-FAT-把固件分析与仿真串成一条命令.md) —— 解包 + 仿真一条命令

### ④ 设备 Web 面与协议

- [浅析 CGI 与 Lighttpd 之间的调用过程：路由器 Web 服务的攻击面入口](articles/杂项/2021-01-01-浅析-CGI-与-Lighttpd-之间的调用过程-路由器-Web-服务的攻击面入口.md) —— 路由器 Web 服务的调用链
- [Ruijie 路由器漏洞分析（看雪）](articles/Openwrt/2023-01-01-Ruijie-路由器漏洞分析-看雪.md) —— 国产路由器固件漏洞分析实例
- [DG50: ZigBee：IEEE 802.15.4 上的无线协议与安全模型（2015）](articles/协议安全/2015-04-14-DG50-ZigBee-IEEE-802-15-4-上的无线协议与安全模型-2015.md) —— ZigBee 安全模型与入网流程
- [MQTT：IoT 最主流的通信协议长什么样（FrOSCon 2018）](articles/协议安全/2018-08-26-MQTT-IoT-最主流的通信协议长什么样-FrOSCon-2018.md) —— IoT 最主流协议的认证与主题权限
- [Decoding the LoRa PHY：用 SDR 嗅探与注入 LoRa 帧（33C3）](articles/协议安全/2016-12-29-Decoding-the-LoRa-PHY-用-SDR-嗅探与注入-LoRa-帧-33C3.md) —— LoRa 嗅探与注入

### ⑤ 固件加密与密钥恢复

- [SonicOS 固件解密分析（2022）：企业防火墙的固件加密怎么破](articles/固件解密/2022-02-08-SonicOS-固件解密分析-2022-企业防火墙的固件加密怎么破.md) —— 企业防火墙固件解密
- [D-Link DIR3060 固件加密破解（Part 1）：解密例程静态分析](articles/固件解密/2021-01-01-D-Link-DIR3060-固件加密破解-Part-1-解密例程静态分析.md) —— 解密例程静态分析
- [破解乐鑫（Espressif）Flash 加密：从理论到实操](articles/固件解密/2024-01-01-破解乐鑫-Espressif-Flash-加密-从理论到实操.md) —— XTS-AES + eFuse 密钥体系
- [FACEB13D：猜出调试 AES 密钥，解锁 Nvidia CMP 170HX 里的 A100 核心（2026）](articles/固件解密/2026-09-13-FACEB13D-猜出调试-AES-密钥-解锁-Nvidia-CMP-170HX-里的-A100-核心-2026.md) —— 猜调试密钥 → 解固件 → 找洞
- [Self-encrypting deception：SSD 硬件全盘加密的固件级破解（35C3）](articles/固件解密/2018-12-29-Self-encrypting-deception-SSD-硬件全盘加密的固件级破解-35C3.md) —— 自加密 SSD 的固件级破解

### ⑥ 物理攻击：故障注入与侧信道

- [ChipWhisperer 官方 Tips & Tricks：毛刺硬件选型、亚周期精度与触发排障](articles/故障注入/2026-11-14-ChipWhisperer-官方-Tips-Tricks-毛刺硬件选型-亚周期精度与触发排障.md) —— 毛刺选型、精度与触发排障
- [findus / fault-injection-library：Pico Glitcher 软件框架 + 12 个 MCU 靶项目](articles/故障注入/2026-11-14-findus-fault-injection-library-Pico-Glitcher-软件框架-12-个-MCU-靶.md) —— 参数空间工程化与热图
- [ESP32 全安全模式双毛刺：绕过 Secure Boot 并读出 FEK/SBK（CVE-2019-15894 / CVE-2019-17391）](articles/故障注入/2019-09-01-ESP32-全安全模式双毛刺-绕过-Secure-Boot-并读出-FEK-SBK-CVE-2019-15894-CVE.md) —— 双电源域绕过 Secure Boot
- [RP2350 OTP 毛刺：割断 USB_OTP_VDD 后在 ~1.75ms 窗口篡改 OTP](articles/故障注入/2026-11-14-RP2350-OTP-毛刺-割断-USB_OTP_VDD-后在-1-75ms-窗口篡改-OTP.md) —— 割线 + 1.75ms 窗口
- [Laser Beams & Light Streams：自制低成本光攻击硬件（39C3）](articles/故障注入/2025-12-27-Laser-Beams-Light-Streams-自制低成本光攻击硬件-39C3.md) —— 自制低成本光攻击台架
- [ATECC608A 安全元件：两发激光故障读出 PIN hash（Coldcard Mk3 种子可窃）](articles/故障注入/2021-06-01-ATECC608A-安全元件-两发激光故障读出-PIN-hash-Coldcard-Mk3-种子可窃.md) —— 两发激光读 PIN hash

### ⑦ 启动链与信任根

- [Unfit to Boot: Breaking U-Boot's FIT Signature Verification](articles/安全启动/2026-07-09-Unfit-to-Boot-Breaking-U-Boot-s-FIT-Signature-Verification.md) —— U-Boot FIT 签名校验的 6 个漏洞
- [潜伏16年的UEFI漏洞：开机那几秒，你的所有防线都还没上线](articles/安全启动/2026-11-05-潜伏16年的UEFI漏洞-开机那几秒-你的所有防线都还没上线.md) —— Secure Boot 校验前执行代码
- [The One Weird Trick SecureROM Hates：用 UAF 从零构建 iOS 越狱（36C3）](articles/安全启动/2019-12-29-The-One-Weird-Trick-SecureROM-Hates-用-UAF-从零构建-iOS-越狱-36C3.md) —— checkm8：不可修复的启动链漏洞
- [Zynq-7000 Secure Boot：故障注入攻破 RSA 位流认证（WOOT'24）](articles/安全启动/2024-08-13-Zynq-7000-Secure-Boot-故障注入攻破-RSA-位流认证-WOOT-24.md) —— FPGA SoC 的 RSA 验签攻击
- [Not To Be Trusted：Android TEE 里的一串设计问题（39C3）](articles/芯片安全/2025-12-27-Not-To-Be-Trusted-Android-TEE-里的一串设计问题-39C3.md) —— Android TEE 的设计问题

## 按年份浏览

> 快照按**文章公开年份**倒序统计，共 **433** 篇。完整列表见 [articles/BY_YEAR.md](articles/BY_YEAR.md)（按年分组，每篇标注板块）。

| 年份 | 篇数 | 代表篇目 | 全年 |
|---|--:|---|---|
| 2026 | 109 | [PowerFuzz: Power-Based Black-Box Firmware Fuzzing](articles/FUZZ/2026-06-23-PowerFuzz-Power-Based-Black-Box-Firmware-Fuzzing.md)；[Vulnerability REsearch using VulHunt](articles/Openwrt/2026-02-20-Vulnerability-REsearch-using-VulHunt.md)；[Implementing OCPP 1.6 CentralSystem for Fun and Profit：自建充电桩后台（GLT 2026）](articles/充电桩/2026-04-11-Implementing-OCPP-1-6-CentralSystem-for-Fun-and-Profit-自建充电桩.md) | [全年](articles/BY_YEAR.md#2026-年109-篇) |
| 2025 | 49 | [Build a Fake Phone, Find Real Bugs：用 libafl-qemu 仿真高通 GPU 做模糊测试](articles/FUZZ/2025-12-29-Build-a-Fake-Phone-Find-Real-Bugs-用-libafl-qemu-仿真高通-GPU-做模糊.md)；[From WAN to NAS：Pwn2Own 的 SOHO 攻击面之旅（QNAP 路由 → TrueNAS）](articles/Openwrt/2025-08-09-From-WAN-to-NAS-Pwn2Own-的-SOHO-攻击面之旅-QNAP-路由-TrueNAS.md)；[Cracking open what makes Apple's Low-Latency WiFi so fast（39C3）](articles/WIFI安全/2025-12-28-Cracking-open-what-makes-Apple-s-Low-Latency-WiFi-so-fast-39.md) | [全年](articles/BY_YEAR.md#2025-年49-篇) |
| 2024 | 31 | [Digital Skeleton Keys：离线门禁系统的万能卡（EMF 2024）](articles/RFID/2024-06-01-Digital-Skeleton-Keys-离线门禁系统的万能卡-EMF-2024.md)；[Pwn2Own Automotive 2024：CHARX 充电桩漏洞分析（Part 1）](articles/充电桩/2024-07-17-Pwn2Own-Automotive-2024-CHARX-充电桩漏洞分析-Part-1.md)；[医疗设备行业的“静默风暴”：网络安全何时才被当回事（38C3）](articles/医疗设备/2024-12-29-医疗设备行业的-静默风暴-网络安全何时才被当回事-38C3.md) | [全年](articles/BY_YEAR.md#2024-年31-篇) |
| 2023 | 27 | [Ruijie 路由器漏洞分析（看雪）](articles/Openwrt/2023-01-01-Ruijie-路由器漏洞分析-看雪.md)；[逆向破解南京大学纯 CPU SAK28 FM1208 NFC 校园卡](articles/RFID/2023-01-01-逆向破解南京大学纯-CPU-SAK28-FM1208-NFC-校园卡.md)；[Updated Standard for Secure Satellite Communications: Analysis of Satellites, Attack Vectors, Existing Standards, and Enterprise and Security Architectures](articles/卫星安全/2023-10-29-Updated-Standard-for-Secure-Satellite-Communications-Analysi.md) | [全年](articles/BY_YEAR.md#2023-年27-篇) |
| 2022 | 22 | [Respirators, Runtime Errors, Regulations：医疗软件实现之路（mch2022）](articles/医疗设备/2022-07-23-Respirators-Runtime-Errors-Regulations-医疗软件实现之路-mch2022.md)；[Glitched on Earth by Humans: A Black-Box Security Evaluation of the SpaceX Starlink User Terminal](articles/卫星安全/2022-08-11-Glitched-on-Earth-by-Humans-A-Black-Box-Security-Evaluation.md)；[Lexmark 固件分析：打印机的固件安全与密钥处理](articles/固件解密/2022-01-01-Lexmark-固件分析-打印机的固件安全与密钥处理.md) | [全年](articles/BY_YEAR.md#2022-年22-篇) |
| 2021 | 26 | [小米路由器 Root 技术研究：从固件到持久化控制](articles/Openwrt/2021-01-01-小米路由器-Root-技术研究-从固件到持久化控制.md)；[身边的智能卡安全么？——IC 卡安全性初探](articles/RFID/2021-01-01-身边的智能卡安全么-IC-卡安全性初探.md)；[FragAttacks：Wi-Fi 帧聚合与分片引起的 12 个新漏洞](articles/WIFI安全/2021-05-11-FragAttacks-Wi-Fi-帧聚合与分片引起的-12-个新漏洞.md) | [全年](articles/BY_YEAR.md#2021-年26-篇) |
| 2020 | 20 | [ChameleonMini / ChameleonUltra：卡片模拟与克隆的开源方案](articles/RFID/2020-06-01-ChameleonMini-ChameleonUltra-卡片模拟与克隆的开源方案.md)；[SweynTooth：BLE SoC 协议栈的 16 个漏洞与 PoC（2020）](articles/协议安全/2020-02-01-SweynTooth-BLE-SoC-协议栈的-16-个漏洞与-PoC-2020.md)；[dlink-decrypt：D-Link 加密固件的自动解密脚本](articles/固件解密/2020-01-01-dlink-decrypt-D-Link-加密固件的自动解密脚本.md) | [全年](articles/BY_YEAR.md#2020-年20-篇) |
| 2019 | 30 | [Don't Ruck Us Too Hard：拿下 Ruckus 无线 AP 与控制器（36C3）](articles/Openwrt/2019-12-28-Don-t-Ruck-Us-Too-Hard-拿下-Ruckus-无线-AP-与控制器-36C3.md)；[Proxmark3：RFID 攻防的事实标准硬件与 Iceman 固件](articles/RFID/2019-01-01-Proxmark3-RFID-攻防的事实标准硬件与-Iceman-固件.md)；[50 万台起搏器召回、20 亿美元市值蒸发：一次医疗设备安全评估的连锁后果（Camp 2019）](articles/医疗设备/2019-08-22-50-万台起搏器召回-20-亿美元市值蒸发-一次医疗设备安全评估的连锁后果-Camp-2019.md) | [全年](articles/BY_YEAR.md#2019-年30-篇) |
| 2018 | 24 | [Turris：把“安全”做进开源路由器的设计里（FrOSCon 2018）](articles/Openwrt/2018-08-26-Turris-把-安全-做进开源路由器的设计里-FrOSCon-2018.md)；[RFID/NFC-Grundlagen：从渗透测试者视角看 RFID/NFC 选型（gpn18）](articles/RFID/2018-05-10-RFID-NFC-Grundlagen-从渗透测试者视角看-RFID-NFC-选型-gpn18.md)；[MQTT：IoT 最主流的通信协议长什么样（FrOSCon 2018）](articles/协议安全/2018-08-26-MQTT-IoT-最主流的通信协议长什么样-FrOSCon-2018.md) | [全年](articles/BY_YEAR.md#2018-年24-篇) |
| 2017 | 25 | [A look at TR-06FAIL：CPE 配置管理协议的更多灾难（SHA2017）](articles/Openwrt/2017-08-06-A-look-at-TR-06FAIL-CPE-配置管理协议的更多灾难-SHA2017.md)；[NFCGate：用两台安卓手机做 NFC 中继、篡改与 UID 克隆（EH2017）](articles/RFID/2017-04-14-NFCGate-用两台安卓手机做-NFC-中继-篡改与-UID-克隆-EH2017.md)；[KRACK：WPA2 四次握手密钥重装攻击](articles/WIFI安全/2017-10-16-KRACK-WPA2-四次握手密钥重装攻击.md) | [全年](articles/BY_YEAR.md#2017-年25-篇) |
| 2016 | 12 | [NexMon：逆向手机 Wi-Fi 固件，给 Nexus 5 打开监听模式（MRMCD）](articles/WIFI安全/2016-09-02-NexMon-逆向手机-Wi-Fi-固件-给-Nexus-5-打开监听模式-MRMCD.md)；[Medical Security Nightmares：医疗设备攻击与患者安全（MRMCD 2016）](articles/医疗设备/2016-09-02-Medical-Security-Nightmares-医疗设备攻击与患者安全-MRMCD-2016.md)；[Decoding the LoRa PHY：用 SDR 嗅探与注入 LoRa 帧（33C3）](articles/协议安全/2016-12-29-Decoding-the-LoRa-PHY-用-SDR-嗅探与注入-LoRa-帧-33C3.md) | [全年](articles/BY_YEAR.md#2016-年12-篇) |
| 2015 | 15 | [Beyond your cable modem：从有线调制解调器到数十万终端（32C3）](articles/Openwrt/2015-12-27-Beyond-your-cable-modem-从有线调制解调器到数十万终端-32C3.md)；[Unpatchable：当植入式医疗设备无法打补丁（32C3）](articles/医疗设备/2015-12-28-Unpatchable-当植入式医疗设备无法打补丁-32C3.md)；[DG50: ZigBee：IEEE 802.15.4 上的无线协议与安全模型（2015）](articles/协议安全/2015-04-14-DG50-ZigBee-IEEE-802-15-4-上的无线协议与安全模型-2015.md) | [全年](articles/BY_YEAR.md#2015-年15-篇) |
| 2014 | 13 | [Too Many Cooks：万物互联时代的 TR-069 大规模攻陷（31C3）](articles/Openwrt/2014-12-28-Too-Many-Cooks-万物互联时代的-TR-069-大规模攻陷-31C3.md)；[SATCOM Terminals: Hacking by Air, Sea, and Land](articles/卫星安全/2014-08-06-SATCOM-Terminals-Hacking-by-Air-Sea-and-Land.md)；[SS7: Locate. Track. Manipulate.：信令网上的定位与监听](articles/基站/2014-12-27-SS7-Locate-Track-Manipulate-信令网上的定位与监听.md) | [全年](articles/BY_YEAR.md#2014-年13-篇) |
| 2013 | 15 | [10 Years of Fun with Embedded Devices：OpenWrt 十年（30C3）](articles/Openwrt/2013-12-27-10-Years-of-Fun-with-Embedded-Devices-OpenWrt-十年-30C3.md)；[Building a safe NFC ticketing system：NFC 票务的安全设计与常见错误实现（30C3）](articles/RFID/2013-12-29-Building-a-safe-NFC-ticketing-system-NFC-票务的安全设计与常见错误实现-30C3.md)；[Hacking Medical Devices：医疗设备的通信面与安全研究（MRMCD 2013）](articles/医疗设备/2013-09-08-Hacking-Medical-Devices-医疗设备的通信面与安全研究-MRMCD-2013.md) | [全年](articles/BY_YEAR.md#2013-年15-篇) |
| 2011 | 4 | [Reverse-engineering a Qualcomm baseband：系统级逆向](articles/基站/2011-12-28-Reverse-engineering-a-Qualcomm-baseband-系统级逆向.md)；[SCADA and PLC Vulnerabilities in Correctional Facilities：监狱门禁 PLC 可被远程打开（28C3）](articles/工业控制/2011-12-27-SCADA-and-PLC-Vulnerabilities-in-Correctional-Facilities-监狱门.md)；[Hacking MFPs：用 PostScript 把多功能打印机变成攻击平台（28C3）](articles/打印机/2011-12-28-Hacking-MFPs-用-PostScript-把多功能打印机变成攻击平台-28C3.md) | [全年](articles/BY_YEAR.md#2011-年4-篇) |
| 2010 | 2 | [The Baseband Apocalypse：把基带当作独立攻击面](articles/基站/2010-12-28-The-Baseband-Apocalypse-把基带当作独立攻击面.md)；[无钥匙进入的接力攻击：现代汽车 PKE/PKES 系统的中继攻击（eprint 2010/332）](articles/车机/2010-06-01-无钥匙进入的接力攻击-现代汽车-PKE-PKES-系统的中继攻击-eprint-2010-332.md) | [全年](articles/BY_YEAR.md#2010-年2-篇) |
| 2008 | 2 | [反向工程密码学 RFID 标签：MIFARE Classic 的 Crypto-1 被完整攻破（USENIX Security 2008）](articles/RFID/2008-07-31-反向工程密码学-RFID-标签-MIFARE-Classic-的-Crypto-1-被完整攻破-USENIX-Secur.md) | [全年](articles/BY_YEAR.md#2008-年2-篇) |
| 2007 | 4 | [Practical RFID Attacks：用 OpenPCD/OpenPICC 读写、模拟与嗅探 13.56MHz 卡片（camp 2007）](articles/RFID/2007-08-10-Practical-RFID-Attacks-用-OpenPCD-OpenPICC-读写-模拟与嗅探-13-56MHz.md)；[Reverse Engineering of Embedded Devices：拆解市售 SOHO 路由（24C3 经典）](articles/固件解密/2007-12-29-Reverse-Engineering-of-Embedded-Devices-拆解市售-SOHO-路由-24C3-经典.md)；[Hacking SCADA：工控环境与 IT 安全的本质差异（24C3 经典）](articles/工业控制/2007-12-28-Hacking-SCADA-工控环境与-IT-安全的本质差异-24C3-经典.md) | [全年](articles/BY_YEAR.md#2007-年4-篇) |
| 2006 | 1 | [Router and Infrastructure Hacking：基础设施设备攻击方法论（2006 经典）](articles/防火墙/2006-12-28-Router-and-Infrastructure-Hacking-基础设施设备攻击方法论-2006-经典.md) | [全年](articles/BY_YEAR.md#2006-年1-篇) |
| 2005 | 2 | [Hacking OpenWRT：把家用无线路由变成可定制的 Linux 盒子（22C3 经典）](articles/Openwrt/2005-12-27-Hacking-OpenWRT-把家用无线路由变成可定制的-Linux-盒子-22C3-经典.md)；[Hacking CCTV：从无线频率到摄像头弱点（22C3 经典）](articles/摄像头/2005-12-27-Hacking-CCTV-从无线频率到摄像头弱点-22C3-经典.md) | [全年](articles/BY_YEAR.md#2005-年2-篇) |


> 注：年份取快照 front matter 的 `published`（原文发表时间），一篇经典演讲即使今年才归档，也归入它发表的那一年。

## 最新归档

> 按**收录时间**排序：专题补录的经典文章原文日期可能较早，但依然属于最近一次更新。

<!-- LATEST:START -->
| 收录 | 原文 | 板块 | 文章 |
|:--|:--|:--|:--|
| 2026-12-26 | 2015-12-27 | 芯片安全 | [Hardware-Trojaner in Security-Chips：安全芯片里的硬件木马（32C3）](articles/芯片安全/2015-12-27-Hardware-Trojaner-in-Security-Chips-安全芯片里的硬件木马-32C3.md) |
| 2026-12-26 | 2014-12-28 | 杂项 | [Forging the USB armory：从零打造一把硬件安全“瑞士军刀”（31C3）](articles/杂项/2014-12-28-Forging-the-USB-armory-从零打造一把硬件安全-瑞士军刀-31C3.md) |
| 2026-12-26 | 2014-12-28 | 芯片安全 | [Fernvale：基于（名义上）闭源 MT6260 SoC 的开源硬件/软件平台（31C3）](articles/芯片安全/2014-12-28-Fernvale-基于-名义上-闭源-MT6260-SoC-的开源硬件-软件平台-31C3.md) |
| 2026-12-26 | 2013-12-29 | 硬件钱包 | [Trezor: Bitcoin hardware wallet：把私钥关进硬件里的最早尝试（30C3）](articles/硬件钱包/2013-12-29-Trezor-Bitcoin-hardware-wallet-把私钥关进硬件里的最早尝试-30C3.md) |
| 2026-12-26 | 2013-12-29 | 芯片安全 | [Persistent, Stealthy, Remote-controlled Dedicated Hardware Malware：跨重启的硬件级后门（30C3）](articles/芯片安全/2013-12-29-Persistent-Stealthy-Remote-controlled-Dedicated-Hardware-Mal.md) |
| 2026-12-26 | 2013-12-28 | 芯片安全 | [Hardware Attacks, Advanced ARM Exploitation, and Android Hacking（30C3）](articles/芯片安全/2013-12-28-Hardware-Attacks-Advanced-ARM-Exploitation-and-Android-Hacki.md) |
| 2026-12-26 | 2013-12-28 | 芯片安全 | [Security of the IC Backside：从芯片背面攻击（30C3）](articles/芯片安全/2013-12-28-Security-of-the-IC-Backside-从芯片背面攻击-30C3.md) |
| 2026-12-26 | 2013-12-27 | 安全启动 | [Hardening hardware and choosing a #goodBIOS：一台抗 evil maid 的笔记本（30C3）](articles/安全启动/2013-12-27-Hardening-hardware-and-choosing-a-goodBIOS-一台抗-evil-maid-的笔记.md) |
| 2026-12-25 | 2014-12-28 | 芯片安全 | [Uncaging Microchips：芯片开封（decapsulation）的方法与设备（31C3）](articles/芯片安全/2014-12-28-Uncaging-Microchips-芯片开封-decapsulation-的方法与设备-31C3.md) |
| 2026-12-25 | 2014-12-27 | 工业控制 | [SCADA StrangeLove: Too Smart Grid in da Cloud（31C3）](articles/工业控制/2014-12-27-SCADA-StrangeLove-Too-Smart-Grid-in-da-Cloud-31C3.md) |
| 2026-12-25 | 2014-12-27 | 故障注入 | [Glitching For n00bs：电压毛刺入门实验（31C3）](articles/故障注入/2014-12-27-Glitching-For-n00bs-电压毛刺入门实验-31C3.md) |
| 2026-12-25 | 2014-12-27 | 芯片安全 | [AMD x86 SMU firmware analysis：x86 处理器里的系统管理单元固件（31C3）](articles/芯片安全/2014-12-27-AMD-x86-SMU-firmware-analysis-x86-处理器里的系统管理单元固件-31C3.md) |
| 2026-12-25 | 2013-12-29 | 芯片安全 | [The Exploration and Exploitation of an SD Memory Card：SD 卡里的控制器（30C3）](articles/芯片安全/2013-12-29-The-Exploration-and-Exploitation-of-an-SD-Memory-Card-SD-卡里的.md) |
| 2026-12-25 | 2013-12-28 | 车机 | [Script Your Car!：用免提套件把车机变成可编程的联网终端（30C3）](articles/车机/2013-12-28-Script-Your-Car-用免提套件把车机变成可编程的联网终端-30C3.md) |
| 2026-12-25 | 2013-12-27 | Openwrt | [10 Years of Fun with Embedded Devices：OpenWrt 十年（30C3）](articles/Openwrt/2013-12-27-10-Years-of-Fun-with-Embedded-Devices-OpenWrt-十年-30C3.md) |
| 2026-12-25 | 2013-12-27 | 固件解密 | [An introduction to Firmware Analysis：拿得到、解得出、认得清（30C3）](articles/固件解密/2013-12-27-An-introduction-to-Firmware-Analysis-拿得到-解得出-认得清-30C3.md) |
<!-- LATEST:END -->

全部归档见 [articles/INDEX.md](articles/INDEX.md)。

## Openwrt

> 路由器与固件层面的漏洞挖掘、Root 与固件升级链

- [浅析 LuCI 系统的漏洞挖掘技术](https://mp.weixin.qq.com/s/kBOfQhNHZCFNNzu_euLIgA)
- [Vulnerability REsearch using VulHunt](articles/Openwrt/2026-02-20-Vulnerability-REsearch-using-VulHunt.md) · [原文](https://www.binarly.io/blog/vulnerability-research-using-vulhunt)
- [Hacking OpenWRT：把家用无线路由变成可定制的 Linux 盒子（22C3 经典）](articles/Openwrt/2005-12-27-Hacking-OpenWRT-把家用无线路由变成可定制的-Linux-盒子-22C3-经典.md) · [原文](https://media.ccc.de/v/22C3-1099-en-hacking_openwrt)
- [From WAN to NAS：Pwn2Own 的 SOHO 攻击面之旅（QNAP 路由 → TrueNAS）](articles/Openwrt/2025-08-09-From-WAN-to-NAS-Pwn2Own-的-SOHO-攻击面之旅-QNAP-路由-TrueNAS.md) · [原文](https://media.ccc.de/v/why2025-99-from-wan-to-nas-a-pwn2own-journey-through-the-soho-attack-surface)
- [Taking Apart A Telekom Router：Speedport Smart 3 固件提取与改机](articles/Openwrt/2026-10-31-Taking-Apart-A-Telekom-Router-Speedport-Smart-3-固件提取与改机.md) · [原文](https://media.ccc.de/v/dhcp26-126-taking-apart-a-telekom-router)
- [Turris：把“安全”做进开源路由器的设计里（FrOSCon 2018）](articles/Openwrt/2018-08-26-Turris-把-安全-做进开源路由器的设计里-FrOSCon-2018.md) · [原文](https://media.ccc.de/v/froscon2018-2104-turris_secure_open_source_router)
- [Ruijie 路由器漏洞分析（看雪）](articles/Openwrt/2023-01-01-Ruijie-路由器漏洞分析-看雪.md) · [原文](https://bbs.kanxue.com/thread-277386.htm)
- [小米路由器 Root 技术研究：从固件到持久化控制](articles/Openwrt/2021-01-01-小米路由器-Root-技术研究-从固件到持久化控制.md) · [原文](https://blog.thalium.re/posts/rooting-xiaomi-wifi-routers/)
- [Don't Ruck Us Too Hard：拿下 Ruckus 无线 AP 与控制器（36C3）](articles/Openwrt/2019-12-28-Don-t-Ruck-Us-Too-Hard-拿下-Ruckus-无线-AP-与控制器-36C3.md) · [原文](https://media.ccc.de/v/36c3-10816-don_t_ruck_us_too_hard_-_owning_ruckus_ap_devices)
- [Too Many Cooks：万物互联时代的 TR-069 大规模攻陷（31C3）](articles/Openwrt/2014-12-28-Too-Many-Cooks-万物互联时代的-TR-069-大规模攻陷-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6166_-_en_-_saal_6_-_201412282145_-_too_many_cooks_-_exploiting_the_internet-of-tr-069_things_-_lior_oppenheim_-_shahar_tal)
- [Beyond your cable modem：从有线调制解调器到数十万终端（32C3）](articles/Openwrt/2015-12-27-Beyond-your-cable-modem-从有线调制解调器到数十万终端-32C3.md) · [原文](https://media.ccc.de/v/32c3-7133-beyond_your_cable_modem)
- [A look at TR-06FAIL：CPE 配置管理协议的更多灾难（SHA2017）](articles/Openwrt/2017-08-06-A-look-at-TR-06FAIL-CPE-配置管理协议的更多灾难-SHA2017.md) · [原文](https://media.ccc.de/v/SHA2017-176-a_look_at_tr-06fail_and_other_cpe_configuration_management_disasters)
- [10 Years of Fun with Embedded Devices：OpenWrt 十年（30C3）](articles/Openwrt/2013-12-27-10-Years-of-Fun-with-Embedded-Devices-OpenWrt-十年-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5497_-_en_-_saal_g_-_201312271400_-_10_years_of_fun_with_embedded_devices_-_nbd)

## 摄像头

> IPC / NVR 类设备的认证绕过与 RCE

- [Exploiting a Chinese camera for fun（CVE-2024-48214）](https://medium.com/%40shenhavmor/exploiting-a-chinese-camera-for-fun-cve-2024-48214-2d56848870c2)
- [TPLink-Tapo C310](https://sizeof.cat/post/tp-link-tapo-c310-camera/)
- [Hikvision 摄像头后门固件分析（2017）](articles/摄像头/2017-01-01-Hikvision-摄像头后门固件分析-2017.md) · [原文](https://ipvm.com/reports/hikvision-backdoor)
- [Hacking CCTV：从无线频率到摄像头弱点（22C3 经典）](articles/摄像头/2005-12-27-Hacking-CCTV-从无线频率到摄像头弱点-22C3-经典.md) · [原文](https://media.ccc.de/v/22C3-605-de-hacking_cctv)
- [Hacking CCTVS + public space：把监控摄像头变成表达渠道（gpn19）](articles/摄像头/2019-05-31-Hacking-CCTVS-public-space-把监控摄像头变成表达渠道-gpn19.md) · [原文](https://media.ccc.de/v/gpn19-54-hacking-cctvs-public-space)
- [libobscura: Cameras are difficult：自己写一套摄像头软件栈（38C3）](articles/摄像头/2024-12-27-libobscura-Cameras-are-difficult-自己写一套摄像头软件栈-38C3.md) · [原文](https://media.ccc.de/v/38c3-libobscura-cameras-are-difficult)
- [逆向平板电脑的摄像头驱动：ACPI、寄存器与内核开发（eh23）](articles/摄像头/2026-04-03-逆向平板电脑的摄像头驱动-ACPI-寄存器与内核开发-eh23.md) · [原文](https://media.ccc.de/v/eh23-how-i-reverse-engineered-my-tablets-camera-driver)
- [拆开单反：逆向 Canon EOS 5D Mark II 的图像传感器（gpn23）](articles/摄像头/2025-06-21-拆开单反-逆向-Canon-EOS-5D-Mark-II-的图像传感器-gpn23.md) · [原文](https://media.ccc.de/v/gpn23-315--you-press-the-button-we-do-the-rest-exploring-the-material-basis-of-digital-photography-by-reverse-engineering-the-image-sensor-of-the-canon-eos-5d-mark-ii-camera)
- [Mirai 源码：奠定 IoT 僵尸网络的经典样本](articles/摄像头/2016-10-01-Mirai-源码-奠定-IoT-僵尸网络的经典样本.md) · [原文](https://github.com/jgamblin/Mirai-Source-Code)
- [TP-Link Tapo C200 未授权 RCE（CVE-2021-4045）PoC](articles/摄像头/2021-09-01-TP-Link-Tapo-C200-未授权-RCE-CVE-2021-4045-PoC.md) · [原文](https://github.com/hacefresko/CVE-2021-4045)
- [TP-Link Tapo C100 漏洞分析：从云端接口到设备控制](articles/摄像头/2024-01-05-TP-Link-Tapo-C100-漏洞分析-从云端接口到设备控制.md) · [原文](https://pwner.gg/blog/2024-01-05-tp-link-tapo-c100)
- [TP-Link Tapo 系列研究合集：多个型号的漏洞与利用](articles/摄像头/2023-01-01-TP-Link-Tapo-系列研究合集-多个型号的漏洞与利用.md) · [原文](https://drmnsamoliu.github.io/index.html)
- [TP-Link Tapo C200 未授权 RCE 完整分析](articles/摄像头/2021-09-01-TP-Link-Tapo-C200-未授权-RCE-完整分析.md) · [原文](https://www.hacefresko.com/posts/tp-link-tapo-c200-unauthenticated-rce)

## 无人机

> 固件、协议、APP 与遥控链路

- [绿盟 2023 无人机安全报告](https://book.yunzhan365.com/tkgd/ghoo/mobile/index.html)
- [绿盟 2024 无人机安全报告](https://book.yunzhan365.com/tkgd/gmpv/mobile/index.html)
- [针对基于mavlink协议的无人机进行攻击](https://mp.weixin.qq.com/s/HfFqgQcgOyA_rmb3UFXhww)
- [无人机mavlink中间人攻击](https://mp.weixin.qq.com/s/gfzdWSlzBkc14fvG1n36Cg)
- [无人机MAVLINK协议安全剖析](https://mp.weixin.qq.com/s/WEivJpxTBSVcmAa5QvvDxQ)
- [基于模糊测试的小型多旋翼无人机漏洞分析](https://xz.aliyun.com/course-view?id=11)
- [315 晚会曝光：大疆无人机被劫持始末](articles/无人机/2016-03-15-315-晚会曝光-大疆无人机被劫持始末.md) · [原文](https://www.leiphone.com/category/zixun/aeqQVEI2hvyRBPDh.html)
- [DJI Mavic 3 固件研究（Part 1）：固件提取与架构分析](articles/无人机/2023-01-01-DJI-Mavic-3-固件研究-Part-1-固件提取与架构分析.md) · [原文](https://www.nozominetworks.com/blog/dji-mavic-3-drone-research-part-1-firmware-analysis)
- [DJI Mavic 3 漏洞分析（Part 2）：从固件缺陷到实际影响](articles/无人机/2023-02-01-DJI-Mavic-3-漏洞分析-Part-2-从固件缺陷到实际影响.md) · [原文](https://www.nozominetworks.com/blog/dji-mavic-3-drone-research-part-2-vulnerability-analysis)
- [DJI RM500 遥控器提权漏洞：从遥控器打进无人机链路](articles/无人机/2022-06-01-DJI-RM500-遥控器提权漏洞-从遥控器打进无人机链路.md) · [原文](https://icanhack.nl/blog/dji-rm500-privilege-escalation/)
- [DroneSploit：无人机渗透测试框架](articles/无人机/2020-01-01-DroneSploit-无人机渗透测试框架.md) · [原文](https://github.com/dhondta/dronesploit)
- [WTF DJI, UAV CTF?!：把 DJI Mini 系列打到自定义固件（camp2023）](articles/无人机/2023-08-18-WTF-DJI-UAV-CTF-把-DJI-Mini-系列打到自定义固件-camp2023.md) · [原文](https://media.ccc.de/v/camp2023-57063-wtf_dji_uav_ctf)
- [Wifibroadcast：改造廉价网卡做远距离无人机图传（36C3）](articles/无人机/2019-12-29-Wifibroadcast-改造廉价网卡做远距离无人机图传-36C3.md) · [原文](https://media.ccc.de/v/36c3-10630-wifibroadcast)
- [无人机安全简介：攻击面、通信链路与研究入口](articles/无人机/2022-01-01-无人机安全简介-攻击面-通信链路与研究入口.md) · [原文](https://payatu.com/blog/flying-securely-an-introduction-to-drone-security/)
- [无人机常见攻击方式：从信号干扰到协议劫持](articles/无人机/2019-01-01-无人机常见攻击方式-从信号干扰到协议劫持.md) · [原文](https://www.anquanke.com/post/id/82761)
- [用 Wireshark 解析无人机数据包：图传/遥控链路的逆向入门](articles/无人机/2020-01-01-用-Wireshark-解析无人机数据包-图传-遥控链路的逆向入门.md) · [原文](https://hackernoon.com/lang/zh/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E6%95%B0%E6%8D%AE%E5%8C%85%E8%A7%A3%E5%89%96%E4%BD%BF%E7%94%A8-wireshark-%E5%AF%B9%E6%97%A0%E4%BA%BA%E6%9C%BA%E8%BF%9B%E8%A1%8C%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B)
- [某无人机 APP 逆向分析：从移动端打进设备链路](articles/无人机/2022-01-01-某无人机-APP-逆向分析-从移动端打进设备链路.md) · [原文](https://v5le0n9.github.io/posts/ac4cb042.html)
- [某无人机漏洞挖掘实录：从接口到控制链路](articles/无人机/2022-06-01-某无人机漏洞挖掘实录-从接口到控制链路.md) · [原文](https://v5le0n9.github.io/posts/8a5081f6.html)
- [315 晚会报道的无人机是怎么被劫持的？](articles/无人机/2016-03-16-315-晚会报道的无人机是怎么被劫持的.md) · [原文](https://security.tencent.com/index.php/blog/msg/103)
- [攻防速写｜击穿 DJI 大疆控制设备的致命漏洞](articles/无人机/2024-01-01-攻防速写-击穿-DJI-大疆控制设备的致命漏洞.md) · [原文](https://www.ctfiot.com/232771.html)

**论文 / 理论综述**

- [几种小型UAV安全漏洞研究](https://ndxb.imu.edu.cn/__local/8/16/3D/02E8C65FA6BC939DC5776397BCE_8849FAC7_67446D.pdf)
- [针对 DJI 无人机的安全研究（NDSS 2023 论文）](articles/无人机/2023-02-27-针对-DJI-无人机的安全研究-NDSS-2023-论文.md) · [原文](https://www.ndss-symposium.org/wp-content/uploads/2023/02/ndss2023_f217_paper.pdf)

## 车机

> 车机、ECU、CAN 总线与整车攻击面

- [Mercedes 防盗器 ECU 过压毛刺：短暂恢复被熔断的 JTAG](articles/车机/2025-06-01-Mercedes-防盗器-ECU-过压毛刺-短暂恢复被熔断的-JTAG.md) · [原文](https://troopers.de/troopers25/talks/et37yq/)
- [MC9S12/HCS12 复位安全评估窗口毛刺：解锁 BDM 读全片 flash](articles/车机/2026-11-14-MC9S12-HCS12-复位安全评估窗口毛刺-解锁-BDM-读全片-flash.md) · [原文](https://github.com/wichers/mc9s12-voltage-glitch-attack)
- [Remote Attack to Tesla Model S：从 Wi-Fi 到 CAN 总线的远程控制（KeenLab 2016）](articles/车机/2016-09-19-Remote-Attack-to-Tesla-Model-S-从-Wi-Fi-到-CAN-总线的远程控制-KeenLab.md) · [原文](https://keenlab.tencent.com/en/2016/09/19/Keen-Security-Lab-of-Tencent-Car-Hacking-Research-Remote-Attack-to-Tesla-Cars/)
- [Remote Car Hacking：Jeep Cherokee 攻击面白皮书（Miller & Valasek）](articles/车机/2015-08-05-Remote-Car-Hacking-Jeep-Cherokee-攻击面白皮书-Miller-Valasek.md) · [原文](https://ioactive.com/wp-content/uploads/2018/05/IOActive_Remote_Car_Hacking-1.pdf)
- [Xiaomi 电动滑板车的新固件安全措施：BLE 锁与刷机防护的攻防演进](articles/车机/2022-09-15-Xiaomi-电动滑板车的新固件安全措施-BLE-锁与刷机防护的攻防演进.md) · [原文](https://robocoffee.de/?p=193)
- [Brightway 电动滑板车破解案例研究（Xiaomi 3 Lite / 4 Pro 代工方）](articles/车机/2023-02-22-Brightway-电动滑板车破解案例研究-Xiaomi-3-Lite-4-Pro-代工方.md) · [原文](https://robocoffee.de/?p=436)
- [LEQI Scooter Elite 技术分析：又一款滑板车固件被拆开](articles/车机/2026-11-24-LEQI-Scooter-Elite-技术分析-又一款滑板车固件被拆开.md) · [原文](https://robocoffee.de/?p=979)
- [NAVEE 就是 Xiaomi：共享平台滑板车的安全同源问题](articles/车机/2026-08-29-NAVEE-就是-Xiaomi-共享平台滑板车的安全同源问题.md) · [原文](https://robocoffee.de/?p=1015)
- [Brightway 安全再评估：Xiaomi 4 Pro（第二代）把刷机口彻底焊死](articles/车机/2023-06-01-Brightway-安全再评估-Xiaomi-4-Pro-第二代-把刷机口彻底焊死.md) · [原文](https://robocoffee.de/?p=897)
- [Xiaomi 滑板车产品谱系指南：哪些型号能刷、为什么](articles/车机/2026-11-25-Xiaomi-滑板车产品谱系指南-哪些型号能刷-为什么.md) · [原文](https://robocoffee.de/?p=424)
- [Pwn My Ride：用一个 AirPlay SDK 漏洞越狱 CarPlay 车机](articles/车机/2025-11-26-Pwn-My-Ride-用一个-AirPlay-SDK-漏洞越狱-CarPlay-车机.md) · [原文](https://media.ccc.de/v/god2025-56485-pwn-my-ride-jailbreaking-c)
- [无钥匙进入的接力攻击：现代汽车 PKE/PKES 系统的中继攻击（eprint 2010/332）](articles/车机/2010-06-01-无钥匙进入的接力攻击-现代汽车-PKE-PKES-系统的中继攻击-eprint-2010-332.md) · [原文](https://eprint.iacr.org/2010/332)
- [大众 MMX 车机（MIB）漏洞分析：从信息娱乐系统进入车内网络](articles/车机/2018-07-01-大众-MMX-车机-MIB-漏洞分析-从信息娱乐系统进入车内网络.md) · [原文](https://sector7.computest.nl/post/2018-07-mib/)
- [Black Hat Asia 2025：日产 Leaf 的远程利用](articles/车机/2025-04-01-Black-Hat-Asia-2025-日产-Leaf-的远程利用.md) · [原文](https://i.blackhat.com/Asia-25/Asia-25-Evdokimov-Remote-Exploitation-of-Nissan-Leaf.pdf)
- [Automotive microcontrollers：安全 ≠ 功能安全（SHA2017）](articles/车机/2017-08-05-Automotive-microcontrollers-安全-功能安全-SHA2017.md) · [原文](https://media.ccc.de/v/SHA2017-168-automotive_microcontrollers_safety_security)
- [Horror Stories from the Automotive Industry：50+ 汽车渗透测试中的真实问题（camp2023）](articles/车机/2023-08-17-Horror-Stories-from-the-Automotive-Industry-50-汽车渗透测试中的真实问题.md) · [原文](https://media.ccc.de/v/camp2023-57024-horror_stories_from_the_automotive_industry)
- [A Brief History of Automotive Insecurities：十年汽车攻防史（mch2022）](articles/车机/2022-07-24-A-Brief-History-of-Automotive-Insecurities-十年汽车攻防史-mch2022.md) · [原文](https://media.ccc.de/v/mch2022-252-a-brief-history-of-automotive-insecurities)
- [OBD-II：显然有缺陷的设计——我的汽车黑客入门（EMF 2026）](articles/车机/2026-07-19-OBD-II-显然有缺陷的设计-我的汽车黑客入门-EMF-2026.md) · [原文](https://media.ccc.de/v/emf2026-57-1-obd-ii-obviously-broken-design-too)
- [Unlocking the Road Ahead：汽车数字取证（37C3）](articles/车机/2023-12-27-Unlocking-the-Road-Ahead-汽车数字取证-37C3.md) · [原文](https://media.ccc.de/v/37c3-11935-unlocking_the_road_ahead_automotive_digital_forensics)
- [RollJam：30 美元的“万能钥匙”如何击破滚动码遥控（2015）](articles/车机/2015-08-01-RollJam-30-美元的-万能钥匙-如何击破滚动码遥控-2015.md) · [原文](https://samy.pl/rolljam/)
- [OwnStar：MITM 拦截 OnStar RemoteLink，定位/解锁/启动通用汽车（2015）](articles/车机/2015-01-01-OwnStar-MITM-拦截-OnStar-RemoteLink-定位-解锁-启动通用汽车-2015.md) · [原文](https://samy.pl/ownstar/)
- [Script Your Car!：用免提套件把车机变成可编程的联网终端（30C3）](articles/车机/2013-12-28-Script-Your-Car-用免提套件把车机变成可编程的联网终端-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5360_-_en_-_saal_2_-_201312281600_-_script_your_car_-_felix_tmbinc_domke)

**论文 / 理论综述**

- [Automotive HSMs - Architectural Challenges and Security Implications](articles/车机/2026-08-25-Automotive-HSMs-Architectural-Challenges-and-Security-Implic.md) · [原文](http://arxiv.org/abs/2608.25216v1)
- [腾讯科恩实验室：奔驰梅赛德斯车机安全研究](articles/车机/2018-01-01-腾讯科恩实验室-奔驰梅赛德斯车机安全研究.md) · [原文](https://keenlab.tencent.com/en/whitepapers/Mercedes_Benz_Security_Research_Report_Final.pdf)

## 充电桩

> EVSE 与 OCPP 相关研究

- [从蓝牙入侵充电桩](https://www.youtube.com/watch?v=8gNhfR1YZGA)
- [破解 Autel MaxiCharger](https://sector7.computest.nl/post/2024-08-pwn2own-automotive-autel-maxicharger/)
- [Pwn2Own Automotive 2024: Hacking the Autel MaxiCharger](articles/充电桩/2024-09-05-Pwn2Own-Automotive-2024-Hacking-the-Autel-MaxiCharger.md) · [原文](https://defion.security/en/research-labs/pwn2own-automotive-2024-hacking-the-autel-maxicharger/)
- [Pwn2Own Automotive 2024: Hacking the JuiceBox 40](articles/充电桩/2024-08-29-Pwn2Own-Automotive-2024-Hacking-the-JuiceBox-40.md) · [原文](https://defion.security/en/research-labs/pwn2own-automotive-2024-hacking-the-juicebox-40/)
- [Pwn2Own Automotive 2024: Hacking the ChargePoint Home Flex (and their cloud...)](articles/充电桩/2024-08-08-Pwn2Own-Automotive-2024-Hacking-the-ChargePoint-Home-Flex-an.md) · [原文](https://defion.security/en/research-labs/pwn2own-automotive-2024-hacking-the-chargepoint-home-flex-and-their-cloud/)
- [Pwn2Own Automotive 2024：CHARX 充电桩漏洞分析（Part 1）](articles/充电桩/2024-07-17-Pwn2Own-Automotive-2024-CHARX-充电桩漏洞分析-Part-1.md) · [原文](https://blog.ret2.io/2024/07/17/pwn2own-auto-2024-charx-bugs/)
- [Pwn2Own Automotive 2024：CHARX 充电桩漏洞利用（Part 2）](articles/充电桩/2024-07-24-Pwn2Own-Automotive-2024-CHARX-充电桩漏洞利用-Part-2.md) · [原文](https://blog.ret2.io/2024/07/24/pwn2own-auto-2024-charx-exploit/)
- [Low Energy to High Energy：通过蓝牙攻破附近的电动车充电桩（why2025）](articles/充电桩/2025-08-10-Low-Energy-to-High-Energy-通过蓝牙攻破附近的电动车充电桩-why2025.md) · [原文](https://media.ccc.de/v/why2025-100-low-energy-to-high-energy-hacking-nearby-ev-chargers-over-bluetooth)
- [Implementing OCPP 1.6 CentralSystem for Fun and Profit：自建充电桩后台（GLT 2026）](articles/充电桩/2026-04-11-Implementing-OCPP-1-6-CentralSystem-for-Fun-and-Profit-自建充电桩.md) · [原文](https://media.ccc.de/v/glt26-693-implementing-ocpp-1-6-centralsystem-for-fun-and-profit)
- [Ladeinfrastruktur für Elektroautos：充电基础设施扩张与安全缺失（34C3）](articles/充电桩/2017-12-27-Ladeinfrastruktur-f-r-Elektroautos-充电基础设施扩张与安全缺失-34C3.md) · [原文](https://media.ccc.de/v/34c3-9092-ladeinfrastruktur_fur_elektroautos_ausbau_statt_sicherheit)

## 基站

> 4G/5G 基站与核心网

- [NextEPC 漏洞分析](https://cellularsecurity.org/ransacked)
- [使用用户设备对 5G 基站进行攻击](https://www.trendmicro.com/en_gb/research/23/i/attacks-on-5g-infrastructure-from-users-devices.html)
- [Bringing Rust to the Pixel Baseband](articles/基站/2026-04-10-Bringing-Rust-to-the-Pixel-Baseband.md) · [原文](http://security.googleblog.com/2026/04/bringing-rust-to-pixel-baseband.html)
- [The Baseband Apocalypse：把基带当作独立攻击面](articles/基站/2010-12-28-The-Baseband-Apocalypse-把基带当作独立攻击面.md) · [原文](https://media.ccc.de/v/27c3-4090-en-baseband_apocalypse)
- [Reverse-engineering a Qualcomm baseband：系统级逆向](articles/基站/2011-12-28-Reverse-engineering-a-Qualcomm-baseband-系统级逆向.md) · [原文](https://media.ccc.de/v/28c3-4735-en-reverse_engineering_a_qualcomm_baseband)
- [Baseband Exploitation in 2013：LTE 时代的利用难度](articles/基站/2013-12-27-Baseband-Exploitation-in-2013-LTE-时代的利用难度.md) · [原文](https://media.ccc.de/v/30C3_-_5618_-_en_-_saal_1_-_201312272145_-_baseband_exploitation_in_2013_-_rpw_esizkur)
- [SS7: Locate. Track. Manipulate.：信令网上的定位与监听](articles/基站/2014-12-27-SS7-Locate-Track-Manipulate-信令网上的定位与监听.md) · [原文](https://media.ccc.de/v/31c3_-_6249_-_en_-_saal_1_-_201412271715_-_ss7_locate_track_manipulate_-_tobias_engel)
- [Mobile Data Interception from the Interconnection Link：Diameter 也能被滥用](articles/基站/2017-12-28-Mobile-Data-Interception-from-the-Interconnection-Link-Diame.md) · [原文](https://media.ccc.de/v/34c3-8879-mobile_data_interception_from_the_interconnection_link)
- [SIM card technology from A-Z：SIM/eSIM 攻击面全景](articles/基站/2019-12-27-SIM-card-technology-from-A-Z-SIM-eSIM-攻击面全景.md) · [原文](https://media.ccc.de/v/36c3-10737-sim_card_technology_from_a-z)
- [Advanced Hexagon Diag：在现货手机上玩转基带诊断协议](articles/基站/2020-12-28-Advanced-Hexagon-Diag-在现货手机上玩转基带诊断协议.md) · [原文](https://media.ccc.de/v/rc3-11397-advanced_hexagon_diag)
- [OpenRAN – 5G hacking just got a lot more interesting](articles/基站/2022-07-23-OpenRAN-5G-hacking-just-got-a-lot-more-interesting.md) · [原文](https://media.ccc.de/v/mch2022-273-openran-5g-hacking-just-got-a-lot-more-interesting)
- [Analyzing Cellular Basebands with FirmWire：开源基带分析平台](articles/基站/2023-08-17-Analyzing-Cellular-Basebands-with-FirmWire-开源基带分析平台.md) · [原文](https://media.ccc.de/v/camp2023-57330-analyzing_cellular_basebands_with_firmwire)
- [Over-The-Air Baseband Exploit：5G 手机上的远程基带 RCE（Black Hat USA 2021）](articles/基站/2021-08-04-Over-The-Air-Baseband-Exploit-5G-手机上的远程基带-RCE-Black-Hat-USA.md) · [原文](https://i.blackhat.com/USA21/Wednesday-Handouts/us-21-Over-The-Air-Baseband-Exploit-Gaining-Remote-Code-Execution-On-5G-Smartphones-wp.pdf)
- [Exploring TP-Link m7350 & porting rayhunter：便携路由改造与 IMSI Catcher 检测](articles/基站/2025-09-13-Exploring-TP-Link-m7350-porting-rayhunter-便携路由改造与-IMSI-Catch.md) · [原文](https://media.ccc.de/v/2025-537-exploring-tp-link-m7350-porting-rayhunter)

## 防火墙

> VPN / 防火墙 / 安全设备

- [FortiOS 关键漏洞分析（2025）](https://www.akamai.com/blog/security-research/2025-february-fortinet-critical-vulnerabilities)
- [PAN-OS 完整攻击链分析](https://www.horizon3.ai/attack-research/disclosures/palo-alto-expedition-from-n-day-to-full-compromise/)
- [Palo Alto 分析报告](https://mp.weixin.qq.com/s?__biz=MjM5NTc2MDYxMw==&mid=2458589341&idx=1&sn=c57db95a9d3d5f4d3d5993b9e4d2398e&chksm=b058fa0e9bed1058d3630a5e1eb6e07af731a0dd15a60c93ffc6f651afe5d8d410438491fea3&mpshare=1&scene=2&srcid=0208LPPhzgrDbMTj76w5Y3S0&sharer_shareinfo=d134b3645062ee3043dfb811bdfe2842&sharer_shareinfo_first=d134b3645062ee3043dfb811bdfe2842#rd)
- [Pre-Auth RCE in Zyxel GS1900 Exploited in the Wild as a Zero-Day](articles/防火墙/2026-11-03-Pre-Auth-RCE-in-Zyxel-GS1900-Exploited-in-the-Wild-as-a-Zero.md) · [原文](https://www.binarly.io/blog/zyxel-gs1900-rce-cve-2026-107441)
- [Additional Ivanti Connect Secure zero-days exploited in the wild (CVE-2026-111357, CVE-2026-118527)](articles/防火墙/2026-11-02-Additional-Ivanti-Connect-Secure-zero-days-exploited-in-the.md) · [原文](https://www.rapid7.com/blog/post/etr-additional-ivanti-connect-secure-zero-days-exploited-in-the-wild-cve-2026-111357-cve-2026-118527)
- [Inside KeyDrift: Analyzing historical UAT-11473 activity on Cisco SD-WAN](articles/防火墙/2026-10-29-Inside-KeyDrift-Analyzing-historical-UAT-11473-activity-on-C.md) · [原文](https://blog.talosintelligence.com/uat-11473-keydrift/)
- [Barracuda Networks is your new best friend (Barracuda Email Security Gateway Pre-Auth Remote Root RCE CVE-2026-116606 / CVE-2026-111560)](articles/防火墙/2026-11-06-Barracuda-Networks-is-your-new-best-friend-Barracuda-Email-S.md) · [原文](https://labs.watchtowr.com/barracuda-networks-is-your-new-best-friend-barracuda-email-security-gateway-pre-auth-remote-root-rce-cve-2026-116606-cve-2026-111560/)
- [PHP2Shell Exploitation on Check Point Gateway](articles/防火墙/2026-11-12-PHP2Shell-Exploitation-on-Check-Point-Gateway.md) · [原文](https://research.checkpoint.com/2026/php2shell-exploitation-on-check-point-gateway/)
- [Active Exploitation of May 2026 PAN-OS CVE-2026-0257 (Updated October 20)](articles/防火墙/2026-10-21-Active-Exploitation-of-May-2026-PAN-OS-CVE-2026-0257-Updated.md) · [原文](https://unit42.paloaltonetworks.com/active-exploitation-of-pan-os-cve-2026-0257/)
- [Here We Go Again (Citrix NetScaler DTLS Preauth Memory Overflow CVE-2026-88772)](articles/防火墙/2026-09-29-Here-We-Go-Again-Citrix-NetScaler-DTLS-Preauth-Memory-Overfl.md) · [原文](https://labs.watchtowr.com/here-we-go-again-citrix-netscaler-dtls-preauth-memory-overflow-cve-2026-88772/)
- [Oh Look, The Foot Gun Went Off Again (Citrix NetScaler PreAuth Command Injection CVE-2026-88771)](articles/防火墙/2026-09-28-Oh-Look-The-Foot-Gun-Went-Off-Again-Citrix-NetScaler-PreAuth.md) · [原文](https://labs.watchtowr.com/oh-look-the-foot-gun-went-off-again-citrix-netscaler-preauth-command-injection-cve-2026-88771/)
- [Is This A Joke? In The Auth Header? (F5 BIG-IP UnAuth Heap-Overflow to RCE CVE-2026-94127)](articles/防火墙/2026-09-24-Is-This-A-Joke-In-The-Auth-Header-F5-BIG-IP-UnAuth-Heap-Over.md) · [原文](https://labs.watchtowr.com/is-this-a-joke-in-the-auth-header-f5-big-ip-unauth-heap-overflow-to-rce-cve-2026-94127/)
- [You’re Back In The Room (Citrix NetScaler Pre-Auth RCE CVE-2026-8452(?))](articles/防火墙/2026-08-14-You-re-Back-In-The-Room-Citrix-NetScaler-Pre-Auth-RCE-CVE-20.md) · [原文](https://labs.watchtowr.com/youre-back-in-the-room-citrix-netscaler-pre-auth-rce-cve-2026-8452/)
- [CitrixBleed To Infinity And Beyond (Citrix NetScaler Pre-Auth Memory Overread CVE-2026-8451)](articles/防火墙/2026-07-01-CitrixBleed-To-Infinity-And-Beyond-Citrix-NetScaler-Pre-Auth.md) · [原文](https://labs.watchtowr.com/citrixbleed-to-infinity-and-beyond-citrix-netscaler-pre-auth-memory-overread-cve-2026-8451/)
- [Marking Your Own Homework (Check Point Remote Access VPN IKEv1 Authentication Bypass CVE-2026-50751)](articles/防火墙/2026-06-12-Marking-Your-Own-Homework-Check-Point-Remote-Access-VPN-IKEv.md) · [原文](https://labs.watchtowr.com/marking-your-own-homework-check-point-remote-access-vpn-ikev1-authentication-bypass-cve-2026-50751/)
- [More Evidence That Words Don't Mean What We Thought They Meant (Ivanti Sentry Pre-Auth OS Command Injection CVE-2026-10520)](articles/防火墙/2026-06-10-More-Evidence-That-Words-Don-t-Mean-What-We-Thought-They-Mea.md) · [原文](https://labs.watchtowr.com/more-evidence-that-words-dont-mean-what-we-thought-they-meant-ivanti-sentry-pre-auth-os-command-injection-cve-2026-10520/)
- [Ruckus Unleashed: Multiple vulnerabilities exploited](articles/防火墙/2025-07-21-Ruckus-Unleashed-Multiple-vulnerabilities-exploited.md) · [原文](https://defion.security/en/research-labs/ruckus-unleashed-multiple-vulnerabilities-exploited/)
- [Pull the Plug: FIRESTARTER Survives Patches, Reboots, and Your Incident Response Plan](articles/防火墙/2026-05-07-Pull-the-Plug-FIRESTARTER-Survives-Patches-Reboots-and-Your.md) · [原文](https://eclypsium.com/blog/firestarter-cisco-firewall-backdoor-survives-patches/)
- [Php2shell 的网络边缘处置手册：哪些安全设备还停在漏洞上](articles/防火墙/2026-11-11-Php2shell-的网络边缘处置手册-哪些安全设备还停在漏洞上.md) · [原文](https://eclypsium.com/blog/php2shell-network-appliances-status/)
- [Cato VPN 客户端：从分流上传到 SYSTEM 提权（CVE-2026-10739）](articles/防火墙/2026-10-01-Cato-VPN-客户端-从分流上传到-SYSTEM-提权-CVE-2026-10739.md) · [原文](https://blog.quarkslab.com/cato-vpn-client-split-tunnel-and-privilege-escalation-cve-2026-10739.html)
- [Don't Ruck Us Too Hard：攻破 Ruckus 无线 AP 与控制器（3 个 pre-auth RCE）](articles/防火墙/2019-12-28-Don-t-Ruck-Us-Too-Hard-攻破-Ruckus-无线-AP-与控制器-3-个-pre-auth-RCE.md) · [原文](https://media.ccc.de/v/36c3-10816-don_t_ruck_us_too_hard_-_owning_ruckus_ap_devices)
- [Router and Infrastructure Hacking：基础设施设备攻击方法论（2006 经典）](articles/防火墙/2006-12-28-Router-and-Infrastructure-Hacking-基础设施设备攻击方法论-2006-经典.md) · [原文](https://media.ccc.de/v/23C3-1700-en-router_and_infrastructure_hacking)
- [Defeating planned obsolescence：为 Cisco Meraki 交换机自研开源固件](articles/防火墙/2023-08-18-Defeating-planned-obsolescence-为-Cisco-Meraki-交换机自研开源固件.md) · [原文](https://media.ccc.de/v/camp2023-57142-defeating_planned_obsolescence_for_cisco_meraki_switches)
- [Ivanti Connect Secure RCE（CVE-2025-0282）：完整利用走查](articles/防火墙/2025-01-09-Ivanti-Connect-Secure-RCE-CVE-2025-0282-完整利用走查.md) · [原文](https://labs.watchtowr.com/exploitation-walkthrough-and-techniques-ivanti-connect-secure-rce-cve-2025-0282/)
- [PAN-OS 路径混淆认证绕过：nginx/Apache 行为差异如何绕过鉴权](articles/防火墙/2024-11-01-PAN-OS-路径混淆认证绕过-nginx-Apache-行为差异如何绕过鉴权.md) · [原文](https://slcyber.io/blog/nginx-apache-path-confusion-to-auth-bypass-in-pan-os/)
- [Check Point CVE-2024-24919：'Wrong Check Point' 信息泄露与绕过](articles/防火墙/2024-05-30-Check-Point-CVE-2024-24919-Wrong-Check-Point-信息泄露与绕过.md) · [原文](https://labs.watchtowr.com/check-point-wrong-check-point-cve-2024-24919/)
- [CVE-2025-22457 分析：Ivanti 边缘设备再遭在野利用](articles/防火墙/2025-04-01-CVE-2025-22457-分析-Ivanti-边缘设备再遭在野利用.md) · [原文](https://attackerkb.com/topics/0ybGQIkHzR/cve-2025-22457/rapid7-analysis)
- [SD-WAN a New Hop：软件定义广域网把边界安全带到哪里（35C3）](articles/防火墙/2018-12-27-SD-WAN-a-New-Hop-软件定义广域网把边界安全带到哪里-35C3.md) · [原文](https://media.ccc.de/v/35c3-9446-sd-wan_a_new_hop)

## 卫星安全

> 卫星终端与 GNSS

- [攻防速写｜我们拆了一台Starlink星链终端](https://mp.weixin.qq.com/s/QsLyWHp1zb89Gq7aXgWZwA)
- [Glitched on Earth by Humans: A Black-Box Security Evaluation of the SpaceX Starlink User Terminal](articles/卫星安全/2022-08-11-Glitched-on-Earth-by-Humans-A-Black-Box-Security-Evaluation.md) · [原文](https://i.blackhat.com/USA-22/Wednesday/US-22-Wouters-Glitched-On-Earth.pdf)
- [SATCOM Terminals: Hacking by Air, Sea, and Land](articles/卫星安全/2014-08-06-SATCOM-Terminals-Hacking-by-Air-Sea-and-Land.md) · [原文](https://www.blackhat.com/docs/us-14/materials/us-14-Santamarta-SATCOM-Terminals-Hacking-By-Air-Sea-And-Land-WP.pdf)
- [Don't look up：地球同步卫星上大量敏感链路是明文的](articles/卫星安全/2025-12-28-Don-t-look-up-地球同步卫星上大量敏感链路是明文的.md) · [原文](https://media.ccc.de/v/39c3-don-t-look-up-there-are-sensitive-internal-links-in-the-clear-on-geo-satellites)
- [Who cares about the Baltic Jammer：当导航系统“不理会”干扰机（R-Mode）](articles/卫星安全/2025-12-27-Who-cares-about-the-Baltic-Jammer-当导航系统-不理会-干扰机-R-Mode.md) · [原文](https://media.ccc.de/v/39c3-who-cares-about-the-baltic-jammer-terrestrial-navigation-in-the-baltic-sea-region)
- [Investigating the Iridium Satellite Network：用 SDR 监听铱星网络](articles/卫星安全/2024-12-27-Investigating-the-Iridium-Satellite-Network-用-SDR-监听铱星网络.md) · [原文](https://media.ccc.de/v/38c3-investigating-the-iridium-satellite-network)
- [Hacking yourself a satellite：抢救一颗失效的 BEESAT-1](articles/卫星安全/2024-12-28-Hacking-yourself-a-satellite-抢救一颗失效的-BEESAT-1.md) · [原文](https://media.ccc.de/v/38c3-hacking-yourself-a-satellite-recovering-beesat-1)
- [Iridium Pager Hacking：逆向铱星寻呼系统的始末](articles/卫星安全/2014-12-28-Iridium-Pager-Hacking-逆向铱星寻呼系统的始末.md) · [原文](https://media.ccc.de/v/31c3_-_6236_-_en_-_saal_1_-_201412281645_-_iridium_pager_hacking_-_sec_-_schneider)
- [osmo-gmr：卫星电话协议的开源实现与安全分析](articles/卫星安全/2014-12-27-osmo-gmr-卫星电话协议的开源实现与安全分析.md) · [原文](https://media.ccc.de/v/31c3_-_6267_-_en_-_saal_g_-_201412271600_-_osmo-gmr_what_s_up_with_sat-phones_-_sylvain_munaut)

**论文 / 理论综述**

- [SpyChain: Multi-Vector Supply Chain Attacks on Small Satellite Systems](articles/卫星安全/2025-10-08-SpyChain-Multi-Vector-Supply-Chain-Attacks-on-Small-Satellit.md) · [原文](http://arxiv.org/abs/2510.06535v2)
- [SatBleed: Security of Commoditized Communication Modules in Satellites](articles/卫星安全/2026-10-05-SatBleed-Security-of-Commoditized-Communication-Modules-in-S.md) · [原文](http://arxiv.org/abs/2610.06258v1)
- [Systematic Security Analysis of the Iridium Satellite Radio Link](articles/卫星安全/2026-03-12-Systematic-Security-Analysis-of-the-Iridium-Satellite-Radio.md) · [原文](http://arxiv.org/abs/2603.12062v1)
- [JANUS: Denial-of-Service Attack Against Beam Hopping in LEO Satellite Networks](articles/卫星安全/2026-09-17-JANUS-Denial-of-Service-Attack-Against-Beam-Hopping-in-LEO-S.md) · [原文](http://arxiv.org/abs/2609.19977v1)
- [Silent Subversion: Sensor Spoofing Attacks via Supply Chain Implants in Satellite Systems](articles/卫星安全/2026-03-11-Silent-Subversion-Sensor-Spoofing-Attacks-via-Supply-Chain-I.md) · [原文](http://arxiv.org/abs/2603.10388v1)
- [Updated Standard for Secure Satellite Communications: Analysis of Satellites, Attack Vectors, Existing Standards, and Enterprise and Security Architectures](articles/卫星安全/2023-10-29-Updated-Standard-for-Secure-Satellite-Communications-Analysi.md) · [原文](http://arxiv.org/abs/2310.19105v1)
- [SATversary: Adversarial Attacks and Defenses for Satellite Fingerprinting](articles/卫星安全/2025-06-06-SATversary-Adversarial-Attacks-and-Defenses-for-Satellite-Fi.md) · [原文](http://arxiv.org/abs/2506.06119v2)

## 打印机

> MFP 类设备的多漏洞面

- [通过三个步骤入侵打印机](https://www.crowdstrike.com/en-us/blog/how-to-compromise-a-printer-in-3-simple-steps/)
- [Sharp MFP 17 漏洞分析](https://pierrekim.github.io/blog/2024-06-27-sharp-mfp-17-vulnerabilities.html#pre-auth-memory-corruption)
- [Xerox WorkCentre 未授权 RCE 漏洞](https://swarm.ptsecurity.com/inside-xerox-workcentre-two-unauthenticated-rces/)
- [CVE-2024-0244 – A heap buffer overflow in the Canon MF753Cdw printer](articles/打印机/2026-09-24-CVE-2024-0244-A-heap-buffer-overflow-in-the-Canon-MF753Cdw-p.md) · [原文](https://www.thezdi.com/blog/2026/9/23/cve-2024-0244-a-heap-buffer-overflow-in-the-canon-mf753cdw-printer)
- [打印机攻击面与 PJL 后门：用打印语言控制设备](articles/打印机/2017-06-01-打印机攻击面与-PJL-后门-用打印语言控制设备.md) · [原文](https://www.contextis.com/en/blog/printer-exploitation)
- [Hacking Printers Wiki：打印机攻击知识库](articles/打印机/2026-11-24-Hacking-Printers-Wiki-打印机攻击知识库.md) · [原文](https://hacking-printers.net/wiki/index.php/Main_Page)
- [Print Me If You Dare：网络打印机作为通用 bot-node（28C3）](articles/打印机/2011-12-29-Print-Me-If-You-Dare-网络打印机作为通用-bot-node-28C3.md) · [原文](https://media.ccc.de/v/28c3-4780-en-print_me_if_you_dare)
- [Hacking MFPs：用 PostScript 把多功能打印机变成攻击平台（28C3）](articles/打印机/2011-12-28-Hacking-MFPs-用-PostScript-把多功能打印机变成攻击平台-28C3.md) · [原文](https://media.ccc.de/v/28c3-4871-en-hacking_mfps)
- [What The Fax?!：传真机作为内网入侵入口（35C3）](articles/打印机/2018-12-27-What-The-Fax-传真机作为内网入侵入口-35C3.md) · [原文](https://media.ccc.de/v/35c3-9462-what_the_fax)

## 智能家居

> 智能音箱、称重设备、DVB 等消费级设备

- [谷歌智能音箱安全分析](https://security.tencent.com/index.php/blog/msg/141)
- [Pwning Millions of Smart Weighing Machines with API and Hardware Hacking](https://spaceraccoon.dev/pwning-millions-smart-weighing-machines-api-hardware-hacking/)
- [Hack the Channel：DVB 接收机安全深度分析](https://www.synacktiv.com/en/publications/hack-the-channel-a-deep-dive-into-dvb-receiver-security)
- [Flicker and fall: rooting the Philips Hue Bridge both remotely and wirelessly](articles/智能家居/2026-06-08-Flicker-and-fall-rooting-the-Philips-Hue-Bridge-both-remotel.md) · [原文](https://blog.thalium.re/posts/rooting-the-philips-hue-bridge-remotely-and-wirelessly/)
- [Streaming Zero-Fi Shells to Your Smart Speaker](articles/智能家居/2025-06-11-Streaming-Zero-Fi-Shells-to-Your-Smart-Speaker.md) · [原文](https://blog.ret2.io/2025/06/11/pwn2own-soho-2024-sonos-exploit/)
- [Apple AirTag（nRF52832）电压毛刺解锁 APPROTECT 并转储固件](articles/智能家居/2026-11-14-Apple-AirTag-nRF52832-电压毛刺解锁-APPROTECT-并转储固件.md) · [原文](https://github.com/ensingerphilipp/airtag-glitch-dump-improved)
- [Chipolo 蓝牙追踪器：FI 绕调试锁 → 固件逆向 → 蓝牙栈 RCE](articles/智能家居/2024-12-27-Chipolo-蓝牙追踪器-FI-绕调试锁-固件逆向-蓝牙栈-RCE.md) · [原文](https://media.ccc.de/v/38c3-from-fault-injection-to-rce-analyzing-a-bluetooth-tracker)
- [Echo Hacking Wiki：Amazon Echo 固件提取与硬件分析](articles/智能家居/2017-06-01-Echo-Hacking-Wiki-Amazon-Echo-固件提取与硬件分析.md) · [原文](https://github.com/echohacking/wiki/wiki)
- [给小米（Yeelight）人体感应夜灯刷自定义固件](articles/智能家居/2026-11-24-给小米-Yeelight-人体感应夜灯刷自定义固件.md) · [原文](https://robocoffee.de/?p=849)
- [Hacking washing machines：洗衣机/洗碗机的私有总线与隐藏诊断口](articles/智能家居/2025-12-27-Hacking-washing-machines-洗衣机-洗碗机的私有总线与隐藏诊断口.md) · [原文](https://media.ccc.de/v/39c3-hacking-washing-machines)
- [利用任意文件写入与容器逃逸攻陷Home Assistant智能设备通过.pth注入与Supervisor API劫持](articles/智能家居/2026-11-28-利用任意文件写入与容器逃逸攻陷Home-Assistant智能设备通过-pth注入与Supervisor-API劫持.md) · [原文](https://xz.aliyun.com/news/93518)
- [Internet of Baby：智能婴儿监视器的隐私影响（EMF 2026）](articles/智能家居/2026-07-17-Internet-of-Baby-智能婴儿监视器的隐私影响-EMF-2026.md) · [原文](https://media.ccc.de/v/emf2026-220-1-internet-of-baby-the-privacy-implications-of-a-smart-nursery)
- [Smart Home - Smart Hack：一家平台的漏洞如何波及数百万设备（35C3）](articles/智能家居/2018-12-28-Smart-Home-Smart-Hack-一家平台的漏洞如何波及数百万设备-35C3.md) · [原文](https://media.ccc.de/v/35c3-9723-smart_home_-_smart_hack)
- [谷歌智能音箱安全分析：从语音助手设备到云端链路](articles/智能家居/2018-01-01-谷歌智能音箱安全分析-从语音助手设备到云端链路.md) · [原文](https://security.tencent.com/index.php/blog/msg/141)
- [Pwning Millions of Smart Weighing Machines：API 与硬件双路攻破体脂秤](articles/智能家居/2022-01-01-Pwning-Millions-of-Smart-Weighing-Machines-API-与硬件双路攻破体脂秤.md) · [原文](https://spaceraccoon.dev/pwning-millions-smart-weighing-machines-api-hardware-hacking/)
- [Hack the Channel：DVB 接收机安全深度分析](articles/智能家居/2023-01-01-Hack-the-Channel-DVB-接收机安全深度分析.md) · [原文](https://www.synacktiv.com/en/publications/hack-the-channel-a-deep-dive-into-dvb-receiver-security)
- [Unleash your smart-home devices：扫地机器人数据流与本地化改造（34C3）](articles/智能家居/2017-12-27-Unleash-your-smart-home-devices-扫地机器人数据流与本地化改造-34C3.md) · [原文](https://media.ccc.de/v/34c3-9147-unleash_your_smart-home_devices_vacuum_cleaning_robot_hacking)
- [A Smart Light Hacking Journey：攻破 Tuya 白牌智能灯（mch2022）](articles/智能家居/2022-07-26-A-Smart-Light-Hacking-Journey-攻破-Tuya-白牌智能灯-mch2022.md) · [原文](https://media.ccc.de/v/mch2022-191-a-smart-light-hacking-journey)
- [Hacking the Aeotec Smart Hub：加密 Flash、Secure Boot 与密钥恢复（why2025）](articles/智能家居/2025-08-11-Hacking-the-Aeotec-Smart-Hub-加密-Flash-Secure-Boot-与密钥恢复-why2.md) · [原文](https://media.ccc.de/v/why2025-101-hacking-the-aeotec-smart-hub-the-little-hub-that-could)
- [MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic](articles/智能家居/2026-12-09-MatterProbe-Directed-Greybox-Fuzzing-of-Vendor-Specific-Firm.md) · [原文](https://arxiv.org/abs/2612.12917)
- [Toniebox 逆向：儿童音频盒的自定义固件与自建云（37C3）](articles/智能家居/2023-12-27-Toniebox-逆向-儿童音频盒的自定义固件与自建云-37C3.md) · [原文](https://media.ccc.de/v/37c3-11993-toniebox_reverse_engineering)

## 机器人

> 机器人本体与控制链路

- [宇树GO1机器人分析](https://think-awesome.com/download_unitree_report)
- [Rogue Robots：工业机器人软件的老旧依赖与物理后果](articles/机器人/2017-05-03-Rogue-Robots-工业机器人软件的老旧依赖与物理后果.md) · [原文](https://www.trendmicro.com/vinfo/it/security/news/internet-of-things/rogue-robots-testing-industrial-robot-security)
- [Hacking Robots Before Skynet（POC 2017 演示稿）](articles/机器人/2017-11-01-Hacking-Robots-Before-Skynet-POC-2017-演示稿.md) · [原文](https://powerofcommunity.net/assets/v0/poc2017/lucas.pdf)
- [Vacuum robot security and privacy：扫地机器人五年后的攻击面](articles/机器人/2023-08-18-Vacuum-robot-security-and-privacy-扫地机器人五年后的攻击面.md) · [原文](https://media.ccc.de/v/camp2023-57158-vacuum_robot_security_and_privacy)
- [Sucking dust and cutting grass：逆向机器人并绕过安全机制](articles/机器人/2023-12-27-Sucking-dust-and-cutting-grass-逆向机器人并绕过安全机制.md) · [原文](https://media.ccc.de/v/37c3-11943-sucking_dust_and_cutting_grass_reversing_robots_and_bypassing_security)
- [Skynet Starter Kit：Unitree 机器人生态的端到端攻破（39C3）](articles/机器人/2025-12-28-Skynet-Starter-Kit-Unitree-机器人生态的端到端攻破-39C3.md) · [原文](https://media.ccc.de/v/39c3-skynet-starter-kit-from-embodied-ai-jailbreak-to-remote-takeover-of-humanoid-robots)
- [Smart vacuum cleaners as remote wiretapping devices：QNX 扫地机的窃听](articles/机器人/2019-04-21-Smart-vacuum-cleaners-as-remote-wiretapping-devices-QNX-扫地机的.md) · [原文](https://media.ccc.de/v/eh19-157-smart-vacuum-cleaners-as-remote-wiretapping-devices)
- [How (not) to build autonomous robots：配送机器人背后的工程与安全债](articles/机器人/2019-12-27-How-not-to-build-autonomous-robots-配送机器人背后的工程与安全债.md) · [原文](https://media.ccc.de/v/36c3-10601-how_not_to_build_autonomous_robots)
- [ROS 安全：机器人操作系统的攻击面权威分析（vandersanden/Dieber 等，2017）](articles/机器人/2017-09-01-ROS-安全-机器人操作系统的攻击面权威分析-vandersanden-Dieber-等-2017.md) · [原文](https://arxiv.org/abs/1709.08826)
- [dustcloud：小米扫地机器人逆向与免拆机 Root](articles/机器人/2026-11-24-dustcloud-小米扫地机器人逆向与免拆机-Root.md) · [原文](https://github.com/dgiese/dustcloud)
- [Dennis Giese：扫地机器人安全研究的长期档案](articles/机器人/2026-11-24-Dennis-Giese-扫地机器人安全研究的长期档案.md) · [原文](https://dontvacuum.me/)

**论文 / 理论综述**

- [Hacking Robots Before Skynet（技术附录）：工业与协作机器人的攻击面](articles/机器人/2017-07-01-Hacking-Robots-Before-Skynet-技术附录-工业与协作机器人的攻击面.md) · [原文](https://www.ioactive.com/wp-content/uploads/pdfs/Hacking-Robots-Before-Skynet-Technical-Appendix.pdf)
- [RIPA：针对 LLM 控制 ROS 2 机器人的感知向量提示注入](articles/机器人/2026-06-01-RIPA-针对-LLM-控制-ROS-2-机器人的感知向量提示注入.md) · [原文](https://arxiv.org/abs/2606.28649)
- [Seeing is Not Believing：打破机器人的物理-数字信任边界](articles/机器人/2026-09-01-Seeing-is-Not-Believing-打破机器人的物理-数字信任边界.md) · [原文](https://arxiv.org/abs/2609.08280)

## 医疗设备

> 植入式器械、医疗软件与临床设备

- [Unpatchable：当植入式医疗设备无法打补丁（32C3）](articles/医疗设备/2015-12-28-Unpatchable-当植入式医疗设备无法打补丁-32C3.md) · [原文](https://media.ccc.de/v/32c3-7273-unpatchable)
- [Listen to Your Heart：植入式心脏设备的安全与隐私（rC3）](articles/医疗设备/2021-12-28-Listen-to-Your-Heart-植入式心脏设备的安全与隐私-rC3.md) · [原文](https://media.ccc.de/v/rc3-2021-cwtv-272-listen-to-your-heart-s)
- [医疗设备行业的“静默风暴”：网络安全何时才被当回事（38C3）](articles/医疗设备/2024-12-29-医疗设备行业的-静默风暴-网络安全何时才被当回事-38C3.md) · [原文](https://media.ccc.de/v/38c3-the-ongoing-silent-storm-in-the-medical-devices-industry-and-since-when-cybersecurity-is-a-thing)
- [Respirators, Runtime Errors, Regulations：医疗软件实现之路（mch2022）](articles/医疗设备/2022-07-23-Respirators-Runtime-Errors-Regulations-医疗软件实现之路-mch2022.md) · [原文](https://media.ccc.de/v/mch2022-179-respirators-runtime-errors-regulations-a-journey-into-medical-software-realization)
- [Hacking Medical Devices：医疗设备的通信面与安全研究（MRMCD 2013）](articles/医疗设备/2013-09-08-Hacking-Medical-Devices-医疗设备的通信面与安全研究-MRMCD-2013.md) · [原文](https://media.ccc.de/v/MRMCD2013_-_5209_-_de_-_gate_104_-_201309081123_-_hacking_medical_devices_-_flo)
- [50 万台起搏器召回、20 亿美元市值蒸发：一次医疗设备安全评估的连锁后果（Camp 2019）](articles/医疗设备/2019-08-22-50-万台起搏器召回-20-亿美元市值蒸发-一次医疗设备安全评估的连锁后果-Camp-2019.md) · [原文](https://media.ccc.de/v/Camp2019-10288-500_000_recalled_pacemakers_2_billion_stock_value_loss)
- [Medical Security Nightmares：医疗设备攻击与患者安全（MRMCD 2016）](articles/医疗设备/2016-09-02-Medical-Security-Nightmares-医疗设备攻击与患者安全-MRMCD-2016.md) · [原文](https://media.ccc.de/v/MRMCD16-7742-medical_security_nightmares)
- [The sustainability of safety, security and privacy：要给 2043 年还在用的设备打补丁（36C3）](articles/医疗设备/2019-12-28-The-sustainability-of-safety-security-and-privacy-要给-2043-年还.md) · [原文](https://media.ccc.de/v/36c3-10924-the_sustainability_of_safety_security_and_privacy)


## 工业控制

> PLC、SCADA、电力与公用事业

- [A Deep Dive Into Unconstrained Code Execution on Siemens S7 PLCs（36C3）](articles/工业控制/2019-12-27-A-Deep-Dive-Into-Unconstrained-Code-Execution-on-Siemens-S7.md) · [原文](https://media.ccc.de/v/36c3-10709-a_deep_dive_into_unconstrained_code_execution_on_siemens_s7_plcs)
- [PLC-Blaster：只活在 PLC 里的蠕虫（32C3）](articles/工业控制/2015-12-27-PLC-Blaster-只活在-PLC-里的蠕虫-32C3.md) · [原文](https://media.ccc.de/v/32c3-7229-plc-blaster)
- [SCADA - Gateway to (s)hell：现场总线网关的固件与加密（34C3）](articles/工业控制/2017-12-30-SCADA-Gateway-to-s-hell-现场总线网关的固件与加密-34C3.md) · [原文](https://media.ccc.de/v/34c3-8956-scada_-_gateway_to_s_hell)
- [发电厂汽轮机控制系统的不安全本质（36C3）](articles/工业控制/2019-12-28-发电厂汽轮机控制系统的不安全本质-36C3.md) · [原文](https://media.ccc.de/v/36c3-10689-on_the_insecure_nature_of_turbine_control_systems_in_power_generation)
- [BlinkenCity：用长波无线电遥控路灯与发电厂（38C3）](articles/工业控制/2024-12-28-BlinkenCity-用长波无线电遥控路灯与发电厂-38C3.md) · [原文](https://media.ccc.de/v/38c3-blinkencity-radio-controlling-street-lamps-and-power-plants)
- [The Great Train Cyber Robbery：从 SCADA 到铁路安全的连锁后果（32C3）](articles/工业控制/2015-12-27-The-Great-Train-Cyber-Robbery-从-SCADA-到铁路安全的连锁后果-32C3.md) · [原文](https://media.ccc.de/v/32c3-7490-the_great_train_cyber_robbery)
- [No Magic, Just Modbus：OT 安全入门与攻击结构化分析（eh23）](articles/工业控制/2026-04-05-No-Magic-Just-Modbus-OT-安全入门与攻击结构化分析-eh23.md) · [原文](https://media.ccc.de/v/eh23-no-magic-just-modbus-einfuehrung-in-die-ot-sicherheit)
- [ICS stands for Insecure Control Systems：Pwn2Own Miami 五个 ICS 0day（mch2022）](articles/工业控制/2022-07-23-ICS-stands-for-Insecure-Control-Systems-Pwn2Own-Miami-五个-ICS.md) · [原文](https://media.ccc.de/v/mch2022-294-ics-stands-for-insecure-control-systems)
- [SCADA StrangeLove 2：西门子 ICS 漏洞与负责任披露的边界（30C3）](articles/工业控制/2013-12-28-SCADA-StrangeLove-2-西门子-ICS-漏洞与负责任披露的边界-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5582_-_en_-_saal_2_-_201312282300_-_scada_strangelove_2_-_repdet_-_sgordey)
- [Hacking SCADA：工控环境与 IT 安全的本质差异（24C3 经典）](articles/工业控制/2007-12-28-Hacking-SCADA-工控环境与-IT-安全的本质差异-24C3-经典.md) · [原文](https://media.ccc.de/v/24c3-2227-en-hacking_scada)
- [SCADA and PLC Vulnerabilities in Correctional Facilities：监狱门禁 PLC 可被远程打开（28C3）](articles/工业控制/2011-12-27-SCADA-and-PLC-Vulnerabilities-in-Correctional-Facilities-监狱门.md) · [原文](https://media.ccc.de/v/28c3-4661-en-scade_and_plc_vulnerabilities_in_correctional_facilities)
- [Do as I Say not as I Do：用引脚控制攻击篡改 PLC 的 I/O（33C3）](articles/工业控制/2016-12-29-Do-as-I-Say-not-as-I-Do-用引脚控制攻击篡改-PLC-的-I-O-33C3.md) · [原文](https://media.ccc.de/v/33c3-7853-do_as_i_say_not_as_i_do_stealth_modification_of_programmable_logic_controllers_i_o_by_pin_control_attack)
- [SCADA StrangeLove: Too Smart Grid in da Cloud（31C3）](articles/工业控制/2014-12-27-SCADA-StrangeLove-Too-Smart-Grid-in-da-Cloud-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6010_-_en_-_saal_1_-_201412271400_-_scada_strangelove_too_smart_grid_in_da_cloud_-_sergey_gordeychik_-_aleksandr_timorin)

## 芯片安全

> SoC / 微码 / 熔丝密钥

- [Last barrier destroyed, or compromise of Fuse Encryption Key for Intel Security Fuses](https://swarm.ptsecurity.com/last-barrier-destroyed-or-compromise-of-fuse-encryption-key-for-intel-security-fuses/)
- [Bypassing Android Hardware Attestation from the Analyst's Chair](articles/芯片安全/2026-08-11-Bypassing-Android-Hardware-Attestation-from-the-Analyst-s-Ch.md) · [原文](http://blog.quarkslab.com/bypassing-android-hardware-attestation.html)
- [Black Box Probing: a Security Analysis of Xiaomi's MJA1 Secure Chip](articles/芯片安全/2026-06-18-Black-Box-Probing-a-Security-Analysis-of-Xiaomi-s-MJA1-Secur.md) · [原文](http://blog.quarkslab.com/black-box-probing-a-security-analysis-of-xiaomis-mja1-secure-chip.html)
- [Supporting Rowhammer research to protect the DRAM ecosystem](articles/芯片安全/2025-09-16-Supporting-Rowhammer-research-to-protect-the-DRAM-ecosystem.md) · [原文](http://security.googleblog.com/2025/09/supporting-rowhammer-research-to.html)
- [Further Hardening Android GPUs](articles/芯片安全/2025-12-10-Further-Hardening-Android-GPUs.md) · [原文](http://security.googleblog.com/2025/12/further-hardening-android-gpus.html)
- [Don't let TEEs break your MPC](articles/芯片安全/2026-09-25-Don-t-let-TEEs-break-your-MPC.md) · [原文](https://blog.trailofbits.com/2026/09/25/dont-let-tees-break-your-mpc/)
- [GA100 数据中心 GPU PWMVID 电压毛刺实验台](articles/芯片安全/2026-11-14-GA100-数据中心-GPU-PWMVID-电压毛刺实验台.md) · [原文](https://github.com/kate-land/ga100vfi)
- [压电打火机 EMFI 打 DRAM 总线：笔记本 Linux 提权 root](articles/芯片安全/2024-10-07-压电打火机-EMFI-打-DRAM-总线-笔记本-Linux-提权-root.md) · [原文](https://www.da.vidbuchanan.co.uk/blog/dram-emfi.html)
- [利用AVX-512越界写漏洞CVE-2026-114938实现Java Base64解码远程代码执行](articles/芯片安全/2026-11-19-利用AVX-512越界写漏洞CVE-2026-114938实现Java-Base64解码远程代码执行.md) · [原文](https://xz.aliyun.com/news/93395)
- [Java4Shell：补 Java 之前，先看处理器（AVX-512 版本差异命中不同目标）](articles/芯片安全/2026-11-19-Java4Shell-补-Java-之前-先看处理器-AVX-512-版本差异命中不同目标.md) · [原文](https://eclypsium.com/blog/java4shell-patch-java-check-the-processor/)
- [Manipulating AI Models from the Hardware Up：从硬件层篡改 AI 计算基础设施](articles/芯片安全/2026-11-17-Manipulating-AI-Models-from-the-Hardware-Up-从硬件层篡改-AI-计算基础设施.md) · [原文](https://eclypsium.com/events/manipulating-ai-models-from-the-hardware-up/)
- [在 LKS32 运动控制 MCU 上运行自定义固件](articles/芯片安全/2026-11-24-在-LKS32-运动控制-MCU-上运行自定义固件.md) · [原文](https://robocoffee.de/?p=876)
- [Reverse engineering the Pixel TitanM2 firmware：谷歌安全芯片固件的逆向与仿真](articles/芯片安全/2025-12-28-Reverse-engineering-the-Pixel-TitanM2-firmware-谷歌安全芯片固件的逆向与仿.md) · [原文](https://media.ccc.de/v/39c3-reverse-engineering-the-pixel-titanm2-firmware)
- [Not To Be Trusted：Android TEE 里的一串设计问题（39C3）](articles/芯片安全/2025-12-27-Not-To-Be-Trusted-Android-TEE-里的一串设计问题-39C3.md) · [原文](https://media.ccc.de/v/39c3-not-to-be-trusted-a-fiasco-in-android-tees)
- [TrustZone-M(eh)：打破 ARMv8-M 的安全世界（36C3）](articles/芯片安全/2019-12-28-TrustZone-M-eh-打破-ARMv8-M-的安全世界-36C3.md) · [原文](https://media.ccc.de/v/36c3-10859-trustzone-m_eh_breaking_armv8-m_s_security)
- [TrustZone is not enough：用 CoreSight 调试组件补足嵌入式安全](articles/芯片安全/2017-12-30-TrustZone-is-not-enough-用-CoreSight-调试组件补足嵌入式安全.md) · [原文](https://media.ccc.de/v/34c3-8831-trustzone_is_not_enough)
- [Microarchitectural Attacks on Trusted Execution Environments（34C3）](articles/芯片安全/2017-12-27-Microarchitectural-Attacks-on-Trusted-Execution-Environments.md) · [原文](https://media.ccc.de/v/34c3-8950-microarchitectural_attacks_on_trusted_execution_environments)
- [Ramming Enclave Gates：TEE 屏蔽运行时的系统性漏洞评估（rC3）](articles/芯片安全/2020-12-29-Ramming-Enclave-Gates-TEE-屏蔽运行时的系统性漏洞评估-rC3.md) · [原文](https://media.ccc.de/v/rc3-11366-ramming_enclave_gates_a_systematic_vulnerability_assessment_of_tee_shielding_runtimes)
- [Plundervolt：不用 Rowhammer，用软件改电压翻比特（CVE-2019-11157）](articles/芯片安全/2019-12-27-Plundervolt-不用-Rowhammer-用软件改电压翻比特-CVE-2019-11157.md) · [原文](https://media.ccc.de/v/36c3-10883-plundervolt_flipping_bits_from_software_without_rowhammer)
- [From Silicon to Darude Sand-storm：逆向知名合成器的自定义 DSP 芯片（39C3）](articles/芯片安全/2025-12-27-From-Silicon-to-Darude-Sand-storm-逆向知名合成器的自定义-DSP-芯片-39C3.md) · [原文](https://media.ccc.de/v/39c3-from-silicon-to-darude-sand-storm-breaking-famous-synthesizer-dsps)
- [eMMC hacking：从一颗坏掉的 Galaxy S3 到芯片内代码执行（34C3）](articles/芯片安全/2017-12-27-eMMC-hacking-从一颗坏掉的-Galaxy-S3-到芯片内代码执行-34C3.md) · [原文](https://media.ccc.de/v/34c3-8784-emmc_hacking_or_how_i_fixed_long-dead_galaxy_s3_phones)
- [Hacking (with) a TPM：把 TPM 用起来（也把它当作攻击面）（36C3）](articles/芯片安全/2019-12-29-Hacking-with-a-TPM-把-TPM-用起来-也把它当作攻击面-36C3.md) · [原文](https://media.ccc.de/v/36c3-10564-hacking_with_a_tpm)
- [Hertzbleed：把 CPU 功耗侧信道变成远程计时攻击（2022）](articles/芯片安全/2022-06-14-Hertzbleed-把-CPU-功耗侧信道变成远程计时攻击-2022.md) · [原文](https://www.hertzbleed.com/)
- [Retbleed：用 Retbleed 绕过芯片级 Spectre 缓解（2022）](articles/芯片安全/2022-07-12-Retbleed-用-Retbleed-绕过芯片级-Spectre-缓解-2022.md) · [原文](https://comsec.ethz.ch/research/microarch/retbleed/)
- [Rowhammer.js：只靠 JavaScript 在浏览器里翻转 DRAM 位（2015）](articles/芯片安全/2015-07-01-Rowhammer-js-只靠-JavaScript-在浏览器里翻转-DRAM-位-2015.md) · [原文](https://github.com/IAIK/rowhammerjs)
- [Exploiting the DRAM rowhammer bug to gain kernel privileges（Project Zero 2015）](articles/芯片安全/2015-03-09-Exploiting-the-DRAM-rowhammer-bug-to-gain-kernel-privileges.md) · [原文](https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html)
- [AMD x86 SMU firmware analysis：x86 处理器里的系统管理单元固件（31C3）](articles/芯片安全/2014-12-27-AMD-x86-SMU-firmware-analysis-x86-处理器里的系统管理单元固件-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6103_-_en_-_saal_2_-_201412272145_-_amd_x86_smu_firmware_analysis_-_rudolf_marek)
- [Uncaging Microchips：芯片开封（decapsulation）的方法与设备（31C3）](articles/芯片安全/2014-12-28-Uncaging-Microchips-芯片开封-decapsulation-的方法与设备-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6084_-_en_-_saal_6_-_201412281130_-_uncaging_microchips_-_peter_laackmann_-_marcus_janke)
- [The Exploration and Exploitation of an SD Memory Card：SD 卡里的控制器（30C3）](articles/芯片安全/2013-12-29-The-Exploration-and-Exploitation-of-an-SD-Memory-Card-SD-卡里的.md) · [原文](https://media.ccc.de/v/30C3_-_5294_-_en_-_saal_1_-_201312291400_-_the_exploration_and_exploitation_of_an_sd_memory_card_-_bunnie_-_xobs)
- [Fernvale：基于（名义上）闭源 MT6260 SoC 的开源硬件/软件平台（31C3）](articles/芯片安全/2014-12-28-Fernvale-基于-名义上-闭源-MT6260-SoC-的开源硬件-软件平台-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6156_-_en_-_saal_1_-_201412282145_-_fernvale_an_open_hardware_and_software_platform_based_on_the_nominally_closed-source_mt6260_soc_-_bunnie_-_xobs)
- [Security of the IC Backside：从芯片背面攻击（30C3）](articles/芯片安全/2013-12-28-Security-of-the-IC-Backside-从芯片背面攻击-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5459_-__-_saal_1_-_201312282145_-_security_of_the_ic_backside_-_nedos)
- [Hardware Attacks, Advanced ARM Exploitation, and Android Hacking（30C3）](articles/芯片安全/2013-12-28-Hardware-Attacks-Advanced-ARM-Exploitation-and-Android-Hacki.md) · [原文](https://media.ccc.de/v/30C3_-_5193_-_en_-_saal_1_-_201312281715_-_hardware_attacks_advanced_arm_exploitation_and_android_hacking_-_stephen_a_ridley)
- [Persistent, Stealthy, Remote-controlled Dedicated Hardware Malware：跨重启的硬件级后门（30C3）](articles/芯片安全/2013-12-29-Persistent-Stealthy-Remote-controlled-Dedicated-Hardware-Mal.md) · [原文](https://media.ccc.de/v/30C3_-_5380_-_en_-_saal_2_-_201312291830_-_persistent_stealthy_remote-controlled_dedicated_hardware_malware_-_patrick_stewin)
- [Hardware-Trojaner in Security-Chips：安全芯片里的硬件木马（32C3）](articles/芯片安全/2015-12-27-Hardware-Trojaner-in-Security-Chips-安全芯片里的硬件木马-32C3.md) · [原文](https://media.ccc.de/v/32c3-7146-hardware-trojaner_in_security-chips)

**论文 / 理论综述**

- [TriSweep: A Four-Drone Swarm Framework for Electromagnetic Side-Channel Analysis](articles/芯片安全/2026-05-21-TriSweep-A-Four-Drone-Swarm-Framework-for-Electromagnetic-Si.md) · [原文](http://arxiv.org/abs/2605.22709v1)
- [Side-Channel Attacks on RISC-V Processors: Current Progress, Challenges, and Opportunities](articles/芯片安全/2021-06-16-Side-Channel-Attacks-on-RISC-V-Processors-Current-Progress-C.md) · [原文](http://arxiv.org/abs/2106.08877v1)
- [SoK: Where's the "up"?! A Comprehensive (bottom-up) Study on the Security of Arm Cortex-M Systems](articles/芯片安全/2024-01-27-SoK-Where-s-the-up-A-Comprehensive-bottom-up-Study-on-the-Se.md) · [原文](http://arxiv.org/abs/2401.15289v3)
- [One Exploit to Rule them All? On the Security of Drop-in Replacement and Counterfeit Microcontrollers](articles/芯片安全/2020-08-21-One-Exploit-to-Rule-them-All-On-the-Security-of-Drop-in-Repl.md) · [原文](http://arxiv.org/abs/2008.09710v1)
- [Hardware Security Evaluation of MAX 10 FPGA](articles/芯片安全/2019-10-11-Hardware-Security-Evaluation-of-MAX-10-FPGA.md) · [原文](http://arxiv.org/abs/1910.05086v1)
- [BugWhisperer: Fine-Tuning LLMs for SoC Hardware Vulnerability Detection](articles/芯片安全/2025-05-28-BugWhisperer-Fine-Tuning-LLMs-for-SoC-Hardware-Vulnerability.md) · [原文](http://arxiv.org/abs/2505.22878v1)
- [Rowhammer 原始论文：反复刷新同一行即可翻转相邻行比特（ISCA 2014）](articles/芯片安全/2014-06-14-Rowhammer-原始论文-反复刷新同一行即可翻转相邻行比特-ISCA-2014.md) · [原文](https://users.ece.cmu.edu/~yoonguk/papers/kim-isca14.pdf)
- [Rowhammer.js：用 JavaScript 在浏览器里触发 Rowhammer（DIMVA 2015）](articles/芯片安全/2015-05-12-Rowhammer-js-用-JavaScript-在浏览器里触发-Rowhammer-DIMVA-2015.md) · [原文](https://arxiv.org/abs/1505.02573)
- [Drammer：Android 手机上的确定性 Rowhammer（CCS 2016）](articles/芯片安全/2016-10-24-Drammer-Android-手机上的确定性-Rowhammer-CCS-2016.md) · [原文](https://arxiv.org/abs/1610.03526)
- [TRRespass：用锤击“多行”打穿 TRR 缓解（S&P 2020）](articles/芯片安全/2020-08-01-TRRespass-用锤击-多行-打穿-TRR-缓解-S-P-2020.md) · [原文](https://arxiv.org/abs/1908.03026)
- [Dedup Est Machina：用 Rowhammer 翻转指针窃取机密（S&P 2016）](articles/芯片安全/2016-05-22-Dedup-Est-Machina-用-Rowhammer-翻转指针窃取机密-S-P-2016.md) · [原文](https://arxiv.org/abs/1610.02829)
- [SMASH：同步多侧锤击，绕过现代 DRAM 防护（S&P 2021）](articles/芯片安全/2021-03-01-SMASH-同步多侧锤击-绕过现代-DRAM-防护-S-P-2021.md) · [原文](https://arxiv.org/abs/2103.03081)
- [Half-Double：跨行锤击让“相邻行防护”失效（Google）](articles/芯片安全/2021-05-12-Half-Double-跨行锤击让-相邻行防护-失效-Google.md) · [原文](https://arxiv.org/abs/2106.05850)
- [Blacksmith：面向现代 DRAM 的可扩展 Rowhammer（S&P 2022）](articles/芯片安全/2021-10-18-Blacksmith-面向现代-DRAM-的可扩展-Rowhammer-S-P-2022.md) · [原文](https://arxiv.org/abs/2110.09101)
- [Rowhammer 在 RISC-V / 嵌入式平台上的评估](articles/芯片安全/2023-02-20-Rowhammer-在-RISC-V-嵌入式平台上的评估.md) · [原文](https://arxiv.org/abs/2302.09544)
- [Rowhammer 的工程可复现性评估：成功率、时间与平台差异](articles/芯片安全/2020-06-13-Rowhammer-的工程可复现性评估-成功率-时间与平台差异.md) · [原文](https://arxiv.org/abs/2006.07671)
- [Meltdown：利用乱序执行与权限检查时序泄露内核内存](articles/芯片安全/2018-01-03-Meltdown-利用乱序执行与权限检查时序泄露内核内存.md) · [原文](https://meltdownattack.com/meltdown.pdf)
- [Spectre：利用分支预测污染诱导推测执行泄漏](articles/芯片安全/2018-01-03-Spectre-利用分支预测污染诱导推测执行泄漏.md) · [原文](https://spectreattack.com/spectre.pdf)
- [Spectre 与嵌入式处理器：Cortex-A/M 与 RISC-V 的系统性评估](articles/芯片安全/2020-02-15-Spectre-与嵌入式处理器-Cortex-A-M-与-RISC-V-的系统性评估.md) · [原文](https://arxiv.org/abs/2002.06639)
- [Spectre-BHB：分支历史缓冲区污染（ARM 白皮书）](articles/芯片安全/2022-03-08-Spectre-BHB-分支历史缓冲区污染-ARM-白皮书.md) · [原文](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Security%20Update%2008%20March%202022/Spectre-BHB%20White%20Paper%20v1.6.pdf)
- [ARM Trusted Firmware / OP-TEE 对 Meltdown/Spectre 的官方说明](articles/芯片安全/2018-02-07-ARM-Trusted-Firmware-OP-TEE-对-Meltdown-Spectre-的官方说明.md) · [原文](https://raw.githubusercontent.com/Linaro/website/2cff169892eed936388e815811c330bef24f6c34/_posts/previous/2018-02-07-meltdown-spectre-2.md)
- [Linux 内核视角的 Spectre 缓解与状态检查](articles/芯片安全/2018-01-04-Linux-内核视角的-Spectre-缓解与状态检查.md) · [原文](https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/spectre.html)
- [meltdownattack.com：漏洞披露、PoC 与厂商响应汇总](articles/芯片安全/2018-01-03-meltdownattack-com-漏洞披露-PoC-与厂商响应汇总.md) · [原文](https://meltdownattack.com/)

## RFID

> NFC / MIFARE / 智能卡

- [IC卡加密方式和基本常识](https://mp.weixin.qq.com/s/MC_gsU3lbOUfmkfKK_0RTQ)
- [反向工程密码学 RFID 标签：MIFARE Classic 的 Crypto-1 被完整攻破（USENIX Security 2008）](articles/RFID/2008-07-31-反向工程密码学-RFID-标签-MIFARE-Classic-的-Crypto-1-被完整攻破-USENIX-Secur.md) · [原文](https://www.usenix.org/legacy/event/sec08/tech/nohl.html)
- [NFCGate：用两台安卓手机做 NFC 中继、篡改与 UID 克隆（EH2017）](articles/RFID/2017-04-14-NFCGate-用两台安卓手机做-NFC-中继-篡改与-UID-克隆-EH2017.md) · [原文](https://media.ccc.de/v/EH2017-8502-nfcgate_-_nfc_security_analysis_with_smartphones)
- [Proxmark3：RFID 攻防的事实标准硬件与 Iceman 固件](articles/RFID/2019-01-01-Proxmark3-RFID-攻防的事实标准硬件与-Iceman-固件.md) · [原文](https://github.com/RfidResearchGroup/proxmark3)
- [ChameleonMini / ChameleonUltra：卡片模拟与克隆的开源方案](articles/RFID/2020-06-01-ChameleonMini-ChameleonUltra-卡片模拟与克隆的开源方案.md) · [原文](https://github.com/RfidResearchGroup/ChameleonMini)
- [Practical RFID Attacks：用 OpenPCD/OpenPICC 读写、模拟与嗅探 13.56MHz 卡片（camp 2007）](articles/RFID/2007-08-10-Practical-RFID-Attacks-用-OpenPCD-OpenPICC-读写-模拟与嗅探-13-56MHz.md) · [原文](https://media.ccc.de/v/cccamp07-en-1957-Practical_RFID_Attacks)
- [Building a safe NFC ticketing system：NFC 票务的安全设计与常见错误实现（30C3）](articles/RFID/2013-12-29-Building-a-safe-NFC-ticketing-system-NFC-票务的安全设计与常见错误实现-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5479_-_en_-_saal_6_-_201312291215_-_building_a_safe_nfc_ticketing_system_-_bughardy_-_eagle1753)
- [Attacking NFC mobile phones：早期 NFC 手机服务的安全评估（25C3）](articles/RFID/2008-12-29-Attacking-NFC-mobile-phones-早期-NFC-手机服务的安全评估-25C3.md) · [原文](https://media.ccc.de/v/25c3-2639-en-attacking_nfc_mobile_phones)
- [MIFARE Classic 静态加密 nonce 变体的攻破（eprint 2024/1275）](articles/RFID/2024-09-01-MIFARE-Classic-静态加密-nonce-变体的攻破-eprint-2024-1275.md) · [原文](https://eprint.iacr.org/2024/1275)
- [身边的智能卡安全么？——IC 卡安全性初探](articles/RFID/2021-01-01-身边的智能卡安全么-IC-卡安全性初探.md) · [原文](https://xz.aliyun.com/news/8265)
- [RFID 射频卡安全梳理：从低频到高频的攻击面](articles/RFID/2019-01-01-RFID-射频卡安全梳理-从低频到高频的攻击面.md) · [原文](https://stdio.io/1345)
- [逆向破解南京大学纯 CPU SAK28 FM1208 NFC 校园卡](articles/RFID/2023-01-01-逆向破解南京大学纯-CPU-SAK28-FM1208-NFC-校园卡.md) · [原文](https://blog.lyc8503.net/post/reverse-nju-cpu-card/)
- [Digital Skeleton Keys：离线门禁系统的万能卡（EMF 2024）](articles/RFID/2024-06-01-Digital-Skeleton-Keys-离线门禁系统的万能卡-EMF-2024.md) · [原文](https://media.ccc.de/v/emf2024-80-digital-skeleton-keys-we-ve-got-a-bone-to-pick)
- [Cracking HiTag2 Crypto：破解 125kHz 双向认证加密标签（EMF 2018）](articles/RFID/2018-08-31-Cracking-HiTag2-Crypto-破解-125kHz-双向认证加密标签-EMF-2018.md) · [原文](https://media.ccc.de/v/emf2018-73-cracking-hitag2-crypto)
- [Curious case of Indian metros：印度地铁票卡的 NFC 漏洞（camp2023）](articles/RFID/2023-08-19-Curious-case-of-Indian-metros-印度地铁票卡的-NFC-漏洞-camp2023.md) · [原文](https://media.ccc.de/v/camp2023-57308-curious_case_of_indian_metros)
- [Mifare：Nohl 首次公开 MIFARE 芯片的密码学弱点（24C3）](articles/RFID/2007-12-28-Mifare-Nohl-首次公开-MIFARE-芯片的密码学弱点-24C3.md) · [原文](https://media.ccc.de/v/24c3-2378-en-mifare_security)
- [In Soviet Russia Smart Card Hacks You：智能卡驱动把攻击者送进系统（35C3）](articles/RFID/2018-12-29-In-Soviet-Russia-Smart-Card-Hacks-You-智能卡驱动把攻击者送进系统-35C3.md) · [原文](https://media.ccc.de/v/35c3-9346-in_soviet_russia_smart_card_hacks_you)
- [RFID/NFC-Grundlagen：从渗透测试者视角看 RFID/NFC 选型（gpn18）](articles/RFID/2018-05-10-RFID-NFC-Grundlagen-从渗透测试者视角看-RFID-NFC-选型-gpn18.md) · [原文](https://media.ccc.de/v/gpn18-79-rfid-nfc-grundlagen-a-pentesters-perspective)

**论文 / 理论综述**


## WIFI安全

> 802.11 协议层漏洞

- [KRACK：WPA2 四次握手密钥重装攻击](articles/WIFI安全/2017-10-16-KRACK-WPA2-四次握手密钥重装攻击.md) · [原文](https://www.krackattacks.com/)
- [FragAttacks：Wi-Fi 帧聚合与分片引起的 12 个新漏洞](articles/WIFI安全/2021-05-11-FragAttacks-Wi-Fi-帧聚合与分片引起的-12-个新漏洞.md) · [原文](https://www.fragattacks.com/)
- [NexMon：逆向手机 Wi-Fi 固件，给 Nexus 5 打开监听模式（MRMCD）](articles/WIFI安全/2016-09-02-NexMon-逆向手机-Wi-Fi-固件-给-Nexus-5-打开监听模式-MRMCD.md) · [原文](https://media.ccc.de/v/MRMCD16-7748-nexmon_-_make_wi-fi_hacking_on_smartphones_great_again)
- [Cracking open what makes Apple's Low-Latency WiFi so fast（39C3）](articles/WIFI安全/2025-12-28-Cracking-open-what-makes-Apple-s-Low-Latency-WiFi-so-fast-39.md) · [原文](https://media.ccc.de/v/39c3-cracking-open-what-makes-apple-s-low-latency-wifi-so-fast)
- [WPA2 KRACK 漏洞综合分析报告（安天）](articles/WIFI安全/2017-10-17-WPA2-KRACK-漏洞综合分析报告-安天.md) · [原文](https://www.antiy.com/response/krack.html)

## 协议安全

> 蓝牙、无线电与通用协议栈

- [无线电安全攻防之蓝牙协议栈技术初探](https://mp.weixin.qq.com/s/OTSwW2E1BRHYuGg1XxAC8g)
- [Dragonblood：WPA3 Dragonfly 握手的侧信道与降级攻击](articles/协议安全/2019-04-10-Dragonblood-WPA3-Dragonfly-握手的侧信道与降级攻击.md) · [原文](https://wpa3.mathyvanhoef.com/)
- [Fastlane：Apple AirDrop 的协议逆向与攻击分析（USENIX Security 2021）](articles/协议安全/2021-08-11-Fastlane-Apple-AirDrop-的协议逆向与攻击分析-USENIX-Security-2021.md) · [原文](https://www.usenix.org/conference/usenixsecurity21/presentation/stute)
- [Signal K Server 认证链断在“读文件”这一步：一个 ../ 读走 JWT 密钥](articles/协议安全/2026-11-13-Signal-K-Server-认证链断在-读文件-这一步-一个-读走-JWT-密钥.md) · [原文](https://xz.aliyun.com/news/93323)
- [QUIC and Covert：用 HTTP/3 隧道承载的 RAT 攻击东南亚政府目标](articles/协议安全/2026-11-17-QUIC-and-Covert-用-HTTP-3-隧道承载的-RAT-攻击东南亚政府目标.md)
- [一条 SIP MESSAGE 打穿 FreeSWITCH：CVE-2026-116779 远程命令执行复现](articles/协议安全/2026-11-20-一条-SIP-MESSAGE-打穿-FreeSWITCH-CVE-2026-116779-远程命令执行复现.md) · [原文](https://xz.aliyun.com/news/93416)
- [Hacking DOCSIS：AVM 中间 CA 私钥丢失、机顶盒 telnet 与 Modem Uncapping](articles/协议安全/2017-04-15-Hacking-DOCSIS-AVM-中间-CA-私钥丢失-机顶盒-telnet-与-Modem-Uncapping.md) · [原文](https://media.ccc.de/v/EH2017-8488-hacking_docsis)
- [Hoermann BiSecur：AES-128 双向无线门控被攻破](articles/协议安全/2017-12-28-Hoermann-BiSecur-AES-128-双向无线门控被攻破.md) · [原文](https://media.ccc.de/v/34c3-9029-uncovering_vulnerabilities_in_hoermann_bisecur)
- [All wireless communication stacks are equally broken：LTE/Wi-Fi/蓝牙/NFC 的统一攻击视角（36C3）](articles/协议安全/2019-12-28-All-wireless-communication-stacks-are-equally-broken-LTE-Wi.md) · [原文](https://media.ccc.de/v/36c3-10531-all_wireless_communication_stacks_are_equally_broken)
- [Beyond BLE：拆开低成本 RF 单片机的黑盒（38C3）](articles/协议安全/2024-12-29-Beyond-BLE-拆开低成本-RF-单片机的黑盒-38C3.md) · [原文](https://media.ccc.de/v/38c3-beyond-ble-cracking-open-the-black-box-of-rf-microcontrollers)
- [Dissecting Broadcom Bluetooth：从固件补丁到远程利用（35C3）](articles/协议安全/2018-12-30-Dissecting-Broadcom-Bluetooth-从固件补丁到远程利用-35C3.md) · [原文](https://media.ccc.de/v/35c3-9498-dissecting_broadcom_bluetooth)
- [No PoC? No Fix!：蓝牙安全里的一段糟心事（DiVOC）](articles/协议安全/2020-04-11-No-PoC-No-Fix-蓝牙安全里的一段糟心事-DiVOC.md) · [原文](https://media.ccc.de/v/DiVOC-7-no_poc_no_fix_a_sad_story_about_bluetooth_security)
- [DG50: ZigBee：IEEE 802.15.4 上的无线协议与安全模型（2015）](articles/协议安全/2015-04-14-DG50-ZigBee-IEEE-802-15-4-上的无线协议与安全模型-2015.md) · [原文](https://media.ccc.de/v/dg50-ZigBee)
- [DNSpooq 系列漏洞分析与复现：dnsmasq 的七个洞](articles/协议安全/2021-02-01-DNSpooq-系列漏洞分析与复现-dnsmasq-的七个洞.md) · [原文](https://www.venustech.com.cn/new_type/aqldfx/20210201/22352.html)
- [蓝牙攻击论文集：CVE-2025-27840 与相关 PoC](articles/协议安全/2025-01-01-蓝牙攻击论文集-CVE-2025-27840-与相关-PoC.md) · [原文](https://github.com/demining/Bluetooth-Attacks-CVE-2025-27840)
- [Hacker's Guide to Meshtastic：低成本离网加密 LoRa 组网（38C3）](articles/协议安全/2024-12-29-Hacker-s-Guide-to-Meshtastic-低成本离网加密-LoRa-组网-38C3.md) · [原文](https://media.ccc.de/v/38c3-hacker-s-guide-to-meshtastic-off-grid-encrypted-lora-meshnets-for-cheap)
- [Decoding the LoRa PHY：用 SDR 嗅探与注入 LoRa 帧（33C3）](articles/协议安全/2016-12-29-Decoding-the-LoRa-PHY-用-SDR-嗅探与注入-LoRa-帧-33C3.md) · [原文](https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy)
- [IoT – 6LoWPAN, CoAP, BLE, RPL, DTLS：不用 Wi-Fi 的 IoT 协议栈全景（eh19）](articles/协议安全/2019-04-20-IoT-6LoWPAN-CoAP-BLE-RPL-DTLS-不用-Wi-Fi-的-IoT-协议栈全景-eh19.md) · [原文](https://media.ccc.de/v/eh19-163-iot-6lowpan-coap-ble-rpl-dtls)
- [MQTT：IoT 最主流的通信协议长什么样（FrOSCon 2018）](articles/协议安全/2018-08-26-MQTT-IoT-最主流的通信协议长什么样-FrOSCon-2018.md) · [原文](https://media.ccc.de/v/froscon2018-2206-mqtt)
- [AMNESIA:33：33 个漏洞波及数百万嵌入式 TCP/IP 协议栈（2020）](articles/协议安全/2020-12-08-AMNESIA-33-33-个漏洞波及数百万嵌入式-TCP-IP-协议栈-2020.md) · [原文](https://www.forescout.com/research-labs/amnesia33/)
- [SweynTooth：BLE SoC 协议栈的 16 个漏洞与 PoC（2020）](articles/协议安全/2020-02-01-SweynTooth-BLE-SoC-协议栈的-16-个漏洞与-PoC-2020.md) · [原文](https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks)
- [Analysis of a proprietary mesh network protocol](articles/协议安全/2026-12-22-Analysis-of-a-proprietary-mesh-network-protocol.md) · [原文](http://blog.quarkslab.com/analysis-of-a-proprietary-mesh-network-protocol.html)
- [All I want for Christmas is a secure Bluetooth butt plug](articles/协议安全/2026-12-22-All-I-want-for-Christmas-is-a-secure-Bluetooth-butt-plug.md) · [原文](https://www.pentestpartners.com/security-blog/all-i-want-for-christmas-is-a-secure-bluetooth-butt-plug/)

**论文 / 理论综述**

- [Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis](articles/协议安全/2026-12-10-Bluetooth-Low-Energy-in-the-Crosshairs-An-Open-Advertising-L.md) · [原文](https://arxiv.org/abs/2612.15408)
- [Concurrency in the Linux IP stack using RSS and IP fragmentation](articles/协议安全/2026-12-18-Concurrency-in-the-Linux-IP-stack-using-RSS-and-IP-fragmenta.md) · [原文](https://projectzero.google/2026/12/linux-ip-concurrency.html)

## 硬件钱包

> Web3 硬件钱包的攻击面

- [攻防速写｜假如捡到 Web3 硬件钱包的人是黑客](https://mp.weixin.qq.com/s/FYDgYG9UCTgwc7KxAdIjjw)
- [Trezor 穿壳 EMFI：毛刺 USB 栈长度检查读出 metadata/seed](articles/硬件钱包/2019-03-06-Trezor-穿壳-EMFI-毛刺-USB-栈长度检查读出-metadata-seed.md) · [原文](https://colinoflynn.com/2019/03/glitching-trezor-using-emfi-through-the-enclosure/)
- [STM32F2/F4 故障注入：EMFI/VFI 双档 RDP2→RDP1 + FPB 两毛刺读全片 flash](articles/硬件钱包/2026-11-14-STM32F2-F4-故障注入-EMFI-VFI-双档-RDP2-RDP1-FPB-两毛刺读全片-flash.md) · [原文](https://github.com/joegrand/stm32-fault-injection)
- [wallet.fail：破解主流加密货币硬件钱包（35C3）](articles/硬件钱包/2018-12-27-wallet-fail-破解主流加密货币硬件钱包-35C3.md) · [原文](https://media.ccc.de/v/35c3-9563-wallet_fail)
- [Wallet Security：密钥存储方案与“kleptogram”后门](articles/硬件钱包/2018-12-28-Wallet-Security-密钥存储方案与-kleptogram-后门.md) · [原文](https://media.ccc.de/v/35c3-9492-wallet_security)
- [Trezor: Bitcoin hardware wallet：硬件钱包安全模型的起点](articles/硬件钱包/2013-12-29-Trezor-Bitcoin-hardware-wallet-硬件钱包安全模型的起点.md) · [原文](https://media.ccc.de/v/30C3_-_5545_-_en_-_saal_1_-_201312292200_-_trezor_bitcoin_hardware_wallet_-_pavol_stick_rusnak)
- [Cryptocurrency Hardware Wallets：Monero 硬件钱包的工程实践](articles/硬件钱包/2018-08-25-Cryptocurrency-Hardware-Wallets-Monero-硬件钱包的工程实践.md) · [原文](https://media.ccc.de/v/froscon2018-2109-cryptocurrency_hardware_wallets)
- [TROPIC01 开源安全元件的激光故障注入（Ledger Donjon）](articles/硬件钱包/2026-06-03-TROPIC01-开源安全元件的激光故障注入-Ledger-Donjon.md) · [原文](https://donjon.ledger.com/blog/tropic01-laser-fault-injection/)
- [Bypassing Tangem Card Security with a Laser Attack（Ledger Donjon）](articles/硬件钱包/2026-07-09-Bypassing-Tangem-Card-Security-with-a-Laser-Attack-Ledger-Do.md) · [原文](https://donjon.ledger.com/blog/bypassing-tangem-card-security-with-laser-attack/)
- [Why Secure Elements make a crucial difference：安全元件与钱包设计取舍](articles/硬件钱包/2025-01-01-Why-Secure-Elements-make-a-crucial-difference-安全元件与钱包设计取舍.md) · [原文](https://www.ledger.com/why-secure-elements-make-a-crucial-difference-to-hardware-wallet-security)
- [Lessons from Building an Open-Architecture Secure Element（39C3）](articles/硬件钱包/2025-12-28-Lessons-from-Building-an-Open-Architecture-Secure-Element-39.md) · [原文](https://media.ccc.de/v/39c3-lessons-from-building-an-open-architecture-secure-element)
- [OpenPGP 智能卡横向评测：机械强度、防护能力与开放度](articles/硬件钱包/2019-06-15-OpenPGP-智能卡横向评测-机械强度-防护能力与开放度.md) · [原文](https://media.ccc.de/v/cosin-16-openpgp-smartcard-vergleich)
- [Ledger硬件钱包事件 | 悄然伸向Web3圈的黑手](articles/硬件钱包/2026-12-12-Ledger硬件钱包事件-悄然伸向Web3圈的黑手.md) · [原文](https://www.4hou.com/posts/DrkK)
- [Trezor: Bitcoin hardware wallet：把私钥关进硬件里的最早尝试（30C3）](articles/硬件钱包/2013-12-29-Trezor-Bitcoin-hardware-wallet-把私钥关进硬件里的最早尝试-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5545_-_en_-_saal_1_-_201312292200_-_trezor_bitcoin_hardware_wallet_-_pavol_stick_rusnak)

**论文 / 理论综述**

- [Trezor / KeepKey 硬件钱包安全分析（CVUT 学位论文）](articles/硬件钱包/2020-06-01-Trezor-KeepKey-硬件钱包安全分析-CVUT-学位论文.md) · [原文](https://dspace.cvut.cz/bitstream/handle/10467/88181/F8-BP-2020-Kozak-Lukas-thesis.pdf)

## FUZZ

> 固件与二进制 fuzz 方法

- [RV130X Firmware Analysis](https://raffo24.github.io/hardware%20hacking/FirmwareAnalysis/)
- [Snapshotting our way to CVE-2026-9539](articles/FUZZ/2026-10-27-Snapshotting-our-way-to-CVE-2026-9539.md) · [原文](http://blog.quarkslab.com/snapshotting-our-way-to-cve-2026-9539.html)
- [从一千多个“漏洞”到三处没修完的补丁：给 AI agent 做固件审计工具的经验](articles/FUZZ/2026-11-19-从一千多个-漏洞-到三处没修完的补丁-给-AI-agent-做固件审计工具的经验.md) · [原文](https://xz.aliyun.com/news/93403)
- [Build a Fake Phone, Find Real Bugs：用 libafl-qemu 仿真高通 GPU 做模糊测试](articles/FUZZ/2025-12-29-Build-a-Fake-Phone-Find-Real-Bugs-用-libafl-qemu-仿真高通-GPU-做模糊.md) · [原文](https://media.ccc.de/v/39c3-build-a-fake-phone-find-real-bugs-qualcomm-gpu-emulation-and-fuzzing-with-libafl-qemu)

**论文 / 理论综述**

- [Fuzz'EMup: Leveraging EM Side-Channel Emanation to Guide Black-Box Embedded Firmware Fuzzing](articles/FUZZ/2026-07-17-Fuzz-EMup-Leveraging-EM-Side-Channel-Emanation-to-Guide-Blac.md) · [原文](http://arxiv.org/abs/2607.16487v1)
- [PowerFuzz: Power-Based Black-Box Firmware Fuzzing](articles/FUZZ/2026-06-23-PowerFuzz-Power-Based-Black-Box-Firmware-Fuzzing.md) · [原文](http://arxiv.org/abs/2606.24692v1)

## 安全启动

> Secure Boot / U-Boot / UEFI 启动链

- [TP-Link C210 安全启动分析](https://watchfulip.github.io/28-12-24/tp-link_c210_v2.html)
- [U-Boot 逆向分析（Part 1）](https://www.shielder.com/blog/2022/03/reversing-embedded-device-bootloader-u-boot-p.1/)
- [U-Boot 逆向分析（Part 2）](https://www.shielder.com/blog/2022/03/reversing-embedded-device-bootloader-u-boot-p.2/)
- [潜伏16年的UEFI漏洞：开机那几秒，你的所有防线都还没上线](articles/安全启动/2026-11-05-潜伏16年的UEFI漏洞-开机那几秒-你的所有防线都还没上线.md) · [原文](https://www.anquanke.com/post/id/316426)
- [Can AI Hack Firmware? Evaluating LLMs on UEFI Vulnerability Discovery](articles/安全启动/2026-08-12-Can-AI-Hack-Firmware-Evaluating-LLMs-on-UEFI-Vulnerability-D.md) · [原文](https://www.binarly.io/blog/uefi-vulnerability-discovery-ai)
- [Hidden beneFITs: Bypassing Signature Verification in U-Boot SPL](articles/安全启动/2026-08-06-Hidden-beneFITs-Bypassing-Signature-Verification-in-U-Boot-S.md) · [原文](https://www.binarly.io/blog/signature-verification-bypass-in-u-boot-spl)
- [Fit for Detection: Hunting U-Boot Vulnerabilities at Scale](articles/安全启动/2026-07-16-Fit-for-Detection-Hunting-U-Boot-Vulnerabilities-at-Scale.md) · [原文](https://www.binarly.io/blog/hunting-u-boot-at-scale)
- [Unfit to Boot: Breaking U-Boot's FIT Signature Verification](articles/安全启动/2026-07-09-Unfit-to-Boot-Breaking-U-Boot-s-FIT-Signature-Verification.md) · [原文](https://www.binarly.io/blog/unfit-to-boot-breaking-u-boots-fit-signature-verification)
- [Have you patched? Are you sure? The story of the sticky Supermicro BMC bugs](articles/安全启动/2026-01-26-Have-you-patched-Are-you-sure-The-story-of-the-sticky-Superm.md) · [原文](https://www.binarly.io/blog/have-you-patched--are-you-sure--the-story-of-the-sticky-supermicro-bmc-bugs)
- [Missing Mitigations: Inside The Security Gap in UEFI Firmware](articles/安全启动/2025-10-17-Missing-Mitigations-Inside-The-Security-Gap-in-UEFI-Firmware.md) · [原文](https://www.binarly.io/blog/missing-mitigations-inside-security-gap-uefi-firmware)
- [Signed and Dangerous: BYOVD Attacks on Secure Boot](articles/安全启动/2025-09-10-Signed-and-Dangerous-BYOVD-Attacks-on-Secure-Boot.md) · [原文](https://www.binarly.io/blog/signed-and-dangerous-byovd-attacks-on-secure-boot)
- [Ghost in the Controller: Abusing Supermicro BMC Firmware Verification](articles/安全启动/2025-07-02-Ghost-in-the-Controller-Abusing-Supermicro-BMC-Firmware-Veri.md) · [原文](https://www.binarly.io/blog/ghost-in-the-controller-abusing-supermicro-bmc-firmware)
- [UEFI Bootkit Hunting: In-Depth Search for Unique Code Behavior](articles/安全启动/2025-03-13-UEFI-Bootkit-Hunting-In-Depth-Search-for-Unique-Code-Behavio.md) · [原文](https://www.binarly.io/blog/uefi-bootkit-hunting-in-depth-search-for-unique-code-behavior)
- [CVE-2024-36435 Deep-Dive: The Year's Most Critical BMC Security Flaw](articles/安全启动/2024-09-26-CVE-2024-36435-Deep-Dive-The-Year-s-Most-Critical-BMC-Securi.md) · [原文](https://www.binarly.io/blog/cve-2024-36435-deep-dive-critical-bmc-security-flaw)
- [Another Crack in the Chain of Trust: Uncovering (Yet Another) Secure Boot Bypass](articles/安全启动/2025-06-10-Another-Crack-in-the-Chain-of-Trust-Uncovering-Yet-Another-S.md) · [原文](https://www.binarly.io/blog/another-crack-in-chain-of-trust-secure-boot-bypass)
- [Broken Trust: Fixed Supermicro BMC Bug Gains a New Life in Two New Vulnerabilities](articles/安全启动/2025-09-24-Broken-Trust-Fixed-Supermicro-BMC-Bug-Gains-a-New-Life-in-Tw.md) · [原文](https://www.binarly.io/blog/broken-trust-fixed-supermicro-bmc-bug-gains-new-life)
- [How an Old Bug in Lighttpd Gained New Life in AMI BMC, Including Lenovo and Intel products](articles/安全启动/2025-11-19-How-an-Old-Bug-in-Lighttpd-Gained-New-Life-in-AMI-BMC-Includ.md) · [原文](https://www.binarly.io/blog/how-an-old-bug-in-lighttpd-gained-new-life-in-ami-bmc-including-lenovo-and-intel-products)
- [Clevo Boot Guard Keys Leaked in Update Package](articles/安全启动/2025-03-20-Clevo-Boot-Guard-Keys-Leaked-in-Update-Package.md) · [原文](https://www.binarly.io/blog/clevo-boot-guard-keys-leaked-in-update-package)
- [LogoFAIL Exploited to Deploy Bootkitty, the first UEFI bootkit for Linux](articles/安全启动/2024-11-29-LogoFAIL-Exploited-to-Deploy-Bootkitty-the-first-UEFI-bootki.md) · [原文](https://www.binarly.io/blog/logofail-exploited-deploy-bootkitty-first-uefi-bootkit-linux)
- [bootl-attacks（CHES'21）：LPC1343 ROP / STM8 双毛刺 / Renesas 78K0 符号执行制导](articles/安全启动/2021-09-01-bootl-attacks-CHES-21-LPC1343-ROP-STM8-双毛刺-Renesas-78K0-符号执行.md) · [原文](https://github.com/janvdherrewegen/bootl-attacks)
- [RP2350 光子发射引导激光 FI：恢复被永久关闭的 Secure Debug](articles/安全启动/2026-11-13-RP2350-光子发射引导激光-FI-恢复被永久关闭的-Secure-Debug.md) · [原文](https://donjon.ledger.com/blog/rp2350-secure-debug-laser-fault-injection/)
- [Thunderstrike：MacBook EFI 固件 bootkit 与 Thunderbolt 攻击面](articles/安全启动/2014-12-29-Thunderstrike-MacBook-EFI-固件-bootkit-与-Thunderbolt-攻击面.md) · [原文](https://trmm.net/Thunderstrike/)
- [Of Boot Vectors and Double Glitches：RP2350 安全启动挑战的五个攻击](articles/安全启动/2025-12-27-Of-Boot-Vectors-and-Double-Glitches-RP2350-安全启动挑战的五个攻击.md) · [原文](https://media.ccc.de/v/39c3-of-boot-vectors-and-double-glitches-bypassing-rp2350-s-secure-boot)
- [BootStomp：Android Bootloader 的自动化漏洞发现（34C3）](articles/安全启动/2017-12-27-BootStomp-Android-Bootloader-的自动化漏洞发现-34C3.md) · [原文](https://media.ccc.de/v/34c3-9205-bootstomp_on_the_security_of_bootloaders_in_mobile_devices)
- [The One Weird Trick SecureROM Hates：用 UAF 从零构建 iOS 越狱（36C3）](articles/安全启动/2019-12-29-The-One-Weird-Trick-SecureROM-Hates-用-UAF-从零构建-iOS-越狱-36C3.md) · [原文](https://media.ccc.de/v/36c3-11238-the_one_weird_trick_securerom_hates)
- [Hardening hardware and choosing a #goodBIOS：一台抗 evil maid 的笔记本（30C3）](articles/安全启动/2013-12-27-Hardening-hardware-and-choosing-a-goodBIOS-一台抗-evil-maid-的笔记.md) · [原文](https://media.ccc.de/v/30C3_-_5529_-_en_-_saal_2_-_201312271830_-_hardening_hardware_and_choosing_a_goodbios_-_peter_stuge)

**论文 / 理论综述**

- [Zynq-7000 Secure Boot：故障注入攻破 RSA 位流认证（WOOT'24）](articles/安全启动/2024-08-13-Zynq-7000-Secure-Boot-故障注入攻破-RSA-位流认证-WOOT-24.md) · [原文](https://www.usenix.org/conference/woot24/presentation/ravi)

## 固件解密

> 加密固件解包与密钥恢复

- [D-Link 固件漏洞分析](https://bbs.kanxue.com/thread-281043.htm)
- [D-Link 固件漏洞研究](https://wzt.ac.cn/2019/09/18/D-Link_BUG/)
- [D-Link 固件解密脚本](https://github.com/0xricksanchez/dlink-decrypt)
- [SonicOS 固件解密分析（2024）](https://wzt.ac.cn/2024/09/05/sonicwall_dec2/)
- [SonicOS 固件解密分析（2022）](https://wzt.ac.cn/2022/02/08/sonicwall_dec1/)
- [Linksys 固件漏洞分析](https://www.anquanke.com/post/id/246659)
- [D-Link DIR3060 固件解密分析（Part 1）](https://0x00sec.org/t/breaking-the-d-link-dir3060-firmware-encryption-static-analysis-of-the-decryption-routine-part-2-1/22099)
- [D-Link DIR3060 固件解密分析（Part 2）](https://0x00sec.org/t/breaking-the-d-link-dir3060-firmware-encryption-static-analysis-of-the-decryption-routine-part-2-2/22260)
- [Lexmark 固件漏洞分析](https://haxx.in/posts/wtm-wtf/)
- [乐鑫芯片 Flash 加密破解](https://courk.cc/breaking-flash-encryption-of-espressif-parts#breaking-flash-encryption-of-espressif-parts)
- [使用机器学习解密固件](https://something.fromnothing.blog/posts/something-from-nothing/)
- [摄像头逆向分析之旅-程序还原](https://blog.nsfocus.net/lot-flash/)
- [Two Oracles to Get One Key: A tale of recovering a symmetric key from an encrypt-only firmware update scheme](articles/固件解密/2026-11-10-Two-Oracles-to-Get-One-Key-A-tale-of-recovering-a-symmetric.md) · [原文](https://www.ioactive.com/two-oracles-recovering-aes-firmware-key/)
- [STM32-TraceRip：不注入故障，用 CRC 状态步进重建受保护 flash](articles/固件解密/2025-06-10-STM32-TraceRip-不注入故障-用-CRC-状态步进重建受保护-flash.md) · [原文](https://hardwear.io/wp-content/uploads/2026/03/TraceRip-Hardwear.pdf)
- [Binwalk：固件逆向与文件系统提取的事实标准工具](articles/固件解密/2023-06-01-Binwalk-固件逆向与文件系统提取的事实标准工具.md) · [原文](https://github.com/ReFirmLabs/binwalk)
- [FACT：固件分析与比较工具（Firmware Analysis and Comparison Tool）](articles/固件解密/2024-01-01-FACT-固件分析与比较工具-Firmware-Analysis-and-Comparison-Tool.md) · [原文](https://github.com/fkie-cad/FACT_core)
- [Firmware Fat Camp：给固件“减肥”，删掉多余组件缩小攻击面](articles/固件解密/2013-12-27-Firmware-Fat-Camp-给固件-减肥-删掉多余组件缩小攻击面.md) · [原文](https://media.ccc.de/v/30C3_-_5356_-_en_-_saal_6_-_201312272300_-_firmware_fat_camp_-_angcui)
- [(In)Security of Embedded Devices' Firmware：大规模固件安全分析](articles/固件解密/2015-12-29-In-Security-of-Embedded-Devices-Firmware-大规模固件安全分析.md) · [原文](https://media.ccc.de/v/32c3-7252-in_security_of_embedded_devices_firmware_-_fast_and_furious_at_large_scale)
- [EMBA：面向固件安全分析的自动化流水线](articles/固件解密/2021-06-01-EMBA-面向固件安全分析的自动化流水线.md) · [原文](https://github.com/e-m-b-a/emba)
- [unblob：新一代固件解包器，处理嵌套与未知格式](articles/固件解密/2022-06-01-unblob-新一代固件解包器-处理嵌套与未知格式.md) · [原文](https://github.com/onekey-sec/unblob)
- [Reverse Engineering of Embedded Devices：拆解市售 SOHO 路由（24C3 经典）](articles/固件解密/2007-12-29-Reverse-Engineering-of-Embedded-Devices-拆解市售-SOHO-路由-24C3-经典.md) · [原文](https://media.ccc.de/v/24c3-2166-en-embedded_devices_reverse_engineering)
- [D-Link 固件漏洞研究：从解包到漏洞定位](articles/固件解密/2019-09-18-D-Link-固件漏洞研究-从解包到漏洞定位.md) · [原文](https://wzt.ac.cn/2019/09/18/D-Link_BUG/)
- [SonicOS 固件解密分析（2022）：企业防火墙的固件加密怎么破](articles/固件解密/2022-02-08-SonicOS-固件解密分析-2022-企业防火墙的固件加密怎么破.md) · [原文](https://wzt.ac.cn/2022/02/08/sonicwall_dec1/)
- [SonicOS 固件解密分析（2024）：新一代加密方案的跟进](articles/固件解密/2024-09-05-SonicOS-固件解密分析-2024-新一代加密方案的跟进.md) · [原文](https://wzt.ac.cn/2024/09/05/sonicwall_dec2/)
- [D-Link 固件漏洞分析（看雪）](articles/固件解密/2024-01-01-D-Link-固件漏洞分析-看雪.md) · [原文](https://bbs.kanxue.com/thread-281043.htm)
- [dlink-decrypt：D-Link 加密固件的自动解密脚本](articles/固件解密/2020-01-01-dlink-decrypt-D-Link-加密固件的自动解密脚本.md) · [原文](https://github.com/0xricksanchez/dlink-decrypt)
- [Linksys 固件漏洞分析：从解密到漏洞复现](articles/固件解密/2022-01-01-Linksys-固件漏洞分析-从解密到漏洞复现.md) · [原文](https://www.anquanke.com/post/id/246659)
- [D-Link DIR3060 固件加密破解（Part 1）：解密例程静态分析](articles/固件解密/2021-01-01-D-Link-DIR3060-固件加密破解-Part-1-解密例程静态分析.md) · [原文](https://0x00sec.org/t/breaking-the-d-link-dir3060-firmware-encryption-static-analysis-of-the-decryption-routine-part-2-1/22099)
- [D-Link DIR3060 固件加密破解（Part 2）：算法还原与解包](articles/固件解密/2021-02-01-D-Link-DIR3060-固件加密破解-Part-2-算法还原与解包.md) · [原文](https://0x00sec.org/t/breaking-the-d-link-dir3060-firmware-encryption-static-analysis-of-the-decryption-routine-part-2-2/22260)
- [Lexmark 固件分析：打印机的固件安全与密钥处理](articles/固件解密/2022-01-01-Lexmark-固件分析-打印机的固件安全与密钥处理.md) · [原文](https://haxx.in/posts/wtm-wtf/)
- [破解乐鑫（Espressif）Flash 加密：从理论到实操](articles/固件解密/2024-01-01-破解乐鑫-Espressif-Flash-加密-从理论到实操.md) · [原文](https://courk.cc/breaking-flash-encryption-of-espressif-parts)
- [用机器学习解密固件：从熵到密钥的推断](articles/固件解密/2021-01-01-用机器学习解密固件-从熵到密钥的推断.md) · [原文](https://something.fromnothing.blog/posts/something-from-nothing/)
- [摄像头逆向分析之旅：固件提取与程序还原](articles/固件解密/2021-01-01-摄像头逆向分析之旅-固件提取与程序还原.md) · [原文](https://blog.nsfocus.net/lot-flash/)
- [Self-encrypting deception：SSD 硬件全盘加密的固件级破解（35C3）](articles/固件解密/2018-12-29-Self-encrypting-deception-SSD-硬件全盘加密的固件级破解-35C3.md) · [原文](https://media.ccc.de/v/35c3-9671-self-encrypting_deception)
- [FACEB13D：猜出调试 AES 密钥，解锁 Nvidia CMP 170HX 里的 A100 核心（2026）](articles/固件解密/2026-09-13-FACEB13D-猜出调试-AES-密钥-解锁-Nvidia-CMP-170HX-里的-A100-核心-2026.md) · [原文](https://media.ccc.de/v/2026-757-faceb13d-exploit-liberating-the-a100-beast-inside-nvidia-s-cmp-170hx-e-waste)
- [An introduction to Firmware Analysis：拿得到、解得出、认得清（30C3）](articles/固件解密/2013-12-27-An-introduction-to-Firmware-Analysis-拿得到-解得出-认得清-30C3.md) · [原文](https://media.ccc.de/v/30C3_-_5477_-_en_-_saal_1_-_201312271245_-_an_introduction_to_firmware_analysis_-_stefan_widmann)

**论文 / 理论综述**

- [DrayTek 固件解密分析](https://www.hexacon.fr/slides/hexacon_draytek_2022_final.pdf)
- [When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code](articles/固件解密/2026-12-10-When-Firmware-Analysis-Gets-Taint-Wrong-LLM-Guided-Taint-Ana.md) · [原文](https://arxiv.org/abs/2612.14384)

## 故障注入

> 电压毛刺、EMFI 等物理攻击

- [Fault Injection – Down the Rabbit Hole](https://security.humanativaspa.it/fault-injection-down-the-rabbit-hole/)
- [Google Wifi Pro Glitching from Root to EL3 (Part 1: Characterization)](articles/故障注入/2026-05-01-Google-Wifi-Pro-Glitching-from-Root-to-EL3-Part-1-Characteri.md) · [原文](https://raelize.com/blog/google-wifi-pro-glitching-from-root-to-el3-part-1-characterization/)
- [Google Wifi Pro Glitching from Root to EL3 (Part 3: Arbitrary Code Execution)](articles/故障注入/2026-05-20-Google-Wifi-Pro-Glitching-from-Root-to-EL3-Part-3-Arbitrary.md) · [原文](https://raelize.com/blog/google-wifi-pro-glitching-from-root-to-el3-part-3-arbitrary-code-exec/)
- [setresuid(⚡): Glitching Google's TV Streamer from adb to Root](articles/故障注入/2026-04-01-setresuid-Glitching-Google-s-TV-Streamer-from-adb-to-Root.md) · [原文](https://raelize.com/blog/setresuid-glitching-google-tv-streamer-from-adb-to-root/)
- [AI-FI: Giving Claude Code Glitch Skills for Bypassing Secure Boot](articles/故障注入/2026-06-01-AI-FI-Giving-Claude-Code-Glitch-Skills-for-Bypassing-Secure.md) · [原文](https://raelize.com/blog/ai-fi-giving-claude-code-glitch-skills-for-bypassing-secure-boot/)
- [Triple Exploit Chain with Laser Fault Injection on a Secure Element](articles/故障注入/2024-10-01-Triple-Exploit-Chain-with-Laser-Fault-Injection-on-a-Secure.md) · [原文](https://hardwear.io/talks/triple-exploit-chain-with-laser-fault-injection-on-a-secure-element/)
- [ESP32 全安全模式双毛刺：绕过 Secure Boot 并读出 FEK/SBK（CVE-2019-15894 / CVE-2019-17391）](articles/故障注入/2019-09-01-ESP32-全安全模式双毛刺-绕过-Secure-Boot-并读出-FEK-SBK-CVE-2019-15894-CVE.md) · [原文](https://limitedresults.com/results/pwn-the-esp32-secure-boot)
- [Espressif AR2023-007：ESP32-C3/C6 遭 CPA + 电压毛刺组合绕过 Secure Boot 与 Flash 加密](articles/故障注入/2024-01-05-Espressif-AR2023-007-ESP32-C3-C6-遭-CPA-电压毛刺组合绕过-Secure-Boot.md) · [原文](https://www.espressif.com/sites/default/files/advisory_downloads/AR2023-007%20Security%20Advisory%20Concerning%20Bypassing%20Secure%20Boot%20and%20Flash%20Encryption%20using%20CPA%20and%20FI%20attack%20on%20ESP32-C3%20and%20ESP32-C6%20EN.pdf)
- [Qualcomm IPQ40xx QSEE：EMFI 绕过安全范围检查实现任意 NULL 写](articles/故障注入/2021-06-07-Qualcomm-IPQ40xx-QSEE-EMFI-绕过安全范围检查实现任意-NULL-写.md) · [原文](https://raelize.com/blog/qualcomm-ipq40xx-breaking-into-qsee-using-fault-injection/)
- [PS Vita BootROM 毛刺：ChipWhisperer 时钟注入执行自定义 payload](articles/故障注入/2018-12-01-PS-Vita-BootROM-毛刺-ChipWhisperer-时钟注入执行自定义-payload.md) · [原文](https://github.com/TeamMolecule/petite-mort)
- [RP2350 OTP 毛刺：割断 USB_OTP_VDD 后在 ~1.75ms 窗口篡改 OTP](articles/故障注入/2026-11-14-RP2350-OTP-毛刺-割断-USB_OTP_VDD-后在-1-75ms-窗口篡改-OTP.md) · [原文](https://mkesenheimer.github.io/blog/glitching-the-rp2350.html)
- [findus / fault-injection-library：Pico Glitcher 软件框架 + 12 个 MCU 靶项目](articles/故障注入/2026-11-14-findus-fault-injection-library-Pico-Glitcher-软件框架-12-个-MCU-靶.md) · [原文](https://github.com/MKesenheimer/fault-injection-library)
- [ChipWhisperer 官方 Tips & Tricks：毛刺硬件选型、亚周期精度与触发排障](articles/故障注入/2026-11-14-ChipWhisperer-官方-Tips-Tricks-毛刺硬件选型-亚周期精度与触发排障.md) · [原文](https://github.com/newaetech/cw_tips_tricks)
- [Raelize RapidBlockMode：PicoScope 分段采集 + GPIO 选通的对齐基础设施](articles/故障注入/2026-11-14-Raelize-RapidBlockMode-PicoScope-分段采集-GPIO-选通的对齐基础设施.md) · [原文](https://github.com/raelize/RapidBlockMode)
- [GlitchGlück（WOOT'25）：用状态转移图引导硬件故障注入复现软件漏洞](articles/故障注入/2026-11-14-GlitchGl-ck-WOOT-25-用状态转移图引导硬件故障注入复现软件漏洞.md) · [原文](https://github.com/Secure-Embedded-Systems/woot2025-GlitchGluck)
- [Rainbow：Unicorn 指令级侧信道 / 故障注入仿真器（Ledger Donjon）](articles/故障注入/2026-11-14-Rainbow-Unicorn-指令级侧信道-故障注入仿真器-Ledger-Donjon.md) · [原文](https://github.com/Ledger-Donjon/rainbow)
- [ot-sca：OpenTitan 官方 SCA + 故障注入评估框架](articles/故障注入/2026-11-14-ot-sca-OpenTitan-官方-SCA-故障注入评估框架.md) · [原文](https://github.com/lowRISC/ot-sca)
- [Cypherock EMFI Board：低成本开源电磁故障注入台架（附 7 款钱包 DUT）](articles/故障注入/2026-11-14-Cypherock-EMFI-Board-低成本开源电磁故障注入台架-附-7-款钱包-DUT.md) · [原文](https://github.com/Cypherock/emfi-board)
- [SiliconToaster：开源 0–1000V 电磁故障注入发生器（Ledger Donjon）](articles/故障注入/2026-11-14-SiliconToaster-开源-0-1000V-电磁故障注入发生器-Ledger-Donjon.md) · [原文](https://github.com/Ledger-Donjon/silicon-toaster)
- [ChipShover：EMFI/EM 探针的 XYZ 定位台](articles/故障注入/2026-11-14-ChipShover-EMFI-EM-探针的-XYZ-定位台.md) · [原文](https://github.com/newaetech/ChipShover)
- [ESP32 EMFI 绕 Secure Boot（CVE-2020-13629 / 15048 系列）](articles/故障注入/2020-07-24-ESP32-EMFI-绕-Secure-Boot-CVE-2020-13629-15048-系列.md) · [原文](https://raelize.com/blog/espressif-systems-esp32-bypassing-sb-using-emfi/)
- [ESP32 OTP Transfer EMFI：打 eFuse→shadow 寄存器的纯硬件搬运窗口](articles/故障注入/2023-03-10-ESP32-OTP-Transfer-EMFI-打-eFuse-shadow-寄存器的纯硬件搬运窗口.md) · [原文](https://raelize.com/blog/espressif-systems-esp32-glitching-otp-transfer/)
- [RP2350 预算级激光故障注入（Glasgow + DEF CON 33 Playground）](articles/故障注入/2026-11-14-RP2350-预算级激光故障注入-Glasgow-DEF-CON-33-Playground.md) · [原文](https://github.com/courk/rp2350-lfi)
- [SPHINCS+ 故障攻击与对策（TCHES 2023 官方 artifact）](articles/故障注入/2023-06-01-SPHINCS-故障攻击与对策-TCHES-2023-官方-artifact.md) · [原文](https://github.com/AymericGenet/SPHINCSplus-FA)
- [RHme2 / RHme3 故障注入挑战解题合集（Riscure CTF）](articles/故障注入/2018-01-01-RHme2-RHme3-故障注入挑战解题合集-Riscure-CTF.md) · [原文](https://github.com/Riscure/Rhme-2016)
- [把故障注入仿真塞进开发流（Ledger Donjon：rust_fi + Rainbow + CI）](articles/故障注入/2026-11-14-把故障注入仿真塞进开发流-Ledger-Donjon-rust_fi-Rainbow-CI.md) · [原文](https://github.com/Ledger-Donjon/fault_injection_checks_demo)
- [Laser Beams & Light Streams：自制低成本光攻击硬件（39C3）](articles/故障注入/2025-12-27-Laser-Beams-Light-Streams-自制低成本光攻击硬件-39C3.md) · [原文](https://media.ccc.de/v/39c3-laser-beams-light-streams-letting-hackers-go-pew-pew-building-affordable-light-based-hardware-security-tooling)
- [Glitching For n00bs：电压毛刺入门实验（31C3）](articles/故障注入/2014-12-27-Glitching-For-n00bs-电压毛刺入门实验-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6499_-_en_-_saal_2_-_201412271715_-_glitching_for_n00bs_-_exide)

**论文 / 理论综述**

- [Glitch in the Sky: Exploiting Voltage Fault Injection in UAV Flight Controllers](articles/故障注入/2026-04-17-Glitch-in-the-Sky-Exploiting-Voltage-Fault-Injection-in-UAV.md) · [原文](http://arxiv.org/abs/2604.16699v1)
- [One Glitch to Rule Them All: Fault Injection Attacks Against AMD's Secure Encrypted Virtualization](articles/故障注入/2021-08-10-One-Glitch-to-Rule-Them-All-Fault-Injection-Attacks-Against.md) · [原文](http://arxiv.org/abs/2108.04575v4)
- [Oops..! I Glitched It Again! How to Multi-Glitch the Glitching-Protections on ARM TrustZone-M](articles/故障注入/2023-02-14-Oops-I-Glitched-It-Again-How-to-Multi-Glitch-the-Glitching-P.md) · [原文](http://arxiv.org/abs/2302.06932v2)
- [Injecting Software Vulnerabilities with Voltage Glitching](articles/故障注入/2019-02-14-Injecting-Software-Vulnerabilities-with-Voltage-Glitching.md) · [原文](http://arxiv.org/abs/1903.08102v1)
- [Physical and Software Based Fault Injection Attacks Against TEEs in Mobile Devices: A Systemisation of Knowledge](articles/故障注入/2024-11-22-Physical-and-Software-Based-Fault-Injection-Attacks-Against.md) · [原文](http://arxiv.org/abs/2411.14878v1)
- [The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs](articles/故障注入/2021-08-13-The-Forgotten-Threat-of-Voltage-Glitching-A-Case-Study-on-Nv.md) · [原文](http://arxiv.org/abs/2108.06131v2)
- [Keyless Entry: Breaking and Entering eMMC RPMB with EMFI](articles/故障注入/2025-11-27-Keyless-Entry-Breaking-and-Entering-eMMC-RPMB-with-EMFI.md) · [原文](http://arxiv.org/abs/2511.22340v1)
- [NonSense: On the (In)security of FPGA Anti-tamper Sensors](articles/故障注入/2026-11-12-NonSense-On-the-In-security-of-FPGA-Anti-tamper-Sensors.md) · [原文](http://arxiv.org/abs/2611.17065v1)
- [EM-Fault It Yourself: Building a Replicable EMFI Setup for Desktop and Server Hardware](articles/故障注入/2022-09-20-EM-Fault-It-Yourself-Building-a-Replicable-EMFI-Setup-for-De.md) · [原文](http://arxiv.org/abs/2209.09835v1)
- [EMMap: A Systematic Framework for Spatial EMFI Mapping and Fault Classification on Microcontrollers](articles/故障注入/2025-12-09-EMMap-A-Systematic-Framework-for-Spatial-EMFI-Mapping-and-Fa.md) · [原文](http://arxiv.org/abs/2512.09049v1)
- [Honest to a Fault: Root-Causing Fault Attacks with Pre-Silicon RISC Pipeline Characterization](articles/故障注入/2025-03-05-Honest-to-a-Fault-Root-Causing-Fault-Attacks-with-Pre-Silico.md) · [原文](http://arxiv.org/abs/2503.04846v2)
- [ATECC608A 安全元件：两发激光故障读出 PIN hash（Coldcard Mk3 种子可窃）](articles/故障注入/2021-06-01-ATECC608A-安全元件-两发激光故障读出-PIN-hash-Coldcard-Mk3-种子可窃.md) · [原文](https://www.sstic.org/media/SSTIC2021/SSTIC-actes/defeating_a_secure_element_with_multiple_laser_fau/SSTIC2021-Article-defeating_a_secure_element_with_multiple_laser_fault_injections-heriveaux.pdf)

## 绕过ASLR

> 信息泄露、ROP 与地址随机化绕过

- [How CVE-2015-7547 (GLIBC getaddrinfo) Can Bypass ASLR](https://mp.weixin.qq.com/s/AEOc49tz_WlDABXucmVPNw)
- [使用栈上 gadget 绕过 ASLR：没有信息泄露时的思路](articles/绕过ASLR/2020-01-01-使用栈上-gadget-绕过-ASLR-没有信息泄露时的思路.md) · [原文](https://www.anquanke.com/post/id/180252)
- [Pwn2Own WAN-to-LAN：改 sendsize 触发 DNS 查询泄露地址](articles/绕过ASLR/2023-01-01-Pwn2Own-WAN-to-LAN-改-sendsize-触发-DNS-查询泄露地址.md) · [原文](https://claroty.com/team82/research/pwn2own-wan-to-lan-exploit-showcase)
- [通过文件包含漏洞绕过 ASLR：从 LFI 到 RCE 的 ROP 之路](articles/绕过ASLR/2023-01-01-通过文件包含漏洞绕过-ASLR-从-LFI-到-RCE-的-ROP-之路.md) · [原文](https://modzero.com/en/blog/roping-our-way-to-rce/)

**论文 / 理论综述**

- [Armis：CDPwn 漏洞链如何绕过 ASLR](https://media.armis.com/image/upload/v1679440790/PDFs/wp-armis-cdpwn-aslr-bypass-en.pdf)

## 固件下载

> 厂商固件官方下载入口

- [TENDA 固件下载](https://www.tenda.com.cn/download/default.html)
- [迅捷固件下载](https://service.fastcom.com.cn/download-list.html#0)
- [TP-LINK 固件下载（国内）](https://resource.tp-link.com.cn/?&productorlist=1&filterClass=%5B4%5D)
- [TP-LINK 固件下载（国外）](https://www.tp-link.com/us/support/download/)
- [水星固件下载](https://service.mercurycom.com.cn/download-list.html)
- [艾泰固件下载](https://www.utt.com.cn/downloadcenter.php)
- [锐捷固件下载](https://www.ruijie.com.cn/fw/rj-first-2321/)
- [DLINK 固件下载](https://support.dlink.com/resource/products/)
- [NETGEAR 固件下载](http://support.netgear.cn/download.asp)
- [SOFTPEDIA 驱动下载](https://drivers.softpedia.com/)
- [DrayTek 固件下载](https://www.draytek.com/support/resources/routers#version)
- [iptime 固件下载](https://iptime.com/iptime/?page_id=126)
- [ubiquiti 固件下载](https://ui.com.cn/download/releases/firmware)
- [grandstream 固件下载](https://www.grandstream.com/support/firmware)
- [peplink 固件下载](https://www.peplink.com/support/downloads/)
- [AVM（Fritz!Box）固件下载](https://avm.de/service/downloads/)
- [axis 固件下载](https://www.axis.com/support/device-software)
- [海康威视固件下载](https://www.hiksemitech.com/en/hiksemi/support/download.html)

## 虚拟机镜像

> 可直接复现的固件/仿真镜像

- [FirmAE：给固件仿真打进“可执行”补丁的自动化框架（USENIX Sec 2020）](articles/虚拟机镜像/2020-08-12-FirmAE-给固件仿真打进-可执行-补丁的自动化框架-USENIX-Sec-2020.md) · [原文](https://github.com/pr0v3rbs/FirmAE)
- [Firmadyne：全系统固件仿真的奠基性框架](articles/虚拟机镜像/2016-08-01-Firmadyne-全系统固件仿真的奠基性框架.md) · [原文](https://github.com/firmadyne/firmadyne)
- [Firmware Analysis Toolkit (FAT)：把固件分析与仿真串成一条命令](articles/虚拟机镜像/2017-06-01-Firmware-Analysis-Toolkit-FAT-把固件分析与仿真串成一条命令.md) · [原文](https://github.com/attify/firmware-analysis-toolkit)
- [OWASP IoTGoat：故意留洞的 IoT 固件靶场](articles/虚拟机镜像/2018-10-01-OWASP-IoTGoat-故意留洞的-IoT-固件靶场.md) · [原文](https://github.com/OWASP/IoTGoat)
- [Halucinator：不用 QEMU 全系统，也能把固件跑起来（固件重宿主）](articles/虚拟机镜像/2019-08-01-Halucinator-不用-QEMU-全系统-也能把固件跑起来-固件重宿主.md) · [原文](https://github.com/halucinator/halucinator)
- [avatar²：二进制固件动态插桩与分析框架（34C3）](articles/虚拟机镜像/2017-12-29-avatar-二进制固件动态插桩与分析框架-34C3.md) · [原文](https://media.ccc.de/v/34c3-9195-avatar)
- [PANDA：架构无关的动态分析平台（record/replay 与重宿主）](articles/虚拟机镜像/2019-01-01-PANDA-架构无关的动态分析平台-record-replay-与重宿主.md) · [原文](https://github.com/panda-re/panda)
- [两层 QEMU 固件仿真环境搭建与调试](articles/虚拟机镜像/2026-12-17-两层-QEMU-固件仿真环境搭建与调试.md) · [原文](https://xz.aliyun.com/news/93634)

## 杂项

> 逆向工具、白皮书与其他资料

- [史上最全 U-Boot 命令解析](https://cloud.tencent.com/developer/article/2102295)
- [通过 WIFI 修改加热器固件](https://blog.includesecurity.com/2025/02/replacing-a-space-heater-firmware-over-wifi/)
- [IOT设备常见配置文件加解密分析总结](https://mp.weixin.qq.com/s/vik2Xp459afeV0e3xcihHQ)
- [VxWorks固件系统研究技术总结二](https://mp.weixin.qq.com/s/SnooEM6NLLPIz8u2t4_MOw)
- [BinQL: a CodeQL extension for binary formats](articles/杂项/2026-11-13-BinQL-a-CodeQL-extension-for-binary-formats.md) · [原文](https://blog.thalium.re/posts/binql-a-codeql-extension-for-binary-formats/)
- [Exploiting the Synology DiskStation with Null-byte Writes](articles/杂项/2025-04-23-Exploiting-the-Synology-DiskStation-with-Null-byte-Writes.md) · [原文](https://blog.ret2.io/2025/04/23/pwn2own-soho-2024-diskstation/)
- [Your KVM is the Weak Link: How $30 Devices Can Own Your Entire Network](articles/杂项/2026-03-17-Your-KVM-is-the-Weak-Link-How-30-Devices-Can-Own-Your-Entire.md) · [原文](https://eclypsium.com/blog/your-kvm-is-the-weak-link-how-30-dollar-devices-can-own-your-entire-network/)
- [Fake Kernel Threads Are Hiding Backdoors on Linux Servers and Appliances](articles/杂项/2026-10-20-Fake-Kernel-Threads-Are-Hiding-Backdoors-on-Linux-Servers-an.md) · [原文](https://eclypsium.com/blog/linux-malware-fake-kernel-threads/)
- [The Explosion of Hardware-Hacking Devices](articles/杂项/2025-02-08-The-Explosion-of-Hardware-Hacking-Devices.md) · [原文](https://eclypsium.com/blog/the-explosion-of-hardware-hacking-devices/)
- [Android’s pKVM Becomes First Globally Certified Software to Achieve Prestigious SESIP Level 5 Security Certification](articles/杂项/2025-08-13-Android-s-pKVM-Becomes-First-Globally-Certified-Software-to.md) · [原文](http://security.googleblog.com/2025/08/Android-pKVM-Certified-SESIP-Level-5.html)
- [CVE-2026-53676：ThingsBoard 远程 JS 执行器沙箱逃逸漏洞分析](articles/杂项/2026-11-19-CVE-2026-53676-ThingsBoard-远程-JS-执行器沙箱逃逸漏洞分析.md) · [原文](https://xz.aliyun.com/news/93399)
- [VirtualBox Process Hardening on Windows 2026 Edition: What’s a Single Bit Between Friends?](articles/杂项/2026-11-23-VirtualBox-Process-Hardening-2026.md) · [原文](https://projectzero.google/2026/11/virtualbox-process-hardening.html)
- [欧洲制冷攻击事件评估：OT 设备被远程打穿后的物理后果](articles/杂项/2026-11-03-欧洲制冷攻击事件评估-OT-设备被远程打穿后的物理后果.md) · [原文](https://www.sentinelone.com/labs/defrost-and-disrupt-an-assessment-of-europe-s-refrigeration-attacks/)
- [VerifiedIDA：让 LLM 驱动的逆向分析可审计、可续做](articles/杂项/2026-11-04-VerifiedIDA-让-LLM-驱动的逆向分析可审计-可续做.md) · [原文](https://www.sentinelone.com/labs/verifiedida-making-llm-driven-reverse-engineering-inspectable-continuable-and-reproducible/)
- [MyReport Updater：从 gRPC 到 SYSTEM 的提权与 RCE](articles/杂项/2026-10-13-MyReport-Updater-从-gRPC-到-SYSTEM-的提权与-RCE.md) · [原文](https://blog.quarkslab.com/myreport-updater-from-grpc-to-system.html)
- [只有 strip 过的二进制时：把 8735 个函数缩到 81 条线索](articles/杂项/2026-11-25-只有-strip-过的二进制时-把-8735-个函数缩到-81-条线索.md) · [原文](https://xz.aliyun.com/news/93408)
- [De'Longhi Dedica 咖啡机调校指南：把家用机改成能出好浓缩](articles/杂项/2026-11-25-De-Longhi-Dedica-咖啡机调校指南-把家用机改成能出好浓缩.md) · [原文](https://robocoffee.de/?p=382)
- [Set-top box hacking：解锁法国 ISP 的 Freebox（路由器 + PVR）](articles/杂项/2025-12-29-Set-top-box-hacking-解锁法国-ISP-的-Freebox-路由器-PVR.md) · [原文](https://media.ccc.de/v/39c3-set-top-box-hacking-freeing-the-freebox)
- [BE Modded：破解 Vital Bracelet 可穿戴玩具生态（NFC、OTP ROM 与自定义固件）](articles/杂项/2025-12-29-BE-Modded-破解-Vital-Bracelet-可穿戴玩具生态-NFC-OTP-ROM-与自定义固件.md) · [原文](https://media.ccc.de/v/39c3-be-modded-exploring-and-hacking-the-vital-bracelet-ecosystem)
- [Beyond your cable modem：运营商 CPE 背后的数万终端与号码暴露面](articles/杂项/2015-12-27-Beyond-your-cable-modem-运营商-CPE-背后的数万终端与号码暴露面.md) · [原文](https://media.ccc.de/v/32c3-7133-beyond_your_cable_modem)
- [CVE-2026-99362：nfsd 预认证堆越界写复现](articles/杂项/2026-11-30-CVE-2026-99362-nfsd-预认证堆越界写复现.md) · [原文](https://xz.aliyun.com/news/93541)
- [BitUnlocker：用 Windows 恢复环境提取 BitLocker 密钥（39C3）](articles/杂项/2025-12-27-BitUnlocker-用-Windows-恢复环境提取-BitLocker-密钥-39C3.md) · [原文](https://media.ccc.de/v/39c3-bitunlocker-leveraging-windows-recovery-to-extract-bitlocker-secrets)
- [浅析 CGI 与 Lighttpd 之间的调用过程：路由器 Web 服务的攻击面入口](articles/杂项/2021-01-01-浅析-CGI-与-Lighttpd-之间的调用过程-路由器-Web-服务的攻击面入口.md) · [原文](https://www.iotsec-zone.com/article/319)
- [Brushing Up on Hardware Hacking Part 2：SPI、UART、PulseView 与 Flashrom](articles/杂项/2020-01-01-Brushing-Up-on-Hardware-Hacking-Part-2-SPI-UART-PulseView-与.md) · [原文](https://voidstarsec.com/blog/brushing-up-part-2)
- [嵌入式设备后门与 shellcode 生成工具](articles/杂项/2020-01-01-嵌入式设备后门与-shellcode-生成工具.md) · [原文](https://bbs.kanxue.com/thread-275619.htm)
- [深入剖析路由器 FOTA 固件升级流程：从解包到逆向分析](articles/杂项/2023-01-01-深入剖析路由器-FOTA-固件升级流程-从解包到逆向分析.md) · [原文](https://xz.aliyun.com/news/17402)
- [Secure Hardware Design（MIT 课程）：硬件安全设计基础](articles/杂项/2021-01-01-Secure-Hardware-Design-MIT-课程-硬件安全设计基础.md) · [原文](https://shd.mit.edu/home/)
- [企业安全设备漏洞研究（共享资料）](articles/杂项/2022-01-01-企业安全设备漏洞研究-共享资料.md) · [原文](https://drive.google.com/file/d/1W6kVh6zJ-R61WR69xX7V02mmESTuwPJO/view)
- [Brushing Up on Hardware Hacking Part 1：从设备识别到调试接口](articles/杂项/2019-01-01-Brushing-Up-on-Hardware-Hacking-Part-1-从设备识别到调试接口.md) · [原文](https://voidstarsec.com/blog/brushing-up-part-1)
- [Brushing Up on Hardware Hacking Part 3：从固件提取到漏洞发现](articles/杂项/2021-01-01-Brushing-Up-on-Hardware-Hacking-Part-3-从固件提取到漏洞发现.md) · [原文](https://voidstarsec.com/blog/brushing-up-part-3)
- [Thunderspy：Thunderbolt 的“无感知”物理攻击（2020）](articles/杂项/2020-02-01-Thunderspy-Thunderbolt-的-无感知-物理攻击-2020.md) · [原文](https://thunderspy.io/)
- [Dirty Pipe（CVE-2022-0847）：不改大小写任意覆盖只读文件（2022）](articles/杂项/2022-03-07-Dirty-Pipe-CVE-2022-0847-不改大小写任意覆盖只读文件-2022.md) · [原文](https://dirtypipe.cm4all.com/)
- [MagSpoof：用一枚线圈电磁仿真任意磁条卡（2015）](articles/杂项/2015-09-01-MagSpoof-用一枚线圈电磁仿真任意磁条卡-2015.md) · [原文](https://samy.pl/magspoof/)
- [Dirty COW（CVE-2016-5195）：Linux 内核写时复制竞态提权（2016）](articles/杂项/2016-10-19-Dirty-COW-CVE-2016-5195-Linux-内核写时复制竞态提权-2016.md) · [原文](https://dirtycow.ninja/)
- [Forging the USB armory：从零打造一把硬件安全“瑞士军刀”（31C3）](articles/杂项/2014-12-28-Forging-the-USB-armory-从零打造一把硬件安全-瑞士军刀-31C3.md) · [原文](https://media.ccc.de/v/31c3_-_6541_-_en_-_saal_2_-_201412281730_-_forging_the_usb_armory_-_andrea_barisani)

**论文 / 理论综述**

- [智能网联汽车信息安全测试白皮书](https://report.secbug.cc/2025%E6%99%BA%E8%83%BD%E7%BD%91%E8%81%94%E6%B1%BD%E8%BD%A6%E4%BF%A1%E6%81%AF%E5%AE%89%E5%85%A8%E6%B5%8B%E8%AF%95%E7%99%BD%E7%9A%AE%E4%B9%A6.pdf)
- [Deep dip teardown of tubeless insulin pump](articles/杂项/2017-09-18-Deep-dip-teardown-of-tubeless-insulin-pump.md) · [原文](http://arxiv.org/abs/1709.06026v1)
- [Lessons from the Hardware Hacking Competitions: Verification Techniques, Findings, and Insights](articles/杂项/2026-08-23-Lessons-from-the-Hardware-Hacking-Competitions-Verification.md) · [原文](http://arxiv.org/abs/2608.22202v1)

## 更新日志

<details>
<summary>展开查看（最新在上）</summary>

### 2026-12-26 · 2026-W87

- [Forging the USB armory：从零打造一把硬件安全“瑞士军刀”（31C3）](articles/杂项/2014-12-28-Forging-the-USB-armory-从零打造一把硬件安全-瑞士军刀-31C3.md) —— 杂项
- [Fernvale：基于（名义上）闭源 MT6260 SoC 的开源硬件/软件平台（31C3）](articles/芯片安全/2014-12-28-Fernvale-基于-名义上-闭源-MT6260-SoC-的开源硬件-软件平台-31C3.md) —— 芯片安全
- [Security of the IC Backside：从芯片背面攻击（30C3）](articles/芯片安全/2013-12-28-Security-of-the-IC-Backside-从芯片背面攻击-30C3.md) —— 芯片安全
- [Hardware Attacks, Advanced ARM Exploitation, and Android Hacking（30C3）](articles/芯片安全/2013-12-28-Hardware-Attacks-Advanced-ARM-Exploitation-and-Android-Hacki.md) —— 芯片安全
- [Persistent, Stealthy, Remote-controlled Dedicated Hardware Malware：跨重启的硬件级后门（30C3）](articles/芯片安全/2013-12-29-Persistent-Stealthy-Remote-controlled-Dedicated-Hardware-Mal.md) —— 芯片安全
- [Trezor: Bitcoin hardware wallet：把私钥关进硬件里的最早尝试（30C3）](articles/硬件钱包/2013-12-29-Trezor-Bitcoin-hardware-wallet-把私钥关进硬件里的最早尝试-30C3.md) —— 硬件钱包
- [Hardening hardware and choosing a #goodBIOS：一台抗 evil maid 的笔记本（30C3）](articles/安全启动/2013-12-27-Hardening-hardware-and-choosing-a-goodBIOS-一台抗-evil-maid-的笔记.md) —— 安全启动
- [Hardware-Trojaner in Security-Chips：安全芯片里的硬件木马（32C3）](articles/芯片安全/2015-12-27-Hardware-Trojaner-in-Security-Chips-安全芯片里的硬件木马-32C3.md) —— 芯片安全

### 2026-12-25 · 2026-W86

- [Glitching For n00bs：电压毛刺入门实验（31C3）](articles/故障注入/2014-12-27-Glitching-For-n00bs-电压毛刺入门实验-31C3.md) —— 故障注入
- [AMD x86 SMU firmware analysis：x86 处理器里的系统管理单元固件（31C3）](articles/芯片安全/2014-12-27-AMD-x86-SMU-firmware-analysis-x86-处理器里的系统管理单元固件-31C3.md) —— 芯片安全
- [Uncaging Microchips：芯片开封（decapsulation）的方法与设备（31C3）](articles/芯片安全/2014-12-28-Uncaging-Microchips-芯片开封-decapsulation-的方法与设备-31C3.md) —— 芯片安全
- [SCADA StrangeLove: Too Smart Grid in da Cloud（31C3）](articles/工业控制/2014-12-27-SCADA-StrangeLove-Too-Smart-Grid-in-da-Cloud-31C3.md) —— 工业控制
- [The Exploration and Exploitation of an SD Memory Card：SD 卡里的控制器（30C3）](articles/芯片安全/2013-12-29-The-Exploration-and-Exploitation-of-an-SD-Memory-Card-SD-卡里的.md) —— 芯片安全
- [An introduction to Firmware Analysis：拿得到、解得出、认得清（30C3）](articles/固件解密/2013-12-27-An-introduction-to-Firmware-Analysis-拿得到-解得出-认得清-30C3.md) —— 固件解密
- [Script Your Car!：用免提套件把车机变成可编程的联网终端（30C3）](articles/车机/2013-12-28-Script-Your-Car-用免提套件把车机变成可编程的联网终端-30C3.md) —— 车机
- [10 Years of Fun with Embedded Devices：OpenWrt 十年（30C3）](articles/Openwrt/2013-12-27-10-Years-of-Fun-with-Embedded-Devices-OpenWrt-十年-30C3.md) —— Openwrt

### 2026-12-24 · 2026-W85

- [RollJam：30 美元的“万能钥匙”如何击破滚动码遥控（2015）](articles/车机/2015-08-01-RollJam-30-美元的-万能钥匙-如何击破滚动码遥控-2015.md) —— 车机
- [OwnStar：MITM 拦截 OnStar RemoteLink，定位/解锁/启动通用汽车（2015）](articles/车机/2015-01-01-OwnStar-MITM-拦截-OnStar-RemoteLink-定位-解锁-启动通用汽车-2015.md) —— 车机
- [MagSpoof：用一枚线圈电磁仿真任意磁条卡（2015）](articles/杂项/2015-09-01-MagSpoof-用一枚线圈电磁仿真任意磁条卡-2015.md) —— 杂项
- [Rowhammer.js：只靠 JavaScript 在浏览器里翻转 DRAM 位（2015）](articles/芯片安全/2015-07-01-Rowhammer-js-只靠-JavaScript-在浏览器里翻转-DRAM-位-2015.md) —— 芯片安全
- [Exploiting the DRAM rowhammer bug to gain kernel privileges（Project Zero 2015）](articles/芯片安全/2015-03-09-Exploiting-the-DRAM-rowhammer-bug-to-gain-kernel-privileges.md) —— 芯片安全
- [Dirty COW（CVE-2016-5195）：Linux 内核写时复制竞态提权（2016）](articles/杂项/2016-10-19-Dirty-COW-CVE-2016-5195-Linux-内核写时复制竞态提权-2016.md) —— 杂项
- [Do as I Say not as I Do：用引脚控制攻击篡改 PLC 的 I/O（33C3）](articles/工业控制/2016-12-29-Do-as-I-Say-not-as-I-Do-用引脚控制攻击篡改-PLC-的-I-O-33C3.md) —— 工业控制

### 2026-12-23 · 2026-W52

- [Analysis of a proprietary mesh network protocol](articles/协议安全/2026-12-22-Analysis-of-a-proprietary-mesh-network-protocol.md) —— 协议安全
- [All I want for Christmas is a secure Bluetooth butt plug](articles/协议安全/2026-12-22-All-I-want-for-Christmas-is-a-secure-Bluetooth-butt-plug.md) —— 协议安全

### 2026-12-23 · 2026-W84

- [AMNESIA:33：33 个漏洞波及数百万嵌入式 TCP/IP 协议栈（2020）](articles/协议安全/2020-12-08-AMNESIA-33-33-个漏洞波及数百万嵌入式-TCP-IP-协议栈-2020.md) —— 协议安全
- [SweynTooth：BLE SoC 协议栈的 16 个漏洞与 PoC（2020）](articles/协议安全/2020-02-01-SweynTooth-BLE-SoC-协议栈的-16-个漏洞与-PoC-2020.md) —— 协议安全
- [Thunderspy：Thunderbolt 的“无感知”物理攻击（2020）](articles/杂项/2020-02-01-Thunderspy-Thunderbolt-的-无感知-物理攻击-2020.md) —— 杂项
- [Dirty Pipe（CVE-2022-0847）：不改大小写任意覆盖只读文件（2022）](articles/杂项/2022-03-07-Dirty-Pipe-CVE-2022-0847-不改大小写任意覆盖只读文件-2022.md) —— 杂项
- [Hertzbleed：把 CPU 功耗侧信道变成远程计时攻击（2022）](articles/芯片安全/2022-06-14-Hertzbleed-把-CPU-功耗侧信道变成远程计时攻击-2022.md) —— 芯片安全
- [Retbleed：用 Retbleed 绕过芯片级 Spectre 缓解（2022）](articles/芯片安全/2022-07-12-Retbleed-用-Retbleed-绕过芯片级-Spectre-缓解-2022.md) —— 芯片安全

### 2026-12-22 · 2026-W83

- [Don't Ruck Us Too Hard：拿下 Ruckus 无线 AP 与控制器（36C3）](articles/Openwrt/2019-12-28-Don-t-Ruck-Us-Too-Hard-拿下-Ruckus-无线-AP-与控制器-36C3.md) —— Openwrt
- [Too Many Cooks：万物互联时代的 TR-069 大规模攻陷（31C3）](articles/Openwrt/2014-12-28-Too-Many-Cooks-万物互联时代的-TR-069-大规模攻陷-31C3.md) —— Openwrt
- [Beyond your cable modem：从有线调制解调器到数十万终端（32C3）](articles/Openwrt/2015-12-27-Beyond-your-cable-modem-从有线调制解调器到数十万终端-32C3.md) —— Openwrt
- [A look at TR-06FAIL：CPE 配置管理协议的更多灾难（SHA2017）](articles/Openwrt/2017-08-06-A-look-at-TR-06FAIL-CPE-配置管理协议的更多灾难-SHA2017.md) —— Openwrt
- [SD-WAN a New Hop：软件定义广域网把边界安全带到哪里（35C3）](articles/防火墙/2018-12-27-SD-WAN-a-New-Hop-软件定义广域网把边界安全带到哪里-35C3.md) —— 防火墙

### 2026-12-21 · 2026-W52

- [Concurrency in the Linux IP stack using RSS and IP fragmentation](articles/协议安全/2026-12-18-Concurrency-in-the-Linux-IP-stack-using-RSS-and-IP-fragmenta.md) —— 协议安全
- [两层 QEMU 固件仿真环境搭建与调试](articles/虚拟机镜像/2026-12-17-两层-QEMU-固件仿真环境搭建与调试.md) —— 虚拟机镜像

### 2026-12-21 · 2026-W82

- [Print Me If You Dare：网络打印机作为通用 bot-node（28C3）](articles/打印机/2011-12-29-Print-Me-If-You-Dare-网络打印机作为通用-bot-node-28C3.md) —— 打印机
- [Hacking MFPs：用 PostScript 把多功能打印机变成攻击平台（28C3）](articles/打印机/2011-12-28-Hacking-MFPs-用-PostScript-把多功能打印机变成攻击平台-28C3.md) —— 打印机
- [What The Fax?!：传真机作为内网入侵入口（35C3）](articles/打印机/2018-12-27-What-The-Fax-传真机作为内网入侵入口-35C3.md) —— 打印机
- [Low Energy to High Energy：通过蓝牙攻破附近的电动车充电桩（why2025）](articles/充电桩/2025-08-10-Low-Energy-to-High-Energy-通过蓝牙攻破附近的电动车充电桩-why2025.md) —— 充电桩
- [Implementing OCPP 1.6 CentralSystem for Fun and Profit：自建充电桩后台（GLT 2026）](articles/充电桩/2026-04-11-Implementing-OCPP-1-6-CentralSystem-for-Fun-and-Profit-自建充电桩.md) —— 充电桩
- [Ladeinfrastruktur für Elektroautos：充电基础设施扩张与安全缺失（34C3）](articles/充电桩/2017-12-27-Ladeinfrastruktur-f-r-Elektroautos-充电基础设施扩张与安全缺失-34C3.md) —— 充电桩
- [avatar²：二进制固件动态插桩与分析框架（34C3）](articles/虚拟机镜像/2017-12-29-avatar-二进制固件动态插桩与分析框架-34C3.md) —— 虚拟机镜像
- [PANDA：架构无关的动态分析平台（record/replay 与重宿主）](articles/虚拟机镜像/2019-01-01-PANDA-架构无关的动态分析平台-record-replay-与重宿主.md) —— 虚拟机镜像

### 2026-12-16 · 2026-W81

- [Hacking Medical Devices：医疗设备的通信面与安全研究（MRMCD 2013）](articles/医疗设备/2013-09-08-Hacking-Medical-Devices-医疗设备的通信面与安全研究-MRMCD-2013.md) —— 医疗设备
- [50 万台起搏器召回、20 亿美元市值蒸发：一次医疗设备安全评估的连锁后果（Camp 2019）](articles/医疗设备/2019-08-22-50-万台起搏器召回-20-亿美元市值蒸发-一次医疗设备安全评估的连锁后果-Camp-2019.md) —— 医疗设备
- [Medical Security Nightmares：医疗设备攻击与患者安全（MRMCD 2016）](articles/医疗设备/2016-09-02-Medical-Security-Nightmares-医疗设备攻击与患者安全-MRMCD-2016.md) —— 医疗设备
- [The sustainability of safety, security and privacy：要给 2043 年还在用的设备打补丁（36C3）](articles/医疗设备/2019-12-28-The-sustainability-of-safety-security-and-privacy-要给-2043-年还.md) —— 医疗设备
- [SCADA StrangeLove 2：西门子 ICS 漏洞与负责任披露的边界（30C3）](articles/工业控制/2013-12-28-SCADA-StrangeLove-2-西门子-ICS-漏洞与负责任披露的边界-30C3.md) —— 工业控制
- [Hacking SCADA：工控环境与 IT 安全的本质差异（24C3 经典）](articles/工业控制/2007-12-28-Hacking-SCADA-工控环境与-IT-安全的本质差异-24C3-经典.md) —— 工业控制
- [SCADA and PLC Vulnerabilities in Correctional Facilities：监狱门禁 PLC 可被远程打开（28C3）](articles/工业控制/2011-12-27-SCADA-and-PLC-Vulnerabilities-in-Correctional-Facilities-监狱门.md) —— 工业控制

### 2026-12-15 · 2026-W80

- [Toniebox 逆向：儿童音频盒的自定义固件与自建云（37C3）](articles/智能家居/2023-12-27-Toniebox-逆向-儿童音频盒的自定义固件与自建云-37C3.md) —— 智能家居
- [Unlocking the Road Ahead：汽车数字取证（37C3）](articles/车机/2023-12-27-Unlocking-the-Road-Ahead-汽车数字取证-37C3.md) —— 车机

### 2026-12-14 · 2026-W79

- [Ivanti Connect Secure RCE（CVE-2025-0282）：完整利用走查](articles/防火墙/2025-01-09-Ivanti-Connect-Secure-RCE-CVE-2025-0282-完整利用走查.md) —— 防火墙
- [PAN-OS 路径混淆认证绕过：nginx/Apache 行为差异如何绕过鉴权](articles/防火墙/2024-11-01-PAN-OS-路径混淆认证绕过-nginx-Apache-行为差异如何绕过鉴权.md) —— 防火墙
- [Check Point CVE-2024-24919：'Wrong Check Point' 信息泄露与绕过](articles/防火墙/2024-05-30-Check-Point-CVE-2024-24919-Wrong-Check-Point-信息泄露与绕过.md) —— 防火墙
- [CVE-2025-22457 分析：Ivanti 边缘设备再遭在野利用](articles/防火墙/2025-04-01-CVE-2025-22457-分析-Ivanti-边缘设备再遭在野利用.md) —— 防火墙
- [TP-Link Tapo C200 未授权 RCE（CVE-2021-4045）PoC](articles/摄像头/2021-09-01-TP-Link-Tapo-C200-未授权-RCE-CVE-2021-4045-PoC.md) —— 摄像头
- [TP-Link Tapo C100 漏洞分析：从云端接口到设备控制](articles/摄像头/2024-01-05-TP-Link-Tapo-C100-漏洞分析-从云端接口到设备控制.md) —— 摄像头
- [TP-Link Tapo 系列研究合集：多个型号的漏洞与利用](articles/摄像头/2023-01-01-TP-Link-Tapo-系列研究合集-多个型号的漏洞与利用.md) —— 摄像头
- [TP-Link Tapo C200 未授权 RCE 完整分析](articles/摄像头/2021-09-01-TP-Link-Tapo-C200-未授权-RCE-完整分析.md) —— 摄像头
- [使用栈上 gadget 绕过 ASLR：没有信息泄露时的思路](articles/绕过ASLR/2020-01-01-使用栈上-gadget-绕过-ASLR-没有信息泄露时的思路.md) —— 绕过ASLR
- [Pwn2Own WAN-to-LAN：改 sendsize 触发 DNS 查询泄露地址](articles/绕过ASLR/2023-01-01-Pwn2Own-WAN-to-LAN-改-sendsize-触发-DNS-查询泄露地址.md) —— 绕过ASLR
- [通过文件包含漏洞绕过 ASLR：从 LFI 到 RCE 的 ROP 之路](articles/绕过ASLR/2023-01-01-通过文件包含漏洞绕过-ASLR-从-LFI-到-RCE-的-ROP-之路.md) —— 绕过ASLR
- [Pwn2Own Automotive 2024：CHARX 充电桩漏洞分析（Part 1）](articles/充电桩/2024-07-17-Pwn2Own-Automotive-2024-CHARX-充电桩漏洞分析-Part-1.md) —— 充电桩
- [Pwn2Own Automotive 2024：CHARX 充电桩漏洞利用（Part 2）](articles/充电桩/2024-07-24-Pwn2Own-Automotive-2024-CHARX-充电桩漏洞利用-Part-2.md) —— 充电桩
- [Ruijie 路由器漏洞分析（看雪）](articles/Openwrt/2023-01-01-Ruijie-路由器漏洞分析-看雪.md) —— Openwrt
- [小米路由器 Root 技术研究：从固件到持久化控制](articles/Openwrt/2021-01-01-小米路由器-Root-技术研究-从固件到持久化控制.md) —— Openwrt
- [WPA2 KRACK 漏洞综合分析报告（安天）](articles/WIFI安全/2017-10-17-WPA2-KRACK-漏洞综合分析报告-安天.md) —— WIFI安全

### 2026-12-13 · 2026-W50

- [Ledger硬件钱包事件 | 悄然伸向Web3圈的黑手](articles/硬件钱包/2026-12-12-Ledger硬件钱包事件-悄然伸向Web3圈的黑手.md) —— 硬件钱包

### 2026-12-13 · 2026-W78

- [浅析 CGI 与 Lighttpd 之间的调用过程：路由器 Web 服务的攻击面入口](articles/杂项/2021-01-01-浅析-CGI-与-Lighttpd-之间的调用过程-路由器-Web-服务的攻击面入口.md) —— 杂项
- [Brushing Up on Hardware Hacking Part 2：SPI、UART、PulseView 与 Flashrom](articles/杂项/2020-01-01-Brushing-Up-on-Hardware-Hacking-Part-2-SPI-UART-PulseView-与.md) —— 杂项
- [嵌入式设备后门与 shellcode 生成工具](articles/杂项/2020-01-01-嵌入式设备后门与-shellcode-生成工具.md) —— 杂项
- [深入剖析路由器 FOTA 固件升级流程：从解包到逆向分析](articles/杂项/2023-01-01-深入剖析路由器-FOTA-固件升级流程-从解包到逆向分析.md) —— 杂项
- [Secure Hardware Design（MIT 课程）：硬件安全设计基础](articles/杂项/2021-01-01-Secure-Hardware-Design-MIT-课程-硬件安全设计基础.md) —— 杂项
- [企业安全设备漏洞研究（共享资料）](articles/杂项/2022-01-01-企业安全设备漏洞研究-共享资料.md) —— 杂项
- [Brushing Up on Hardware Hacking Part 1：从设备识别到调试接口](articles/杂项/2019-01-01-Brushing-Up-on-Hardware-Hacking-Part-1-从设备识别到调试接口.md) —— 杂项
- [Brushing Up on Hardware Hacking Part 3：从固件提取到漏洞发现](articles/杂项/2021-01-01-Brushing-Up-on-Hardware-Hacking-Part-3-从固件提取到漏洞发现.md) —— 杂项

### 2026-12-12 · 2026-W77

- [身边的智能卡安全么？——IC 卡安全性初探](articles/RFID/2021-01-01-身边的智能卡安全么-IC-卡安全性初探.md) —— RFID
- [RFID 射频卡安全梳理：从低频到高频的攻击面](articles/RFID/2019-01-01-RFID-射频卡安全梳理-从低频到高频的攻击面.md) —— RFID
- [逆向破解南京大学纯 CPU SAK28 FM1208 NFC 校园卡](articles/RFID/2023-01-01-逆向破解南京大学纯-CPU-SAK28-FM1208-NFC-校园卡.md) —— RFID
- [Digital Skeleton Keys：离线门禁系统的万能卡（EMF 2024）](articles/RFID/2024-06-01-Digital-Skeleton-Keys-离线门禁系统的万能卡-EMF-2024.md) —— RFID
- [Cracking HiTag2 Crypto：破解 125kHz 双向认证加密标签（EMF 2018）](articles/RFID/2018-08-31-Cracking-HiTag2-Crypto-破解-125kHz-双向认证加密标签-EMF-2018.md) —— RFID
- [Curious case of Indian metros：印度地铁票卡的 NFC 漏洞（camp2023）](articles/RFID/2023-08-19-Curious-case-of-Indian-metros-印度地铁票卡的-NFC-漏洞-camp2023.md) —— RFID
- [Mifare：Nohl 首次公开 MIFARE 芯片的密码学弱点（24C3）](articles/RFID/2007-12-28-Mifare-Nohl-首次公开-MIFARE-芯片的密码学弱点-24C3.md) —— RFID
- [In Soviet Russia Smart Card Hacks You：智能卡驱动把攻击者送进系统（35C3）](articles/RFID/2018-12-29-In-Soviet-Russia-Smart-Card-Hacks-You-智能卡驱动把攻击者送进系统-35C3.md) —— RFID
- [RFID/NFC-Grundlagen：从渗透测试者视角看 RFID/NFC 选型（gpn18）](articles/RFID/2018-05-10-RFID-NFC-Grundlagen-从渗透测试者视角看-RFID-NFC-选型-gpn18.md) —— RFID

### 2026-12-11 · 2026-W50

- [When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code](articles/固件解密/2026-12-10-When-Firmware-Analysis-Gets-Taint-Wrong-LLM-Guided-Taint-Ana.md) —— 固件解密
- [Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis](articles/协议安全/2026-12-10-Bluetooth-Low-Energy-in-the-Crosshairs-An-Open-Advertising-L.md) —— 协议安全

### 2026-12-11 · 2026-W76

- [DNSpooq 系列漏洞分析与复现：dnsmasq 的七个洞](articles/协议安全/2021-02-01-DNSpooq-系列漏洞分析与复现-dnsmasq-的七个洞.md) —— 协议安全
- [蓝牙攻击论文集：CVE-2025-27840 与相关 PoC](articles/协议安全/2025-01-01-蓝牙攻击论文集-CVE-2025-27840-与相关-PoC.md) —— 协议安全
- [No Magic, Just Modbus：OT 安全入门与攻击结构化分析（eh23）](articles/工业控制/2026-04-05-No-Magic-Just-Modbus-OT-安全入门与攻击结构化分析-eh23.md) —— 工业控制
- [ICS stands for Insecure Control Systems：Pwn2Own Miami 五个 ICS 0day（mch2022）](articles/工业控制/2022-07-23-ICS-stands-for-Insecure-Control-Systems-Pwn2Own-Miami-五个-ICS.md) —— 工业控制
- [Hacker's Guide to Meshtastic：低成本离网加密 LoRa 组网（38C3）](articles/协议安全/2024-12-29-Hacker-s-Guide-to-Meshtastic-低成本离网加密-LoRa-组网-38C3.md) —— 协议安全
- [Decoding the LoRa PHY：用 SDR 嗅探与注入 LoRa 帧（33C3）](articles/协议安全/2016-12-29-Decoding-the-LoRa-PHY-用-SDR-嗅探与注入-LoRa-帧-33C3.md) —— 协议安全
- [IoT – 6LoWPAN, CoAP, BLE, RPL, DTLS：不用 Wi-Fi 的 IoT 协议栈全景（eh19）](articles/协议安全/2019-04-20-IoT-6LoWPAN-CoAP-BLE-RPL-DTLS-不用-Wi-Fi-的-IoT-协议栈全景-eh19.md) —— 协议安全
- [MQTT：IoT 最主流的通信协议长什么样（FrOSCon 2018）](articles/协议安全/2018-08-26-MQTT-IoT-最主流的通信协议长什么样-FrOSCon-2018.md) —— 协议安全

### 2026-12-10 · 2026-W50

- [MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic](articles/智能家居/2026-12-09-MatterProbe-Directed-Greybox-Fuzzing-of-Vendor-Specific-Firm.md) —— 智能家居

### 2026-12-10 · 2026-W75

- [大众 MMX 车机（MIB）漏洞分析：从信息娱乐系统进入车内网络](articles/车机/2018-07-01-大众-MMX-车机-MIB-漏洞分析-从信息娱乐系统进入车内网络.md) —— 车机
- [Black Hat Asia 2025：日产 Leaf 的远程利用](articles/车机/2025-04-01-Black-Hat-Asia-2025-日产-Leaf-的远程利用.md) —— 车机
- [腾讯科恩实验室：奔驰梅赛德斯车机安全研究](articles/车机/2018-01-01-腾讯科恩实验室-奔驰梅赛德斯车机安全研究.md) —— 车机
- [Automotive microcontrollers：安全 ≠ 功能安全（SHA2017）](articles/车机/2017-08-05-Automotive-microcontrollers-安全-功能安全-SHA2017.md) —— 车机
- [Horror Stories from the Automotive Industry：50+ 汽车渗透测试中的真实问题（camp2023）](articles/车机/2023-08-17-Horror-Stories-from-the-Automotive-Industry-50-汽车渗透测试中的真实问题.md) —— 车机
- [A Brief History of Automotive Insecurities：十年汽车攻防史（mch2022）](articles/车机/2022-07-24-A-Brief-History-of-Automotive-Insecurities-十年汽车攻防史-mch2022.md) —— 车机
- [OBD-II：显然有缺陷的设计——我的汽车黑客入门（EMF 2026）](articles/车机/2026-07-19-OBD-II-显然有缺陷的设计-我的汽车黑客入门-EMF-2026.md) —— 车机

### 2026-12-09 · 2026-W74

- [无人机安全简介：攻击面、通信链路与研究入口](articles/无人机/2022-01-01-无人机安全简介-攻击面-通信链路与研究入口.md) —— 无人机
- [无人机常见攻击方式：从信号干扰到协议劫持](articles/无人机/2019-01-01-无人机常见攻击方式-从信号干扰到协议劫持.md) —— 无人机
- [用 Wireshark 解析无人机数据包：图传/遥控链路的逆向入门](articles/无人机/2020-01-01-用-Wireshark-解析无人机数据包-图传-遥控链路的逆向入门.md) —— 无人机
- [某无人机 APP 逆向分析：从移动端打进设备链路](articles/无人机/2022-01-01-某无人机-APP-逆向分析-从移动端打进设备链路.md) —— 无人机
- [某无人机漏洞挖掘实录：从接口到控制链路](articles/无人机/2022-06-01-某无人机漏洞挖掘实录-从接口到控制链路.md) —— 无人机
- [315 晚会报道的无人机是怎么被劫持的？](articles/无人机/2016-03-16-315-晚会报道的无人机是怎么被劫持的.md) —— 无人机
- [攻防速写｜击穿 DJI 大疆控制设备的致命漏洞](articles/无人机/2024-01-01-攻防速写-击穿-DJI-大疆控制设备的致命漏洞.md) —— 无人机
- [针对 DJI 无人机的安全研究（NDSS 2023 论文）](articles/无人机/2023-02-27-针对-DJI-无人机的安全研究-NDSS-2023-论文.md) —— 无人机

### 2026-12-08 · 2026-W73

- [谷歌智能音箱安全分析：从语音助手设备到云端链路](articles/智能家居/2018-01-01-谷歌智能音箱安全分析-从语音助手设备到云端链路.md) —— 智能家居
- [Pwning Millions of Smart Weighing Machines：API 与硬件双路攻破体脂秤](articles/智能家居/2022-01-01-Pwning-Millions-of-Smart-Weighing-Machines-API-与硬件双路攻破体脂秤.md) —— 智能家居
- [Hack the Channel：DVB 接收机安全深度分析](articles/智能家居/2023-01-01-Hack-the-Channel-DVB-接收机安全深度分析.md) —— 智能家居
- [Unleash your smart-home devices：扫地机器人数据流与本地化改造（34C3）](articles/智能家居/2017-12-27-Unleash-your-smart-home-devices-扫地机器人数据流与本地化改造-34C3.md) —— 智能家居
- [A Smart Light Hacking Journey：攻破 Tuya 白牌智能灯（mch2022）](articles/智能家居/2022-07-26-A-Smart-Light-Hacking-Journey-攻破-Tuya-白牌智能灯-mch2022.md) —— 智能家居
- [Hacking the Aeotec Smart Hub：加密 Flash、Secure Boot 与密钥恢复（why2025）](articles/智能家居/2025-08-11-Hacking-the-Aeotec-Smart-Hub-加密-Flash-Secure-Boot-与密钥恢复-why2.md) —— 智能家居
- [DG50: ZigBee：IEEE 802.15.4 上的无线协议与安全模型（2015）](articles/协议安全/2015-04-14-DG50-ZigBee-IEEE-802-15-4-上的无线协议与安全模型-2015.md) —— 协议安全

### 2026-12-07 · 2026-W72

- [D-Link 固件漏洞研究：从解包到漏洞定位](articles/固件解密/2019-09-18-D-Link-固件漏洞研究-从解包到漏洞定位.md) —— 固件解密
- [SonicOS 固件解密分析（2022）：企业防火墙的固件加密怎么破](articles/固件解密/2022-02-08-SonicOS-固件解密分析-2022-企业防火墙的固件加密怎么破.md) —— 固件解密
- [SonicOS 固件解密分析（2024）：新一代加密方案的跟进](articles/固件解密/2024-09-05-SonicOS-固件解密分析-2024-新一代加密方案的跟进.md) —— 固件解密
- [D-Link 固件漏洞分析（看雪）](articles/固件解密/2024-01-01-D-Link-固件漏洞分析-看雪.md) —— 固件解密
- [dlink-decrypt：D-Link 加密固件的自动解密脚本](articles/固件解密/2020-01-01-dlink-decrypt-D-Link-加密固件的自动解密脚本.md) —— 固件解密
- [Linksys 固件漏洞分析：从解密到漏洞复现](articles/固件解密/2022-01-01-Linksys-固件漏洞分析-从解密到漏洞复现.md) —— 固件解密
- [D-Link DIR3060 固件加密破解（Part 1）：解密例程静态分析](articles/固件解密/2021-01-01-D-Link-DIR3060-固件加密破解-Part-1-解密例程静态分析.md) —— 固件解密
- [D-Link DIR3060 固件加密破解（Part 2）：算法还原与解包](articles/固件解密/2021-02-01-D-Link-DIR3060-固件加密破解-Part-2-算法还原与解包.md) —— 固件解密
- [Lexmark 固件分析：打印机的固件安全与密钥处理](articles/固件解密/2022-01-01-Lexmark-固件分析-打印机的固件安全与密钥处理.md) —— 固件解密
- [破解乐鑫（Espressif）Flash 加密：从理论到实操](articles/固件解密/2024-01-01-破解乐鑫-Espressif-Flash-加密-从理论到实操.md) —— 固件解密
- [用机器学习解密固件：从熵到密钥的推断](articles/固件解密/2021-01-01-用机器学习解密固件-从熵到密钥的推断.md) —— 固件解密
- [摄像头逆向分析之旅：固件提取与程序还原](articles/固件解密/2021-01-01-摄像头逆向分析之旅-固件提取与程序还原.md) —— 固件解密
- [Self-encrypting deception：SSD 硬件全盘加密的固件级破解（35C3）](articles/固件解密/2018-12-29-Self-encrypting-deception-SSD-硬件全盘加密的固件级破解-35C3.md) —— 固件解密
- [The One Weird Trick SecureROM Hates：用 UAF 从零构建 iOS 越狱（36C3）](articles/安全启动/2019-12-29-The-One-Weird-Trick-SecureROM-Hates-用-UAF-从零构建-iOS-越狱-36C3.md) —— 安全启动
- [FACEB13D：猜出调试 AES 密钥，解锁 Nvidia CMP 170HX 里的 A100 核心（2026）](articles/固件解密/2026-09-13-FACEB13D-猜出调试-AES-密钥-解锁-Nvidia-CMP-170HX-里的-A100-核心-2026.md) —— 固件解密

### 2026-12-07 · 2026-W71

- [DJI Mavic 3 固件研究（Part 1）：固件提取与架构分析](articles/无人机/2023-01-01-DJI-Mavic-3-固件研究-Part-1-固件提取与架构分析.md) —— 无人机
- [DJI Mavic 3 漏洞分析（Part 2）：从固件缺陷到实际影响](articles/无人机/2023-02-01-DJI-Mavic-3-漏洞分析-Part-2-从固件缺陷到实际影响.md) —— 无人机
- [DJI RM500 遥控器提权漏洞：从遥控器打进无人机链路](articles/无人机/2022-06-01-DJI-RM500-遥控器提权漏洞-从遥控器打进无人机链路.md) —— 无人机
- [DroneSploit：无人机渗透测试框架](articles/无人机/2020-01-01-DroneSploit-无人机渗透测试框架.md) —— 无人机
- [WTF DJI, UAV CTF?!：把 DJI Mini 系列打到自定义固件（camp2023）](articles/无人机/2023-08-18-WTF-DJI-UAV-CTF-把-DJI-Mini-系列打到自定义固件-camp2023.md) —— 无人机
- [Wifibroadcast：改造廉价网卡做远距离无人机图传（36C3）](articles/无人机/2019-12-29-Wifibroadcast-改造廉价网卡做远距离无人机图传-36C3.md) —— 无人机

### 2026-12-06 · 2026-W70

- [Hacking OpenWRT：把家用无线路由变成可定制的 Linux 盒子（22C3 经典）](articles/Openwrt/2005-12-27-Hacking-OpenWRT-把家用无线路由变成可定制的-Linux-盒子-22C3-经典.md) —— Openwrt
- [From WAN to NAS：Pwn2Own 的 SOHO 攻击面之旅（QNAP 路由 → TrueNAS）](articles/Openwrt/2025-08-09-From-WAN-to-NAS-Pwn2Own-的-SOHO-攻击面之旅-QNAP-路由-TrueNAS.md) —— Openwrt
- [Taking Apart A Telekom Router：Speedport Smart 3 固件提取与改机](articles/Openwrt/2026-10-31-Taking-Apart-A-Telekom-Router-Speedport-Smart-3-固件提取与改机.md) —— Openwrt
- [Turris：把“安全”做进开源路由器的设计里（FrOSCon 2018）](articles/Openwrt/2018-08-26-Turris-把-安全-做进开源路由器的设计里-FrOSCon-2018.md) —— Openwrt
- [Reverse Engineering of Embedded Devices：拆解市售 SOHO 路由（24C3 经典）](articles/固件解密/2007-12-29-Reverse-Engineering-of-Embedded-Devices-拆解市售-SOHO-路由-24C3-经典.md) —— 固件解密
- [Exploring TP-Link m7350 & porting rayhunter：便携路由改造与 IMSI Catcher 检测](articles/基站/2025-09-13-Exploring-TP-Link-m7350-porting-rayhunter-便携路由改造与-IMSI-Catch.md) —— 基站
- [Smart Home - Smart Hack：一家平台的漏洞如何波及数百万设备（35C3）](articles/智能家居/2018-12-28-Smart-Home-Smart-Hack-一家平台的漏洞如何波及数百万设备-35C3.md) —— 智能家居

### 2026-12-05 · 2026-W69

- [Laser Beams & Light Streams：自制低成本光攻击硬件（39C3）](articles/故障注入/2025-12-27-Laser-Beams-Light-Streams-自制低成本光攻击硬件-39C3.md) —— 故障注入
- [From Silicon to Darude Sand-storm：逆向知名合成器的自定义 DSP 芯片（39C3）](articles/芯片安全/2025-12-27-From-Silicon-to-Darude-Sand-storm-逆向知名合成器的自定义-DSP-芯片-39C3.md) —— 芯片安全
- [BootStomp：Android Bootloader 的自动化漏洞发现（34C3）](articles/安全启动/2017-12-27-BootStomp-Android-Bootloader-的自动化漏洞发现-34C3.md) —— 安全启动
- [eMMC hacking：从一颗坏掉的 Galaxy S3 到芯片内代码执行（34C3）](articles/芯片安全/2017-12-27-eMMC-hacking-从一颗坏掉的-Galaxy-S3-到芯片内代码执行-34C3.md) —— 芯片安全
- [Hacking (with) a TPM：把 TPM 用起来（也把它当作攻击面）（36C3）](articles/芯片安全/2019-12-29-Hacking-with-a-TPM-把-TPM-用起来-也把它当作攻击面-36C3.md) —— 芯片安全
- [The Great Train Cyber Robbery：从 SCADA 到铁路安全的连锁后果（32C3）](articles/工业控制/2015-12-27-The-Great-Train-Cyber-Robbery-从-SCADA-到铁路安全的连锁后果-32C3.md) —— 工业控制
- [BitUnlocker：用 Windows 恢复环境提取 BitLocker 密钥（39C3）](articles/杂项/2025-12-27-BitUnlocker-用-Windows-恢复环境提取-BitLocker-密钥-39C3.md) —— 杂项

### 2026-12-04 · 2026-W68

- [Proxmark3：RFID 攻防的事实标准硬件与 Iceman 固件](articles/RFID/2019-01-01-Proxmark3-RFID-攻防的事实标准硬件与-Iceman-固件.md) —— RFID
- [ChameleonMini / ChameleonUltra：卡片模拟与克隆的开源方案](articles/RFID/2020-06-01-ChameleonMini-ChameleonUltra-卡片模拟与克隆的开源方案.md) —— RFID
- [Practical RFID Attacks：用 OpenPCD/OpenPICC 读写、模拟与嗅探 13.56MHz 卡片（camp 2007）](articles/RFID/2007-08-10-Practical-RFID-Attacks-用-OpenPCD-OpenPICC-读写-模拟与嗅探-13-56MHz.md) —— RFID
- [Building a safe NFC ticketing system：NFC 票务的安全设计与常见错误实现（30C3）](articles/RFID/2013-12-29-Building-a-safe-NFC-ticketing-system-NFC-票务的安全设计与常见错误实现-30C3.md) —— RFID
- [Attacking NFC mobile phones：早期 NFC 手机服务的安全评估（25C3）](articles/RFID/2008-12-29-Attacking-NFC-mobile-phones-早期-NFC-手机服务的安全评估-25C3.md) —— RFID
- [无钥匙进入的接力攻击：现代汽车 PKE/PKES 系统的中继攻击（eprint 2010/332）](articles/车机/2010-06-01-无钥匙进入的接力攻击-现代汽车-PKE-PKES-系统的中继攻击-eprint-2010-332.md) —— 车机
- [MIFARE Classic 静态加密 nonce 变体的攻破（eprint 2024/1275）](articles/RFID/2024-09-01-MIFARE-Classic-静态加密-nonce-变体的攻破-eprint-2024-1275.md) —— RFID

### 2026-12-03 · 2026-W49

- [CVE-2026-99362：nfsd 预认证堆越界写复现](articles/杂项/2026-11-30-CVE-2026-99362-nfsd-预认证堆越界写复现.md) —— 杂项

### 2026-12-03 · 2026-W67

- [FirmAE：给固件仿真打进“可执行”补丁的自动化框架（USENIX Sec 2020）](articles/虚拟机镜像/2020-08-12-FirmAE-给固件仿真打进-可执行-补丁的自动化框架-USENIX-Sec-2020.md) —— 虚拟机镜像
- [Firmadyne：全系统固件仿真的奠基性框架](articles/虚拟机镜像/2016-08-01-Firmadyne-全系统固件仿真的奠基性框架.md) —— 虚拟机镜像
- [Firmware Analysis Toolkit (FAT)：把固件分析与仿真串成一条命令](articles/虚拟机镜像/2017-06-01-Firmware-Analysis-Toolkit-FAT-把固件分析与仿真串成一条命令.md) —— 虚拟机镜像
- [OWASP IoTGoat：故意留洞的 IoT 固件靶场](articles/虚拟机镜像/2018-10-01-OWASP-IoTGoat-故意留洞的-IoT-固件靶场.md) —— 虚拟机镜像
- [Halucinator：不用 QEMU 全系统，也能把固件跑起来（固件重宿主）](articles/虚拟机镜像/2019-08-01-Halucinator-不用-QEMU-全系统-也能把固件跑起来-固件重宿主.md) —— 虚拟机镜像
- [EMBA：面向固件安全分析的自动化流水线](articles/固件解密/2021-06-01-EMBA-面向固件安全分析的自动化流水线.md) —— 固件解密
- [unblob：新一代固件解包器，处理嵌套与未知格式](articles/固件解密/2022-06-01-unblob-新一代固件解包器-处理嵌套与未知格式.md) —— 固件解密

### 2026-12-02 · 2026-W66

- [Hacking CCTV：从无线频率到摄像头弱点（22C3 经典）](articles/摄像头/2005-12-27-Hacking-CCTV-从无线频率到摄像头弱点-22C3-经典.md) —— 摄像头
- [Hacking CCTVS + public space：把监控摄像头变成表达渠道（gpn19）](articles/摄像头/2019-05-31-Hacking-CCTVS-public-space-把监控摄像头变成表达渠道-gpn19.md) —— 摄像头
- [libobscura: Cameras are difficult：自己写一套摄像头软件栈（38C3）](articles/摄像头/2024-12-27-libobscura-Cameras-are-difficult-自己写一套摄像头软件栈-38C3.md) —— 摄像头
- [逆向平板电脑的摄像头驱动：ACPI、寄存器与内核开发（eh23）](articles/摄像头/2026-04-03-逆向平板电脑的摄像头驱动-ACPI-寄存器与内核开发-eh23.md) —— 摄像头
- [拆开单反：逆向 Canon EOS 5D Mark II 的图像传感器（gpn23）](articles/摄像头/2025-06-21-拆开单反-逆向-Canon-EOS-5D-Mark-II-的图像传感器-gpn23.md) —— 摄像头
- [Mirai 源码：奠定 IoT 僵尸网络的经典样本](articles/摄像头/2016-10-01-Mirai-源码-奠定-IoT-僵尸网络的经典样本.md) —— 摄像头
- [Internet of Baby：智能婴儿监视器的隐私影响（EMF 2026）](articles/智能家居/2026-07-17-Internet-of-Baby-智能婴儿监视器的隐私影响-EMF-2026.md) —— 智能家居

### 2026-12-01 · 2026-W49

- [利用任意文件写入与容器逃逸攻陷Home Assistant智能设备通过.pth注入与Supervisor API劫持](articles/智能家居/2026-11-28-利用任意文件写入与容器逃逸攻陷Home-Assistant智能设备通过-pth注入与Supervisor-API劫持.md) —— 智能家居

### 2026-12-01 · 2026-W65

- [All wireless communication stacks are equally broken：LTE/Wi-Fi/蓝牙/NFC 的统一攻击视角（36C3）](articles/协议安全/2019-12-28-All-wireless-communication-stacks-are-equally-broken-LTE-Wi.md) —— 协议安全
- [Beyond BLE：拆开低成本 RF 单片机的黑盒（38C3）](articles/协议安全/2024-12-29-Beyond-BLE-拆开低成本-RF-单片机的黑盒-38C3.md) —— 协议安全
- [Dissecting Broadcom Bluetooth：从固件补丁到远程利用（35C3）](articles/协议安全/2018-12-30-Dissecting-Broadcom-Bluetooth-从固件补丁到远程利用-35C3.md) —— 协议安全
- [No PoC? No Fix!：蓝牙安全里的一段糟心事（DiVOC）](articles/协议安全/2020-04-11-No-PoC-No-Fix-蓝牙安全里的一段糟心事-DiVOC.md) —— 协议安全
- [NFCGate：用两台安卓手机做 NFC 中继、篡改与 UID 克隆（EH2017）](articles/RFID/2017-04-14-NFCGate-用两台安卓手机做-NFC-中继-篡改与-UID-克隆-EH2017.md) —— RFID
- [NexMon：逆向手机 Wi-Fi 固件，给 Nexus 5 打开监听模式（MRMCD）](articles/WIFI安全/2016-09-02-NexMon-逆向手机-Wi-Fi-固件-给-Nexus-5-打开监听模式-MRMCD.md) —— WIFI安全
- [Cracking open what makes Apple's Low-Latency WiFi so fast（39C3）](articles/WIFI安全/2025-12-28-Cracking-open-what-makes-Apple-s-Low-Latency-WiFi-so-fast-39.md) —— WIFI安全

### 2026-11-30 · 2026-W64

- [Unpatchable：当植入式医疗设备无法打补丁（32C3）](articles/医疗设备/2015-12-28-Unpatchable-当植入式医疗设备无法打补丁-32C3.md) —— 医疗设备
- [Listen to Your Heart：植入式心脏设备的安全与隐私（rC3）](articles/医疗设备/2021-12-28-Listen-to-Your-Heart-植入式心脏设备的安全与隐私-rC3.md) —— 医疗设备
- [医疗设备行业的“静默风暴”：网络安全何时才被当回事（38C3）](articles/医疗设备/2024-12-29-医疗设备行业的-静默风暴-网络安全何时才被当回事-38C3.md) —— 医疗设备
- [Respirators, Runtime Errors, Regulations：医疗软件实现之路（mch2022）](articles/医疗设备/2022-07-23-Respirators-Runtime-Errors-Regulations-医疗软件实现之路-mch2022.md) —— 医疗设备
- [A Deep Dive Into Unconstrained Code Execution on Siemens S7 PLCs（36C3）](articles/工业控制/2019-12-27-A-Deep-Dive-Into-Unconstrained-Code-Execution-on-Siemens-S7.md) —— 工业控制
- [PLC-Blaster：只活在 PLC 里的蠕虫（32C3）](articles/工业控制/2015-12-27-PLC-Blaster-只活在-PLC-里的蠕虫-32C3.md) —— 工业控制
- [SCADA - Gateway to (s)hell：现场总线网关的固件与加密（34C3）](articles/工业控制/2017-12-30-SCADA-Gateway-to-s-hell-现场总线网关的固件与加密-34C3.md) —— 工业控制
- [发电厂汽轮机控制系统的不安全本质（36C3）](articles/工业控制/2019-12-28-发电厂汽轮机控制系统的不安全本质-36C3.md) —— 工业控制
- [BlinkenCity：用长波无线电遥控路灯与发电厂（38C3）](articles/工业控制/2024-12-28-BlinkenCity-用长波无线电遥控路灯与发电厂-38C3.md) —— 工业控制

### 2026-11-29 · 2026-W63

- [Not To Be Trusted：Android TEE 里的一串设计问题（39C3）](articles/芯片安全/2025-12-27-Not-To-Be-Trusted-Android-TEE-里的一串设计问题-39C3.md) —— 芯片安全
- [TrustZone-M(eh)：打破 ARMv8-M 的安全世界（36C3）](articles/芯片安全/2019-12-28-TrustZone-M-eh-打破-ARMv8-M-的安全世界-36C3.md) —— 芯片安全
- [TrustZone is not enough：用 CoreSight 调试组件补足嵌入式安全](articles/芯片安全/2017-12-30-TrustZone-is-not-enough-用-CoreSight-调试组件补足嵌入式安全.md) —— 芯片安全
- [Microarchitectural Attacks on Trusted Execution Environments（34C3）](articles/芯片安全/2017-12-27-Microarchitectural-Attacks-on-Trusted-Execution-Environments.md) —— 芯片安全
- [Ramming Enclave Gates：TEE 屏蔽运行时的系统性漏洞评估（rC3）](articles/芯片安全/2020-12-29-Ramming-Enclave-Gates-TEE-屏蔽运行时的系统性漏洞评估-rC3.md) —— 芯片安全
- [Plundervolt：不用 Rowhammer，用软件改电压翻比特（CVE-2019-11157）](articles/芯片安全/2019-12-27-Plundervolt-不用-Rowhammer-用软件改电压翻比特-CVE-2019-11157.md) —— 芯片安全
- [Build a Fake Phone, Find Real Bugs：用 libafl-qemu 仿真高通 GPU 做模糊测试](articles/FUZZ/2025-12-29-Build-a-Fake-Phone-Find-Real-Bugs-用-libafl-qemu-仿真高通-GPU-做模糊.md) —— FUZZ

### 2026-11-28 · 2026-W62

- [Who cares about the Baltic Jammer：当导航系统“不理会”干扰机（R-Mode）](articles/卫星安全/2025-12-27-Who-cares-about-the-Baltic-Jammer-当导航系统-不理会-干扰机-R-Mode.md) —— 卫星安全
- [Investigating the Iridium Satellite Network：用 SDR 监听铱星网络](articles/卫星安全/2024-12-27-Investigating-the-Iridium-Satellite-Network-用-SDR-监听铱星网络.md) —— 卫星安全
- [Hacking yourself a satellite：抢救一颗失效的 BEESAT-1](articles/卫星安全/2024-12-28-Hacking-yourself-a-satellite-抢救一颗失效的-BEESAT-1.md) —— 卫星安全
- [Iridium Pager Hacking：逆向铱星寻呼系统的始末](articles/卫星安全/2014-12-28-Iridium-Pager-Hacking-逆向铱星寻呼系统的始末.md) —— 卫星安全
- [osmo-gmr：卫星电话协议的开源实现与安全分析](articles/卫星安全/2014-12-27-osmo-gmr-卫星电话协议的开源实现与安全分析.md) —— 卫星安全
- [Hoermann BiSecur：AES-128 双向无线门控被攻破](articles/协议安全/2017-12-28-Hoermann-BiSecur-AES-128-双向无线门控被攻破.md) —— 协议安全
- [Pwn My Ride：用一个 AirPlay SDK 漏洞越狱 CarPlay 车机](articles/车机/2025-11-26-Pwn-My-Ride-用一个-AirPlay-SDK-漏洞越狱-CarPlay-车机.md) —— 车机

### 2026-11-27 · 2026-W61

- [Beyond your cable modem：运营商 CPE 背后的数万终端与号码暴露面](articles/杂项/2015-12-27-Beyond-your-cable-modem-运营商-CPE-背后的数万终端与号码暴露面.md) —— 杂项
- [Hacking DOCSIS：AVM 中间 CA 私钥丢失、机顶盒 telnet 与 Modem Uncapping](articles/协议安全/2017-04-15-Hacking-DOCSIS-AVM-中间-CA-私钥丢失-机顶盒-telnet-与-Modem-Uncapping.md) —— 协议安全
- [Don't Ruck Us Too Hard：攻破 Ruckus 无线 AP 与控制器（3 个 pre-auth RCE）](articles/防火墙/2019-12-28-Don-t-Ruck-Us-Too-Hard-攻破-Ruckus-无线-AP-与控制器-3-个-pre-auth-RCE.md) —— 防火墙
- [Router and Infrastructure Hacking：基础设施设备攻击方法论（2006 经典）](articles/防火墙/2006-12-28-Router-and-Infrastructure-Hacking-基础设施设备攻击方法论-2006-经典.md) —— 防火墙
- [Firmware Fat Camp：给固件“减肥”，删掉多余组件缩小攻击面](articles/固件解密/2013-12-27-Firmware-Fat-Camp-给固件-减肥-删掉多余组件缩小攻击面.md) —— 固件解密
- [(In)Security of Embedded Devices' Firmware：大规模固件安全分析](articles/固件解密/2015-12-29-In-Security-of-Embedded-Devices-Firmware-大规模固件安全分析.md) —— 固件解密
- [Defeating planned obsolescence：为 Cisco Meraki 交换机自研开源固件](articles/防火墙/2023-08-18-Defeating-planned-obsolescence-为-Cisco-Meraki-交换机自研开源固件.md) —— 防火墙

### 2026-11-26 · 2026-W60

- [Hacking washing machines：洗衣机/洗碗机的私有总线与隐藏诊断口](articles/智能家居/2025-12-27-Hacking-washing-machines-洗衣机-洗碗机的私有总线与隐藏诊断口.md) —— 智能家居
- [Set-top box hacking：解锁法国 ISP 的 Freebox（路由器 + PVR）](articles/杂项/2025-12-29-Set-top-box-hacking-解锁法国-ISP-的-Freebox-路由器-PVR.md) —— 杂项
- [Reverse engineering the Pixel TitanM2 firmware：谷歌安全芯片固件的逆向与仿真](articles/芯片安全/2025-12-28-Reverse-engineering-the-Pixel-TitanM2-firmware-谷歌安全芯片固件的逆向与仿.md) —— 芯片安全
- [BE Modded：破解 Vital Bracelet 可穿戴玩具生态（NFC、OTP ROM 与自定义固件）](articles/杂项/2025-12-29-BE-Modded-破解-Vital-Bracelet-可穿戴玩具生态-NFC-OTP-ROM-与自定义固件.md) —— 杂项
- [Don't look up：地球同步卫星上大量敏感链路是明文的](articles/卫星安全/2025-12-28-Don-t-look-up-地球同步卫星上大量敏感链路是明文的.md) —— 卫星安全
- [Of Boot Vectors and Double Glitches：RP2350 安全启动挑战的五个攻击](articles/安全启动/2025-12-27-Of-Boot-Vectors-and-Double-Glitches-RP2350-安全启动挑战的五个攻击.md) —— 安全启动

### 2026-11-25 · 2026-W59

- [只有 strip 过的二进制时：把 8735 个函数缩到 81 条线索](articles/杂项/2026-11-25-只有-strip-过的二进制时-把-8735-个函数缩到-81-条线索.md) —— 杂项
- [一条 SIP MESSAGE 打穿 FreeSWITCH：CVE-2026-116779 远程命令执行复现](articles/协议安全/2026-11-20-一条-SIP-MESSAGE-打穿-FreeSWITCH-CVE-2026-116779-远程命令执行复现.md) —— 协议安全
- [Brightway 安全再评估：Xiaomi 4 Pro（第二代）把刷机口彻底焊死](articles/车机/2023-06-01-Brightway-安全再评估-Xiaomi-4-Pro-第二代-把刷机口彻底焊死.md) —— 车机
- [Xiaomi 滑板车产品谱系指南：哪些型号能刷、为什么](articles/车机/2026-11-25-Xiaomi-滑板车产品谱系指南-哪些型号能刷-为什么.md) —— 车机
- [De'Longhi Dedica 咖啡机调校指南：把家用机改成能出好浓缩](articles/杂项/2026-11-25-De-Longhi-Dedica-咖啡机调校指南-把家用机改成能出好浓缩.md) —— 杂项

### 2026-11-24 · 2026-W58

- [Xiaomi 电动滑板车的新固件安全措施：BLE 锁与刷机防护的攻防演进](articles/车机/2022-09-15-Xiaomi-电动滑板车的新固件安全措施-BLE-锁与刷机防护的攻防演进.md) —— 车机
- [Brightway 电动滑板车破解案例研究（Xiaomi 3 Lite / 4 Pro 代工方）](articles/车机/2023-02-22-Brightway-电动滑板车破解案例研究-Xiaomi-3-Lite-4-Pro-代工方.md) —— 车机
- [给小米（Yeelight）人体感应夜灯刷自定义固件](articles/智能家居/2026-11-24-给小米-Yeelight-人体感应夜灯刷自定义固件.md) —— 智能家居
- [在 LKS32 运动控制 MCU 上运行自定义固件](articles/芯片安全/2026-11-24-在-LKS32-运动控制-MCU-上运行自定义固件.md) —— 芯片安全
- [LEQI Scooter Elite 技术分析：又一款滑板车固件被拆开](articles/车机/2026-11-24-LEQI-Scooter-Elite-技术分析-又一款滑板车固件被拆开.md) —— 车机
- [NAVEE 就是 Xiaomi：共享平台滑板车的安全同源问题](articles/车机/2026-08-29-NAVEE-就是-Xiaomi-共享平台滑板车的安全同源问题.md) —— 车机
- [dustcloud：小米扫地机器人逆向与免拆机 Root](articles/机器人/2026-11-24-dustcloud-小米扫地机器人逆向与免拆机-Root.md) —— 机器人
- [Dennis Giese：扫地机器人安全研究的长期档案](articles/机器人/2026-11-24-Dennis-Giese-扫地机器人安全研究的长期档案.md) —— 机器人
- [Hacking Printers Wiki：打印机攻击知识库](articles/打印机/2026-11-24-Hacking-Printers-Wiki-打印机攻击知识库.md) —— 打印机
- [Cato VPN 客户端：从分流上传到 SYSTEM 提权（CVE-2026-10739）](articles/防火墙/2026-10-01-Cato-VPN-客户端-从分流上传到-SYSTEM-提权-CVE-2026-10739.md) —— 防火墙
- [MyReport Updater：从 gRPC 到 SYSTEM 的提权与 RCE](articles/杂项/2026-10-13-MyReport-Updater-从-gRPC-到-SYSTEM-的提权与-RCE.md) —— 杂项

### 2026-11-24 · 2026-W57

- [VirtualBox Process Hardening on Windows 2026 Edition: What’s a Single Bit Between Friends?](articles/杂项/2026-11-23-VirtualBox-Process-Hardening-2026.md) —— 杂项
- [Java4Shell：补 Java 之前，先看处理器（AVX-512 版本差异命中不同目标）](articles/芯片安全/2026-11-19-Java4Shell-补-Java-之前-先看处理器-AVX-512-版本差异命中不同目标.md) —— 芯片安全
- [Manipulating AI Models from the Hardware Up：从硬件层篡改 AI 计算基础设施](articles/芯片安全/2026-11-17-Manipulating-AI-Models-from-the-Hardware-Up-从硬件层篡改-AI-计算基础设施.md) —— 芯片安全
- [Signal K Server 认证链断在“读文件”这一步：一个 ../ 读走 JWT 密钥](articles/协议安全/2026-11-13-Signal-K-Server-认证链断在-读文件-这一步-一个-读走-JWT-密钥.md) —— 协议安全
- [Php2shell 的网络边缘处置手册：哪些安全设备还停在漏洞上](articles/防火墙/2026-11-11-Php2shell-的网络边缘处置手册-哪些安全设备还停在漏洞上.md) —— 防火墙
- [欧洲制冷攻击事件评估：OT 设备被远程打穿后的物理后果](articles/杂项/2026-11-03-欧洲制冷攻击事件评估-OT-设备被远程打穿后的物理后果.md) —— 杂项
- [VerifiedIDA：让 LLM 驱动的逆向分析可审计、可续做](articles/杂项/2026-11-04-VerifiedIDA-让-LLM-驱动的逆向分析可审计-可续做.md) —— 杂项
- [QUIC and Covert：用 HTTP/3 隧道承载的 RAT 攻击东南亚政府目标](articles/协议安全/2026-11-17-QUIC-and-Covert-用-HTTP-3-隧道承载的-RAT-攻击东南亚政府目标.md) —— 协议安全

### 2026-11-23 · 2026-W56

- [Rowhammer 原始论文：反复刷新同一行即可翻转相邻行比特（ISCA 2014）](articles/芯片安全/2014-06-14-Rowhammer-原始论文-反复刷新同一行即可翻转相邻行比特-ISCA-2014.md) —— 芯片安全
- [Rowhammer.js：用 JavaScript 在浏览器里触发 Rowhammer（DIMVA 2015）](articles/芯片安全/2015-05-12-Rowhammer-js-用-JavaScript-在浏览器里触发-Rowhammer-DIMVA-2015.md) —— 芯片安全
- [Drammer：Android 手机上的确定性 Rowhammer（CCS 2016）](articles/芯片安全/2016-10-24-Drammer-Android-手机上的确定性-Rowhammer-CCS-2016.md) —— 芯片安全
- [TRRespass：用锤击“多行”打穿 TRR 缓解（S&P 2020）](articles/芯片安全/2020-08-01-TRRespass-用锤击-多行-打穿-TRR-缓解-S-P-2020.md) —— 芯片安全
- [Dedup Est Machina：用 Rowhammer 翻转指针窃取机密（S&P 2016）](articles/芯片安全/2016-05-22-Dedup-Est-Machina-用-Rowhammer-翻转指针窃取机密-S-P-2016.md) —— 芯片安全
- [SMASH：同步多侧锤击，绕过现代 DRAM 防护（S&P 2021）](articles/芯片安全/2021-03-01-SMASH-同步多侧锤击-绕过现代-DRAM-防护-S-P-2021.md) —— 芯片安全
- [Half-Double：跨行锤击让“相邻行防护”失效（Google）](articles/芯片安全/2021-05-12-Half-Double-跨行锤击让-相邻行防护-失效-Google.md) —— 芯片安全
- [Blacksmith：面向现代 DRAM 的可扩展 Rowhammer（S&P 2022）](articles/芯片安全/2021-10-18-Blacksmith-面向现代-DRAM-的可扩展-Rowhammer-S-P-2022.md) —— 芯片安全
- [Rowhammer 在 RISC-V / 嵌入式平台上的评估](articles/芯片安全/2023-02-20-Rowhammer-在-RISC-V-嵌入式平台上的评估.md) —— 芯片安全
- [Rowhammer 的工程可复现性评估：成功率、时间与平台差异](articles/芯片安全/2020-06-13-Rowhammer-的工程可复现性评估-成功率-时间与平台差异.md) —— 芯片安全
- [Meltdown：利用乱序执行与权限检查时序泄露内核内存](articles/芯片安全/2018-01-03-Meltdown-利用乱序执行与权限检查时序泄露内核内存.md) —— 芯片安全
- [Spectre：利用分支预测污染诱导推测执行泄漏](articles/芯片安全/2018-01-03-Spectre-利用分支预测污染诱导推测执行泄漏.md) —— 芯片安全
- [Spectre 与嵌入式处理器：Cortex-A/M 与 RISC-V 的系统性评估](articles/芯片安全/2020-02-15-Spectre-与嵌入式处理器-Cortex-A-M-与-RISC-V-的系统性评估.md) —— 芯片安全
- [Spectre-BHB：分支历史缓冲区污染（ARM 白皮书）](articles/芯片安全/2022-03-08-Spectre-BHB-分支历史缓冲区污染-ARM-白皮书.md) —— 芯片安全
- [ARM Trusted Firmware / OP-TEE 对 Meltdown/Spectre 的官方说明](articles/芯片安全/2018-02-07-ARM-Trusted-Firmware-OP-TEE-对-Meltdown-Spectre-的官方说明.md) —— 芯片安全
- [Linux 内核视角的 Spectre 缓解与状态检查](articles/芯片安全/2018-01-04-Linux-内核视角的-Spectre-缓解与状态检查.md) —— 芯片安全
- [meltdownattack.com：漏洞披露、PoC 与厂商响应汇总](articles/芯片安全/2018-01-03-meltdownattack-com-漏洞披露-PoC-与厂商响应汇总.md) —— 芯片安全

### 2026-11-23 · 2026-W55

- [KRACK：WPA2 四次握手密钥重装攻击](articles/WIFI安全/2017-10-16-KRACK-WPA2-四次握手密钥重装攻击.md) —— WIFI安全
- [FragAttacks：Wi-Fi 帧聚合与分片引起的 12 个新漏洞](articles/WIFI安全/2021-05-11-FragAttacks-Wi-Fi-帧聚合与分片引起的-12-个新漏洞.md) —— WIFI安全
- [Dragonblood：WPA3 Dragonfly 握手的侧信道与降级攻击](articles/协议安全/2019-04-10-Dragonblood-WPA3-Dragonfly-握手的侧信道与降级攻击.md) —— 协议安全
- [Fastlane：Apple AirDrop 的协议逆向与攻击分析（USENIX Security 2021）](articles/协议安全/2021-08-11-Fastlane-Apple-AirDrop-的协议逆向与攻击分析-USENIX-Security-2021.md) —— 协议安全
- [反向工程密码学 RFID 标签：MIFARE Classic 的 Crypto-1 被完整攻破（USENIX Security 2008）](articles/RFID/2008-07-31-反向工程密码学-RFID-标签-MIFARE-Classic-的-Crypto-1-被完整攻破-USENIX-Secur.md) —— RFID
- [Remote Attack to Tesla Model S：从 Wi-Fi 到 CAN 总线的远程控制（KeenLab 2016）](articles/车机/2016-09-19-Remote-Attack-to-Tesla-Model-S-从-Wi-Fi-到-CAN-总线的远程控制-KeenLab.md) —— 车机
- [Remote Car Hacking：Jeep Cherokee 攻击面白皮书（Miller & Valasek）](articles/车机/2015-08-05-Remote-Car-Hacking-Jeep-Cherokee-攻击面白皮书-Miller-Valasek.md) —— 车机
- [315 晚会曝光：大疆无人机被劫持始末](articles/无人机/2016-03-15-315-晚会曝光-大疆无人机被劫持始末.md) —— 无人机
- [Hikvision 摄像头后门固件分析（2017）](articles/摄像头/2017-01-01-Hikvision-摄像头后门固件分析-2017.md) —— 摄像头
- [打印机攻击面与 PJL 后门：用打印语言控制设备](articles/打印机/2017-06-01-打印机攻击面与-PJL-后门-用打印语言控制设备.md) —— 打印机
- [Echo Hacking Wiki：Amazon Echo 固件提取与硬件分析](articles/智能家居/2017-06-01-Echo-Hacking-Wiki-Amazon-Echo-固件提取与硬件分析.md) —— 智能家居
- [Thunderstrike：MacBook EFI 固件 bootkit 与 Thunderbolt 攻击面](articles/安全启动/2014-12-29-Thunderstrike-MacBook-EFI-固件-bootkit-与-Thunderbolt-攻击面.md) —— 安全启动
- [Binwalk：固件逆向与文件系统提取的事实标准工具](articles/固件解密/2023-06-01-Binwalk-固件逆向与文件系统提取的事实标准工具.md) —— 固件解密
- [FACT：固件分析与比较工具（Firmware Analysis and Comparison Tool）](articles/固件解密/2024-01-01-FACT-固件分析与比较工具-Firmware-Analysis-and-Comparison-Tool.md) —— 固件解密
- [ROS 安全：机器人操作系统的攻击面权威分析（vandersanden/Dieber 等，2017）](articles/机器人/2017-09-01-ROS-安全-机器人操作系统的攻击面权威分析-vandersanden-Dieber-等-2017.md) —— 机器人

### 2026-11-23 · 2026-W48

- [CVE-2026-53676：ThingsBoard 远程 JS 执行器沙箱逃逸漏洞分析](articles/杂项/2026-11-19-CVE-2026-53676-ThingsBoard-远程-JS-执行器沙箱逃逸漏洞分析.md) —— 杂项
- [利用AVX-512越界写漏洞CVE-2026-114938实现Java Base64解码远程代码执行](articles/芯片安全/2026-11-19-利用AVX-512越界写漏洞CVE-2026-114938实现Java-Base64解码远程代码执行.md) —— 芯片安全
- [从一千多个“漏洞”到三处没修完的补丁：给 AI agent 做固件审计工具的经验](articles/FUZZ/2026-11-19-从一千多个-漏洞-到三处没修完的补丁-给-AI-agent-做固件审计工具的经验.md) —— FUZZ

### 2026-11-19 · 2026-W53

- [The Baseband Apocalypse：把基带当作独立攻击面](articles/基站/2010-12-28-The-Baseband-Apocalypse-把基带当作独立攻击面.md) —— 基站
- [Reverse-engineering a Qualcomm baseband：系统级逆向](articles/基站/2011-12-28-Reverse-engineering-a-Qualcomm-baseband-系统级逆向.md) —— 基站
- [Baseband Exploitation in 2013：LTE 时代的利用难度](articles/基站/2013-12-27-Baseband-Exploitation-in-2013-LTE-时代的利用难度.md) —— 基站
- [SS7: Locate. Track. Manipulate.：信令网上的定位与监听](articles/基站/2014-12-27-SS7-Locate-Track-Manipulate-信令网上的定位与监听.md) —— 基站
- [Mobile Data Interception from the Interconnection Link：Diameter 也能被滥用](articles/基站/2017-12-28-Mobile-Data-Interception-from-the-Interconnection-Link-Diame.md) —— 基站
- [SIM card technology from A-Z：SIM/eSIM 攻击面全景](articles/基站/2019-12-27-SIM-card-technology-from-A-Z-SIM-eSIM-攻击面全景.md) —— 基站
- [Advanced Hexagon Diag：在现货手机上玩转基带诊断协议](articles/基站/2020-12-28-Advanced-Hexagon-Diag-在现货手机上玩转基带诊断协议.md) —— 基站
- [OpenRAN – 5G hacking just got a lot more interesting](articles/基站/2022-07-23-OpenRAN-5G-hacking-just-got-a-lot-more-interesting.md) —— 基站
- [Analyzing Cellular Basebands with FirmWire：开源基带分析平台](articles/基站/2023-08-17-Analyzing-Cellular-Basebands-with-FirmWire-开源基带分析平台.md) —— 基站
- [Over-The-Air Baseband Exploit：5G 手机上的远程基带 RCE（Black Hat USA 2021）](articles/基站/2021-08-04-Over-The-Air-Baseband-Exploit-5G-手机上的远程基带-RCE-Black-Hat-USA.md) —— 基站
- [Hacking Robots Before Skynet（技术附录）：工业与协作机器人的攻击面](articles/机器人/2017-07-01-Hacking-Robots-Before-Skynet-技术附录-工业与协作机器人的攻击面.md) —— 机器人
- [Rogue Robots：工业机器人软件的老旧依赖与物理后果](articles/机器人/2017-05-03-Rogue-Robots-工业机器人软件的老旧依赖与物理后果.md) —— 机器人
- [Hacking Robots Before Skynet（POC 2017 演示稿）](articles/机器人/2017-11-01-Hacking-Robots-Before-Skynet-POC-2017-演示稿.md) —— 机器人
- [Vacuum robot security and privacy：扫地机器人五年后的攻击面](articles/机器人/2023-08-18-Vacuum-robot-security-and-privacy-扫地机器人五年后的攻击面.md) —— 机器人
- [Sucking dust and cutting grass：逆向机器人并绕过安全机制](articles/机器人/2023-12-27-Sucking-dust-and-cutting-grass-逆向机器人并绕过安全机制.md) —— 机器人
- [Skynet Starter Kit：Unitree 机器人生态的端到端攻破（39C3）](articles/机器人/2025-12-28-Skynet-Starter-Kit-Unitree-机器人生态的端到端攻破-39C3.md) —— 机器人
- [Smart vacuum cleaners as remote wiretapping devices：QNX 扫地机的窃听](articles/机器人/2019-04-21-Smart-vacuum-cleaners-as-remote-wiretapping-devices-QNX-扫地机的.md) —— 机器人
- [How (not) to build autonomous robots：配送机器人背后的工程与安全债](articles/机器人/2019-12-27-How-not-to-build-autonomous-robots-配送机器人背后的工程与安全债.md) —— 机器人
- [RIPA：针对 LLM 控制 ROS 2 机器人的感知向量提示注入](articles/机器人/2026-06-01-RIPA-针对-LLM-控制-ROS-2-机器人的感知向量提示注入.md) —— 机器人
- [Seeing is Not Believing：打破机器人的物理-数字信任边界](articles/机器人/2026-09-01-Seeing-is-Not-Believing-打破机器人的物理-数字信任边界.md) —— 机器人
- [wallet.fail：破解主流加密货币硬件钱包（35C3）](articles/硬件钱包/2018-12-27-wallet-fail-破解主流加密货币硬件钱包-35C3.md) —— 硬件钱包
- [Wallet Security：密钥存储方案与“kleptogram”后门](articles/硬件钱包/2018-12-28-Wallet-Security-密钥存储方案与-kleptogram-后门.md) —— 硬件钱包
- [Trezor: Bitcoin hardware wallet：硬件钱包安全模型的起点](articles/硬件钱包/2013-12-29-Trezor-Bitcoin-hardware-wallet-硬件钱包安全模型的起点.md) —— 硬件钱包
- [Cryptocurrency Hardware Wallets：Monero 硬件钱包的工程实践](articles/硬件钱包/2018-08-25-Cryptocurrency-Hardware-Wallets-Monero-硬件钱包的工程实践.md) —— 硬件钱包
- [Trezor / KeepKey 硬件钱包安全分析（CVUT 学位论文）](articles/硬件钱包/2020-06-01-Trezor-KeepKey-硬件钱包安全分析-CVUT-学位论文.md) —— 硬件钱包
- [TROPIC01 开源安全元件的激光故障注入（Ledger Donjon）](articles/硬件钱包/2026-06-03-TROPIC01-开源安全元件的激光故障注入-Ledger-Donjon.md) —— 硬件钱包
- [Bypassing Tangem Card Security with a Laser Attack（Ledger Donjon）](articles/硬件钱包/2026-07-09-Bypassing-Tangem-Card-Security-with-a-Laser-Attack-Ledger-Do.md) —— 硬件钱包
- [Why Secure Elements make a crucial difference：安全元件与钱包设计取舍](articles/硬件钱包/2025-01-01-Why-Secure-Elements-make-a-crucial-difference-安全元件与钱包设计取舍.md) —— 硬件钱包
- [Lessons from Building an Open-Architecture Secure Element（39C3）](articles/硬件钱包/2025-12-28-Lessons-from-Building-an-Open-Architecture-Secure-Element-39.md) —— 硬件钱包
- [OpenPGP 智能卡横向评测：机械强度、防护能力与开放度](articles/硬件钱包/2019-06-15-OpenPGP-智能卡横向评测-机械强度-防护能力与开放度.md) —— 硬件钱包

### 2026-11-19 · 2026-W52

- [findus / fault-injection-library：Pico Glitcher 软件框架 + 12 个 MCU 靶项目](articles/故障注入/2026-11-14-findus-fault-injection-library-Pico-Glitcher-软件框架-12-个-MCU-靶.md) —— 故障注入
- [ChipWhisperer 官方 Tips & Tricks：毛刺硬件选型、亚周期精度与触发排障](articles/故障注入/2026-11-14-ChipWhisperer-官方-Tips-Tricks-毛刺硬件选型-亚周期精度与触发排障.md) —— 故障注入
- [Raelize RapidBlockMode：PicoScope 分段采集 + GPIO 选通的对齐基础设施](articles/故障注入/2026-11-14-Raelize-RapidBlockMode-PicoScope-分段采集-GPIO-选通的对齐基础设施.md) —— 故障注入
- [GlitchGlück（WOOT'25）：用状态转移图引导硬件故障注入复现软件漏洞](articles/故障注入/2026-11-14-GlitchGl-ck-WOOT-25-用状态转移图引导硬件故障注入复现软件漏洞.md) —— 故障注入
- [Rainbow：Unicorn 指令级侧信道 / 故障注入仿真器（Ledger Donjon）](articles/故障注入/2026-11-14-Rainbow-Unicorn-指令级侧信道-故障注入仿真器-Ledger-Donjon.md) —— 故障注入
- [ot-sca：OpenTitan 官方 SCA + 故障注入评估框架](articles/故障注入/2026-11-14-ot-sca-OpenTitan-官方-SCA-故障注入评估框架.md) —— 故障注入
- [Cypherock EMFI Board：低成本开源电磁故障注入台架（附 7 款钱包 DUT）](articles/故障注入/2026-11-14-Cypherock-EMFI-Board-低成本开源电磁故障注入台架-附-7-款钱包-DUT.md) —— 故障注入
- [SiliconToaster：开源 0–1000V 电磁故障注入发生器（Ledger Donjon）](articles/故障注入/2026-11-14-SiliconToaster-开源-0-1000V-电磁故障注入发生器-Ledger-Donjon.md) —— 故障注入
- [ChipShover：EMFI/EM 探针的 XYZ 定位台](articles/故障注入/2026-11-14-ChipShover-EMFI-EM-探针的-XYZ-定位台.md) —— 故障注入
- [ESP32 EMFI 绕 Secure Boot（CVE-2020-13629 / 15048 系列）](articles/故障注入/2020-07-24-ESP32-EMFI-绕-Secure-Boot-CVE-2020-13629-15048-系列.md) —— 故障注入
- [ESP32 OTP Transfer EMFI：打 eFuse→shadow 寄存器的纯硬件搬运窗口](articles/故障注入/2023-03-10-ESP32-OTP-Transfer-EMFI-打-eFuse-shadow-寄存器的纯硬件搬运窗口.md) —— 故障注入
- [RP2350 预算级激光故障注入（Glasgow + DEF CON 33 Playground）](articles/故障注入/2026-11-14-RP2350-预算级激光故障注入-Glasgow-DEF-CON-33-Playground.md) —— 故障注入
- [ATECC608A 安全元件：两发激光故障读出 PIN hash（Coldcard Mk3 种子可窃）](articles/故障注入/2021-06-01-ATECC608A-安全元件-两发激光故障读出-PIN-hash-Coldcard-Mk3-种子可窃.md) —— 故障注入
- [SPHINCS+ 故障攻击与对策（TCHES 2023 官方 artifact）](articles/故障注入/2023-06-01-SPHINCS-故障攻击与对策-TCHES-2023-官方-artifact.md) —— 故障注入
- [RHme2 / RHme3 故障注入挑战解题合集（Riscure CTF）](articles/故障注入/2018-01-01-RHme2-RHme3-故障注入挑战解题合集-Riscure-CTF.md) —— 故障注入
- [STM32-TraceRip：不注入故障，用 CRC 状态步进重建受保护 flash](articles/固件解密/2025-06-10-STM32-TraceRip-不注入故障-用-CRC-状态步进重建受保护-flash.md) —— 固件解密
- [把故障注入仿真塞进开发流（Ledger Donjon：rust_fi + Rainbow + CI）](articles/故障注入/2026-11-14-把故障注入仿真塞进开发流-Ledger-Donjon-rust_fi-Rainbow-CI.md) —— 故障注入

### 2026-11-19 · 2026-W51

- [ESP32 全安全模式双毛刺：绕过 Secure Boot 并读出 FEK/SBK（CVE-2019-15894 / CVE-2019-17391）](articles/故障注入/2019-09-01-ESP32-全安全模式双毛刺-绕过-Secure-Boot-并读出-FEK-SBK-CVE-2019-15894-CVE.md) —— 故障注入
- [Espressif AR2023-007：ESP32-C3/C6 遭 CPA + 电压毛刺组合绕过 Secure Boot 与 Flash 加密](articles/故障注入/2024-01-05-Espressif-AR2023-007-ESP32-C3-C6-遭-CPA-电压毛刺组合绕过-Secure-Boot.md) —— 故障注入
- [Apple AirTag（nRF52832）电压毛刺解锁 APPROTECT 并转储固件](articles/智能家居/2026-11-14-Apple-AirTag-nRF52832-电压毛刺解锁-APPROTECT-并转储固件.md) —— 智能家居
- [GA100 数据中心 GPU PWMVID 电压毛刺实验台](articles/芯片安全/2026-11-14-GA100-数据中心-GPU-PWMVID-电压毛刺实验台.md) —— 芯片安全
- [Qualcomm IPQ40xx QSEE：EMFI 绕过安全范围检查实现任意 NULL 写](articles/故障注入/2021-06-07-Qualcomm-IPQ40xx-QSEE-EMFI-绕过安全范围检查实现任意-NULL-写.md) —— 故障注入
- [Trezor 穿壳 EMFI：毛刺 USB 栈长度检查读出 metadata/seed](articles/硬件钱包/2019-03-06-Trezor-穿壳-EMFI-毛刺-USB-栈长度检查读出-metadata-seed.md) —— 硬件钱包
- [STM32F2/F4 故障注入：EMFI/VFI 双档 RDP2→RDP1 + FPB 两毛刺读全片 flash](articles/硬件钱包/2026-11-14-STM32F2-F4-故障注入-EMFI-VFI-双档-RDP2-RDP1-FPB-两毛刺读全片-flash.md) —— 硬件钱包
- [Mercedes 防盗器 ECU 过压毛刺：短暂恢复被熔断的 JTAG](articles/车机/2025-06-01-Mercedes-防盗器-ECU-过压毛刺-短暂恢复被熔断的-JTAG.md) —— 车机
- [Chipolo 蓝牙追踪器：FI 绕调试锁 → 固件逆向 → 蓝牙栈 RCE](articles/智能家居/2024-12-27-Chipolo-蓝牙追踪器-FI-绕调试锁-固件逆向-蓝牙栈-RCE.md) —— 智能家居
- [PS Vita BootROM 毛刺：ChipWhisperer 时钟注入执行自定义 payload](articles/故障注入/2018-12-01-PS-Vita-BootROM-毛刺-ChipWhisperer-时钟注入执行自定义-payload.md) —— 故障注入
- [Zynq-7000 Secure Boot：故障注入攻破 RSA 位流认证（WOOT'24）](articles/安全启动/2024-08-13-Zynq-7000-Secure-Boot-故障注入攻破-RSA-位流认证-WOOT-24.md) —— 安全启动
- [bootl-attacks（CHES'21）：LPC1343 ROP / STM8 双毛刺 / Renesas 78K0 符号执行制导](articles/安全启动/2021-09-01-bootl-attacks-CHES-21-LPC1343-ROP-STM8-双毛刺-Renesas-78K0-符号执行.md) —— 安全启动
- [RP2350 光子发射引导激光 FI：恢复被永久关闭的 Secure Debug](articles/安全启动/2026-11-13-RP2350-光子发射引导激光-FI-恢复被永久关闭的-Secure-Debug.md) —— 安全启动
- [RP2350 OTP 毛刺：割断 USB_OTP_VDD 后在 ~1.75ms 窗口篡改 OTP](articles/故障注入/2026-11-14-RP2350-OTP-毛刺-割断-USB_OTP_VDD-后在-1-75ms-窗口篡改-OTP.md) —— 故障注入
- [MC9S12/HCS12 复位安全评估窗口毛刺：解锁 BDM 读全片 flash](articles/车机/2026-11-14-MC9S12-HCS12-复位安全评估窗口毛刺-解锁-BDM-读全片-flash.md) —— 车机
- [压电打火机 EMFI 打 DRAM 总线：笔记本 Linux 提权 root](articles/芯片安全/2024-10-07-压电打火机-EMFI-打-DRAM-总线-笔记本-Linux-提权-root.md) —— 芯片安全

### 2026-11-19 · 2026-W50

- [Glitch in the Sky: Exploiting Voltage Fault Injection in UAV Flight Controllers](articles/故障注入/2026-04-17-Glitch-in-the-Sky-Exploiting-Voltage-Fault-Injection-in-UAV.md) —— 故障注入
- [One Glitch to Rule Them All: Fault Injection Attacks Against AMD's Secure Encrypted Virtualization](articles/故障注入/2021-08-10-One-Glitch-to-Rule-Them-All-Fault-Injection-Attacks-Against.md) —— 故障注入
- [Oops..! I Glitched It Again! How to Multi-Glitch the Glitching-Protections on ARM TrustZone-M](articles/故障注入/2023-02-14-Oops-I-Glitched-It-Again-How-to-Multi-Glitch-the-Glitching-P.md) —— 故障注入
- [Injecting Software Vulnerabilities with Voltage Glitching](articles/故障注入/2019-02-14-Injecting-Software-Vulnerabilities-with-Voltage-Glitching.md) —— 故障注入
- [Physical and Software Based Fault Injection Attacks Against TEEs in Mobile Devices: A Systemisation of Knowledge](articles/故障注入/2024-11-22-Physical-and-Software-Based-Fault-Injection-Attacks-Against.md) —— 故障注入
- [The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs](articles/故障注入/2021-08-13-The-Forgotten-Threat-of-Voltage-Glitching-A-Case-Study-on-Nv.md) —— 故障注入
- [Keyless Entry: Breaking and Entering eMMC RPMB with EMFI](articles/故障注入/2025-11-27-Keyless-Entry-Breaking-and-Entering-eMMC-RPMB-with-EMFI.md) —— 故障注入
- [NonSense: On the (In)security of FPGA Anti-tamper Sensors](articles/故障注入/2026-11-12-NonSense-On-the-In-security-of-FPGA-Anti-tamper-Sensors.md) —— 故障注入
- [EM-Fault It Yourself: Building a Replicable EMFI Setup for Desktop and Server Hardware](articles/故障注入/2022-09-20-EM-Fault-It-Yourself-Building-a-Replicable-EMFI-Setup-for-De.md) —— 故障注入
- [EMMap: A Systematic Framework for Spatial EMFI Mapping and Fault Classification on Microcontrollers](articles/故障注入/2025-12-09-EMMap-A-Systematic-Framework-for-Spatial-EMFI-Mapping-and-Fa.md) —— 故障注入
- [Honest to a Fault: Root-Causing Fault Attacks with Pre-Silicon RISC Pipeline Characterization](articles/故障注入/2025-03-05-Honest-to-a-Fault-Root-Causing-Fault-Attacks-with-Pre-Silico.md) —— 故障注入
- [TriSweep: A Four-Drone Swarm Framework for Electromagnetic Side-Channel Analysis](articles/芯片安全/2026-05-21-TriSweep-A-Four-Drone-Swarm-Framework-for-Electromagnetic-Si.md) —— 芯片安全
- [Fuzz'EMup: Leveraging EM Side-Channel Emanation to Guide Black-Box Embedded Firmware Fuzzing](articles/FUZZ/2026-07-17-Fuzz-EMup-Leveraging-EM-Side-Channel-Emanation-to-Guide-Blac.md) —— FUZZ
- [PowerFuzz: Power-Based Black-Box Firmware Fuzzing](articles/FUZZ/2026-06-23-PowerFuzz-Power-Based-Black-Box-Firmware-Fuzzing.md) —— FUZZ
- [Side-Channel Attacks on RISC-V Processors: Current Progress, Challenges, and Opportunities](articles/芯片安全/2021-06-16-Side-Channel-Attacks-on-RISC-V-Processors-Current-Progress-C.md) —— 芯片安全
- [SoK: Where's the "up"?! A Comprehensive (bottom-up) Study on the Security of Arm Cortex-M Systems](articles/芯片安全/2024-01-27-SoK-Where-s-the-up-A-Comprehensive-bottom-up-Study-on-the-Se.md) —— 芯片安全
- [One Exploit to Rule them All? On the Security of Drop-in Replacement and Counterfeit Microcontrollers](articles/芯片安全/2020-08-21-One-Exploit-to-Rule-them-All-On-the-Security-of-Drop-in-Repl.md) —— 芯片安全
- [Automotive HSMs - Architectural Challenges and Security Implications](articles/车机/2026-08-25-Automotive-HSMs-Architectural-Challenges-and-Security-Implic.md) —— 车机
- [Deep dip teardown of tubeless insulin pump](articles/杂项/2017-09-18-Deep-dip-teardown-of-tubeless-insulin-pump.md) —— 杂项
- [Hardware Security Evaluation of MAX 10 FPGA](articles/芯片安全/2019-10-11-Hardware-Security-Evaluation-of-MAX-10-FPGA.md) —— 芯片安全
- [Lessons from the Hardware Hacking Competitions: Verification Techniques, Findings, and Insights](articles/杂项/2026-08-23-Lessons-from-the-Hardware-Hacking-Competitions-Verification.md) —— 杂项
- [BugWhisperer: Fine-Tuning LLMs for SoC Hardware Vulnerability Detection](articles/芯片安全/2025-05-28-BugWhisperer-Fine-Tuning-LLMs-for-SoC-Hardware-Vulnerability.md) —— 芯片安全
- [Glitched on Earth by Humans: A Black-Box Security Evaluation of the SpaceX Starlink User Terminal](articles/卫星安全/2022-08-11-Glitched-on-Earth-by-Humans-A-Black-Box-Security-Evaluation.md) —— 卫星安全
- [SATCOM Terminals: Hacking by Air, Sea, and Land](articles/卫星安全/2014-08-06-SATCOM-Terminals-Hacking-by-Air-Sea-and-Land.md) —— 卫星安全
- [SpyChain: Multi-Vector Supply Chain Attacks on Small Satellite Systems](articles/卫星安全/2025-10-08-SpyChain-Multi-Vector-Supply-Chain-Attacks-on-Small-Satellit.md) —— 卫星安全
- [SatBleed: Security of Commoditized Communication Modules in Satellites](articles/卫星安全/2026-10-05-SatBleed-Security-of-Commoditized-Communication-Modules-in-S.md) —— 卫星安全
- [Systematic Security Analysis of the Iridium Satellite Radio Link](articles/卫星安全/2026-03-12-Systematic-Security-Analysis-of-the-Iridium-Satellite-Radio.md) —— 卫星安全
- [JANUS: Denial-of-Service Attack Against Beam Hopping in LEO Satellite Networks](articles/卫星安全/2026-09-17-JANUS-Denial-of-Service-Attack-Against-Beam-Hopping-in-LEO-S.md) —— 卫星安全
- [Silent Subversion: Sensor Spoofing Attacks via Supply Chain Implants in Satellite Systems](articles/卫星安全/2026-03-11-Silent-Subversion-Sensor-Spoofing-Attacks-via-Supply-Chain-I.md) —— 卫星安全
- [Updated Standard for Secure Satellite Communications: Analysis of Satellites, Attack Vectors, Existing Standards, and Enterprise and Security Architectures](articles/卫星安全/2023-10-29-Updated-Standard-for-Secure-Satellite-Communications-Analysi.md) —— 卫星安全
- [SATversary: Adversarial Attacks and Defenses for Satellite Fingerprinting](articles/卫星安全/2025-06-06-SATversary-Adversarial-Attacks-and-Defenses-for-Satellite-Fi.md) —— 卫星安全
- [Google Wifi Pro Glitching from Root to EL3 (Part 1: Characterization)](articles/故障注入/2026-05-01-Google-Wifi-Pro-Glitching-from-Root-to-EL3-Part-1-Characteri.md) —— 故障注入
- [Google Wifi Pro Glitching from Root to EL3 (Part 3: Arbitrary Code Execution)](articles/故障注入/2026-05-20-Google-Wifi-Pro-Glitching-from-Root-to-EL3-Part-3-Arbitrary.md) —— 故障注入
- [setresuid(⚡): Glitching Google's TV Streamer from adb to Root](articles/故障注入/2026-04-01-setresuid-Glitching-Google-s-TV-Streamer-from-adb-to-Root.md) —— 故障注入
- [AI-FI: Giving Claude Code Glitch Skills for Bypassing Secure Boot](articles/故障注入/2026-06-01-AI-FI-Giving-Claude-Code-Glitch-Skills-for-Bypassing-Secure.md) —— 故障注入
- [Triple Exploit Chain with Laser Fault Injection on a Secure Element](articles/故障注入/2024-10-01-Triple-Exploit-Chain-with-Laser-Fault-Injection-on-a-Secure.md) —— 故障注入
- [Pull the Plug: FIRESTARTER Survives Patches, Reboots, and Your Incident Response Plan](articles/防火墙/2026-05-07-Pull-the-Plug-FIRESTARTER-Survives-Patches-Reboots-and-Your.md) —— 防火墙
- [Your KVM is the Weak Link: How $30 Devices Can Own Your Entire Network](articles/杂项/2026-03-17-Your-KVM-is-the-Weak-Link-How-30-Devices-Can-Own-Your-Entire.md) —— 杂项
- [Fake Kernel Threads Are Hiding Backdoors on Linux Servers and Appliances](articles/杂项/2026-10-20-Fake-Kernel-Threads-Are-Hiding-Backdoors-on-Linux-Servers-an.md) —— 杂项
- [The Explosion of Hardware-Hacking Devices](articles/杂项/2025-02-08-The-Explosion-of-Hardware-Hacking-Devices.md) —— 杂项
- [Supporting Rowhammer research to protect the DRAM ecosystem](articles/芯片安全/2025-09-16-Supporting-Rowhammer-research-to-protect-the-DRAM-ecosystem.md) —— 芯片安全
- [Further Hardening Android GPUs](articles/芯片安全/2025-12-10-Further-Hardening-Android-GPUs.md) —— 芯片安全
- [Android’s pKVM Becomes First Globally Certified Software to Achieve Prestigious SESIP Level 5 Security Certification](articles/杂项/2025-08-13-Android-s-pKVM-Becomes-First-Globally-Certified-Software-to.md) —— 杂项
- [Don't let TEEs break your MPC](articles/芯片安全/2026-09-25-Don-t-let-TEEs-break-your-MPC.md) —— 芯片安全
- [Another Crack in the Chain of Trust: Uncovering (Yet Another) Secure Boot Bypass](articles/安全启动/2025-06-10-Another-Crack-in-the-Chain-of-Trust-Uncovering-Yet-Another-S.md) —— 安全启动
- [Broken Trust: Fixed Supermicro BMC Bug Gains a New Life in Two New Vulnerabilities](articles/安全启动/2025-09-24-Broken-Trust-Fixed-Supermicro-BMC-Bug-Gains-a-New-Life-in-Tw.md) —— 安全启动
- [How an Old Bug in Lighttpd Gained New Life in AMI BMC, Including Lenovo and Intel products](articles/安全启动/2025-11-19-How-an-Old-Bug-in-Lighttpd-Gained-New-Life-in-AMI-BMC-Includ.md) —— 安全启动
- [Clevo Boot Guard Keys Leaked in Update Package](articles/安全启动/2025-03-20-Clevo-Boot-Guard-Keys-Leaked-in-Update-Package.md) —— 安全启动
- [LogoFAIL Exploited to Deploy Bootkitty, the first UEFI bootkit for Linux](articles/安全启动/2024-11-29-LogoFAIL-Exploited-to-Deploy-Bootkitty-the-first-UEFI-bootki.md) —— 安全启动
- [Vulnerability REsearch using VulHunt](articles/Openwrt/2026-02-20-Vulnerability-REsearch-using-VulHunt.md) —— Openwrt

### 2026-11-19 · 2026-W48

- [PHP2Shell Exploitation on Check Point Gateway](articles/防火墙/2026-11-12-PHP2Shell-Exploitation-on-Check-Point-Gateway.md) —— 防火墙
- [Active Exploitation of May 2026 PAN-OS CVE-2026-0257 (Updated October 20)](articles/防火墙/2026-10-21-Active-Exploitation-of-May-2026-PAN-OS-CVE-2026-0257-Updated.md) —— 防火墙
- [Here We Go Again (Citrix NetScaler DTLS Preauth Memory Overflow CVE-2026-88772)](articles/防火墙/2026-09-29-Here-We-Go-Again-Citrix-NetScaler-DTLS-Preauth-Memory-Overfl.md) —— 防火墙
- [Oh Look, The Foot Gun Went Off Again (Citrix NetScaler PreAuth Command Injection CVE-2026-88771)](articles/防火墙/2026-09-28-Oh-Look-The-Foot-Gun-Went-Off-Again-Citrix-NetScaler-PreAuth.md) —— 防火墙
- [CVE-2024-0244 – A heap buffer overflow in the Canon MF753Cdw printer](articles/打印机/2026-09-24-CVE-2024-0244-A-heap-buffer-overflow-in-the-Canon-MF753Cdw-p.md) —— 打印机
- [Is This A Joke? In The Auth Header? (F5 BIG-IP UnAuth Heap-Overflow to RCE CVE-2026-94127)](articles/防火墙/2026-09-24-Is-This-A-Joke-In-The-Auth-Header-F5-BIG-IP-UnAuth-Heap-Over.md) —— 防火墙
- [You’re Back In The Room (Citrix NetScaler Pre-Auth RCE CVE-2026-8452(?))](articles/防火墙/2026-08-14-You-re-Back-In-The-Room-Citrix-NetScaler-Pre-Auth-RCE-CVE-20.md) —— 防火墙
- [Can AI Hack Firmware? Evaluating LLMs on UEFI Vulnerability Discovery](articles/安全启动/2026-08-12-Can-AI-Hack-Firmware-Evaluating-LLMs-on-UEFI-Vulnerability-D.md) —— 安全启动
- [Bypassing Android Hardware Attestation from the Analyst's Chair](articles/芯片安全/2026-08-11-Bypassing-Android-Hardware-Attestation-from-the-Analyst-s-Ch.md) —— 芯片安全
- [Hidden beneFITs: Bypassing Signature Verification in U-Boot SPL](articles/安全启动/2026-08-06-Hidden-beneFITs-Bypassing-Signature-Verification-in-U-Boot-S.md) —— 安全启动
- [Fit for Detection: Hunting U-Boot Vulnerabilities at Scale](articles/安全启动/2026-07-16-Fit-for-Detection-Hunting-U-Boot-Vulnerabilities-at-Scale.md) —— 安全启动
- [Unfit to Boot: Breaking U-Boot's FIT Signature Verification](articles/安全启动/2026-07-09-Unfit-to-Boot-Breaking-U-Boot-s-FIT-Signature-Verification.md) —— 安全启动
- [CitrixBleed To Infinity And Beyond (Citrix NetScaler Pre-Auth Memory Overread CVE-2026-8451)](articles/防火墙/2026-07-01-CitrixBleed-To-Infinity-And-Beyond-Citrix-NetScaler-Pre-Auth.md) —— 防火墙
- [Black Box Probing: a Security Analysis of Xiaomi's MJA1 Secure Chip](articles/芯片安全/2026-06-18-Black-Box-Probing-a-Security-Analysis-of-Xiaomi-s-MJA1-Secur.md) —— 芯片安全
- [Marking Your Own Homework (Check Point Remote Access VPN IKEv1 Authentication Bypass CVE-2026-50751)](articles/防火墙/2026-06-12-Marking-Your-Own-Homework-Check-Point-Remote-Access-VPN-IKEv.md) —— 防火墙
- [More Evidence That Words Don't Mean What We Thought They Meant (Ivanti Sentry Pre-Auth OS Command Injection CVE-2026-10520)](articles/防火墙/2026-06-10-More-Evidence-That-Words-Don-t-Mean-What-We-Thought-They-Mea.md) —— 防火墙
- [Flicker and fall: rooting the Philips Hue Bridge both remotely and wirelessly](articles/智能家居/2026-06-08-Flicker-and-fall-rooting-the-Philips-Hue-Bridge-both-remotel.md) —— 智能家居
- [Bringing Rust to the Pixel Baseband](articles/基站/2026-04-10-Bringing-Rust-to-the-Pixel-Baseband.md) —— 基站
- [Have you patched? Are you sure? The story of the sticky Supermicro BMC bugs](articles/安全启动/2026-01-26-Have-you-patched-Are-you-sure-The-story-of-the-sticky-Superm.md) —— 安全启动
- [Missing Mitigations: Inside The Security Gap in UEFI Firmware](articles/安全启动/2025-10-17-Missing-Mitigations-Inside-The-Security-Gap-in-UEFI-Firmware.md) —— 安全启动
- [Signed and Dangerous: BYOVD Attacks on Secure Boot](articles/安全启动/2025-09-10-Signed-and-Dangerous-BYOVD-Attacks-on-Secure-Boot.md) —— 安全启动
- [Ruckus Unleashed: Multiple vulnerabilities exploited](articles/防火墙/2025-07-21-Ruckus-Unleashed-Multiple-vulnerabilities-exploited.md) —— 防火墙
- [Ghost in the Controller: Abusing Supermicro BMC Firmware Verification](articles/安全启动/2025-07-02-Ghost-in-the-Controller-Abusing-Supermicro-BMC-Firmware-Veri.md) —— 安全启动
- [Streaming Zero-Fi Shells to Your Smart Speaker](articles/智能家居/2025-06-11-Streaming-Zero-Fi-Shells-to-Your-Smart-Speaker.md) —— 智能家居
- [Exploiting the Synology DiskStation with Null-byte Writes](articles/杂项/2025-04-23-Exploiting-the-Synology-DiskStation-with-Null-byte-Writes.md) —— 杂项
- [UEFI Bootkit Hunting: In-Depth Search for Unique Code Behavior](articles/安全启动/2025-03-13-UEFI-Bootkit-Hunting-In-Depth-Search-for-Unique-Code-Behavio.md) —— 安全启动
- [CVE-2024-36435 Deep-Dive: The Year's Most Critical BMC Security Flaw](articles/安全启动/2024-09-26-CVE-2024-36435-Deep-Dive-The-Year-s-Most-Critical-BMC-Securi.md) —— 安全启动
- [Pwn2Own Automotive 2024: Hacking the Autel MaxiCharger](articles/充电桩/2024-09-05-Pwn2Own-Automotive-2024-Hacking-the-Autel-MaxiCharger.md) —— 充电桩
- [Pwn2Own Automotive 2024: Hacking the JuiceBox 40](articles/充电桩/2024-08-29-Pwn2Own-Automotive-2024-Hacking-the-JuiceBox-40.md) —— 充电桩
- [Pwn2Own Automotive 2024: Hacking the ChargePoint Home Flex (and their cloud...)](articles/充电桩/2024-08-08-Pwn2Own-Automotive-2024-Hacking-the-ChargePoint-Home-Flex-an.md) —— 充电桩

### 2026-11-16 · 2026-W47

- 重启仓库：新增 8 篇 IoT / 固件 / 边缘设备研究快照（每篇附「核心 / 价值 / 难度」收录理由）
- 新增 `tools/crawl.py` 与 `tools/publish.py`，此后每周一自动抓取 → 复审 → 归档 → 推送

### 2025-03 ~ 2025-04

- 2025-03-02：建立仓库与分类（固件解密、摄像头、OpenWrt、无人机、防火墙、智能音箱、基站、打印机、安全启动、车机、绕过 ASLR）
- 2025-03-09：补充摄像头、无人机、LuCI 漏洞挖掘，新增 Contributors
- 2025-03-17：补充无人机、绕过 ASLR、故障注入
- 2025-03-30 / 04-07 / 04-14 / 04-21：常规补更（原记录较简略）

</details>

## 收录标准

- **收**：攻击角度新颖 —— 新攻击面、新利用链、反直觉的设计/协议缺陷
- **收**：利用难度极高 —— ASLR/堆布局、竞态、物理接触、侧信道与毛刺、Secure Boot 绕过、baseband、固件密钥恢复
- **不收**：新闻通稿、厂商补丁公告、营销/榜单/趋势、纯 Web 应用层、CTF writeup

- **实战优先**：同一板块内先放可复现、有代码或明确步骤的实战文章；论文、综述与纯理论分析统一排到板块末尾的「论文 / 理论综述」区

## 自动更新

每周一 10:00 自动执行 `tools/crawl.py` → 复审 → `tools/publish.py`（移动快照、挂到对应板块、写更新日志、重建索引）。
抓取全程串行、请求间隔 ≥8s、遵守 `robots.txt`，不登录、不绕过任何访问控制或付费墙；
单篇快照 ≤150KB、单次下载 ≤5MB、仓库总量 ≤60MB。信息源与参数见 [tools/sources.json](tools/sources.json)。

## 贡献

欢迎 PR 补充文章，请附一句「为什么值得收」。

## Contributors

<div align="center">

  <a href="https://www.cnblogs.com/ve1kcon">
    <img src="https://pic1.imgdb.cn/item/67cdb235066befcec6e23553.jpg" alt="ve1kcon" width="100" height="100">
  </a>
  <a href="https://github.com/glkfc">
    <img src="https://pic1.imgdb.cn/item/67cdb48c066befcec6e235c8.jpg" alt="jfkk" width="100" height="100">
  </a>

</div>
