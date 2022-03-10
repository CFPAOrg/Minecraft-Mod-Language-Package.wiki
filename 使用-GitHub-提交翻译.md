**提示**：本页所述内容面向完全没有 Git 及 GitHub 的翻译官，所以不遗巨细。

# GitHub 是什么

GitHub 是通过 Git 进行版本控制的软件源代码托管服务平台<sup>[1](https://zh.wikipedia.org/wiki/GitHub)</sup>。

简单来说，Git 是用来管理**代码**更改的软件，GitHub 把它搬上了云端。我们用它来管理**翻译**的更改。

举个简单的例子，在仓库的 [History](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/commits/main)（历史）页面中，你能看到仓库创建以来的一万六千余次 commit（提交，对一个或多个文件的改动集合）。又如某个文件夹或文件的 History（历史）页面会记录该文件夹或文件的更改记录，以 Ender IO 的为例：Ender IO 的 [History](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/commits/main/projects/1.12.2/assets/1UNKNOWN/enderio/lang/zh_cn.lang) 。

除了能查看每次提交的提交者和内容，Git 还能 revert（还原，一个作用为删除某个提交的提交）某个 commit，这都是后话了。

![image](https://user-images.githubusercontent.com/37480168/157077302-ac1bcf44-6b2f-48fa-8512-bdc9bde65fe1.png)

# 翻译文件位置

projects / {Minecraft 版本} / assets / {CurseForge 项目名称} / {ModID} / lang / zh_cn

# 利用 GitHub 网页提交

## 查找或创建文件（夹）

1. 选择页面最上方仓库名右侧按钮中的“**Fork**”。这时网页应跳转到名为 {你的用户名} / Minecraft-Mod-Language-Package 的仓库。
2. 选择导航栏中的“**Code**”。
3. 选择文件树上方的“**Go to file**”（转到文件）。
4. 键入 modid 查找。输入框在“**……Language-Package /**”的斜杠之后，如果丢失焦点请点击那里。
5. 如果下方列表显示符合“**翻译文件位置**”路径的文件，点击它，查看下一个小节“**propose changes（提议更改）**”，否则继续第 6 步。
6. 按上一节“翻译文件位置”所述，创建文件夹及文件。

## propose changes（提议更改）

1. 选择文件右上角的“笔”形图标进入编辑模式。
2. 把本地编辑器中的汉化文本全数通过复制粘贴转移过来。
3. 拉到网页底部，更改“**Commit changes**”中的选中至“**Create a new branch……**”
4. 把 branch 名字改为模组名或者 modid，选择“**Propose Changes**”。
5. 弹出的页面是 pull request（拉取请求）的页面。
6. 仔细阅读提交模板中的事项并照做，把`- [ ]`改成`- [x]`（x，第二十四个字母）。
7. 如果有其他事项交代，插入到提交模板之前。
8. 选择“**Create pull request**”以创建 PR。

# 利用在线编辑器（github.dev）提交

# 利用 GitHub Desktop 提交



