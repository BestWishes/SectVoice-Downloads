# SectVoice Reader Downloads

这里是 SectVoice Reader 的公开二进制下载页。源码保存在独立的私有仓库中；本仓库不包含源码、模型、声音档案或用户数据。

## 安装

1. 打开右侧 [Releases](https://github.com/BestWishes/SectVoice-Downloads/releases)。
2. 下载 `SectVoice-Setup-0.2.0-x64.exe` 和 `SHA256SUMS.txt`。
3. 校验 SHA-256 后运行安装器，选择安装目录。
4. Reader Core 必装；Basic 是 CPU 档，可选；Standard 需要受支持的 NVIDIA GPU/CUDA，也可稍后在 Reader 中安装。
5. 第一次使用时，用你自己有权使用的参考录音创建声音。公开安装包不附带克隆声音。

当前为未代码签名的测试版。Windows 可能显示来源警告；请只从本仓库 Release 下载并核对哈希。

## 组件

- Reader Core：界面、文档、播放、双击定位、声音创建、FFmpeg 和本地转写。
- Basic：MOSS-TTS-Nano CPU 本地语音包。
- Standard：GPT-SoVITS GPU 本地语音包。
- Advanced：尚未发布，不提供空壳或模拟实现。

安装和卸载 Basic/Standard 不会删除声音档案与文档。卸载 Reader 默认保留 `data` 用户数据目录。

## 隐私与声音权利

朗读、声音创建、转写和缓存均在本机完成。用户应确保对上传的参考音频及生成声音拥有必要权利。本发布不包含“悦文”内部测试声音或任何其他克隆声音。
