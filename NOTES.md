# Git 命令速查（阶段 0）

> pocket-ledger 学习笔记。命令是查出来的，不是背出来的，用多了自然就熟。

## 命令表

| 命令 | 作用 | 什么时候用 |
|---|---|---|
| `python3 -m venv .venv` | 给项目建一份独立的 Python 环境 | 只用一次 |
| `source .venv/bin/activate` | 激活虚拟环境，提示符出现 `(.venv)` | 每次新开终端 |
| `deactivate` | 退出虚拟环境 | 想切回系统 Python 时 |
| `python -m pip install -r requirements.txt` | 按清单安装依赖 | 清单变了才需要 |
| `git init -b main` | 初始化仓库，默认分支叫 `main` | 只用一次 |
| `git status` | 看当前有哪些改动、处在哪一步 | 随时，最常用 |
| `git add <文件>` | 把改动放进暂存区 | 提交前 |
| `git commit -m "<type>: <描述>"` | 把暂存区内容存成一次提交 | 暂存好之后 |
| `git log --oneline` | 一行一条看提交历史 | 想回顾做过什么 |
| `git push` | 把本地提交上传到 GitHub | 提交之后 |
| `gh repo create <仓库名> --public --source=. --remote=origin --push` | 建 GitHub 仓库并首次推送 | 只用一次 |

## 配套要点

- **四个区域**：工作区（磁盘上的文件）→ 暂存区（`git add`）→ 本地仓库（`git commit`）→ 远程仓库（`git push`）。
- **`.gitignore`**：告诉 Git 这些路径不要跟踪。只对还没提交过的文件生效。
- **提交信息格式**：`<type>: <中文描述>`，`type` 用 `feat / fix / docs / test / refactor / chore`。
- **常用四条**：`status` / `add` / `commit` / `push`，每个阶段都会反复用。
