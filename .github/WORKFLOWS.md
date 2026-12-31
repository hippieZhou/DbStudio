# GitHub Actions Workflows

本项目包含以下 GitHub Actions workflow：

## 🚀 Release Workflow (`release.yml`)

**用途**: 自动或手动创建项目发布版本

**触发方式**:

1. **推送 Tag 自动触发**：推送以 `v` 开头的标签（如 `git tag v1.0.0 && git push origin v1.0.0`），自动以该 Tag 作为版本号；若 Tag 包含 `-`（如 `v1.0.0-beta.1`），自动标记为预发布版本
2. **手动触发（`workflow_dispatch`）**：在 GitHub 仓库的 Actions 页面手动触发
   - 版本号为可选项：留空时自动按北京时间生成 `vYYYY.MM.DD.HHmm`（如 `v2026.12.31.0945`），也可手动输入覆盖
   - 可选择是否标记为预发布版本

**功能**:

- 构建 Windows x64 和 x86 版本
- 创建自包含的可执行文件并打包为 `.zip`
- 自动生成 Release Notes（基于 `.github/release.yml` 分类）
- 自动创建 GitHub Release 并上传构建产物

**使用步骤**:

1. 进入 GitHub 仓库的 Actions 页面
2. 选择 "Create Release" workflow
3. 点击 "Run workflow"
4. （可选）输入版本号，留空则自动按北京时间生成 `vYYYY.MM.DD.HHmm`
5. 选择是否为预发布版本
6. 点击 "Run workflow" 开始构建

## 🔧 自定义配置

- 修改 `.github/release.yml` 可以调整自动生成 Release Notes 的分类规则
- 修改 `.github/workflows/release.yml` 可以调整构建配置和发布流程
