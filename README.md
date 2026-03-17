# patent-toc skill for OpenCode

一个用于生成高质量中国专利交底书目录的 [OpenCode](https://opencode.ai) Agent Skill。

## 功能

根据发明人提供的技术材料，自动生成符合中国专利实践规范的专利交底书目录，适用于计算机/软件领域发明。

生成的目录包含七个部分：

1. 封面信息
2. 本发明要解决的技术问题
3. 技术背景与现有技术方案
4. 现有技术的缺点与本发明的目的
5. 本发明技术方案详细描述（含具体实施例）
6. 附图说明
7. 本发明的关键点与保护点
8. 本发明的优点

## 安装

将 `.opencode/skills/patent-toc/SKILL.md` 复制到你的项目目录下的相同路径，或复制到全局配置目录 `~/.config/opencode/skills/patent-toc/SKILL.md`。

## 使用

在 OpenCode 中调用：

```
/skill patent-toc
```

## 特点

- 内置质量检查清单，确保目录符合专利法规范
- 明确区分各部分的写作角度，避免内容重叠
- 包含发明名称规范和示例
- 输出中文，技术术语保留英文
