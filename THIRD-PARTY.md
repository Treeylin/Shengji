# 第三方组件与模型说明

本版随附的许可文本可在访达中右键「声迹」→「显示包内容」→ Contents/Resources/Licenses 查看。下表方便查找原项目。不同组件分别适用其许可。

| 功能 | 上游项目或提供方 |
| --- | --- |
| 转写与标点 | FunAudioLLM / Alibaba Group 的 [SenseVoiceSmall](https://huggingface.co/FunAudioLLM/SenseVoiceSmall)、[FunASR](https://github.com/modelscope/FunASR) CT-Transformer，见 [FunASR 模型协议](https://github.com/modelscope/FunASR/blob/main/MODEL_LICENSE) |
| 本机音频处理 | [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)、[ONNX Runtime](https://github.com/microsoft/onnxruntime)、[Silero VAD](https://github.com/snakers4/silero-vad) |
| 说话人及声纹处理 | [3D-Speaker](https://github.com/modelscope/3D-Speaker)、[FluidAudio](https://github.com/FluidInference/FluidAudio)、[pyannote Community-1](https://huggingface.co/pyannote/speaker-diarization-community-1) |
| 本机纪要推理 | [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| 可选下载 | Qwen 团队的 [Qwen3-VL-2B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct-GGUF) 和 FireRedTeam 的 [FireRedASR2](https://www.modelscope.cn/models/FireRedTeam/FireRedASR2-AED) |
| 其他致谢 | meet-transcriber，Arthur Martinho，见安装包内 meet-transcriber-MIT.txt |

说话人模型使用 pyannote、WeSpeaker、BUT Speech@FIT 与 Fluid Inference 的相关成果。Fluid Inference 对部分模型进行了 Core ML 转换、精度调整和编译。对应文件与修改说明见 Contents/Resources/SpeakerDiarization 下的 NOTICE.md、PROVENANCE.md 和 provenance.json，适用范围以文件清单及上游 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 声明为准。
