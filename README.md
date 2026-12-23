# Nikon Recipe Library

[三代首页对照 · V1 卡片版 / V2 极简版 / V3 极简动态取色](docs/version-gallery.md)

本地浏览尼康云创色彩方案、作者头像、官方样片与拍摄参数，并将自己的 JPG / NEF 照片关联到使用的方案。

支持按作者和器材筛选、方案收藏、照片喜欢、自动增量扫描、可搜索的手动关联及个人记录备份。官方方案由网页手动同步，提供新增标记与发布排序。界面使用中文，文件和目录使用英文。启动脚本按系统收在 `scripts/macos/` 和 `scripts/windows/`，`.command` 用于 macOS，`.cmd` 用于 Windows。

## 日常使用

1. Mac 双击桌面的「尼康云创资料库」替身或 `scripts/macos/open-library.command`，Windows 双击 `scripts/windows/open-library.cmd` 打开资料库。
2. 打开「我的实拍」，点击「添加照片」多选 JPEG（`.jpg` / `.jpeg`），也可以拖到添加区域。导入后自动扫描并显示；重复内容跳过，同名不同内容另存，不覆盖已有照片。也可继续把照片放进 `photos/`，服务每 8 秒自动检查。
3. 需要立即刷新时，点击页面上的「更新照片库」，或双击 Mac 的 `scripts/macos/update-photos.command` / Windows 的 `scripts/windows/update-photos.cmd`。

Mac 关闭浏览器后服务仍在后台运行；双击 `scripts/macos/stop-library.command` 可停止。再次打开会复用同一个资料库服务。

实拍列表末尾并排提供「添加照片」和「删除照片」。点击「删除照片」后勾选一张或多张实拍，再点击「删除所选」确认；「全选」仅选择当前筛选可见的照片。同一实拍的多个文件会列出并一起处理。原文件移至本地 `local/deleted-photos/`，底部可以撤销最近一批删除，喜欢和关联记录保留。删除不会自动更新已发布网页，需要之后手动同步。

完整使用说明请打开根目录的 `guide.html`，也可以阅读 [文档源码](docs/guide.md)。已有的本地官方素材下载完成后，日常浏览无需联网。

更新公开网页时，在本地页面的 **资料与备份** 菜单点击 **同步到 GitHub 网页**。本地已有的云创方案、实拍展示图、收藏和关联状态会一起发布，页面显示进度和完成结果，无需另开程序。只更新实拍时点击这个按钮即可；要获取新的官方方案，先点 **同步云创**，完成后再发布。原始 JPG 保留在本地。`scripts/windows/sync-website.cmd` 仍可作为备用入口；首次部署需安装并登录 GitHub CLI。详情见部署目录 `local/worktrees/static-deploy/docs/deployment.md`。

## 首次安装

Mac 已安装 uv 时，在项目根目录执行一次：

```bash
./scripts/macos/setup-mac.command
./scripts/macos/open-library.command
```

安装脚本为项目准备 Python 3.12 和 `.venv`，下载与缓存保存在忽略目录 `local/`，并配置本机解释器路径。之后直接双击启动入口即可。完整说明与迁移、分支安排见 [Mac 使用说明](docs/macos.md)。

Windows 需要 Python 3.11 或更新版本。以下命令在项目根目录执行：

```powershell
python -m pip install -r requirements.txt
.\scripts\windows\open-library.cmd
```

首次打开可以没有官方素材，在网页点击「同步云创」下载。后续也只有这个按钮会发起官方同步；打开页面、刷新、本地照片扫描和服务重启均不会联系官方接口，没有新增后台定时任务。

同步读取尼康中国站公开接口，无需账户、Cookie 或 Token。它只下载公开目录及官方展示图；公开样片中的相机、镜头是拍摄器材，不表示方案的兼容性限制。

## 四项浏览改进

- **同步云创**：显示进度及新增、更新数量；同时只能执行一次。先在独立目录下载，再验证 ID、JSON、图片格式、路径与哈希，全部通过后切换目录。失败回滚；中断后的文件事务会在下次启动时恢复完整目录。已不在公开列表中的旧方案保留，避免收藏或关联失效。
- **新增与排序**：「新增」和「本次同步新增」指最近一次成功同步增加的方案；下一次成功同步时重置，失败时保留。支持最新发布、新增优先和官网顺序。
- **图片关联**：能自动匹配就直接关联；不能时从下拉列表手动选择，可用搜索框按名称或作者筛选。已关联照片默认收起手动选项，可随时修改或恢复自动识别。
- **关联状态**：统一放在照片卡片右下角，未提供或未识别的状态标黄；相机记录为 AUTO 时正常显示。文件读取问题在照片详情中查看。

同步仅替换 `data/catalog/`，不会写入原照片或 `local/personal-records*.json`。已有照片的自动扫描保持原来的 8 秒间隔；它只读取本地文件，与官方同步无关。当前 `recipes.xlsx` 是原有静态导出，网页同步不重写它。

如需指定 Windows Python 路径或端口，将 `app/runtime.example.json` 复制为 `local/runtime.json` 后编辑。Mac 入口使用项目的 `.venv/bin/python`，端口仍读取这个文件；运行安装脚本会更新解释器路径。

也可以直接运行：

```powershell
python app/library_server.py --port 8765
```

然后访问 `http://127.0.0.1:8765/`。服务仅监听本机回环地址。

## 项目结构

| 路径 | 用途 |
|---|---|
| `scripts/macos/` | Mac 启动、停止、安装、更新照片与网页同步入口 |
| `scripts/windows/` | Windows 启动、更新照片、网页同步与版本恢复入口 |
| `guide.html` | 可直接阅读的使用说明 |
| `photos/` | 自己的原始照片，保留原文件名 |
| `app/` | 前端、照片解析、采集器及本地服务 |
| `data/catalog/` | 下载的官方方案、头像、样片、JSON 和 CSV |
| `local/` | 个人记录、照片索引、预览、运行配置和历史检查 |
| `docs/` | 使用文档源码 |
| `recipes.xlsx` | 本机已有的 Excel 总表 |

照片和 `local/` 全部内容均由 `.gitignore` 排除。下载的官方素材、Excel 导出及生成的 `app/viewer.html` 也不提交；新电脑按首次安装步骤重新生成资料库。复制现有照片库到其他电脑时，请另外保留 `photos/` 和 `local/`。

## 维护

分支与发布约定见 [AGENTS.md](AGENTS.md)：探索性改动在 UI Polish 分支尝试，确认后合入 macOS；明确要做的改动直接在 macOS 分支开发。修改先通过本地测试，再整合并发布网页。

```powershell
# 从已有本地素材重新生成目录，保持离线
python app/collect_nikon.py --offline
python app/build_viewer.py

# 修改说明文档后重新生成阅读页
python app/build_guide.py
```

`app/build_workbook.mjs` 保留原有 Excel 导出工具，需要额外配置 `@oai/artifact-tool` Node 模块；日常浏览和照片管理不需要它。当前 `recipes.xlsx` 已同步更新文件路径。

本项目为个人本地整理工具，与尼康官方无隶属关系。原始照片不被程序修改。自动关联依据照片中的优化校准名称，不等于已核对全部调色参数；名称缺失、截断或有歧义时可手动选择。

## 界面与恢复点

当前本地界面采用深灰摄影画廊布局：宋体风格中文标题、无外壳图片卡片和少量尼康黄状态提示。常驻操作为「更新照片库」和「资料与备份」；云创同步、网页发布、备份与快捷帮助集中在后者，进度和错误仍显示在页面上。页签、搜索、筛选与排序集中在浏览区；收藏图标始终可见，完整图片不裁切。手机「舒展」显示单列大图，「紧凑」显示双列；桌面保留三列／四列布局。详情、专注看图与原有快捷键保持可用，字体无需联网加载。

主项目和展示分支的固定恢复标签为 `v1`、`v1-web`，两个标签均已上传 GitHub；成对恢复工具为 `scripts/windows/restore-v1.cmd`，完整步骤见 [版本恢复说明](docs/versions.md)。本次画廊改版仅应用于当前本地版本，不修改线上分支。
