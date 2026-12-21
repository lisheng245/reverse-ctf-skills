# 逆向工程、CTF 与数字取证技能合集

这是一份按文件内容筛选的合集，涵盖跨版本符号迁移、静态逆向、离线协议解析、CTF 复盘和数字取证。

**[下载完整合集](reverse-ctf-skills.zip)** · [SHA-256](SHA256SUMS.txt) · [文件清单](MANIFEST.json) · [来源与许可](NOTICE.md)

共 **18 个技能、78 个文件**（含清单）。上方为完整目录压缩包。

## 从哪里开始

| 想做什么 | 解压后查看 |
| --- | --- |
| 对比两个版本、迁移符号 | `collections/baobao-reverse/skills/binary-diff/SKILL.md` |
| 静态分析、只读观察、离线协议解析 | `collections/seagull-reverse-reviewed/SKILL.md` |
| 写一份可复核的 CTF 逆向或取证报告 | `collections/mahipal-dfir/ctf-writeup/SKILL.md` |
| 分析 Android APK、Linux ELF 或 Go 二进制 | `collections/mahipal-dfir/` 下对应的 `SKILL.md` |
| 分析内存、网络流量、Windows 注册表和文件系统 | `collections/mahipal-dfir/` 与 `collections/wangshi-reverse/` |
| 从零开始 | `playbooks/reverse-analysis-basics.md` |

合集不包含原始附件、安装器、可执行样本、漏洞利用、授权破解、外挂和主动攻击工作流。工具版本和依赖以各条目说明为准。把技能文档作为资料查看，不要让它们自行安装工具、访问外网或运行样本。对于第三方程序，优先在隔离环境中使用本地工具；不要把私有反汇编或样本交给外部分析服务。

## 来源与许可

Baobao 和往事随风目录保留了各自的 MIT 许可；入选的 Apache-2.0 取证条目保留逐项许可证、作者与参考资料。CTF 模板为本合集独立撰写，保留在原索引位置，不复制原模板。Seagull 目录保留筛选说明及独立编写的分析指南，不含原始技能。仓库不声明统一许可证。见 `NOTICE.md` 和 `MANIFEST.json`。
