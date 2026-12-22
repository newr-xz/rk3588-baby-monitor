# RK3588 NPU 算子索引 · RKNN2 V2.5.0

[返回研究方案](../README.md) · [开发资料](resources.md)

按平台整理，依据[瑞芯微官方中文文档](https://github.com/airockchip/rknn-toolkit2/tree/master/doc/CN)中的《算子支持与约束参考》第 69–125 页，列出 RK3588 章节的 81 个条目，含融合算子。页码按 PDF 文件计。GitHub 预览可能忽略页码锚点，可下载后在 PDF 阅读器中输入对应页码。

本表用于查询 NPU 的输入形状、数据类型和量化限制。模型转换器能否识别某个 ONNX 算子，还需结合模型属性和转换日志判断。

- [SDK 快速入门](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/01_RKNN2_SDK_快速入门_V2.5.0.pdf)
- [SDK 开发指南 · ONNX 模型转换常见问题](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/02_RKNN2_SDK_开发指南_V2.5.0.pdf#page=167)
- [算子参考 · 版本更新记录](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=20)
- [算子参考 · CPU 规格](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=353)

| 算子 | PDF 起始页 |
| --- | ---: |
| Add | [69](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=69) |
| AddRelu | [70](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=70) |
| AveragePool | [94](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=94) |
| BatchNormalization | [70](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=70) |
| Clip/ReLU6 | [98](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=98) |
| Concat | [71](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=71) |
| Convolution | [71](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=71) |
| ConvolutionAdd | [74](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=74) |
| ConvolutionAddRelu | [76](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=76) |
| ConvolutionClip | [74](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=74) |
| ConvolutionElu | [75](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=75) |
| ConvolutionHardSigmoid | [75](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=75) |
| ConvolutionHardSwish | [75](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=75) |
| ConvolutionMish | [76](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=76) |
| ConvolutionPRelu/LeakyRelu | [74](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=74) |
| ConvolutionRelu | [74](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=74) |
| ConvolutionSigmoid | [75](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=75) |
| ConvolutionSoftplus | [75](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=75) |
| ConvolutionSwish | [76](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=76) |
| ConvolutionTanh | [75](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=75) |
| ConvTranposeAdd | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeClip | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeElu | [79](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=79) |
| ConvTranposeHardSigmoid | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeHardSwish | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeMish | [79](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=79) |
| ConvTranposePRelu/LeakyRelu | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeRelu | [77](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=77) |
| ConvTranposeSigmoid | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeSoftplus | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranposeSwish | [79](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=79) |
| ConvTranposeTanh | [78](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=78) |
| ConvTranspose | [76](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=76) |
| Depthwise Convolution | [73](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=73) |
| Div | [79](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=79) |
| Elu | [113](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=113) |
| exConvStreaming | [117](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=117) |
| exConvStreamingPRelu/LeakyRelu | [119](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=119) |
| exGelu | [115](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=115) |
| exGlu | [119](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=119) |
| exMatMul | [119](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=119) |
| exMish | [114](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=114) |
| exNorm | [121](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=121) |
| Expand | [80](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=80) |
| exSDPAttention | [122](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=122) |
| exSoftmax13 | [104](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=104) |
| exSoftmaxMask | [104](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=104) |
| exSwish | [113](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=113) |
| exSwooshL | [116](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=116) |
| exSwooshR | [115](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=115) |
| exWindow | [123](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=123) |
| Gather | [83](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=83) |
| GlobalAveragePool | [96](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=96) |
| GlobalMaxPool | [93](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=93) |
| GRU | [81](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=81) |
| Hardmax | [84](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=84) |
| HardSigmoid | [112](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=112) |
| HardSwish | [112](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=112) |
| LeakyRelu | [99](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=99) |
| LSTM | [85](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=85) |
| Max | [88](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=88) |
| MaxPool | [92](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=92) |
| Min | [89](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=89) |
| Mul | [90](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=90) |
| MulRelu | [91](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=91) |
| Pad | [91](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=91) |
| Pow | [97](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=97) |
| PRelu | [99](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=99) |
| Relu | [97](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=97) |
| Reshape | [100](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=100) |
| Resize | [101](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=101) |
| Sigmoid | [110](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=110) |
| Slice | [102](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=102) |
| Softmax | [103](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=103) |
| Softplus | [111](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=111) |
| Split | [105](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=105) |
| Sub | [106](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=106) |
| Tanh | [111](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=111) |
| Tile | [107](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=107) |
| Transpose | [108](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=108) |
| Where | [116](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=116) |
