## [前言](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki#%E5%89%8D%E8%A8%80)
## 第一章 了解语言文件
### [1. 语言文件发展历史](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#1-%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6%E5%8F%91%E5%B1%95%E5%8E%86%E5%8F%B2)
- [① Minecraft 1.6.1 之前](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-minecraft-161-%E4%B9%8B%E5%89%8D)
- [② Minecraft 1.6.1 ~ Minecraft 1.10.2 之间](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-minecraft-161--minecraft-1102-%E4%B9%8B%E9%97%B4)
- [③ Minecraft 1.11 以后](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-minecraft-111-%E4%BB%A5%E5%90%8E)
### [2. 模组语言文件加载机理](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#2-%E6%A8%A1%E7%BB%84%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6%E5%8A%A0%E8%BD%BD%E6%9C%BA%E7%90%86)
- [① 普通语言文件加载](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-%E6%99%AE%E9%80%9A%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6%E5%8A%A0%E8%BD%BD)
- [② 带有 #PARSE_ESCAPE 注释语言文件加载](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-%E5%B8%A6%E6%9C%89-parse_escape-%E6%B3%A8%E9%87%8A%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6%E5%8A%A0%E8%BD%BD)
- [③ 映射重名问题](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-%E6%98%A0%E5%B0%84%E9%87%8D%E5%90%8D%E9%97%AE%E9%A2%98)
## 第二章 基础知识
### [1. 字符编码](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#1-%E5%AD%97%E7%AC%A6%E7%BC%96%E7%A0%81)
- [① ASCII 码](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-ascii-%E7%A0%81)
- [② ISO-8859-1 编码](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-iso-8859-1-%E7%BC%96%E7%A0%81)
- [③ GB 编码](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-gb-%E7%BC%96%E7%A0%81)
- [④ Unicode 编码](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-unicode-%E7%BC%96%E7%A0%81)
### [2. 文件格式](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#2-%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F)
- [① 原版语言文件](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-%E5%8E%9F%E7%89%88%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6)
- [② JSON 语言文件](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-json-%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6)
- [③ XML 语言文件](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-xml-%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6)
- [④ YAML 语言文件](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-yaml-%E8%AF%AD%E8%A8%80%E6%96%87%E4%BB%B6)
- [⑤ 其他格式](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-%E5%85%B6%E4%BB%96%E6%A0%BC%E5%BC%8F)
### [3. Git 与 GitHub](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#3-git-%E4%B8%8E-github)
- [① Git 基本介绍](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-git-%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%BB%8D)
- [② GitHub 是什么？](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-github-%E6%98%AF%E4%BB%80%E4%B9%88)
- [③ Git 与 GitHub 的使用](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/wiki/%E5%86%85%E5%AE%B9#-git-%E4%B8%8E-github-%E7%9A%84%E4%BD%BF%E7%94%A8)
### 4. 文本编辑器 Atom 的介绍
### 5. 正则表达式
## 第三章 翻译规范
### 1. 翻译指南
### 2. 词库
## 第四章 自动化翻译
### 1. 爬虫系统
### 2. Weblate 翻译平台
### 3. 持续化集成系统