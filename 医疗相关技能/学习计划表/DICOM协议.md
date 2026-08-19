# DICOM 协议

DICOM（**Digital Imaging and Communications in Medicine，医学数字成像和通信标准**）可以理解为医疗影像领域的“**文件格式 + 数据模型 + 网络通信协议**”的综合标准。

它主要解决一个问题：**CT、MR、DR、超声、内窥镜、PACS、工作站等不同厂商的设备，如何统一保存、交换、查询和显示医学影像及其相关信息。**

本质 DICOM ≈ ARINC 661 + ICD/Data Dictionary + 一部分网络业务协议 + 文件格式

## 1. DICOM 不只是图片格式

很多人刚接触时会把 DICOM 理解成 `.dcm` 医学图片格式，但实际上它比 JPEG/PNG 复杂很多。

一个 DICOM 对象通常包含：

```
DICOM Object
│
├── 患者信息
│   ├── Patient Name
│   ├── Patient ID
│   └── Birth Date
│
├── 检查信息
│   ├── Study Instance UID
│   ├── Study Date
│   └── Accession Number
│
├── 序列信息
│   ├── Series Instance UID
│   ├── Modality = CT / MR / US ...
│   └── Series Number
│
├── 图像信息
│   ├── Rows / Columns
│   ├── Pixel Spacing
│   ├── Slice Thickness
│   └── Window Center / Width
│
└── Pixel Data
    └── 真正的影像像素数据
```

## 2. DICOM 最核心的数据组织结构

```
Patient
   │
   └── Study
         │
         └── Series
               │
               └── Instance
```

例如：

```
患者：张三
│
└── Study：2026-08-12 胸部CT检查
    │
    ├── Series 1：定位像
    │
    ├── Series 2：肺窗薄层
    │     ├── Image 001.dcm
    │     ├── Image 002.dcm
    │     ├── Image 003.dcm
    │     └── ...
    │
    └── Series 3：纵隔窗
```

这里最重要的是三个 UID：

```
Study Instance UID
Series Instance UID
SOP Instance UID
```

它们相当于整个 DICOM 世界里的全局唯一 ID。

从你做客户端软件的角度，可以直接类比为：

```
struct DicomInstance {
    QString patientId;

    QString studyUid;
    QString seriesUid;
    QString sopInstanceUid;

    QByteArray pixelData;
};
```

## 3. DICOM 数据元素 Tag

DICOM 中的字段不是普通 JSON Key，而是通过 **Tag** 标识。

形式：

```
(Group, Element)
```

比如：

```
(0010,0010) Patient Name
(0010,0020) Patient ID

(0020,000D) Study Instance UID
(0020,000E) Series Instance UID

(0008,0060) Modality

(0028,0010) Rows
(0028,0011) Columns

(7FE0,0010) Pixel Data
```

例如：

```
(0010,0010) PN [ZHANG^SAN]
(0010,0020) LO [P00001]
(0008,0060) CS [CT]
(0028,0010) US [512]
(0028,0011) US [512]
(7FE0,0010) OW [...]
```

你可以把它类比成：

```
{
    "0010,0010": "ZHANG^SAN",
    "0010,0020": "P00001",
    "0008,0060": "CT",
    "0028,0010": 512,
    "0028,0011": 512
}
```

只是 DICOM 使用的是严格定义的二进制结构。

## 4. VR：每个字段都有自己的数据类型

DICOM Tag 不只是：

```
Tag + Value
```

而是类似：

```
Tag + VR + Length + Value
```

VR = **Value Representation**，可以理解成 DICOM 数据类型。

例如：

|VR|含义|类似 C++|
| ----| -------------------| -------------------------|
|PN|Person Name|QString|
|LO|Long String|QString|
|UI|Unique Identifier|QString|
|DA|Date|日期字符串|
|TM|Time|时间|
|US|Unsigned Short|uint16\_t|
|UL|Unsigned Long|uint32\_t|
|DS|Decimal String|double/string|
|SQ|Sequence|QVector\<Object\>|
|OB|Other Byte|QByteArray|
|OW|Other Word|uint16\_t[]|

例如：

```
(0010,0010) PN 张三
```

其中：

```
0010,0010 = Tag
PN        = VR
张三      = Value
```

## 5. DICOM 中另一个很重要的概念：SOP Class

DICOM 并不是“所有 `.dcm` 文件格式都一样”。

它通过 **SOP Class** 描述对象是什么。

例如：

```
CT Image Storage
MR Image Storage
Ultrasound Image Storage
Digital X-Ray Image Storage
Secondary Capture Image Storage
Structured Report
Segmentation Storage
RT Structure Set Storage
```

例如 CT：

```
CT Image Storage
```

意思就是：

> 这是一个符合 DICOM CT 图像模型的数据对象。

所以可以理解为：

```
SOP Class ≈ 对象类型 / Interface Type
```

而：

```
SOP Instance UID
```

则类似：

```
这个对象实例的 UUID
```

## 6. AE Title

DICOM 网络中有一个非常有特点的概念：

**AE Title（Application Entity Title）**

相当于一个 DICOM 应用节点名称。

例如 CT：

```
AE Title: CT_ROOM_01
IP:       192.168.1.20
Port:     104
```

PACS：

```
AE Title: PACS_SERVER
IP:       192.168.1.100
Port:     11112
```

建立通信时不是单纯：

```
IP + Port
```

还会检查：

```
Calling AE Title
Called AE Title
```

可以粗略理解：

```
IP + Port
      +
应用逻辑名称 AE Title
```

## 7. DIMSE：传统 DICOM 的主要命令

如果你以后写 PACS 客户端，这几个基本必学。

最经典的是：

|命令|功能|
| ----------| --------------------|
|C-ECHO|测试连接|
|C-STORE|发送 DICOM 对象|
|C-FIND|查询|
|C-MOVE|请求服务器发送影像|
|C-GET|获取影像|
|N-CREATE|创建对象|
|N-SET|修改对象|
