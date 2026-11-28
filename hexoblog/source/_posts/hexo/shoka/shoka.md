---
title: shoka
categories:
    - [hexo,shoka]
tags:
    - hexo
    - shoka
---

# shoka

1. 安装依赖的插件：

   | 插件名称                        | npm 地址 | 功能                              | 依赖程度      |
   | ------------------------------- | -------- | --------------------------------- | ------------- |
   | hexo-renderer-multi-markdown-it | 链接     | md 文件渲染器，压缩 css/js/html   | 必需          |
   | hexo-autoprefixer               | 链接     | 给生成的 css 文件们添加浏览器前缀 | 必需          |
   | hexo-algoliasearch              | 链接     | 站内搜索功能                      | 搜索按钮失灵  |
   | hexo-symbols-count-time         | 链接     | 文章或站点字数及阅读时间统计      | 统计没有      |
   | hexo-feed                       | 链接     | 生成 Feed 文件                    | Feed 文件没有 |

   -  hexo-renderer-multi-markdown-it   ：https://www.npmjs.com/package/hexo-renderer-multi-markdown-it
   -  hexo-autoprefixer : https://www.npmjs.com/package/hexo-autoprefixer
   -  hexo-algoliasearch ：https://www.npmjs.com/package/hexo-algoliasearch
   -  hexo-symbols-count-time ：https://www.npmjs.com/package/hexo-symbols-count-time
   -  hexo-feed ：https://www.npmjs.com/package/hexo-feed

2. 如果直接下载上面的插件可能导致 页面的 代码块 显示有问题 这是 版本问题所导致的解决问题如下：修改package.json文件

3. 修改hexo的package.json的文件内容，将shoka的example目录中的package.json文件的内容拷贝到hexo的package.json中即可

4. 修改完package.json文件内容后执行下面的命令降级hexo

   -  如果已经有hexo了那么重新全局安装hexo4.2.1

      ```bash
      npm install -g hexo@4.2.1
      ```

   - 如果没有hexo那么然后在hexo目录下更新依赖 (电脑没安装过hexo的推荐)

      ```bash
      npm install --force
      ```

      - 如果提示npm install hexo --save，那么说明需要下载这个依赖，下载的时候注意加上版本号否则会造成版本不兼容问题npm install hexo@4.2.1 --save

   - 配置图片，找一个图床网站，最少配置6个图片否则背景会出问题

   -  然后重新生成就可以解决问题了

      ```bash
      hexo clean && hexo g && hexo s
      ```

      注意：浏览器可能有缓存，记得刷新缓存

5. 然后将 shoka中的 example\source 目录中的 `_data` ，assets， friends 这几个目录放到hexo的source目录中，注意你要配置友情链接可以看friends目录中的说明，这个目录就是友情链接的配置文件，其余的如下：

6. 什么是about，friends，links？就是如下图

   ![image-20240103190306102](https://raw.githubusercontent.com/PigPigLetsGo/imeages/master/202401031903220.png)

   -  about：关于 的页面配置，在hexo的source目录中创建about目录里面创建index.md文件，在里面写helloworld然后重新生成hexo s 打开网页后点击关于查看 会显示hello world字样

   -  links：链接 的配置同样的在hexo的source目录中创建links目录然后里面创建index.md文件用于配置链接的页面

   -  `_post`：里面是配置 .md 笔记的，在该目录中创建 目录分类 比如 java目录里面存放java的笔记 易于管理

   -  **注意**：创建的文章中写categories和tags即可，不要去config.yml中配置，那里留空即可：

      ```.md笔记文章
      ---
      title: 这是文章的标题
      categories:
      	- [分类,分类,分类]
      tags:
      	- 标签
      	- 标签
      ---
      
      hello world,这里是我的笔记内容
      ```

7. 其它的配置就看个人喜好来配置就好了，至此基本的配置完毕！

## 部署到github

### 1. 创建 `.ssh` 文件夹

Mac / Linux / Git Bash：

```bash
mkdir -p ~/.ssh
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.ssh"
```

### 2. 设置文件夹权限

Mac / Linux / Git Bash：

```bash
chmod 700 ~/.ssh
```

### 3. 创建 SSH 密钥

如果你还没有 SSH Key，可以执行：

```bash
ssh-keygen -t ed25519 -C "你的邮箱@example.com"
```

接下来会提示：

```tex
Enter file in which to save the key
```

直接按 Enter，默认保存到：

```tex
~/.ssh/id_ed25519
```

然后可以设置密码（Passphrase），也可以留空。

### 4. 检查创建结果

```bash
ls -la ~/.ssh
```

正常会看到：

```tex
id_ed25519
id_ed25519.pub
```

### 5. 查看 SSH 公钥

```bash
cat ~/.ssh/id_ed25519.pub
```

复制输出的内容，添加到 GitHub：

https://github.com/settings/ssh/new?utm_source=chatgpt.com

![image-20261108114458929](../../../img/image-20261108114458929.png)

![image-20261108114540707](../../../img/image-20261108114540707.png)

## 精选分类配置

在`_post`目录中创建的笔记目录中存放一个cover.jpg 格式的图片就可以了，注意：必须命名为cover否则无效，具体如下：

![image-20240105160129814](https://raw.githubusercontent.com/PigPigLetsGo/imeages/master/202401051601874.png)

**注意**：文章的 categories 的 顺序会对精选分类产生影响的，不要弄混了，建议按照自己建立目录的顺序来写

## 使用说明

### `links` 链接块

本功能参考 NexT，基于 Hexo Tag 功能，用来建立友链或其他网址链接功能。

文章中的使用格式：

1. 使用 `links` 标签块，包围 `yml` 语法书写的内容，字段包括

| `site`  | 站点名称   | 必填                          |
| ------- | ---------- | ----------------------------- |
| `owner` | 管理员名字 | 可选，默认为 `site` 的值      |
| `url`   | 站点链接   | 必填                          |
| `desc`  | 站点描述   | 可选，默认为 `url` 的值       |
| `image` | 站点图片   | 可选，默认为 `images/404.png` |
| `color` | 方块颜色   | 可选，默认为 `#666`           |

```
{% links %}
- site: #站点名称
  owner: #管理员名字
  url: #站点网址
  desc: #简短描述
  image: #一张图片
  color: #颜色代码
{% endlinks %}
```

举个栗子：

```tex
{% links %}
- site: 優萌初華
  owner: 霜月琉璃
  url: https://shoka.lostyu.me
  desc: 琉璃的医学 & 编程笔记
  image: https://cdn.jsdelivr.net/gh/amehime/shoka@latest/images/avatar.jpg
  color: "#e9546b"

- site: 優萌初華
  owner: 霜月琉璃
  url: https://shoka.lostyu.me
  image: images/avatar.jpg

- site: 優萌初華
  url: https://shoka.lostyu.me 
  desc: 琉璃的医学 & 编程笔记
  color: "#9d5b8b"
{% endlinks %}
```

[優萌初華](https://shoka.lostyu.me/)

琉璃的医学 & 编程笔记

[優萌初華](https://shoka.lostyu.me/)

https://shoka.lostyu.me

[優萌初華](https://shoka.lostyu.me/)

琉璃的医学 & 编程笔记

1. 以上标签块里的内容，还可以保存到一个 `yml` 文件中，然后使用 `linksfile` 标签。
   其中， `path` 位于 `<root>/source` 目录下。

```
{% linksfile [path] %}
```

举个栗子：

```
{% linksfile friends/_data.yml %}
```

### `code` 代码块

使用 `markdown-it-prism` 进行代码高亮，支持显示行号、行高亮 `mark` 、命令行提示符 `command` 、代码块标题。

基本格式： `[language] [title] [url] [link text] [mark] [command]`

| 选项      | 描述                                                         | 默认值 |
| --------- | ------------------------------------------------------------ | ------ |
| language  | 支持的语言戳此如果不需要代码高亮，但希望显示代码块样式，则设为 `raw`留空或设为 `info` ，将不显示代码高亮和代码块样式 | null   |
| title     | 代码块的标题文字                                             | null   |
| url       | 代码块标题右侧显示的链接                                     | null   |
| link text | 上述链接显示的标题                                           | link   |
| mark      | 行高亮显示，格式为 `mark:行号,行号开始-行号结束,其他行号` 。 例如 `mark:1,4-7,10` ，将高亮显示第 1、4、5、6、7、10 行 | null   |
| command   | 命令行提示符，格式为 `command:("提示内容":行号,行号||"提示内容":行号开始-行号结束)` 例如 `command:("[root@localhost] $":1,9-10||"[admin@remotehost] #":4-6)` | null   |

~~~tex
```java 行高亮 https://shoka.lostyu.me 参考链接 mark:1,6-7
import java.util.Scanner;
...
Scanner in = new Scanner (System.in);
// 输入 Scan 之后，按下键盘 Alt + “/” 键，Eclipse 下自动补全。

System.out.println (in.nextLine ());
System.out.println ("Hello" + "world.");
```

```bash 命令行提示符 command:("[root@localhost] $":1,9-10||"[admin@remotehost] #":4-6)
pwd
/usr/home/chris/bin
ls -la
total 2
drwxr-xr-x   2 chris  chris     11 Jan 10 16:48 .
drwxr--r-x  45 chris  chris     92 Feb 14 11:10 ..
-rwxr-xr-x   1 chris  chris    444 Aug 25  2013 backup
-rwxr-xr-x   1 chris  chris    642 Jan 17 14:42 deploy
git add -A
git commit -m "update"
git push
```
import java.util.Scanner;
...
Scanner in = new Scanner(System.in);
// 输入 Scan 之后，按下键盘 Alt + “/” 键，Eclipse 下自动补全。

System.out.println(in.nextLine());
System.out.println("Hello" + " world.");
pwd
/usr/home/chris/bin
ls -la
total 2
drwxr-xr-x   2 chris  chris     11 Jan 10 16:48 .
drwxr--r-x  45 chris  chris     92 Feb 14 11:10 ..
-rwxr-xr-x   1 chris  chris    444 Aug 25  2013 backup
-rwxr-xr-x   1 chris  chris    642 Jan 17 14:42 deploy
git add -A
git commit -m "update"
git push
~~~

### `quiz` 练习题与答案

这个功能是用来显示练习题的。
需要在 Front Matter 中添加 `quiz: true` ，以正确显示题型标签。

```
---
title: 练习题与答案
quiz: true
---

1. 编译时多态主要指运算符重载与函数重载，而运行时多态主要指虚函数。 {.quiz .true}

2. 有基类 `SHAPE`，派生类 `CIRCLE`，声明如下变量：  {.quiz .multi}
    ```cpp
    SHAPE shape1,*p1;
    CIRCLE circle1,*q1;
    ```
    下列哪些项是 “派生类对象替换基类对象”。
    - `p1=&circle1;` {.correct}
    - `q1=&shape1;`
    - `shape1=circle1;` {.correct}
    - `circle1=shape1;`
{.options}
    > - :heavy_check_mark: 令基类对象的指针指向派生类对象
    > - :x: 派生类指针指向基类的引用
    > - :heavy_check_mark: 派生类对象给基类对象赋值
    > - :x: 基类对象给派生类对象赋值
    > {.options}

3. 下列叙述正确的是 []{.gap} 。 {.quiz}
    - 虚函数只能定义成无参函数
    - 虚函数不能有返回值
    - 能定义虚构造函数
    - A、B、C 都不对 {.correct}
{.options}

10. 如果定义 `int e=8; double f=6.4, g=8.9;`，则表达式 `f+int (e/3*int (f+g)/2)%4` 的值为 [9.4]{.gap}。 {.quiz .fill}
    > 注意运算顺序和数据类型
    > [8.4]{.mistake}
```

点击选项可以显示答案，以及答案解析。

1. 下列叙述正确的是 。

   - 虚函数只能定义成无参函数
   - 虚函数不能有返回值
   - 能定义虚构造函数
   - A、B、C 都不对

2. 有基类 `SHAPE` ，派生类 `CIRCLE` ，声明如下变量：

   ```
   SHAPE shape1,*p1;
   CIRCLE circle1,*q1;
   ```

   下列哪些项是 “派生类对象替换基类对象”。

   - `p1=&circle1;`
   - `q1=&shape1;`
   - `shape1=circle1;`
   - `circle1=shape1;`

   > - ✔️ 令基类对象的指针指向派生类对象
   > - ❌ 派生类指针指向基类的引用
   > - ✔️ 派生类对象给基类对象赋值
   > - ❌ 基类对象给派生类对象赋值

3. 编译时多态主要指运算符重载与函数重载，而运行时多态主要指虚函数。

4. 如果定义 `int e=8; double f=6.4, g=8.9;` ，则表达式 `f+int(e/3*int(f+g)/2)%4` 的值为 9.4。

   > 注意运算顺序和数据类型
   > 8.4

#### 使用说明

本功能基于 `markdown-it-bracketed-spans` 和 `markdown-it-attrs`

| 标签               | 含义             |
| ------------------ | ---------------- |
| `{.quiz}`          | 选择题           |
| `{.quiz .multi}`   | 多选题           |
| `{.quiz .true}`    | 正确的判断题     |
| `{.quiz .false}`   | 错误的判断题     |
| `{.quiz .fill}`    | 填空题           |
| `[]{.gap}`         | 空白下划线       |
| `[答案内容]{.gap}` | 答案内容带下划线 |
| `{.options}`       | ABCDE 选项       |
| `{.correct}`       | 选择题的正确选项 |
| `>`                | 答案解析         |
| `[8.4]{.mistake}`  | 错题备注         |

### `emoji` 绘文字

本功能基于 `markdown-it-emoji` ，所有标签参考戳此

```tex
:kissing_heart:
:ring:
:notes:
```

😘 💍 🎶

### `effects` 文字特效

本功能基于 `markdown-it-ins` 、 `markdown-it-bracketed-spans` 和 `markdown-it-attrs`

> 本主题风格颜色通用样式：default、primary、success、info、warning、danger

```
++ 下划线 ++
++ 波浪线 ++{.wavy}
++ 着重点 ++{.dot}
++ 紫色下划线 ++{.primary}
++ 绿色波浪线 ++{.wavy .success}
++ 黄色着重点 ++{.dot .warning}
~~ 删除线～～
~~ 红色删除线～～{.danger}
== 荧光高亮 ==
[赤橙黄绿青蓝紫]{.rainbow}
[红色]{.red}
[粉色]{.pink}
[橙色]{.orange}
[黄色]{.yellow}
[绿色]{.green}
[靛青]{.aqua}
[蓝色]{.blue}
[紫色]{.purple}
[灰色]{.grey}
快捷键 [Ctrl]{.kbd} + [C]{.kbd .red}
H~2~0
29^th^
```

这段代码因为自动被 pangu.js 处理了一下，加了几个空格，导致直接复制代码不能正常显示。
正确的代码是 `++下划线++` `~~删除线~~` `==荧光高亮==` ，不能有空格哦。

### `spoiler` 隐藏文字

本功能基于 `markdown-it-spoiler` 和 `markdown-it-attrs`

```tex
!! 黑幕黑幕黑幕黑幕黑幕黑幕！！： 鼠标滑过显示内容
!! 模糊模糊模糊模糊模糊模糊！！{.bulr} ： 选中文字显示内容
```

黑幕黑幕黑幕黑幕黑幕黑幕 ： 鼠标滑过显示内容
模糊模糊模糊模糊模糊模糊 ： 选中文字显示内容

### `label` 标签块

本功能基于 `markdown-it-bracketed-spans` 和 `markdown-it-attrs`
有以下颜色可选

```tex
[default]{.label}
[primary]{.label .primary}
[info]{.label .info}
[:heavy_check_mark:success]{.label .success}
[warning]{.label .warning}
[:broken_heart:danger]{.label .danger}
```

default
primary
info
✔️success
warning
💔danger

### `note` 提醒块

本功能基于 `markdown-it-container`
标签为：

| 开始行 | `:::[风格颜色]` |
| ------ | --------------- |
| 结束行 | `:::`           |

```tex
:::default
默认默认
:::

:::primary
基本基本
:::

:::info
提示提示
:::

:::success
成功成功
:::

:::warning
警告警告
:::

:::danger
危险危险
:::

:::danger no-icon
危险危险
:::
```

### `tab` 标签卡

本功能基于 `markdown-it-container`
标签为：

| 开始行 | `;;;[同一ID] [标签名称]` |
| ------ | ------------------------ |
| 结束行 | `;;;`                    |

```
;;;id1 卡片 1
这里是卡片 1 的内容
** 加粗 **
[success]{.label .success}

{% links %}
- site: 優萌初華
  owner: 霜月琉璃
  url: https://shoka.lostyu.me
  desc: 琉璃的医学 & 编程笔记
  image: https://cdn.jsdelivr.net/gh/amehime/shoka@latest/images/avatar.jpg
  color: "#e9546b"
{% endlinks %}
;;;

;;;id1 卡片 2
这里是卡片 2 的内容
:::danger
危险危险
:::
- 第一行
- 第二行
;;;

;;;id2 ②号标签卡片 1
这里是卡片 1 的内容
;;;

;;;id2 ②号标签卡片 2
这里是卡片 2 的内容
;;;
```

这里是卡片 1 的内容
**加粗**
success

[優萌初華](https://shoka.lostyu.me/)

琉璃的医学 & 编程笔记

这里是卡片 2 的内容

危险危险

- 第一行
- 第二行

这里是卡片 1 的内容

这里是卡片 2 的内容

### `collapse` 折叠块

本功能基于 `markdown-it-container`
标签为：

| 开始行 | `+++[风格颜色] [标题文字]` |
| ------ | -------------------------- |
| 结束行 | `+++`                      |

```tex
+++ 默认默认 这里是一段文字
++ 下划线 ++
+++


+++primary 紫色
:::info
参考信息
:::

- 第一行
- 第二行
+++


+++info  蓝色
;;;id3 卡片 1
这里是卡片 1 的内容
;;;

;;;id3 卡片 2
这里是卡片 2 的内容
;;;
+++

+++success 绿色
{% links %}
- site: 優萌初華
  url: https://shoka.lostyu.me
  color: "#e9546b"
{% endlinks %}
+++

+++warning 黄色
!! 警告警告警告警告警告！！{.bulr}
[label]{.label .success}
+++

+++danger 红色
[danger]{.label .danger}
+++
```

### `taskList` 待办事项

本功能基于 `markdown-it-task-checkbox` 。
可以利用 `markdown-it-attrs` 添加风格颜色，只可以给 `ul` 标签添加，需要新建两行。

```tex
- [ ] 这是一个小叉叉
- [x] 这是一个红色勾勾

{.danger}

- [ ] 未完成
- [x] 完成

{.primary}

- [ ] 未完成
- [x] 默认颜色
```

### `furigana` 文字注音

原本用于日语汉字假名注音，但别的注音也可以。
为了兼容性，采用 `markdown-it-ruby` 的基本格式： `{文字^注音}` ，并且为了兼容表格，将分隔符由 `|` 换成了 `^` 。
注音分隔基于 `furigana-markdown-it` 显示说明看这里

| `{取り返す^とりかえす}`        | 取と り返かえ す          |
| ------------------------------ | ------------------------- |
| `{可愛い犬^か+わい・い・いぬ}` | 可愛かわい い犬いぬ       |
| `{可愛い犬^か・わい・いいぬ}`  | 可か 愛わい い犬いぬ      |
| `{アクセラレータ^accelerator}` | アクセラレータaccelerator |
| `{accelerator^アクセラレータ}` | acceleratorアクセラレータ |
| `{食べる^たべる}`              | 食た べる                 |
| `{食べる^=たべる}`             | 食べるたべる              |
| `{あいうえお^*}`               | あ●い●う●え●お●           |
| `{あいうえお^*❤}`              | あ❤い❤う❤え❤お❤           |
| `{常用账号^contact}`           | 常用账号contact           |

### `media` 多媒体

本功能基于 Hexo Tag 功能，使用 `media` 标签，目前可选择两种类型，即 `audio` 和 `video` 。

```
{% media audio %}
- name: 示例音频
  url: https://music.163.com/#/song?id=3339210292
{% endmedia %}

{% media audio %}
- title: 诗岸歌单 山山～全是山山～
  list:
    - https://music.163.com/#/playlist?id=8676645748
- title: 『诗岸』全是山山！
  list:
    - https://music.163.com/#/playlist?id=17606384886
{% endmedia %}

-------------------------------------------------------

{% media video %}
- name: "测试 1"
  url: https://cdn.kastatic.org/ka-youtube-converted/O_nY1TM2RZM.mp4/O_nY1TM2RZM.mp4#t=0
- name: "测试 2"
  url: https://cdn.kastatic.org/ka-youtube-converted/O_nY1TM2RZM.mp4/O_nY1TM2RZM.mp4#t=0
{% endmedia %}
```

标签包绕一段 `yml` 格式的内容，格式与[背景音乐]()的配置类似。

亦可以直接使用网易云、虾米、QQ 音乐的播放列表、单曲。

```tex
{% media audio %}
- title: 列表 1
  list:
    - https://music.163.com/#/playlist?id=2943811283
    - https://music.163.com/#/playlist?id=2297706586
- title: 列表 2
  list:
    - https://music.163.com/#/playlist?id=2031842656
{% endmedia %}


{% media video %}
- name: "测试 1"
  url: https://cdn.kastatic.org/ka-youtube-converted/O_nY1TM2RZM.mp4/O_nY1TM2RZM.mp4#t=0
- name: "测试 2"
  url: https://cdn.kastatic.org/ka-youtube-converted/O_nY1TM2RZM.mp4/O_nY1TM2RZM.mp4#t=0
{% endmedia %}
```

### `math` 数学公式

本功能基于 `markdown-it-katex`
在 Front Matter 中添加 `math: true` 以支持 KaTex

```tex
---
title: 数学公式显示
math: true
---

行内公式：$\sqrt {3x-1}+(1+x)^2$

独立块显示：
$$\begin {array}{c}

\nabla \times \vec {\mathbf {B}} -\, \frac1c\, \frac {\partial\vec {\mathbf {E}}}{\partial t} &
= \frac {4\pi}{c}\vec {\mathbf {j}}    \nabla \cdot \vec {\mathbf {E}} & = 4 \pi \rho \\

\nabla \times \vec {\mathbf {E}}\, +\, \frac1c\, \frac {\partial\vec {\mathbf {B}}}{\partial t} & = \vec {\mathbf {0}} \\

\nabla \cdot \vec {\mathbf {B}} & = 0

\end {array}$$
```

### `mermaid` 流程图

本功能基于 `markdown-it-mermaid`
在 Front Matter 中添加 `mermaid: true` 以支持 Mermaid

~~~tex
---
title: 流程图显示
mermaid: true
---

```mermaid
graph LR
    A [Square Rect] -- Link text --> B ((Circle))
    A --> C (Round Rect)
    B --> D {Rhombus}
    C --> D
```

```mermaid
sequenceDiagram
    loop Daily query
        Alice->>Bob: Hello Bob, how are you?
        alt is sick
            Bob->>Alice: Not so good :(
        else is well
            Bob->>Alice: Feeling fresh like a daisy
        end

        opt Extra response
            Bob->>Alice: Thanks for asking
        end
    end
```
graph LR
    A[Square Rect] -- Link text --> B((Circle))
    A --> C(Round Rect)
    B --> D{Rhombus}
    C --> D
sequenceDiagram
    loop Daily query
        Alice->>Bob: Hello Bob, how are you?
        alt is sick
            Bob->>Alice: Not so good :(
        else is well
            Bob->>Alice: Feeling fresh like a daisy
        end

        opt Extra response
            Bob->>Alice: Thanks for asking
        end
    end
~~~

