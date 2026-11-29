# Assembly Patterns — 拼装四模式与胶水骨架

把多个开源项目变成一个自己的工具。选型原则：**从最便宜的模式开始，贵模式只在便宜模式确实卡住时升级**。

模式选择速断：

```
上游是不同语言 / 彼此独立          → 管道式
上游是大块头进程（模型/浏览器/DB） → 服务式
同语言、上游结构清晰可 import     → 模块式
要的是 A 的整体框架              → 借壳式
```

---

## 1. 管道式（Pipeline）

A 的输出经文件或 stdio 交给 B。两边互不知晓，改造成本最低，语言随意混。

适用：A 是 Rust CLI、B 是 Python 脚本这种组合；或两者本来就有干净的输入输出。

```bash
# 典型形态：中间文件交换
<repoA>/exporter.exe --out data.json
python <repoB>/importer.py data.json --out result.csv

# 或 stdio 直连
<repoA>/dump.exe --format json | python <repoB>/process.py
```

胶水骨架（Python 调度两段）：

```python
# glue.py — 管道式胶水：只管编排，不碰两边内部
import subprocess, json, pathlib, sys

def run():
    subprocess.run(["<repoA>/exporter.exe", "--out", "data.json"], check=True)
    subprocess.run([sys.executable, "<repoB>/importer.py", "data.json",
                    "--out", "result.csv"], check=True)

if __name__ == "__main__":
    run()
```

要点：

- 中间文件格式选 JSON/CSV 这类两边都省事的；大文件走 NDJSON 流式。
- Windows 下注意编码坑：子进程输出显式 `encoding="utf-8"`，别信系统默认（GBK 环境）。
- 失败处理：`check=True` + 顶层重试一次就够，管道式不需要更复杂。

---

## 2. 服务式（Service）

A 作为常驻服务跑（HTTP/WebSocket/本地端口），B 当客户端调用。A 不用动一行代码。

适用：A 是模型推理服务、headless 浏览器、数据库引擎这类启动成本高的大家伙；或 A 本来就提供 API。

```python
# glue.py — 服务式胶水：管 A 的生命周期，封装 B 侧调用
import subprocess, time, urllib.request, json

PROC = None

def start_service():
    global PROC
    PROC = subprocess.Popen(["<repoA>/server.exe", "--port", "8765"])
    for _ in range(30):                      # 等就绪，轮询健康端点
        try:
            urllib.request.urlopen("http://127.0.0.1:8765/health", timeout=1)
            return
        except Exception:
            time.sleep(1)
    raise RuntimeError("service did not start")

def call(payload: dict) -> dict:
    req = urllib.request.Request(
        "http://127.0.0.1:8765/predict",
        data=json.dumps(payload).encode(),
        headers={"Content-Type": "application/json"},
    )
    return json.loads(urllib.request.urlopen(req).read())

def stop_service():
    if PROC:
        PROC.terminate()
```

要点：

- 就绪判断别用 `sleep(3)` 赌，轮询健康端点或首个真实请求。
- 生命周期归胶水层管：启动、健康检查、优雅退出（`atexit` 注册 stop）。
- 服务地址可配（环境变量），方便以后挪端口或换机器。

---

## 3. 模块式（Module）

直接 import 上游的核心模块，包一层薄接口。是 vendor 摘码后的天然形态。

适用：同语言（或跨语言绑定），上游核心代码结构清晰、全局状态少。

```python
# glue.py — 模块式胶水：包装上游 API，改动全留在包装层
from vendored_upstream import parser, model_loader   # vendor 进来的代码

def extract(text: str) -> list[dict]:
    """对上游 API 的包装：统一异常、补默认值。上游本身不改。"""
    try:
        return parser.parse(text)
    except parser.ParseError as e:
        raise ValueError(f"extract failed: {e}") from e   # 统一成你项目的异常体系

def load(path):
    if not hasattr(load, "_cache"):     # 上游没有的缓存，包在胶水层
        load._cache = model_loader.load(path)
    return load._cache
```

要点：

- **上游文件头加来源注释**：`# vendored from foo/bar @ a1b2c3d (MIT)`。
- vendor 时处理相对导入：把摘来的目录当独立包，`__init__.py` 补齐；上游内部相对导入尽量保持原样，减少手工缝合。
- 摘完立刻做减法：删 CLI 入口、删 demo、删用不到的平台分支；依赖清单重跑一遍，缺什么补什么。
- 你的代码只 import 胶水层，不直接 import 上游——上游被替换/升级时只动胶水。

---

## 4. 借壳式（Fork-the-Shell）

fork A 的整仓当主程序骨架，把 B 的功能作为插件/模块塞进去。成本最高，换来的是 A 的完整框架（UI、配置、生命周期）。

适用：你要的其实是 A 这个"应用"（比如一个 GUI 桌面端），只想往里加 B 的能力。

步骤骨架：

1. fork A，跑通原版（这一步没跑通之前不要动任何代码）。
2. 找 A 的扩展点，优先级：官方插件目录 > 钩子/事件注册表 > 路由表 > 最后才是硬改源码。
3. 把 B 以模式 3（模块式）vendor 进 `vendored/b/`，在 A 的扩展点写一个 adapter 调它。
4. 你的所有改动集中放一个目录（如 `mods/`），源码尽量用 A 的公开 API 而不是改它内部——这样上游更新时 rebase 痛苦最小。

```text
fork-of-A/
├── <A 原有结构，尽量不动>
├── vendored/b/          # B 的核心，带来源注释
└── mods/
    ├── b_adapter.py     # 唯一塞进 A 扩展点的胶水
    └── patches.md       # 对 A 本体动过的每一处硬改，逐条记录
```

要点：

- 对 A 本体的每一处硬改都记进 `mods/patches.md`（文件、行、为什么）——rebase 时的救命清单。
- fork 当天就打 tag（`our-base-v1.2.3`），以后 `git log our-base..` 一眼看清自己改了什么。

---

## 5. 内化（Internalize）— 从租客变主人

拼装完成只是开始。vendored / fork 代码有两条归宿：

- **保持租客**：上游活跃且改动少 → 继续追随上游，PROVENANCE 持续更新 commit，上游修 bug 你免费搭车。
- **内化成主人**：本地改动持续增长、或上游停止维护而你还想继续用 → 把摘来的代码纳入你的命名空间：重命名包、重整目录、保留必要的版权通知和出处、补你自己的测试、按你的代码风格演进。从此独立进化，不用再追上游。

内化触发线（满足任一条就认真考虑内化）：

1. 本地累计改动 > 上游相关代码约 30%
2. 上游 archived / 停止维护，而你还需要它
3. 你要的方向与上游明显分叉（改动的功能面超过上游一半）

内化合规：PROVENANCE 仍记来源 repo + commit + 许可证。确认实际修改、分发或网络部署获得适用权利，并按具体许可保留通知、提供源码或履行其他义务。改名、重构和自用均不能替代权利证据。内化 ≠ 偷——这是许可证授权内的整合，来源账没丢。

内化步骤：

1. 定新的包名/目录，与原上游命名隔离
2. 批量重命名 + 剥离上游入口（main/CLI/demo）
3. 清掉上游构建配置和冗余依赖，只留核心
4. 补你自己的测试（拿上游测试当起点，改命名空间）
5. PROVENANCE 标注"内化自 `<repo>@<commit>`（策略: 独立演进）"

---

## 通用收尾

任何模式完成后：

1. 端到端跑用户真实路径（不是跑 demo）。
2. 写 `PROVENANCE.md`（格式见 SKILL.md S6）。
3. 零件库登记：零件 + 验货结论 + 踩过的坑 + 用的胶水模式，写进 `~/.oss-library/index.md`（全局索引）——让下一次命中变成直接调用，而不是重新侦察。
4. 汇报用 SKILL.md 的"拿来主义报告"格式，胶水行数如实报。
