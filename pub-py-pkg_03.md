# 3 Python 最小包的解剖结构

本章涵盖

+   Python 包构建系统

+   使用 Setuptools 构建 Python 包

+   Python 包的目录结构

+   为多个目标构建包

Python 包构建是几个不同工具在标准化流程驱动下的协调产物。作为包作者，你面临的最大选择之一是使用哪套工具。评估每个工具的细微差别可能很困难，尤其是如果你是新手的话。幸运的是，工具正在围绕相同的核心工作流程进行标准化，所以一旦你学会了它，你就可以以最小的努力在工具之间切换。本章将介绍这些工具的每个类别能完成什么，以及它们如何协同工作以生成一个包，以及不同系统的包构建有何不同。

重要：在继续阅读之前，请访问附录 B 安装本章所需的工具。

你可以使用代码伴侣 ([`mng.bz/69A5`](http://mng.bz/69A5)) 来检查本章练习中的工作。

## 3.1 Python 构建工作流程

以下章节将介绍当你构建一个包时会发生什么，以及你需要做什么才能成功构建一个包。首先，你需要了解 Python 构建系统的各个部分。

### 3.1.1 Python 构建系统的各个部分

在你的项目的根目录中，首先运行以下命令来执行 `build`：

```
$ pyproject-build
```

由于你的包还没有内容，你应该会看到一个如下所示的错误：

```
ERROR Source /Users/<you>/code/first-python-package does not appear to be
➥ a Python project: no pyproject.toml or setup.py
```

输出提出了两个文件建议。pyproject.toml 是 PEP 518 ([`www.python.org/dev/peps/pep-0518/`](https://www.python.org/dev/peps/pep-0518/)) 中引入的用于配置 Python 打包的新标准文件，除非你想要使用的第三方工具仅与 setup.py 兼容，否则应优先考虑。该文件使用 TOML ([`toml.io/en/`](https://toml.io/en/))，一种类似于 INI 的语言，将配置分割到相关部分。

提示：如果你在现有的包上遵循本书中的实践，并且它使用 setup.py 文件，那么如果你的项目使用静态元数据，你应该考虑迁移到本章后面将介绍的 pyproject.toml 文件和 setup.cfg 文件。Setuptools 的一些功能仍然需要 setup.py；请参阅第四章。

教学 TOML 超出了本书的范围，但你需要用于打包的组件将包含在本书中，并在需要的地方进行解释。使用以下命令创建 pyproject.toml 文件以纠正错误：

```
$ touch pyproject.toml
```

再次运行 `pyproject-build` 命令。这次构建应该会成功运行，你应该会看到大量输出和一些显著的行，如列表 3.1 所示。这里发生了什么？从高层次来看，构建命令消耗了你的源代码和提供的元数据，以及它生成的某些文件，以创建以下内容：

+   *源代码分布软件包*——一个 Python 源代码分布，或 sdist，是一个带有 .tgz 扩展名的源代码压缩存档文件。

+   *二进制分布软件包*——一个 Python 构建分布软件包是一个二进制文件。当前构建分布的标准是众所周知的 wheel 或 bdist_wheel，一个以 .whl 扩展名结尾的文件。

与源代码分布允许几乎任何人在他们的平台上构建您的代码相比，二进制分布是为特定平台预先构建的，从而节省了用户自己构建的工作。这两种分发类型的重要性将在第四章中深入探讨。

列表 3.1 构建空 Python 软件包的结果

```
...
Successfully installed setuptools-57.0.0 wheel-0.36.2    ❶
...
running sdist                                            ❷
...
warning: sdist: standard file not found:                 ❸
➥ should have one of README, README.rst, README.txt, README.md

running check
warning: check: missing required meta-data: name, url    ❹

warning: check: missing meta-data: either (author
➥ and author_email)                                     ❺
➥ or (maintainer and maintainer_email) should be supplied

creating UNKNOWN-0.0.0                                   ❻
...
Creating tar archive                                     ❼
...
Successfully installed setuptools-57.0.0 wheel-0.36.2
...
running bdist_wheel                                      ❽
...
creating '/Users/<you>/code/first-python-
➥ package/dist/tmpgdfzly_7/                             ❾
➥ UNKNOWN-0.0.0-py3-none-any.whl' and adding
➥ 'build/bdist.macosx-11.2-x86_64/wheel' to it
```

❶ Setuptools 和 wheel 软件包用于构建后端。

❷ 源代码分布软件包是由 build_sdist 钩子构建的。

❸ 构建过程期望在几种格式之一中包含一个 README 文件。

❹ 构建过程期望软件包的名称和 URL。

❺ 构建过程期望软件包的作者或维护者。

❻ 该软件包被命名为 UNKNOWN，因为没有指定名称。

❼ 源代码分布是一个压缩的存档文件。

❽ 二进制轮分布软件包是由 build_wheel 钩子构建的。

❾ 二进制轮分布是一个 .whl 文件。

由于您尚未提供任何元数据，构建过程会提醒您缺少一些重要信息，如 README 文件、作者等。在本章的后面将介绍如何添加这些信息。

注意，构建过程会安装 `setuptools` 和 `wheel` 软件包。Setuptools ([`setuptools.readthedocs.io`](https://setuptools.readthedocs.io)) 是一个库，长期以来一直是创建 Python 软件包的唯一方法之一。现在，Setuptools 是 Python 软件包构建的多种可用 *构建后端* 之一。

定义 A *构建后端* 是一个提供几个必需和可选钩子的 Python 对象，这些钩子实现了打包行为。核心构建后端接口在 PEP 517 ([`mng.bz/o5Rj`](http://mng.bz/o5Rj)) 中定义。

构建后端在构建过程中执行创建软件包工件的后勤工作，即通过 `build_sdist` 和 `build_wheel` 钩子。Setuptools 在 `build_wheel` 步骤中使用 `wheel` 软件包来构建 wheel。默认情况下，如果您没有指定，`build` 工具将使用 Setuptools 作为构建后端。

构建后端的出现可能会让您想知道是否也存在构建 *前端*。实际上，您已经使用了一个构建前端。`build` 工具就是一个构建前端！

定义 A *构建前端* 是您运行以从源代码启动构建软件包的工具。构建前端提供用户界面并通过钩子界面与构建后端集成。

为了回顾，您使用 `build` 等构建前端工具来触发构建后端（如 Setuptools），以从您的源代码和元数据创建软件包工件（见图 3.1）。

![图片](img/03-01.png)

图 3.1 Python 构建系统由一个前端用户界面组成，该界面与后端集成以构建包的工件。

因为构建过程会创建包的工件，你现在可以检查运行构建的效果。现在列出你项目的根目录内容。你应该看到以下内容：

```
$ ls -a1 $HOME/code/first-python-package/
.
..
.venv/
UNKNOWN.egg-info/
build/
dist/
pyproject.toml
```

UKNOWN.egg-info/ 和 build/ 目录是中间工件。列出 dist/ 目录的内容，你应该会看到源和二进制 `wheel` 包文件，如下所示：

```
$ ls -a1 $HOME/code/first-python-package/dist/
UNKNOWN-0.0.0-py3-none-any.whl
UNKNOWN-0.0.0.tar.gz
```

其他构建系统工具

如我之前提到的，构建前端和后端都有其他选项。一些包同时提供前端和后端。在这本书的其余部分，继续使用 `build` 和 Setuptools 作为构建的前端和后端。

如果你想探索一些替代的构建工具，请查看 Poetry ([`python-poetry.org/`](https://python-poetry.org/))、flit ([`flit.readthedocs.io`](https://flit.readthedocs.io)) 和 hatch ([`hatch.pypa.io`](https://hatch.pypa.io))。每个构建系统在配置的简便性、功能和用户界面之间都有不同的权衡。例如，flit 和 poetry 主要针对纯 Python 包，而 Setuptools 可以支持其他语言的扩展。第四章将更详细地介绍这一点。

你可以通过几个步骤切换到另一个构建系统，如下所示：

1.  安装新的构建前端包。

1.  将 pyproject.toml 更新为指定新的构建后端及其需求。

1.  将包的元数据移动到新构建后端期望的位置。

回想一下，`build` 使用 Setuptools 作为后备构建后端，因为你没有指定它。你可以通过将列表 3.2 中的行添加到 pyproject.toml 中来指定 Setuptools 作为你的包的构建后端。这些行指定以下内容：

1.  `build-system`—这一部分描述了包的构建系统。

1.  `requires`—这是一个依赖项列表，以字符串形式表示，构建系统必须安装这些依赖项才能工作。Setuptools 构建系统需要 Setuptools 和 wheel，正如你在本章前面所看到的。

1.  `build-backend`—这通过字符串形式使用点分路径来标识构建后端对象的入口点。Setuptools 构建后端对象在 `setuptools.build_meta` 中可用。

这些代表你需要指定的完整配置，以指定构建后端。

列表 3.2 使用 Setuptools 的构建系统后端规范

```
[build-system]                             ❶
requires = ["setuptools", "wheel"]         ❷
build-backend = "setuptools.build_meta"    ❸
```

❶ 打开一个新的 TOML 部分

❷ 将包名作为字符串的列表

❸ 将对象作为字符串的点分路径

一旦你添加了构建系统信息，再次运行构建。输出中不应该有任何变化：你只是将 Setuptools 锁定为显式后端，而不是让 `build` 作为默认值回退到它。现在你已经掌握了 Python 包构建系统，你需要添加一些关于你的包的元数据。

## 3.2 编写包元数据

你了解到每个构建后端可能会在不同的位置和格式中寻找包元数据。对于 Setuptools 后端，你可以在项目根目录中一个名为 setup.cfg 的 INI 风格文件中指定静态元数据。你将在该文件中添加键值对的部分，以提供有关包及其内容的信息。

一些元数据对于构建一个能够被正确识别的包是必不可少的。当你运行构建时，结果生成了文件名中包含“UNKNOWN-0.0.0”的文件，这是由于缺少一些核心元数据的结果。首先，先修复这些核心元数据问题。

### 3.2.1 所需核心元数据

为了修复你的包文件名，首先在你的项目根目录中创建 setup.cfg 文件。

注意 PEP 621 ([`www.python.org/dev/peps/pep-0621/`](https://www.python.org/dev/peps/pep-0621/))描述了在 pyproject.toml 文件中声明静态元数据的标准。尽管它已被接受，但该标准尚未得到广泛采用。特别是，截至撰写本文时，Setuptools 尚不支持它([`github.com/pypa/setuptools/issues/1688`](https://github.com/pypa/setuptools/issues/1688))，尽管可能有其他替代方案。本书和未来的章节试图在 setup.py、setup.cfg 和 pyproject.toml 之间平衡打包、测试、代码质量等方面的开发者体验。

对于一个包，至少需要两个字段：`name`和`version`。这些字段区分了你的包的分布式版本与其他包以及你自己的包的其他版本。将这些字段添加到名为`metadata`的部分的`setup.cfg`中。它应该看起来像以下这样：

```
[metadata]                    ❶
name = first-python-package   ❷
version = 0.0.1
```

❶ 这是“元数据”部分。

❷ 部分包含一个或多个键值对。

保存文件后，删除 dist/目录，并再次运行构建过程。列出新生成的 dist/目录的内容，你应该看到以下内容：

```
$ ls -a1 dist/
.
..
first-python-package-0.0.1.tar.gz
first_python_package-0.0.1-py3-none-any.whl
```

这确认了你已正确提供了名称和版本。构建过程识别了你提供的值，并使用它们来填充包工件文件名。“UNKNOWN”已被“first-python-package”的规范化版本所替代，“0.0.0”已被“0.0.1”所替代（见表 3.1）。

表 3.1 文件名比较

| 之前 | 之后 |
| --- | --- |
| UNKNOWN-0.0.0.tar.gz | first-python-package-0.0.1.tar.gz |
| UNKNOWN-0.0.0-py3-none-any.whl | first-python-package-0.0.1-py3-none-any.whl |

为了确认包包含预期的文件，你可以手动检查其内容。切换到`dist/`目录，并使用以下命令解包源代码分发包：

```
$ cd $HOME/code/first-python-package/dist/
$ tar -xzf first-python-package-0.0.1.tar.gz
```

这将在包文件旁边创建一个名为 first-python-package-0.0.1/的目录，其中包含从你的项目中打包的文件以及一些生成的文件。你应该看到以下内容：

```
$ ls -1R first-python-package-0.0.1/
PKG-INFO                               ❶
first_python_package.egg-info
pyproject.toml                         ❷
setup.cfg

first-python-package-0.0.1/first_python_package.egg-info:
PKG-INFO
SOURCES.txt
dependency_links.txt
top_level.txt
```

❶ 源代码分发包含几个生成的文件。

❷ 源代码分发也包含你在项目中创建的文件。

小贴士：你也可以使用`tree`命令([`linux.die.net/man/1/tree`](https://linux.die.net/man/1/tree))来获得格式良好的输出。如果你没有安装`tree`，你可能可以从你的平台系统包管理器中获取它。

你还可以确认你指定的元数据已经忠实地复制到包中。打开任一 PKG-INFO 文件，查看其内容。PKG-INFO 文件包含元数据的规范化版本。你应该看到以下内容：

```
Metadata-Version: 2.1
Name: first-python-package   ❶
Version: 0.0.1               ❷
Summary: UNKNOWN             ❸
Home-page: UNKNOWN
License: UNKNOWN
Platform: UNKNOWN

UNKNOWN
```

❶ 你指定的包名映射到名称字段。

❷ 你指定的包版本映射到版本字段。

❸ 你尚未指定的字段显示为“未知”。

你指定的包名和版本将显示在这里，但还有几个其他字段仍然是“未知”。构建过程仍在提醒你缺少 URL、README 和作者信息。接下来，你将修复这些问题，并进一步完善元数据，以便让人们了解这个包。

### 3.2.2 可选核心元数据

根据核心元数据规范([`mng.bz/nez8`](http://mng.bz/nez8))，名称和版本是唯一两个严格要求的字段，但其他几个字段被搜索引擎索引或在 PyPI 等网站上以高度可见的方式呈现。如果你想让人们找到并使用你的包，为尽可能多的字段提供信息是个好主意。

包元数据的概述

如果你想了解所有可用的字段以及它们随时间的变化，以下 PEPs([`www.python.org/dev/peps/`](https://www.python.org/dev/peps/))处理包元数据规范：

+   *PEP 241: Python 软件包的元数据* ([`www.python.org/dev/peps/pep-0241/`](https://www.python.org/dev/peps/pep-0241/)) 介绍了 PKG-INFO 文件。

+   *PEP 301: Distutils 的包索引和元数据* ([`www.python.org/dev/peps/pep-0301/`](https://www.python.org/dev/peps/pep-0301/)) 提出了集中式 Python 包索引以及分类器，以更好地区分 Python 包。

+   *PEP 314: Python 软件包的元数据 v1.1* ([`www.python.org/dev/peps/pep-0314/`](https://www.python.org/dev/peps/pep-0314/)) 在 PEP 241 的基础上增加了额外的字段。

+   *PEP 345: Python 软件包的元数据 1.2* ([`www.python.org/dev/peps/pep-0345/`](https://www.python.org/dev/peps/pep-0345/)) 在 PEP 314 的基础上增加了额外的字段、更改的字段和已弃用的字段。

+   *PEP 566: Python 软件包的元数据 2.1* ([`www.python.org/dev/peps/pep-0566/`](https://www.python.org/dev/peps/pep-0566/)) 在 PEP 345 的基础上增加了核心元数据规范、更严格的包名允许值、额外的字段以及将包元数据规范转换为 JSON 的规范转换。

+   *PEP 621: 将项目元数据存储在 pyproject.toml 中* ([`www.python.org/dev/peps/pep-0621/`](https://www.python.org/dev/peps/pep-0621/)) 定义了在 pyproject.toml 文件中提供包元数据的标准，而不是像 setup.py 或 setup.cfg 这样的文件。这已经被接受，但尚未被打包工具广泛采用。

+   *PEP 639: Python 软件包元数据 2.2* ([`www.python.org/dev/peps/pep-0639/`](https://www.python.org/dev/peps/pep-0639/)) 提出了一种标准化包中指定许可证的方法。

核心元数据规范提供了当前可用的字段及其格式的最新列表。

构建过程仍然在提醒你缺少 URL 和作者信息。请将以下字段添加到 setup.cfg 文件中的[metadata]部分，并在适当的位置填写你的个人信息：

```
...
url = https:/ /github.com/<username>/<package repo name>
author = Given Family
author_email = "Given Family" <given.family@example.com>
```

再次运行构建，你应该不再会看到关于缺少 URL 和作者的警告。解压源分发文件，再次查看 PKG-INFO 文件。你应该看到以下内容，包括你添加的新值：

```
Metadata-Version: 2.1
Name: first-python-package
Version: 0.0.1
Summary: UNKNOWN
Home-page: https:/ /github.com/<username>/
➥ <package repo name>                                   ❶
Author: Given Family                                     ❷
Author-email: "Given Family" <given.family@example.com>
License: UNKNOWN
Platform: UNKNOWN

UNKNOWN
```

❶ url 字段映射到 Home-page。

❷ author 和 author_email 字段映射到 Author 和 Author-email。

摘要仍然显示为`UNKNOWN`。摘要是对包目的的简短描述。你可以将其视为你包的电梯演讲：这是人们在搜索要使用的包时最常看到的内容。如果你正在阅读这本书，那么你很可能会想学习如何分享你的代码。如果你在元数据上节省，那么很可能没有人会找到它。元数据确保你的包在将来尽可能容易被发现。在 Setuptools 中，摘要被称为`description`。现在将`description`字段添加到你的元数据中，如下所示：

```
...
description = This package does amazing things.
```

文件末尾还有一个未标记的`UNKNOWN`。这个空间是用于包的长描述，它可以提供有关如何安装和使用包或它解决的问题的更多详细信息。回想一下，构建过程仍在抱怨缺少 README 文件。你可以通过创建一个 README 文件并在元数据中引用它来一次解决这两个问题。现在创建一个 README.md 文件，内容如下所示：

```
# first-python-package

This package does amazing things.

## Installation

```shell

$ python -m pip install first-python-package

```
```

在 setup.cfg 中，你现在可以使用`long_description`字段通过特殊的`file:`指令来引用你的 README 文件。`file:`指令接受相对于 setup.cfg 的文件路径，其内容应作为字段的值。此外，你还需要指定`long_description_content_type`字段来指示你的 README 不是纯文本。因为你的文件是 Markdown 文件，你应该指定`text/markdown`内容类型。现在将这两个字段添加到你的元数据中：

```
...
long_description = file: README.md
long_description_content_type = text/markdown
```

运行构建，提取源分发，并再次检查 PKG-INFO。你应该看到以下内容：

+   `Summary` 字段填充了简短描述。

+   文件现在包含一个 `Description-Content-Type`，其值为 `text/markdown`。

+   文件末尾的 `UNKNOWN` 现在已被你的 README.md 文件内容替换。

当你更新你的 README 文件时，这些更改将被拉入你构建的下一个版本的包中。这种自动化减少了在多个地方记住更新你的文档的问题。许可证是现在你要处理的最后一个 `UNKNOWN` 字段，并且需要一些特别的注意。

### 3.2.3 指定许可证

在大多数地区，软件默认受版权保护。如果你不提供任何许可证，你并没有给予任何人使用你的代码的权限——即使你将其作为开源软件发布（参见 Tal Einat，“Over 10% of Python Packages on PyPI Are Distributed without Any License，” *Snyk*，[`mng.bz/vX9q`](http://mng.bz/vX9q)）。许可证很重要，因为它们帮助你的用户了解他们可以在什么条件下使用你的软件。选择特定许可证的详细过程超出了本书的范围，但像 Choose a License ([`choosealicense.com`](https://choosealicense.com)) 这样的网站会通过询问你希望提供哪些自由和限制来引导你完成这个过程。

许可证粒度

通常，你只需要在包元数据级别指定一次适用于你整个包的许可证。如果你需要向特定的文件或文件集提供更宽松或更严格的许可证，你可以在那些文件中直接包含覆盖许可证。Python 打包过程不提供在项目内部处理复杂文件级许可证粒度的方法，但可能存在第三方工具来帮助处理这个问题。

一旦你选择了一个许可证，你需要在代码旁边声明该许可证，以便用户可以识别他们是否可以使用你的软件。像 GitHub 这样的网站会自动从几个文件（如 LICENSE 或 LICENSE.txt）中发现许可证信息。同时，你需要在你的源和二进制包分布中提供你的许可证，以便安装你的包的人也可以查看许可证。

为了正确识别你选择的许可证并将许可证信息包含在你的构建包分布中，使用以下三个字段的组合：

+   `license`—指定与你的选择许可证对应的 SPDX 许可证列表 ([`spdx.org/licenses/`](https://spdx.org/licenses/)) 中的标识符

+   `license_files`—指定一个或多个许可证文件的路径，相对于 setup.cfg

+   `classifiers`—指定任何相关的 trove 分类器 ([`pypi.org/classifiers/`](https://pypi.org/classifiers/))，你的包在发现目的下属于哪个分类

例如，如果你选择 MIT 许可证 ([`mit-license.org/`](https://mit-license.org/))，你应在项目的根目录中放置一份许可证文本的副本，然后在你的元数据中添加以下字段：

```
...
license = MIT
license_files = LICENSE
classifiers =
    License :: OSI Approved :: MIT License
```

现在你已经学会了如何为 Setuptools 构建后端指定关于你的包的各种元数据，你也看到了构建系统在构建分发包时如何标准化和使用这些元数据。输入文件和输出文件之间的元数据流总结在图 3.2 中。

![图片](img/03-02.png)

图 3.2 输入项目文件与输出分发包文件之间的元数据流

现在你已经了解了元数据是如何从你的项目中流入分发包文件的，现在是时候学习你的源代码是如何做到这一点的了。

## 3.3 控制源代码和文件发现

假设你终于完成了创建一个包，包括 100%的单元测试覆盖率。你发布了它，但开始收到有关错误的报告。结果是你在运行测试时针对的是原始源代码，而不是 CarCorp 在安装包时实际收到的打包代码，而你打包的代码是错误的。

Python 并不对你的代码和测试代码指定特定的目录结构。这种灵活性可能很有帮助，但也自然会引导出多种约定。一些约定可能允许你创建因缺少文件或导入错误而损坏的包。使用一种约定，通过强制你测试打包的代码来阻止这些做法。因此，手动运行打包通常会很繁琐，但第五章将介绍一些减轻这种负担的工具。

将你的测试代码与实现代码完全分开，可以限制意外运行原始源代码测试的可能性。（参见 Ionel Cristian Mărieș，“打包 Python 库”，[`mng.bz/49Bg.`](http://mng.bz/49Bg)) 在以下模型中，实现模块和测试模块各自嵌套在其自己的目录中：

```
some-package/                ❶
    ...
    src/                     ❷
        some_package/        ❸
            __init__.py
            module_one.py
            module_two.py
            module_three.py
    test/                    ❹
        test_module_one.py
        test_module_two.py
        test_module_three.py
```

❶ 这是分发包的根目录。

❷ 此目录包含实现代码。

❸ 这是导入包。

❹ 此目录包含测试代码。

注意：你将在第五章中学习更多关于测试打包代码的内容。

这种方法也使偶然发现你的项目的每个人都更清楚地了解每个顶级目录的目的：src/ 目录可能包含实现代码，而 test/ 目录可能包含测试实现代码的代码。通过将测试与实现分开，你也将这两个区域的结构解耦了。尽管测试和实现共享相似层次结构可能是有意义的，但你并不受此限制。

练习 3.1

为你的包创建布局。你应该创建以下结构组件：

+   一个 src/ 目录

+   一个 test/ 目录

+   一个名为 `imppkg` 的导入包，包含一个名为 `hello.py` 的空模块

完成后，您应该拥有以下目录和文件，除了您在本章早期创建的文件：

```
first-python-package/
    ...
    src/
        imppkg/
            __init__.py
            hello.py
    test/
```

运行构建过程并解压缩发行版文件。注意到有什么缺失吗？`imppkg` 代码文件不在那里。由于项目布局的灵活性，并且因为您可以在单个发行版包中分发多个导入包，一些构建系统可能需要比您想象的更具体的设置来发现您的代码。Setuptools 需要知道以下信息：

+   在哪些目录中查找包

+   要查找的特定（子）包的名称，或一个递归自动查找它们的指令

+   如何将任何找到的包目录映射到不同的导入名称（如果需要）

对于您创建的布局，您可以通过以下额外的部分和字段在 setup.cfg 中实现这一点：

+   `[options]`—此部分为 Setuptools 包构建提供额外的选项。

+   `[options].package_dir`—这是一个键值对列表，用于将发现的目录映射到导入路径。空键表示“根”，这意味着映射到根的任何目录都将从导入路径中删除，并且只包括其子目录。

+   `[options].packages`—这是一个显式的包列表或特殊的 `find:` 指令，告诉 Setuptools 递归地搜索任何包。`find:` 通常是最好的选择，因为如果您以后添加了新包，您不需要更新它。

+   `[options.packages.find]`—此部分为由 `find:` 指令触发的 Setuptools 包发现过程提供选项。

+   `[options.packages.find].where`—这告诉 Setuptools 在哪个目录中查找包。

现在将那些选项添加到您的 setup.cfg 中。配置应该看起来像下面的列表。

列表 3.3 使用 Setuptools 发现包的配置

```
...

[options]
package_dir =             ❶
    =src                  ❷
packages = find:          ❸

[options.packages.find]   ❹
where = src               ❺
```

❶ 配置哪些目录应映射到哪些导入

❷ 将根目录映射到 src，因此只有其子目录将包含在导入路径中

❸ 告诉 Setuptools 自动查找包而不是列出它们

❹ 为 find: 指令提供额外的选项

❺ 告诉 Setuptools 在 src/ 目录中查找包

此配置将导致 Setuptools 在 src/ 目录中搜索，找到那里的 `imppkg` 包，将 src/imppkg/ 目录映射到 `imppkg` 导入包，并将 imppkg/ 目录中的任何模块包含在发行版包中。

显然，此配置不包括 test/ 目录中的任何内容。通常，从发行版包中排除测试是为了减少包的大小，同时也因为用户很少运行第三方包的测试。

小贴士：您可能希望在 `options.packages.find` 中添加一个字段，以显式排除任何测试模块，以防将来任何测试模块意外地出现在 test/ 目录之外，如下所示：

```
...
exclude =
    test*
```

这将排除以`test`开头的任何（子）包从分发包中。

运行构建过程并再次解压分发包。这次，它包含具有其`hello.py`模块忠实复制的`imppkg`包。您已经得到了一个可工作的构建！尽管您已经成功打包了 Python 文件，但仍需要一项配置来确保非 Python 文件包含在您的包中。

## 3.4 在包中包含非 Python 文件

CarCorp 已经收到了您最新的包，他们一直在处理的 bug 已经修复。不幸的是，一个新的 bug 出现了——包含输入数据的 JSON 文件似乎丢失了！

您已经成功打包了 Python 代码和元数据，但您还没有考虑到非 Python 文件。现在在`hello.py`模块相同的目录中创建一个 data.json 文件。运行构建过程并观察 data.json 文件不在分发中。

使用 Setuptools，包含非 Python 文件的最直接方法之一是使用 MANIFEST.in 文件。此文件包含指定如何处理匹配文件集的指令。指令涉及包含或排除，并且具有不同的粒度级别（图 3.3）。

![图片](img/03-03.png)

图 3.3 包含非 Python 文件到包中的 MANIFEST.in 文件指令

最快开始的方式之一是包含 src/目录中的所有文件，并递归地排除由 Python 生成的某些文件。您可以通过在项目的根目录中创建包含以下内容的 MANIFEST.in 文件来实现这一点：

```
graft src                                  ❶
recursive-exclude __pycache__ *.py[cod]    ❷
```

❶ 包含 src/目录中的所有文件 . . .

❷ . . . 除了 __pycache__ 目录或以.pyc、.pyo 或.pyd 结尾的文件

运行构建过程并检查源分发中的 data.json 文件。现在，使用以下命令检查二进制轮分布：

```
$ unzip -l first_python_package-0.0.1-py3-none-any.whl    ❶
```

❶ 列出 ZIP 存档的内容而不解压它

data.json 文件不存在。您可以通过在 setup.cfg 文件的[options]部分添加以下字段来告诉 Setuptools 将源分发中包含的任何非 Python 文件也包含到二进制分发中：

```
...
include_package_data = True
```

二进制轮分布文件现在已配置为包含 data.json 文件。

练习 3.2

再次运行构建过程并解压两个分发包。列出内容并确认 data.json 文件的存在。为了参考，每个分发包中的文件位于以下位置：

```
$ ls <unpacked sdist>/src/imppkg/
__init__.py
data.json
hello.py

$ ls <unpacked bdist_wheel>/imppkg/
__init__.py
data.json
hello.py
```

您已经学会了如何将源代码、元数据和辅助文件打包成单一文件的分发。您还学会了 Python 构建系统的不同部分以及它们如何交互以生成包文件。您已经准备好进入第四章，在那里您将深入了解项目细节、安装第三方依赖项以及为多个目标系统构建。

## 摘要

+   Python 包构建需要一个构建前端和后端、您的源代码以及您的元数据。

+   构建前端和后端可以互换为替代品，但使用相同的核心工作流程。

+   包需要依赖核心所需元数据来正确构建，而系统则依赖额外的元数据来提供丰富的发现和浏览体验。

+   结构可能因项目而异，构建后端必须相应配置以打包正确的代码。

+   构建后端可能需要额外的配置来打包非 Python 文件。
