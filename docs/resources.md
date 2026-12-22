# Orange Pi 5 Pro · RK3588S 开发资料

2026-12-22 整理。板级接口查 Orange Pi 手册，芯片规格查 RK3588S，模型部署查 RKNN2 的 RK3588 章节。

[返回研究方案](../README.md) · [RKLLM 多模态部署示例](https://github.com/airockchip/rknn-llm/tree/f7390530443bf84f0394255a449d7cbe81e69d1c/examples/multimodal_model_demo)

## RKNN2 V2.5.0

| 开发任务 | 官方文档 |
| --- | --- |
| 安装和首次运行 | [01 快速入门](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/01_RKNN2_SDK_快速入门_V2.5.0.pdf) |
| 转换、量化和性能分析 | [02 开发指南](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/02_RKNN2_SDK_开发指南_V2.5.0.pdf) |
| PC 端模型转换 | [03 Toolkit Python API](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/03_RKNN2_Toolkit_Python_API参考_V2.5.0.pdf) |
| 板端 Python 推理 | [04 Toolkit Lite Python API](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/04_RKNN2_Toolkit_Lite_Python_API_参考_V2.5.0.pdf) |
| 板端 C/C++ 推理 | [05 Runtime C API](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/05_RKNN2_Runtime_C_API_参考_V2.5.0.pdf) |
| 核对算子限制 | [06 算子支持与约束参考](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/doc/CN/06_RKNN2_算子支持与约束参考_V2.5.0.pdf#page=69) · [RK3588 索引](operators.md) |
| 查看 SDK 变化 | [更新记录](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/CHANGELOG.md) |

Linux 头文件供查阅，编译时请使用与实际运行库配套的版本。

- [rknn_api.h](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Linux/librknn_api/include/rknn_api.h)
- [rknn_custom_op.h](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Linux/librknn_api/include/rknn_custom_op.h)
- [rknn_matmul_api.h](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Linux/librknn_api/include/rknn_matmul_api.h)

## 图像处理、视频和语言模型

- RGA 图像缩放、裁剪和格式转换 · [IM2D 指南 V2.2.10](https://github.com/airockchip/librga/blob/2b32edcb97b601b25683e2941d888c8515da6d55/docs/Rockchip_Developer_Guide_RGA_CN.md) · [常见问题](https://github.com/airockchip/librga/blob/2b32edcb97b601b25683e2941d888c8515da6d55/docs/Rockchip_FAQ_RGA_CN.md) · [更新记录](https://github.com/airockchip/librga/blob/2b32edcb97b601b25683e2941d888c8515da6d55/CHANGELOG.md)
- MPP 视频编解码 · [开发参考 0.8](https://github.com/rockchip-linux/mpp/blob/9b56348cc61393c84662e6d6dd78feae67773a36/doc/Rockchip_Developer_Guide_MPP_CN.md) · [测试说明](https://github.com/rockchip-linux/mpp/blob/9b56348cc61393c84662e6d6dd78feae67773a36/test/README.md) · [更新记录](https://github.com/rockchip-linux/mpp/blob/9b56348cc61393c84662e6d6dd78feae67773a36/CHANGELOG.md)
- 大语言模型 · [RKLLM SDK 1.3.1 中文手册](https://github.com/airockchip/rknn-llm/blob/f7390530443bf84f0394255a449d7cbe81e69d1c/doc/Rockchip_RKLLM_SDK_CN_1.3.1.pdf)

## 硬件和板卡

- [RK3588S 数据手册 V1.7（ARMdesigner 托管）](https://www.armdesigner.com/uploadfile/download/Rockchip_RK3588S_Datasheet_V1.7-20260105.pdf)
- [RK3588 简版规格 V1.0（瑞芯微官网）](https://www.rock-chips.com/uploads/pdf/2022.8.26/191/Rockchip%20RK3588%20Brief%20Datasheet%20V1.0_20250828.pdf)
- [Orange Pi 5 Pro 中文支持页](http://www.orangepi.cn/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-Pi-5-Pro.html) · [英文用户手册](https://drive.google.com/drive/folders/1j3gmf31XBuKPBeNIQOqqh9X_7SFCOv0s?usp=sharing)

## Model Zoo 示例说明

[中文模型清单](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/README_CN.md) · [编译环境](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/docs/Compilation_Environment_Setup_Guide_CN.md) · [常见问题](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/FAQ_CN.md)

以下链接指向对应版本的官方说明。源码、模型权重、数据集及运行库需从官方仓库另取。YOLO26 的 out.png 是运行结果，仓库未附该图。

[clip](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/clip/README.md) · [deeplabv3](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/deeplabv3/README.md) · [lite_transformer](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/lite_transformer/README.md) · [LPRNet](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/LPRNet/README.md) · [mms_tts](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/mms_tts/README.md) · [mobilenet](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/mobilenet/README.md) · [mobilesam](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/mobilesam/README.md) · [PPOCR](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/PPOCR/README.md) · [ppseg](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/ppseg/README.md) · [ppyoloe](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/ppyoloe/README.md) · [resnet](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/resnet/README.md) · [RetinaFace](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/RetinaFace/README.md) · [wav2vec2](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/wav2vec2/README.md) · [whisper](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/whisper/README.md) · [yamnet](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yamnet/README.md) · [yolo11](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolo11/README.md) · [yolo26](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolo26/README.md) · [yolo_world](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolo_world/README.md) · [yolov10](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov10/README.md) · [yolov5](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md) · [yolov5_seg](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5_seg/README.md) · [yolov6](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov6/README.md) · [yolov7](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov7/README.md) · [yolov8](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov8/README.md) · [yolov8_obb](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov8_obb/README.md) · [yolov8_pose](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov8_pose/README.md) · [yolov8_seg](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov8_seg/README.md) · [yolox](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolox/README.md) · [zipformer](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/zipformer/README.md)

## 官方仓库与下载版本

- [airockchip/rknn-toolkit2 · 2c723177](https://github.com/airockchip/rknn-toolkit2/commit/2c723177a94fac65cbc036d722907ddbc91980cf)
- [airockchip/rknn_model_zoo · 837db8e9](https://github.com/airockchip/rknn_model_zoo/commit/837db8e992815ff8647eadb709f07067f4bc3a71)
- [airockchip/librga · 2b32edcb](https://github.com/airockchip/librga/commit/2b32edcb97b601b25683e2941d888c8515da6d55)
- [rockchip-linux/mpp · 9b56348c](https://github.com/rockchip-linux/mpp/commit/9b56348cc61393c84662e6d6dd78feae67773a36)
- [airockchip/rknn-llm · f7390530](https://github.com/airockchip/rknn-llm/commit/f7390530443bf84f0394255a449d7cbe81e69d1c)
