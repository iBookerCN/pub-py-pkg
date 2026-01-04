# 8 编写和维护文档

本章涵盖

+   使用 reStructuredText 编写散文文档

+   使用 sphinx-apidoc 和 sphinx-autodoc 自动化代码文档收集

+   使用 Sphinx 构建 HTML 文档站点

+   使用 Read the Docs 发布文档

在上一章的结尾，你实现了将你的包发布到 Python 包索引（PyPI）的重要里程碑，以便其他人可以使用。事实是，PyPI 已经有超过 350,000 个包，并且只会继续增长。你在功能、质量和包装物流方面的工作确保了人们*可以*使用它，但如果你想确保他们*会*使用它，你还需要做更多的工作。你已经在 CarCorp 有了一个固定的受众，但随着你尝试扩展到更多客户，他们将会期待更多。

文档是包采用的主要障碍之一。如果没有充分的理由，人们可能不理解为什么他们需要使用你的包。即使有足够的理由，人们可能也不理解如何使用该包，即使他们想这么做。在本章中，你将了解有效的包文档是什么样的，以及如何创建一个随着代码演变而支持你的项目的设置。

重要提示：你可以使用代码伴侣（[`mng.bz/69A5`](http://mng.bz/69A5)）来检查本章练习的工作。

## 8.1 关于文档的一些快速哲学

用户带着通常只有几个明确的目标来寻找文档：

+   他们第一次想要了解代码。

+   他们对代码非常了解，但想要完成他们以前没有做过的一项特定任务。

+   他们对代码的行为非常了解，但仍需要参考诸如签名和语法之类的细节。

+   他们想要了解导致代码达到今天这个地步的推理过程。

虽然从一种目标到另一种目标可能存在信息类型上的重叠，但信息的呈现方式必须专门针对一次一个目标，才能有效。Daniele Procida 的 Diátaxis 框架（[`diataxis.fr/`](https://diataxis.fr/））详细说明了每个目标及其有助于实现每个目标的文档类型，如以下所述：

+   指南帮助新读者通过一个已解决的问题来学习项目的一般思想和方法。

+   指南有助于读者完成他们进入文档想要完成的特定任务。

+   讨论有助于读者了解项目的历史和决策。

+   参考内容有助于读者找到非常具体的信息，例如语法或允许的参数。

Diátaxis 网站上的观点和 Procida 的相应演示文稿有力地论证了将这些问题分开，最大化文档的有效性。这种方法的自然结果是，一些文档将几乎全部是散文，而另一些将几乎全部是代码，还有一些将是两者的混合。您需要一个可以轻松结合散文和代码文档，同时支持两者之间清晰区分的文档系统。

尽管教育、认知科学和教学法的全部深度超出了本书的范围（更多内容请参阅 Felienne Hermans 的《程序员的大脑》，Manning，2021，[http://mng.bz/lRxd](http://mng.bz/lRxd)），但有一些工具可以帮助您的教学蓬勃发展。Sphinx ([`www.sphinx-doc.org`](https://www.sphinx-doc.org)) 是一个文档框架，它利用 reStructuredText ([`mng.bz/BZMw`](http://mng.bz/BZMw)) 的强大功能，以各种输出格式创建分页和交叉引用的文档网站。

其他优秀的文档框架

尽管由于在 Python 文档中使用以及 reStructuredText 的强大功能，Sphinx 是 Python 文档中最受欢迎的框架之一，但它并不是这个领域唯一的参与者。

Python 提供了一个内置的 `pydoc` 模块 ([`docs.python.org/3/library/pydoc.xhtml`](https://docs.python.org/3/library/pydoc.xhtml))，可以从 Python 模块中找到的文档字符串生成文档文件。它没有很好的方法来包含散文文档，但如果你的项目只需要最基本的内容，它可能还是可行的。

MkDocs ([`www.mkdocs.org/`](https://www.mkdocs.org/)) 是另一个使用 Markdown 和 YAML 创建文档网站的第三方文档框架，并且有一个用于处理 Python 文档字符串的 mkdocstrings 插件 ([`github.com/pawamoy/mkdocstrings`](https://github.com/pawamoy/mkdocstrings))。

Sphinx 非常强大，可以通过其基于插件的架构进行扩展。它是 Python 项目的宝贵选择，甚至官方的 Python 文档 ([`docs.python.org`](https://docs.python.org)) 也使用了它。

注意：Sphinx 提供的完整功能和自定义选项超出了本书的范围，但正如您所想象的那样，Sphinx 有出色的文档。如果您喜欢这一章，您可能会喜欢探索 Sphinx 可以做什么的更多内容。

继续阅读，了解您如何使用 Sphinx 创建一个可以在 Read the Docs ([`readthedocs.org/`](https://readthedocs.org/)) 上提供的服务 HTML 文档网站，这是托管 Python 项目文档最受欢迎的地方。

## 8.2 使用 Sphinx 开始您的文档

首先为您的文档创建一个新的 tox 环境。记住，您可以通过在 setup.cfg 文件中添加一个名为`[testenv:docs]`的新部分来配置 tox 环境，这使您能够使用`tox -e docs`运行它。使用`deps`键将`sphinx`包([`pypi.org/project/Sphinx/`](https://pypi.org/project/Sphinx/))作为环境的依赖项。然后，将`commands`键添加到环境中，使用以下命令，该命令在项目根目录中创建一个 docs/目录，并填充初始文档配置和目录结构：

```
[testenv:docs]
...

commands =
    sphinx-quickstart docs
```

Sphinx 快速启动生成的文件之一是 docs/index.rst。此文件是您文档的入口点。index.rst 文件的快速启动版本创建了一个带有嵌套标题和标题的目录表，如下一列表所示。

列表 8.1 Sphinx 中的基本目录表指令

```
.. toctree::               ❶
   :maxdepth: 2            ❷
   :caption: Contents:     ❸
```

❶ 创建目录表

❷ 显示最多两层嵌套页面的链接

❸ 使用字符串“内容”来引入目录

目录表是 Sphinx 的一个重要概念，因为就像在书中一样，读者应该能够找到他们感兴趣阅读的内容。您添加的每一页文档都应该成为目录树的一部分，因此 Sphinx 的快速启动过程从遵循此模式开始。

使用`tox -e docs`命令运行您的环境。Sphinx 会提示您有关包的基本信息：

1.  *目录结构*—您可以选择默认结构，将 _build/目录放置在 docs/目录中，与原始文档并列，或者您可以选择嵌套 source/和 build/目录，以将原始文档和构建文档完全分开。默认结构在这里就很好；本章的其余部分将假设这种结构。

1.  *项目名称*—这应该与您发布包时使用的名称相匹配，以便人们能够识别他们正在阅读他们考虑安装或已安装的包的正确文档。

1.  *作者姓名*—这是您的姓名或其他标识符，例如您公司的名称。

1.  *项目发布*—目前您可以留空。在本章的后面部分，您将在文档配置中动态获取包版本。

1.  *项目语言*—这是您编写文档的自然语言的两个字母 ISO 639-1 代码([`mng.bz/de2g`](http://mng.bz/de2g))。Sphinx 会根据所选语言调整其输出；默认为英语。

快速启动过程的完整输出将类似于以下列表。

列表 8.2 使用 Sphinx 驱动的文档项目的初始设置

```
Welcome to the Sphinx 4.4.0 quickstart utility.

Please enter values for the following settings (just press Enter to
accept a default value, if one is given in brackets).

Selected root path: docs

You have two options for placing the build directory for Sphinx output.
Either, you use a directory "_build" within the root path, or you separate
"source" and "build" directories within the root path.
> Separate source and build directories (y/n) [n]:                        ❶
The project name will occur in several places in the built documentation.
> Project name: pubpypack-harmony-dane-hillard                            ❷
> Author name(s): Dane Hillard                                            ❸
> Project release []:                                                     ❹

If the documents are to be written in a language other than English,
you can select a language here by its language code. Sphinx will then
translate text that it generates into that language.

For a list of supported codes, see
https:/ /www.sphinx-doc.org/en/master/usage/configuration.xhtml#confval-language.
> Project language [en]:                                                  ❺

Creating file /.../first-python-package/docs/conf.py.
Creating file /.../first-python-package/docs/index.rst.
Creating file /.../first-python-package/docs/Makefile.
Creating file /.../first-python-package/docs/make.bat.

Finished: An initial directory structure has been created.

You should now populate your master file
/.../first-python-package/docs/index.rst and create other documentation
source files. Use the Makefile to build the docs, like so:
   make builder
where "builder" is one of the supported builders, e.g., html, latex or linkcheck.
```

❶ 使用默认结构

❷ 使用与已发布包相同的名称

❸ 使用您的姓名或其他适当的标识符

❹ 目前请保持为空。

❺ 选择您首选的语言

您现在应该在项目的根目录中看到`docs/`目录，并在其中看到以下文件和目录：

+   *conf.py*—此文件包含构建您的文档的 Sphinx 配置。

+   *index.rst*—当您构建文档时，这个文件作为 Sphinx 查找所有文档的主要入口点。其内容将是您文档的首页。

+   *Makefile*—您可以使用这个文件在已安装 GNU Make ([`www.gnu.org/software/make/`](https://www.gnu.org/software/make/))的 Unix 系统上手动构建文档。目前您可以删除这个文件；在这个书中您不会用到它。

+   *make.bat*—您可以使用这个文件在 Windows 系统上手动构建文档。目前您可以删除这个文件；在这个书中您不会用到它。

+   *static/*—您可以将 CSS 或图像文件添加到这个目录中，以便在文档中使用。目前您可以删除这个目录；在这个书中您不会用到它。

+   *templates/*—您可以将或覆盖 Sphinx 的默认模板添加到这个目录中，以改变您的文档展示方式。目前您可以先删除这个目录；在这个书中您不会用到它。

除非您想从零开始重新开始您的文档，否则您不需要再次使用`sphinx-quickstart`命令。如果`sphinx-quickstart`命令发现现有的文档，它将产生错误以避免覆盖您已经创建的内容。从现在开始，您希望 tox 环境构建文档。您可以使用`sphinx-build`命令从`docs/`目录构建文档，将其作为 HTML 保存在`docs/_build/`目录中。除了将`index.rst`文件转换为 HTML 外，Sphinx 还会构建索引，支持搜索文档以及允许其他基于 Sphinx 的文档站点进行交叉引用——关于这一点将在本章后面详细说明。请记住，您已经配置了 pytest 和 mypy，如果意外添加了不存在或未使用的引用，它们会明确失败。`sphinx-build`命令也有一些选项可以帮助确保您的文档没有任何损坏的引用。以下每个选项都会改变 Sphinx 的行为以及它输出到控制台的信息：

+   `-n`—挑剔模式使 Sphinx 在日志输出中将缺失的引用作为警告。

+   `-W`—此选项将构建过程中生成的所有警告转换为错误。您可能喜欢启用此选项以降低将问题引入文档的风险，这些问题会静默地允许构建成功。

+   `--keep-going`—此选项运行完整的文档构建，沿途收集所有错误，而不是在第一个错误后失败。这很有用，这样您就可以一次性看到多个错误并修复它们，而不是反复构建并每次都得到新的错误。

更新您的文档 tox 环境的`commands`值，以运行以下命令，该命令从`docs/`目录构建文档，将其作为 HTML 保存在`docs/_build/`目录中：

```
sphinx-build -n -W --keep-going -b html docs/ docs/_build/
```

再次运行 `docs` tox 环境。这次，Sphinx 应该在 conf.py 中找到现有的配置以及 index.rst 文件的内容，并使用它们来构建文档，如下一列表所示。

列表 8.3 使用 sphinx-build 构建 HTML 文档的示例输出

```
Running Sphinx v4.4.0
making output directory... done                                    ❶
building [mo]: targets for 0 po files that are out of date
building [html]: targets for 1 source files that are out of date   ❷
updating environment: [new config] 1 added, 0 changed, 0 removed
reading sources... [100%] index                                    ❸

looking for now-outdated files... none found
pickling environment... done
checking consistency... done
preparing documents... done
writing output... [100%] index                                     ❹
generating indices... genindex done                                ❺
writing additional pages... search done
copying static files... done
copying extra files... done
dumping search index in English (code: en)... done                 ❻
dumping object inventory... done                                   ❼
build succeeded.

The HTML pages are in docs/_build.                                 ❽
_____________ summary _____________
  docs: commands succeeded
  congratulations :)
```

❶ 如果不存在，则创建 _build/ 目录。

❷ 每个源文件的索引.rst 源文件。

❸ 为每个源文件打印一行。

❹ 为每个源文件创建一个输出文件。

❺ 索引支持搜索和交叉引用。

❻ 用户搜索文档的索引

❼ 用于从其他 Sphinx 网站进行交叉引用。

❽ 您可以访问构建的网站

现在您已经将文档构建为 HTML，您可以在浏览器中查看它。尽管您现在只有一个 index.rst 文件，以及 docs/_build/ 目录中的相应 index.xhtml 文件，但 Sphinx 为文档搜索页面和索引构建了 HTML 文件。您可以直接在浏览器中查看 index.xhtml 文件，甚至运行搜索，但更好的方法是使用 Python 内置的 `http.server` 模块来查看具有所有功能的文档。此模块运行一个小型 HTTP 服务器，模拟文件在互联网上的服务器上如何被访问。您可以从项目的根目录运行以下命令来在 http:/ /localhost:9876 上提供文档：

```
$ py -m http.server -d docs/_build/ 9876
```

现在请在浏览器中访问 http:/ /localhost:9876。这显示了文档主页，其中包含您在快速入门过程中提供给 Sphinx 的一些信息（见图 8.1）。

![](img/08-01.png)

图 8.1 Sphinx 为新文档项目创建的裸骨 HTML 网站。它包括包名和作者名。

现在您已经成功运行了 Sphinx，在进一步编写文档之前，下一步是为几件事情构建自动化，以加快您的文档工作。

### 8.2.1 在开发过程中自动化文档刷新

您可以在更新本章中的文档时让 Python HTTP 服务器持续运行，这样您就可以始终在浏览器中访问它们，但每次在将来工作于文档时记住这样做可能会有点困难。您可以使用 `sphinx-autobuild` 包（[`pypi.org/project/sphinx-autobuild/`](https://pypi.org/project/sphinx-autobuild/)) 和它提供的 `sphinx-autobuild` 命令来管理，而不是使用 `sphinx-build` 当您在本地工作于文档时。`sphinx-autobuild` 命令也会启动一个 HTTP 服务器，但它将监视文档源文件的变化，并自动在您的浏览器中刷新文档。这在您快速迭代文档的措辞或结构时可以节省大量时间。创建一个新的 `devdocs` tox 环境，其配置与 `docs` 环境类似，但有以下更改：

+   除了 `sphinx` 包之外，将 `sphinx-autobuild` 包作为依赖项添加。

+   将 `sphinx-build` 命令更改为 `sphinx-autobuild`。

+   删除 `--keep-going` 选项；即使发生错误，`sphinx-autobuild` 也会继续提供文档，并打印一条警告，说明构建的文档与源代码不同步。当你修复错误时，构建将重新同步到最新的源代码。

+   如果需要，可以添加一个 `--port` 选项，以选择机器上可用的端口来提供文档。默认端口是 `8000`。

现在，你可以使用 `tox -e devdocs` 命令在本地提供文档，而不是同时运行文档的 tox 环境和 Python HTTP 服务器。你仍然可以运行 `docs` tox 环境来构建静态文档，这将在本章的后面用于验证文档。现在，继续完善文档本身。

### 8.2.2 自动提取代码文档

代码的低级文档最有效的方式是尽可能接近代码本身。否则，文档很可能会在你写完它的时候就已经过时了。理想情况下，代码文档应该与代码本身交织在一起，直接关联到它所文档化的代码。Python 通过其一些语言结构支持这一点。同时，当用户的目标只是阅读代码的高级内容时，深入代码并不总是对用户来说是最好的选择。你需要一个流程，这个流程允许你将代码参考文档保持在与相关代码的紧密关联中，以便于维护，同时也允许你将其提升到更高的层次，以便于读者的使用。

在第六章，你配置了 mypy 以验证代码中的类型提示。虽然类型提示对于自动化验证很有价值，但它们也有助于开发者阅读代码时理解他们可以期望传递给函数或从函数接收的数据类型。你应该将这些内容作为代码文档的一部分提取出来，因为它们作为参考信息的价值。关于这一点，稍后会有更多说明。

Python 允许你将 *docstrings*（文档字符串）或独立字符串添加到 Python 模块、类、方法和函数中，这些字符串旨在文档化代码。你可能之前见过或使用过 docstrings——可能起到与代码注释类似的作用——但它们的功能要强大得多。Python 将 docstrings 作为它们所文档化的对象结构的一部分进行解析。特别是，任何模块、类、方法或函数的 `__doc__` 属性都包含其 docstring 的值（如果存在）。以下是一个名为 `shapes.py` 的 Python 模块示例，其中展示了每个级别的 docstrings。

列表 8.4 模块、类、方法和独立函数的 docstrings

```
"""                            ❶
shapes.py

This module contains utilities for dealing with shapes.
"""

from math import pi

class Circle:
    """                        ❷
    A class for calculating
    the circumference and area of a circle.
    """

    def __init__(self, radius: int = 1):
        self.radius = radius

    def area(self):
        """                    ❸
        Return the area of this circle.
        """

        return pi * self.radius**2

    def circumference(self):
        """
        Return the length of the perimeter of this circle.
        """

        return 2 * pi * self.radius
```

❶ 模块 docstring

❷ 类 docstring

❸ 方法 docstring

你可以通过检查`shapes.py`模块中对象的`__doc__`属性来观察文档字符串的行为，包括模块本身（见下一条列表）。请注意，由于文档字符串是多行 Python 字符串，它们在`__doc__`属性中以与原始字符串相同的换行符和缩进方式忠实复制。

列表 8.5 使用 __doc__ 属性检查文档字符串

```
>>> import shapes
>>> shapes.__doc__                                       ❶
'\nshapes.py\n\nThis module contains utilities for dealing with
➥ shapes.\n'                                            ❷
>>> shapes.Circle.__doc__                                ❸
'\n    A class for calculating
➥ \n    the circumference and area of a circle.\n    '  ❹
```

❶ 模块文件开头的文档字符串

❷ 文档字符串以换行符开始和结束

❸ Circle 类内部的文档字符串

❹ 文档字符串包含更多的缩进，因为它位于类内部。

这种关联使得文档字符串在自动化系统中非常有用，因为它们可以提取函数的名称、签名和文档字符串以用于文档目的，从而将重点放在 API 和你在文档字符串中添加的叙述性文档上，而不是强迫用户浏览源代码的实现细节。Sphinx 为此类提取提供了工具，这在需要文档化大量对象的项目中通常是一项无法克服的任务。

要让 Sphinx 提取你的代码文档，你必须向你的文档 tox 环境中添加一个额外的命令。Sphinx 提供了一个`sphinx-apidoc`命令（[`mng.bz/rnJx`](http://mng.bz/rnJx)），它可以发现你项目中的所有模块、类、方法和函数，并提取它们拥有的任何文档。该命令提供了大量影响最终文档渲染方式的选择，但这些通常取决于个人品味。我推荐以下选项，因为它们的效果：

+   `--force`—这将导致`sphinx-apidoc`覆盖任何现有的提取文档。由于你直接从代码中连续生成这些文件，而不是偶尔构建一次，因此你需要确保生成的文档与源代码保持同步。如果没有此选项，`sphinx-apidoc`将保守地避免写入已存在的文件。

+   `--implicit-namespaces`—在搜索模块时，你希望 Sphinx 找到任何位于隐式命名空间中的模块，如 PEP 420（[`www.python.org/dev/peps/pep-0420/`](https://www.python.org/dev/peps/pep-0420/)）中定义的。这支持更广泛的包配置，这样在将来你为项目添加隐式命名空间时，它不会导致问题。

+   `--module-first`—通常人们在学习时，先了解高级概念再了解低级概念效果最好。默认情况下，Sphinx 输出的文档是先从最低级代码开始进行文档化；此选项将最高级文档放在前面。

+   `--separate`—如果一页上展示的内容太多，一些读者可能会感到不知所措。默认情况下，Sphinx 将文档分组在一起；此选项将每个模块的文档拆分到其自己的页面上。

接下来的几个选项是必要的，用于告诉 `sphinx-apidoc` 命令在哪里发现和输出文档：

+   `-o` 选项表示文档的输出目录。一个像 `docs/reference/` 这样的目录是一个不错的选择，但如果您喜欢，您可以将其命名为其他名称。这个名称将出现在提取的文档的 URL 中，并且您应该将该目录添加到 .gitignore 文件中，以避免将生成的文档文件提交到版本控制中。

+   位置参数是要开始发现代码的目录，后面跟着零个或多个在搜索过程中要忽略的文件模式。您希望 Sphinx 在您的 `src/imppkg/` 目录中查找，这是您的包源代码所在的位置，并且您希望它忽略所有 `src/imppkg/*.c` 和 `src/imppkg/*.so` 文件，因为这些是由 Cython 生成的非 Python 文件。

`sphinx-apidoc` 命令的最终用法可能有点令人畏惧，但现在您已经理解了它的各个部分。它应该看起来像这里显示的列表。

列表 8.6 使用 sphinx-apidoc 自动提取代码文档

```
sphinx-apidoc \
    --force \                 ❶
    --implicit-namespaces \   ❷
    --module-first \          ❸
    --separate \              ❹
    -o docs/reference/ \      ❺
    src/imppkg/ \             ❻
    src/imppkg/*.c \          ❼
    src/imppkg/*.so
```

❶ 每次都覆盖提取的文档

❷ 包括隐式命名空间中的模块

❸ 先展示高级文档，再展示低级文档

❹ 将每个模块拆分到自己的页面

❺ 将生成的文件输出到这里

❻ 在这里启动文档搜索

❼ 忽略由 Cython 生成的文件

将这个新的 `sphinx-apidoc` 命令作为 `docs` 和 `devdocs` tox 环境中的第一个命令添加，以便在构建和监视完整文档之前，将代码文档提取到 `docs/reference/` 目录中。您几乎准备好提取一些代码文档了，但在这样做之前，您还需要配置两件事。

警告 在 `devdocs` 环境中设置的 `sphinx-autobuild` 命令只能检测现有文档文件的变化。如果在 `devdocs` 环境运行时添加了新的 Python 模块，那么新模块中的任何代码文档都不会被 Sphinx 自动提取。当这种情况发生时，您可以停止并重新运行 `tox -e devdocs` 命令。

`sphinx-apidoc` 命令在 `docs/references/` 目录下生成几个文件，这些文件使用了 Sphinx 的 `autodoc` 扩展的指令 ([`mng.bz/VyMN`](http://mng.bz/VyMN))，而这个扩展默认是未启用的。在 `docs/conf.py` 模块中，查找空的 `extensions` 列表，并添加下一列表中显示的扩展来解释从源代码中提取的文档字符串和类型提示。

列表 8.7 使用 Sphinx 从源代码中提取文档

```
extensions = [
    "sphinx.ext.autodoc",              ❶
    "sphinx.ext.autodoc.typehints",    ❷
]
```

❶ sphinx-apidoc 输出的文件使用这个扩展。

❷ 这个扩展将在文档中渲染类型提示。

`sphinx-apidoc` 命令生成的文件之一被称为 docs/reference/modules.rst。正如 index.rst 作为所有文档的主要入口点一样，modules.rst 文件作为 `sphinx-apidoc` 命令生成的代码文档的入口点。您需要将 index.rst 文件链接到 modules.rst 文件，以便您的文档主页可以链接到代码文档。

生成文档的版本控制

根据我的经验，Sphinx 从您的代码中提取的自动文档应该从版本控制系统中忽略，因为文档在代码更改时重新生成，并将主要增加代码审查的噪音。话虽如此，如果您在一个需要仔细关注以验证其内容的文档的项目上工作，您可以将它们放入版本控制中。您需要决定这个选择对您的项目在完整性和开销之间的权衡。

当您第一次渲染文档并在浏览器中查看时，没有内容；您还没有添加任何文档。因为您即将在 docs/reference/ 目录中构建代码文档，其中 modules.rst 文件将成为该目录中所有文档的入口点，您可以将它添加到 index.rst 中的目录指令。在 reStructuredText 中，您可以使用相对链接到文件，并且如果其他文件也是 reStructuredText 格式，则可以省略扩展名。也就是说，如果您想从 docs/index.rst 引用 docs/reference/modules.rst，相对路径是 reference/modules.rst，您可以使用更短的 reference/modules，因为它是一个 reStructuredText 文件。现在将此值添加到 `toctree` 指令中，用空白行与 `:maxdepth:` 和 `:caption:` 属性分隔，如下一列表所示。

列表 8.8 在目录中链接其他文档

```
.. toctree::
   :maxdepth: 2
   :caption: Contents:

   reference/modules     ❶
```

❶ 在目录中链接此文件中找到的文档

除了为每个 Python 模块生成一个 .rst 文件外，Sphinx 还为每个导入包生成一个 .rst 文件。导入包的文件链接到该包中每个模块的 .rst 文件。反过来，顶级模块.rst 文件链接到每个导入包的 .rst 文件。这创建了一个链接图，当 Sphinx 将其构建成 HTML 站点时，它们创建了一个可浏览的页面结构，如图 8.2 所示。

![图片](img/08-02.png)

图 8.2 Sphinx 将相互链接的文本文档和代码文档处理成可浏览的 HTML 页面图。

警告 Sphinx 将术语 *module* 和 *submodule* 分别与 *import packages* 和 *modules* 互换使用。如果您命名清晰并且对项目的结构非常了解，这不会成为太大的问题，但最好留意这一点。

现在您的 tox 环境已配置为运行 `sphinx-apidoc` 命令，并且 Sphinx 已配置为在 HTML 构建期间使用 `sphinx.ext.autodoc` 扩展来解释该步骤的输出，再次运行 `devdocs` tox 环境。这次您应该会看到 `sphinx-apidoc` 命令的额外输出，指示已创建新的文档文件（见以下列表）。

列表 8.9 使用 sphinx-apidoc 自动生成文档的输出

```
Creating file docs/reference/imppkg.rst.                 ❶
Creating file docs/reference/imppkg.harmonic_mean.rst.   ❷
Creating file docs/reference/imppkg.harmony.rst.
Creating file docs/reference/modules.rst.                ❸
```

❶ 整个 imppkg 包的索引

❷ imppkg 中每个模块的文档

❸ 所有包的索引——Sphinx 称它们为模块。

再次在浏览器中查看文档。现在您应该会在主页上看到链接到 `imppkg` 包（见图 8.3）。

![](img/08-03.png)

图 8.3 使用自动的 sphinx-apidoc 代码文档提取方法构建的 Sphinx 目录表

您还可以通过这些新链接查看针对 `harmonic_mean` 或 `harmony` 模块的特定文档。请记住，文档是一个可浏览的图。

练习 8.1

虽然目前看起来并不多，但您的文档设置已经具备了构建相当丰富的文档的能力。您需要通过在 docs/ 目录中添加更多文本文档和在 Python 代码中添加文档字符串来付出艰苦的努力。

抽空练习为您的代码添加文档字符串，并看看 Sphinx 如何在文档中反映这些内容。将以下文档添加到您的项目中，并观察构建的 HTML 文档如何变化：

+   在 `harmony.py` 模块中添加一个模块级别的文档字符串，解释如何将其用作命令行工具。

+   在 harmonic_mean.pyx Cython 文件中的 `harmonic_mean` 函数中添加一个文档字符串，链接到一个关于谐波平均使用资源的页面。

+   在目录表之前将关于 harmony 包的介绍添加到 index.rst 文件中。

+   为想要添加或更改功能的开发者添加一个解释项目结构的 .rst 文件，并将其链接到目录表中。

除了在 .rst 文件中使用 reStructuredText，您还可以在文档字符串中使用 reStructuredText。如果您想了解如何在 reStructuredText 中实现特定功能，请查看 Sphinx 的 reStructuredText 入门指南（[`mng.bz/xMn7`](http://mng.bz/xMn7)）。在源代码中添加或更改文档字符串时，您需要重新运行 `devdocs` 或 `docs` 环境。

最后，你应该配置包版本，以便 Sphinx 和 Read the Docs 可以将特定的构建与其对应的包版本关联起来。你可以使用`importlib`模块([`docs.python.org/3/library/importlib.xhtml`](https://docs.python.org/3/library/importlib.xhtml))来检索已安装包的版本。`importlib.metadata.version`接受一个分发包的安装名称，并以字符串形式返回已安装的版本。将下一列表中的代码添加到`docs/conf.py`模块中，输入你为发布你的包所选择的名称。

列表 8.10 配置 Sphinx 以理解已安装包的版本

```
from importlib import metadata

PACKAGE_VERSION = metadata.version('pubpypack-harmony-
➥ <firstname>-<lastname>')
version = release = PACKAGE_VERSION
```

注意，Sphinx 的默认主题在文档中不会显示包版本。一些其他内置主题会显示，如果你更喜欢显示版本，你可以自定义主题；关于主题和自定义配置将在稍后详细说明。当你对文档的快速初步审查感到满意时，你可以将这些更改提交到你的项目中，并将它们推送到 GitHub。下一步是将你的文档发布到 Read the Docs。

## 8.3 将文档发布到 Read the Docs

小贴士 在继续本节之前，你必须在 Read the Docs 上创建一个账户([`readthedocs.org/accounts/signup/`](https://readthedocs.org/accounts/signup/))。你可以使用你的电子邮件或 GitHub 账户；我选择 GitHub，因为它使得导入现有的 GitHub 项目变得容易得多。

你的文档已经取得了很好的开端，但如果它只存在于你的仓库中的纯文本文件中，它还没有充分发挥其帮助用户的潜力。你不想强迫试图使用你的代码的人自己构建文档，这会分散他们的注意力。Read the Docs 是一个优秀的托管平台，它将你的 Sphinx 构建的 HTML 文档在线发布。它直接支持 Sphinx，以及一些其他文档系统，并且截至本文撰写时，它对开源项目始终免费。

为私有项目发布文档

你是否有用于组织内部使用的私有包？Read the Docs 提供了一个付费的商业级解决方案([`readthedocs.com`](https://readthedocs.com))，这对于你的组织回馈他们来说是一个很好的方式。如果你的组织更可能为你支付时间和一些私有基础设施的费用，你还可以在 Docker 容器中构建 Sphinx 文档，并使用 nginx([`nginx.org`](https://nginx.org))或 Apache HTTP 服务器([`httpd.apache.org/`](https://httpd.apache.org/))自行提供服务。这是因为 Sphinx 构建最终会将所有文档转换为静态 HTML。

在 Read the Docs 上登录后，您将到达仪表板页面。如果您之前从未使用过 Read the Docs，那里可能不会有太多内容。重要的是导入项目按钮（见图 8.4）。点击那里开始导入您的项目。

![图片](img/08-04.png)

图 8.4 Read the Docs 仪表板显示了您已导入的任何项目，并提示导入新项目。

在第一次导入页面，Read the Docs 会提示您选择要导入的仓库。您可以选择您或您所在组织拥有的任何公共仓库（见图 8.5）。通过点击添加（**+**）从列表中选择您的包仓库。如果您看不到您的仓库，请点击刷新或再次确认您的仓库在 GitHub 上是公开的。

![图片](img/08-05.png)

图 8.5 Read the Docs 可以从您的账户或您所在的任何组织的任何公共仓库导入。

当您添加仓库时，Read the Docs 会提示您输入一些项目信息。此页面已经填充了默认值，但您应该更改以下内容：

1.  将名称字段更改为与您在 Python 包索引上发布包时使用的名称匹配。这应该是类似于`pubpypack-harmony-<firstname>-<lastname>`的东西。

1.  确保默认分支字段设置为您的仓库默认分支，对于新的 GitHub 仓库通常是`main`。如果您正在默认分支之外的分支上编写文档，请暂时将此字段设置为您的文档分支，以便 Read the Docs 可以找到您的文档代码。当您准备好合并文档分支时，可以将此设置切换回`main`。

1.  选择“编辑高级项目选项”选项。

在继续之前，您的设置应该类似于图 8.6。准备好后，点击下一步。

![图片](img/08-06.png)

图 8.6 导入项目时的主要 Read the Docs 设置

下一页会提示您输入有关项目的高级设置，该页面也已填充了一些默认值。更改以下内容：

1.  如果您选择，更新描述以匹配项目 README 文件中的描述。这仅在 Read the Docs 网站上显示。

1.  确保文档类型字段设置为 Sphinx HTML。

1.  确保语言字段设置为编写文档所用的语言。

1.  确保编程语言字段设置为 Python。

1.  添加一些您选择的标签。这些标签有助于他人发现您的项目。添加一个 pubpypack 标签，这样这本书的所有读者都可以找到彼此的项目。

在继续之前，您的设置应该类似于图 8.7。准备好后，点击完成。

![图片](img/08-07.png)

图 8.7 导入项目时的高级 Read the Docs 设置

当你完成项目的导入过程后，Read the Docs 会带你到项目的页面。目前还没有太多信息；它主要反映了你刚刚输入的设置。重要的是，你可以看到“最后构建”字段显示“尚未构建”，状态徽章显示未知状态（见图 8.8）。

![图 8.8](img/08-08.png)

图 8.8 在你从 GitHub 导入仓库后，Read the Docs 项目的页面。可能还没有任何构建。

Read the Docs 已经在后台开始构建你的项目，你可以通过选择构建标签来观察。你应该会看到一个状态为触发、克隆或构建（如图 8.9 所示）的构建。定期刷新此页面；大约一分钟后，状态应该变为通过。

![图 8.9](img/08-09.png)

![图 8.9](img/08-09.png)

当构建成功完成后，点击查看文档以查看你发布的文档。URL 应该类似于 https://pubpypack-harmony-<firstname>-<lastname>.readthedocs.io/<language>/latest/。

仔细查看你新文档网站的首页。注意，你如此仔细配置的 `sphinx-apidoc` 命令提取的代码文档并不在那里。这是因为 Read the Docs 不了解你的 tox 环境——它只是在运行 `sphinx-apidoc` 之前复制了在 docs/ 目录中找到的内容。为了解决这个问题，你可以创建一些额外的配置来告诉 Read the Docs 更多关于你的项目信息。

### 8.3.1 配置 Read the Docs

你当前配置有两个缺点：

1.  Read the Docs 在构建你的文档之前不会运行你的 tox 环境或 `sphinx-apidoc` 命令，这导致了你之前观察到的缺失的代码文档（[`mng.bz/AVye`](http://mng.bz/AVye)）。

1.  Sphinx 不会像你的 tox 环境那样将你的包安装到 Python 环境中。如果你的包有任何第三方依赖项，这些依赖项也不会被安装，Sphinx 在构建文档时遇到未知包导入时可能会失败。

你必须处理这两种情况以确保后续的顺利运行。

Read the Docs 将从你项目的根目录中名为 .readthedocs.yaml 的 YAML 文件中读取配置（[`mng.bz/ZpAN`](http://mng.bz/ZpAN)）。Read the Docs 构建使用操作系统镜像，就像你之前设置的 GitHub Actions 一样。YAML 配置文件可以更改构建过程中使用的工具的版本，等等。Read the Docs 还自动找到了你的 Sphinx 文档文件，但你也可以明确配置这些文件的位置，这样 Read the Docs 以后就不会混淆了。

现在创建一个空的 .readthedocs.yaml 文件。对于你的项目，你需要添加以下内容：

+   `version`—您使用的 Read the Docs 配置架构版本。在撰写本文时，最新版本是 `2`，这是一个必填字段。

+   `sphinx.configuration`—从项目根目录到 Sphinx conf.py 文件的相对路径。

+   `formats`—要构建的输出类型列表。Sphinx 支持除了 HTML 之外的 EPUB 和 PDF 输出。如果您只想构建 HTML，请指定 `htmlzip`。

+   `build.os`—构建的操作系统。使用最新的 Ubuntu LTS 版本，在撰写本文时是 `ubuntu-20.04`。

+   `build.tools.python`—构建的 Python 版本。在撰写本文时，默认为 Python 3.7。您应该使用您的包支持的 Python 版本之一。指定类似于 `"3.10"` 的内容，包括引号；YAML 将不带引号的 `3.10` 解释为十进制数字，结果为 `3.1`。

+   `python.install[0].method`—如何为文档构建安装依赖项。Read the Docs 支持使用 pip 或 Setuptools 来安装包；您应该使用 pip，因为 Setuptools 方法是一个遗留方法，并且您已正确配置了您的包，使其可以使用 Python 的最新构建系统方法进行安装。指定 `pip`。

+   `python.install[0].path`—到包项目目录的相对路径。您的包项目与根目录相同，因此使用点字符（`.`）指定当前目录。

当您完成时，您的 Read the Docs YAML 配置文件应如下所示。

列表 8.11 一个 Read the Docs 配置文件

```
version: 2                       ❶

sphinx:
  configuration: docs/conf.py    ❷

formats:
  - htmlzip                      ❸

build:
  os: ubuntu-20.04               ❹
  tools:
    python: "3.10"               ❺

python:
  install:
    - method: pip                ❻
      path: .                    ❼
```

❶ Read the Docs 配置架构版本

❷ Sphinx 配置的位置

❸ 仅构建 HTML 输出

❹ 如何指定非默认操作系统

❺ 如何指定非默认 Python 版本—记住引号。

❻ 在构建文档之前使用 pip 安装包

❼ 在根项目目录中安装包

在此配置就绪后，您可以稍后向项目中添加依赖项，并确信 Sphinx 不会因为未知导入而失败。接下来，您需要让 Read the Docs 运行 `sphinx-apidoc` 命令。

在 Read the Docs 上运行 sphinx-apidoc

在您的 tox 环境中，您在 `sphinx-build` 和 `sphinx-autobuild` 命令之前分别添加了 `sphinx-apidoc` 命令，以便在完整构建之前提取代码文档。当您的项目在 Read the Docs 上构建时，Read the Docs 正在运行其自己的独立命令集，这些命令与您的 tox 环境无关或未意识到。您不能直接告诉 Read the Docs 改变其过程，但您可以在每次构建之前告诉 Sphinx 做些什么。

作为其基于插件的架构的一部分，Sphinx 公开了一系列“事件”（[`mng.bz/Rv4R`](http://mng.bz/Rv4R)），扩展可以通过这些事件进行交互。其中一个事件称为`builder-inited`（[`mng.bz/2rro`](http://mng.bz/2rro)），它在构建发生之前触发。Sphinx 将在构建期间调用您配置中定义的`setup`函数，在那里您可以连接到您需要监听的事件。您可以利用这个架构以及 sphinx-apidoc 的编程 API 来实现与在 tox 环境中调用`sphinx-apidoc`命令相同的行为。

注意：以下内容可能因您已在 setup.cfg 文件中添加的内容而显得重复，但我建议保留这两种配置。sphinx-apidoc 步骤的持续时间与您的项目包含的 Python 模块数量呈线性增长，因此随着时间的推移，它只会越来越慢。在本地每次构建之前运行它可能会很麻烦，尤其是当您只对文档的文本部分进行更改时。

您的程序配置 sphinx-apidoc 应在构建执行在 Read the Docs 环境中时进行。您可以通过检查`READTHEDOCS`环境变量的值来确定这一点，在 Read the Docs 构建环境中该变量的值为`"True"`。当您检测到构建正在 Read the Docs 上执行时，您可以定义您的`setup`函数以连接到 sphinx-apidoc。sphinx-apidoc 的编程 API 接受与命令行界面相同的参数，因为它暴露了一个`main`函数作为控制台脚本——类似于您为`harmony`命令创建的那个。在`docs/conf.py`模块中使用它的唯一区别是，源代码路径、输出目录和忽略文件的路径需要相对于模块而不是项目根目录。您可以使用 Python 的`os.path`模块([`docs.python.org/3/library/os.path.xhtml`](https://docs.python.org/3/library/os.path.xhtml))或较新的`pathlib`模块([`docs.python.org/3/library/pathlib.xhtml`](https://docs.python.org/3/library/pathlib.xhtml))来实现这一点。

将下一列表中的代码添加到`docs/conf.py`模块的底部。

列表 8.12 使 sphinx-apidoc 作为 Read the Docs 构建过程的一部分运行

```
if os.environ.get("READTHEDOCS") == "True":             ❶
    from pathlib import Path

    PROJECT_ROOT = Path(__file__).parent.parent         ❷
    PACKAGE_ROOT = PROJECT_ROOT / "src" / "imppkg"

    def run_apidoc(_):                                  ❸
        from sphinx.ext import apidoc                   ❹
        apidoc.main([                                   ❺
            "--force",
            "--implicit-namespaces",
            "--module-first",
            "--separate",
            "-o",
            str(PROJECT_ROOT / "docs" / "reference"),   ❻
            str(PACKAGE_ROOT),
            str(PACKAGE_ROOT / "*.c"),
            str(PACKAGE_ROOT / "*.so"),
        ])

    def setup(app):                                     ❼
        app.connect('builder-inited', run_apidoc)       ❽
```

❶ 仅在 Read the Docs 环境中运行此操作。

❷ 计算所需的项目路径

❸ 运行 sphinx-apidoc 的函数

❹ 导入 sphinx-apidoc

❺ 使用与其它地方相同的参数调用 sphinx-apidoc

❻ 路径必须是正确相对的，并且必须是字符串。

❼ 在构建过程中由 Sphinx 调用

❽ 在主要构建之前调用 run_apidoc

当您完成对`docs/conf.py`模块的更改后，您就可以提交您的更改并将它们推送到 GitHub。当这些更改到达 Read the Docs 上指定的分支时，它将触发一个新的构建。当这个构建完成后，您应该能够看到完整的文档。

注意 Read the Docs 为文档站点实施了一个有效的缓存策略。通常，您需要在浏览器中进行强制刷新才能在构建后看到新鲜内容。

在继续之前，Read the Docs 还提供了一项您应该利用的便利功能。

自动化 Read the Docs 为 GitHub 拉取请求构建

Read the Docs 可以为您打开的每个拉取请求构建文档，就像您已经设置的 GitHub Actions 工作流程一样。要添加此功能，请执行以下步骤：

1.  访问 Read the Docs 中的项目页面。

1.  点击“管理员”。

1.  点击“高级设置”。

1.  在全局设置部分的底部选择“为此项目选择构建拉取请求”选项。

1.  在页面底部点击“保存”。

下次您推送更改时，Read the Docs 将在您的拉取请求中添加一个状态，指示文档是否成功构建（如图 8.10 所示）。

![](img/08-10.png)

图 8.10 Read the Docs 在 GitHub 拉取请求上的构建状态

您可以点击 Read the Docs 拉取请求状态上的“详情”链接，查看文档的临时版本。Read the Docs 在 HTML 中添加了一个警告，表明文档不是实时版本（如图 8.11 所示）。

![](img/08-11.png)

图 8.11 Read the Docs 为拉取请求构建了一个临时的文档版本。

您现在拥有一个涵盖以下内容的文档系统：

+   由 reStructuredText 和 Sphinx 驱动的丰富内联链接和样式化的文档

+   完整的代码文档，包括类型提示，同时也支持 reStructuredText 语法

+   通过 Read the Docs 自动构建和发布

这对您和 CarCorp 的用户以及更广泛的人来说都是有价值的，但未来的价值将在于您保持文档详尽和更新的承诺。每次您更改代码时——特别是公共 API——请考虑这种更改对文档的影响，并相应地采取行动。本章的最后几节涵盖了最佳实践和一些额外的提示。如果您对文档感到兴奋，现在就可以查看；否则，您可以转到下一章，在您准备好了解更多信息时再回头来看。

## 8.4 文档最佳实践

在本章的开头，您了解了 Diátaxis 框架，该框架旨在将文档分层为用户的不同目标。一些实践超越了这一模型，几乎适用于任何情况，以确保出色的文档。

### 8.4.1 需要记录的内容

如果您将文档的彻底性视为一个范围——不包括“完全不文档化”的情况——那么一端是记录一切，另一端是仅记录公共 API。Sphinx 提供了可以自动提取代码文档的功能，即使是未文档化或私有的函数和方法，因此从技术角度来看，它支持整个范围。在决定您希望在项目中的哪个位置时，请仔细考虑您的受众。

如果您预计受众是**最终用户**，或者只想利用您的功能来完成自己的工作的人，那么记录公共 API 是最好的选择。这有两个好处：人们不会因为不影响他们的代码而感到不知所措，他们也不会倾向于依赖它。由于 Python 没有真正的私有代码，人们不可避免地会依赖实现细节，尤其是在文档中。如果您需要优先记录某些事物，首先记录用户最想知道的事情，然后逐步处理不那么紧迫的区域。

另一方面，如果您预计受众是其他开发者，他们也会维护该项目，那么您可能需要考虑记录那些难以解决、有已知限制的实现细节等。这可以帮助他们在未来更好地开发项目。他们会有不同的优先级，通常从架构的角度与代码交互，以确定项目的良好前进路径。因为好的文档有助于人们理解代码的“是什么”，而不仅仅是“为什么”，所以您有强调的义务确保项目维护者理解项目的设计和历史。

### 8.4.2 优先选择链接而非重复

除了选择在您自己的项目代码中避免文档化的区域外，避免过度文档化其他项目的代码也同样重要。在您自己的项目中保持代码更新已经相当具有挑战性，而文档化其他项目则又增加了一层复杂性。您无法控制的项目可能会随时发生变化，因此您在周一记录的行为可能在周四发生变化，而您可能几天、几周甚至几个月后才会意识到这一点。相反，考虑提及项目的一个主要功能，并链接到该功能的页面。这还有一个额外的优点，即人们可以理解文档中的高级流程，如果需要了解更多信息，他们可以跳转到详细文档。

默认情况下，Sphinx 允许你使用像`:class:`和`:ref:`这样的角色链接到特定的类、函数等，([`mng.bz/199Q`](http://mng.bz/199Q))，但这些引用只能在你的项目内部工作。幸运的是，Sphinx 提供了一个名为 intersphinx 的扩展（[`mng.bz/Poo8`](http://mng.bz/Poo8)），它允许跨其他 Sphinx 驱动的文档站点进行引用。intersphinx 的唯一要求是在构建项目文档时，任何连接到的文档站点都必须可以通过网络访问。

你可以在许多不同的 Python 项目中看到 intersphinx 在工作。例如，pytest-django ([`pytest-django.readthedocs.io`](https://pytest-django.readthedocs.io)) 对 pytest 文档 ([`docs.pytest.org`](https://docs.pytest.org)) 和 Django 文档 ([`docs.djangoproject.com`](https://docs.djangoproject.com)) 进行了交叉引用。那些项目反过来又链接到 Python 的文档 ([`docs.python.org`](https://docs.python.org))。这些相互链接的文档集确保用户始终能够直接从官方来源获取最新信息。有了结构良好的文档，这可以创造出一个几乎类似于维基百科的体验，用户可以在不同的主题之间浏览和退出。

### 8.4.3 使用一致、富有同情心的语言

文档受益于撰写论文、书籍或其他作品时的许多相同实践。时态应该一致。语法应该正确。对事物的引用应该拼写和大小写正确。任何错别字或令人困惑的段落都会给已经可能在学习材料上面临挑战的用户增加认知负担。

此外，某些语言可能会给用户带来挫败感。想象一下，有人很难理解一个概念，而且他们的代码无法正常工作。当他们访问项目的文档时，文档中提到它应该“只需几个简单步骤”就能工作，或者它“显然不适用于这个用例。”对于这个用户来说，事情并不简单或明显，看到这样的表述可能会让他们非常沮丧。始终努力坚持事实，并删除狡猾的词汇、含糊不清的表述、性别语言等等。

检查你的文档中以下单词，看看它们是否增加了价值：

+   基础

+   简单/容易

+   简单/简单地

+   明显的

+   只是

+   自动/自动化

+   魔法

+   快/慢

以下示例显示了在应用此实践前后一段文字可能的样子：

```
We created this easy API as a way to make international taxes simple.
We created an international taxes API that solves some problems other APIs
weren’t handling.

The developer can use his code to calculate how much manpower is needed.
The developer can use the code to calculate how large a workforce is needed.

This package magically tells you which stock to buy.
This package uses the Bloomberg API and machine learning to recommend a stock
with strong odds of increasing in value.
```

### 8.4.4 避免假设并创建上下文

用户通常在 Google 或其他搜索引擎进行搜索后到达文档。他们可能在没有上下文的情况下随意点击你的文档中的任何页面，甚至可能不知道他们在寻找什么。当你能的时候，尽量避免依赖其他部分或页面的上下文。如果你确实需要从另一个位置假设先前的知识，请明确提及，如果可能的话，链接到它。这将帮助用户更快地找到他们需要的信息，并在必要时进行进一步阅读，以获得对材料的深入理解。

以下示例显示了在应用此实践前后段落可能看起来如何：

```
Make sure to use BCNF when modeling your database.

Using `BCNF <https:/ /en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form>`_
will help ensure that your data model addresses some specific concerns,
listed below.
```

### 8.4.5 创建视觉兴趣和连贯结构

大量的文本墙很难吸收。如果你在 20 行段落的中间迷失或需要暂停，当你重新开始时，你也很难找到你的位置。通过添加新段落、图表等来分割信息，有助于人们找到并保持他们的方向感，减少认知负荷，使他们能够保持参与。

有些段落很难拆分——对于本书中的任何此类段落，我表示歉意——但作为一般规则，尽量将段落限制在每个段落一个专注的主题，并使用列表来列出自然适合列出的内容。使用平行结构（[`mng.bz/wyyB`](http://mng.bz/wyyB)）以便人们可以逻辑地分组短语和概念。

### 8.4.6 为文档供电

因为编写文档可能是一个高摩擦的活动，所以一些最好的文档创建工具专门改进了编写过程。它们可能使编写风格化文本的语法不那么繁琐，帮助检查你的文档是否过时，或者帮助你更有效地交叉引用内容。以下是一些可以进一步探索的快速提示：

+   如果你看到一些由 Sphinx 提供支持的文档，因为其风格或功能而喜欢，你几乎总能查看生成它的源代码。许多由 Sphinx 提供支持的网站直接链接到 GitHub 中的相关文件。你还可以查看该项目的 Sphinx 配置，看看它是否使用了任何有趣的扩展或技术，你可以在自己的项目中采用。Django 的配置（[`mng.bz/qooN`](http://mng.bz/qooN)）有很多东西需要学习，但它有很多有价值的东西你可以探索。

+   如果你更喜欢 Markdown 而不是 reStructuredText，或者你的项目需要两者，请查看 MyST 项目（[`mng.bz/N59n`](http://mng.bz/N59n)）。

+   Python 的 `doctest` 模块（[`docs.python.org/3/library/doctest.xhtml`](https://docs.python.org/3/library/doctest.xhtml)）可以测试代码示例中的 docstrings，以确保它们仍然有效。这是一种确保你的文档保持更新的好方法。

+   阅读并观察大型项目的文档结构，即使它们不是 Python 项目。Vue JavaScript 框架的文档（[`v3.vuejs.org/guide/introduction.xhtml`](https://v3.vuejs.org/guide/introduction.xhtml)）是一个很好的参考。

+   Napoleon 扩展（[`mng.bz/m22y`](http://mng.bz/m22y)）允许您使用一些替代格式来编写 docstrings，这些格式仍然可以被正确解析成结构化的文档。

+   如果您不喜欢默认的 Alabaster 主题，Sphinx 提供了其他可用的内置主题（[`mng.bz/5mmZ`](http://mng.bz/5mmZ)），并且有一个完整的 Sphinx 文档主题社区（[`sphinx-themes.org/`](https://sphinx-themes.org/)）。您还可以从头开始自定义 Sphinx 或修改现有主题以适应项目的需求。

## 摘要

+   文档对于项目的成功采用是必要的。

+   不同用户可能有不同的目标，文档应该专注于一次满足一个目标。

+   使用支持链接和交叉引用的技术来支持读者浏览文档。

+   保持文档更新是一项挑战，因此找到自动化您能做的事情的方法。将代码参考文档与代码保持紧密，并自动提取以供高级使用。

+   Sphinx 是一个可扩展的框架，用于从文本和代码文档中构建文档。

+   Read the Docs 是一个流行的公共文档平台，支持 Sphinx。

+   在写作时考虑读者；如何以最清晰、最诚实的方式表达需要表达的内容？
