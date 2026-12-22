# 扩展名单

## 通用

1. [anysearch mcp](https://www.anysearch.com/)

   从环境变量`ANYSEARCH_API_KEY`获取api_key（若未检测到则给出命令让用户手动设置环境变量）

2. [scan-sci pdf](https://github.com/Rimagination/scansci-pdf)

   装好后提示用户输入：`帮我检查一下论文下载环境并配置学校信息`

3. [tree-learning](https://github.com/Hit-Mickey/tree-learning)

## claude code

1. [academic-research-skills](https://github.com/imbad0202/academic-research-skills)

2. [codex-plugin-cc](https://github.com/openai/codex-plugin-cc)

## codex

1. [academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex)

2. [CCFA-Skills](https://github.com/mikubaka88/CCFA-Skills)

   安装方式：https://github.com/mikubaka88/CCFA-Skills/blob/main/docs/getting-started/CODEX.md#%E6%8E%A8%E8%8D%90%E5%AE%89%E8%A3%85

   更新方式：https://github.com/mikubaka88/CCFA-Skills/blob/main/docs/getting-started/AUTO_UPDATE.md#%E8%BD%BB%E9%87%8F-release-%E7%9A%84%E6%9B%B4%E6%96%B0

3. [p-accept](https://github.com/mikutyan4/P-Accept)

   现在本机查找是否已有克隆的p-accept仓库，若有，进入该仓库进行操作，其中python环境使用conda管理，优先复用已有环境。

   安装方式：https://github.com/mikutyan4/P-Accept#quick-start

   ```
   git clone https://github.com/mikutyan4/P-Accept.git
   cd P-Accept
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -e .
   p-accept install-skill --agent codex
   ```
