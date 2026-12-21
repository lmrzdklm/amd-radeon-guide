# AMD Radeon Cloud 训练与踩坑经验

一份在 **AMD Radeon Cloud（ROCm）** 上做模型训练、推理与无人值守批处理的实战记录与操作清单。

- 适用环境：Radeon Cloud One-click 实例，ROCm 7.x，Python 3.12，PyTorch 2.9–2.10，48G 级显存
- 覆盖任务：RVC 变声/唱歌、人声分离（UVR/Demucs）、GPT-SoVITS、BertVITS2pp、VoxCPM2、MusicGen、SDXL LoRA、Seed-VC、TripoSR、Whisper 评测、分类器/reranker/biencoder
- 内容来源：多轮真实训练、失败复盘与无人值守流水线实践。已去除账号、密钥、主机地址与个人数据

## 目录

| 文档 | 内容 |
|---|---|
| [docs/01-前期准备.md](docs/01-前期准备.md) | 开实例前的准备清单：目标与验收、数据、权重、脚本、环境、平台、打包传输、插件/MCP 通道、无人值守、开跑闸门、时间安排 |
| [docs/02-踩坑经验.md](docs/02-踩坑经验.md) | 平台排队/计费/回收、环境搭建通则、各任务踩坑（现象 → 根因 → 解决）、批处理看门狗设计、传输与网络、快速排错表 |
| [docs/03-轻量内容生产线.md](docs/03-轻量内容生产线.md) | 轻量做短视频：SDXL 生图/表情包/角色三视图 + edge-tts 旁白 + 手机 ffmpeg 运镜字幕剪辑，含音画同步等踩坑 |

## 十条最值钱的坑（速览）

1. **新实例不等于旧实例**：每次新建都是干净镜像，依赖必须全部脚本化并自检。
2. **磁盘打满是头号杀手**：模型缓存、checkpoint、临时数据都会写 `/workspace`，缓存要挪到 `/opt` 等大盘。
3. **别覆盖镜像自带的 ROCm torch**：新 venv 用 `optvenv.pth` 继承系统 site-packages，不要用 `PYTHONPATH`。
4. **RVC 在 ROCm 上的两个硬伤**：`rmvpe` 在 ≥10s 音频上段错误（用 `--f0-method pm` + 切段）；`preprocess` 自动切段会吃数据（先固定 3.7s 切块）。
5. **SDXL LoRA 训练在 ROCm 上别开 `gradient_checkpointing`**：62s/步 vs 1.3s/步。
6. **先确认源是纯人声 stem 再喂变声/唱歌模型**：整首歌直接喂 RVC 会听感很怪。
7. **依赖版本成组固定**：transformers / huggingface_hub / tokenizers / datasets / pyarrow / numpy 互相牵制。
8. **实例寿命按平台规则和实测算**：文档写的回收时间可能与实际不一致，产物必须随跑随拉。
9. **看门狗要防假成功**：`|| true` 吞错、假 `exit 0`、`--output json` 只打印预览，都会导致白跑或误删实例。
10. **计划链路要和平台实际一致**：排队可能数小时，入队可能就预扣首小时；重试要带同一幂等键。

## 使用建议

- 准备阶段：先通读 `docs/01-前期准备.md`，按开跑闸门逐项打勾，再排队。
- 训练/排错：按 `docs/02-踩坑经验.md` 的任务分节和快速排错表定位。
- 换个平台/版本时，优先核对 ROCm 版本、PyTorch 版本与文中给出的版本组合，别直接照搬所有 pin。

## 说明与免责

- 文档中的经验来自特定时间点的真实环境，平台规则、镜像内容与第三方仓库行为可能变化，请以你遇到的实际现象为准。
- 示例命令仅作参考，执行前请确认路径、权限与数据安全。
- 分享或引用时，请保留本仓库地址。

## 许可

见 [LICENSE](LICENSE)。
