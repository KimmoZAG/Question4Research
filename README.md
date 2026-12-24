# Question4Research

用 [Zensical](https://github.com/zensical/zensical) 维护的科研问题库。访问[在线索引](https://kimmozag.github.io/Question4Research/)或直接阅读 [Q001 · KV 缓存写入与同步](docs/questions/q001-kv-admission.md)。

## 新增问题

1. 复制 [TEMPLATE.md](TEMPLATE.md) 到 `docs/questions/q002-short-title.md`，按下一个可用编号命名。编号保持不变。
2. 在 `docs/index.md` 增加摘要，在 `zensical.toml` 的 `nav` 中按研究方向添加链接。
3. 记录状态（待验证、实验中、已有结论），保留负面结果和复现条件。

## 本地预览

推荐 Python 3.12。在虚拟环境中运行以下命令。

```sh
python -m pip install -r requirements.txt
zensical serve
```

运行 `zensical build --strict` 检查构建。推送至 main 后，GitHub Actions 自动构建并发布到 GitHub Pages。
