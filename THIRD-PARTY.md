# 声迹｜第三方组件与署名

可在访达中右键声迹，选择「显示包内容」，在 Contents/Resources/Licenses 查看随附许可和声明。下列项目分别适用各自的许可，声迹的分发不改变其权利归属。

| 用途 | 项目和来源 |
| --- | --- |
| 内置转写与标点 | FunAudioLLM、Alibaba Group 的 SenseVoiceSmall 与 FunASR CT-Transformer，见 FunASR-Models.txt |
| 音频处理 | sherpa-onnx、ONNX Runtime、Silero VAD，见各自许可与 ONNX-ThirdPartyNotices.txt |
| 说话人区分和声纹 | 3D-Speaker、pyannote、WeSpeaker、BUT Speech@FIT、Fluid Inference、FluidAudio |
| 本地推理 | llama.cpp，见 llama-License.txt |
| 可选模型 | Qwen 团队的 Qwen3-VL-2B-Instruct-GGUF、FireRedTeam 的 FireRedASR2，见 Qwen-License.txt、FireRedASR2.txt |
| 其他致谢 | meet-transcriber，Copyright © 2026 Arthur Martinho，MIT 许可见 meet-transcriber-MIT.txt |

说话人组件包含经 Fluid Inference 转换的 Core ML 模型，涉及分离特征计算、调整精度和编译。上游为 pyannote Community-1、WeSpeaker 及 BUT Speech@FIT 的相关工作。相关文件适用的 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 范围、修改、来源、引用和版本见 Contents/Resources/SpeakerDiarization 中的 NOTICE.md、PROVENANCE.md 与 provenance.json。
