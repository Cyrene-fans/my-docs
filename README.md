# my-docs

开源软件开发课程实验七：使用 MkDocs 与 Material 主题构建静态技术文档，并通过 GitHub Actions 自动部署到 GitHub Pages。

网站地址：https://Cyrene-fans.github.io/my-docs/

## 项目结构

- `docs/`：Markdown 文档源文件（首页、关于、指南、API参考）
- `mkdocs.yml`：站点名称、主题与导航配置
- `.github/workflows/deploy.yml`：自动构建与部署工作流

`main` 分支保存源文件和工作流配置；`gh-pages` 分支由工作流维护，保存构建后的静态站点。
