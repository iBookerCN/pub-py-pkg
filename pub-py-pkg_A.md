# 附录 A. 安装 asdf 和 python-launcher

在本书中，你需要管理多个 Python 版本和虚拟环境的安装，以及它们之间的切换。本附录涵盖了安装简化这一负担的工具，你将在章节中了解更多关于这些工具的内容。

重要

本附录中涵盖的工具是我为了方便那些寻找更简单方式在 macOS 上管理环境的人而推荐的，它们也是我自己使用的工具。如果你已经非常熟悉安装基础 Python 版本和管理虚拟环境，那么你可能不需要使用它们。如果你使用的是 Windows 或 Linux，你可能需要安装额外的依赖项以使这些工具正常工作，你可能还希望或需要考虑以下的一些替代方案。为了本书的简洁性和一致性，示例将使用它们，所以请确保至少阅读本附录以最好地理解章节中的示例。最后，如果你想在没有其他工具或生态系统的情况下完成本书，你可以手动安装 Python 版本，手动创建虚拟环境，并手动激活它们。

我根据个人经验推荐的 asdf 的替代方案，按照偏好顺序如下：

1.  pyenv ([`github.com/pyenv/pyenv`](https://github.com/pyenv/pyenv)) 或 pyenv-win ([`pyenv-win.github.io/pyenv-win`](https://pyenv-win.github.io/pyenv-win)) 适用于 Windows 用户

1.  从源代码或为你的平台预构建的二进制文件直接安装 ([`www.python.org/downloads/`](https://www.python.org/downloads/))

1.  Homebrew ([`brew.sh/`](https://brew.sh/)) 或你平台官方的系统包管理器

我根据个人经验推荐的 python-launcher 和 venv 的替代方案，按照偏好顺序如下：

1.  pyenv-virtualenv ([`github.com/pyenv/pyenv-virtualenv`](https://github.com/pyenv/pyenv-virtualenv))

1.  poetry ([`python-poetry.org/`](https://python-poetry.org/))

1.  virtualenv ([`virtualenv.pypa.io/en/latest/`](https://virtualenv.pypa.io/en/latest/)) 和 virtualenvwrapper ([`mng.bz/rndy`](http://mng.bz/rndy)) 以增加管理便利性

1.  pipenv ([`github.com/pypa/pipenv`](https://github.com/pypa/pipenv))

在本书中，任何出现 `py` 命令的地方，除非另有说明，你应该将其视为需要激活你的项目虚拟环境或确保你使用与你的项目关联的 `python` 命令。

## A.1 安装 asdf

asdf ([`github.com/asdf-vm/asdf`](https://github.com/asdf-vm/asdf)) 是一个用于安装多种语言、框架和工具的版本，并在它们之间切换的工具。虽然您可以从源代码或为您的操作系统预构建的二进制文件安装 Python 的基本版本，但 asdf 可以很好地管理已安装的版本和每个目录的配置。除了 Python 之外，它还可以跨其他语言和框架，如 NodeJS、Ruby 等。

您将使用 asdf 安装多个 Python 的基本版本，然后为您的项目创建隔离的环境。您可以在 macOS、Linux 或 Windows 子系统 for Linux 上使用 asdf。

注意：以下说明提供是为了方便您在本书的上下文中停留。您还可能想查看 asdf 的官方文档以了解入门信息 ([`asdf-vm.com/guide/getting-started.xhtml`](https://asdf-vm.com/guide/getting-started.xhtml))，看看是否有任何变化。

要安装 asdf，首先确定最新的标记版本 ([`github.com/asdf-vm/asdf/tags`](https://github.com/asdf-vm/asdf/tags))。然后，将对应版本的分支克隆到 $HOME/.asdf/ 目录中。例如，如果最新版本是 `v1.2.3`，您将运行以下命令：

```
$ git clone \
    https:/ /github.com/asdf-vm/asdf.git \    ❶
    $HOME/.asdf \                             ❷
    --branch v1.2.3                           ❸
```

❶ GitHub 上的 asdf 存储库

❷ 克隆代码的目的地

❸ 要使用的代码版本

在克隆代码后，您需要在 shell 的启动过程中源代码。对于 macOS，其中默认 shell 是 zsh，请将以下行添加到 `$HOME/.zshrc`。对于 bash，请将其添加到 `$HOME/.bash_profile`：

```
if [ -f $HOME/.asdf/asdf.sh ]; then
    source $HOME/.asdf/asdf.sh
fi
```

保存您的启动文件后，打开一个新的 shell 会话。使用以下命令验证 asdf 是否正确安装：

```
$ asdf --version
```

您应该看到一个与您克隆存储库时签出的分支匹配的版本。现在您已经安装了 asdf，请使用以下命令安装 Python 插件：

```
$ asdf plugin add python
```

这将使插件立即可用。验证插件是否正常工作，并使用以下命令查看可用的 Python 版本：

```
$ asdf list all python
```

您应该会看到列出了数百个版本，包括 PyPy、Anaconda 等。向上滚动到只有编号而没有名称的版本——这些是标准的 CPython 实现版本。

您将在 Python 的三个最新次要版本上测试您的项目，因此接下来安装这些版本。例如，如果 Python 的最新版本是 `3.11.X`，您应该安装以下匹配的最新版本：

+   `3.11.X`

+   `3.10.Y`

+   `3.9.Z`

您可以使用以下命令安装这些版本，将版本替换为您想要安装的版本：

```
$ asdf install python 3.11.X
$ asdf install python 3.10.Y
$ asdf install python 3.9.Z
```

警告

macOS Big Sur 及更高版本可能会导致安装较旧版本的 Python 时出现问题。如果在尝试安装 Python 版本时遇到编译错误，可以使用以下方法修复 Python：

```
ASDF_PYTHON_PATCH_URL=\                     ❶
"https:/ /github.com/python/cpython/commit/
➥ 8ea6353.patch?full_index=1" \            ❷
asdf install python 3.11.X
```

❶ 指示 asdf 在编译 Python 代码之前应用补丁

❷ 此特定补丁修复了 macOS Big Sur 上常见的编译问题。

如果您遇到其他问题，可以始终检查 Python 插件的文档（[`github.com/danhper/asdf-python`](https://github.com/danhper/asdf-python)）。

安装您所需的 Python 版本后，您可以使用以下命令列出所有版本：

```
$ asdf list python
```

您应该看到类似以下输出的内容，具体版本可能因安装的版本而异：

```
3.11.X
3.10.Y
3.9.Z
```

最后，使用以下命令将您已安装的所有 Python 版本添加到您的`$PATH`中，适当替换版本：

```
$ asdf global python 3.11.X 3.10.Y 3.9.Z
```

这将创建一个类似以下内容的$HOME/.tool-versions 文件：

```
python 3.11.X 3.10.X 3.9.X
```

指定多个版本将使它们默认在系统中的任何位置可用，这在下一节安装 python-launcher 后将会很有用。您还可以使用项目根目录中的`asdf local python`来减少给定项目中可用的版本，以创建特定于该项目的`.tool-versions`文件。

为了验证您的配置，请启动一个新的 shell 会话并调用`python`命令。这应该会启动您传递给`asdf global python`的第一个 Python 版本的解释器，因为该版本具有最高优先级。您也应该能够从安装的任何版本中启动解释器。例如，如果您已安装 Python 3.9，您应该能够调用`python3.9`命令以获取 Python 3.9 解释器。

## A.2 安装 python-launcher

使用 asdf 单独使用不同的 Python 版本并不太难，但随着您为不同的项目创建环境，这将会变得更加困难。python-launcher ([`github.com/brettcannon/python-launcher`](https://github.com/brettcannon/python-launcher)) 是一个方便的工具，可以在正确的时间启动正确的 Python。使用 python-launcher，您可以使用单个命令`py`来调用基于您当前工作目录或虚拟环境目录存在的 Python 安装。这可以为您节省大量时间，因为您不需要不断激活和关闭虚拟环境。本书中的示例将使用 python-launcher 进行大多数操作。

警告

如果您是 Windows 用户，您不需要自己安装 python-launcher。它已经包含在 Windows 上的 Python 中（[`mng.bz/VypG`](http://mng.bz/VypG)），并且自 2012 年以来就是这样。Unix 系统基于的 python-launcher 最终可能会被纳入 Python 核心，但截至本文撰写时，尚未宣布具体计划。跨平台的统一将有利于使用 Windows 和 Unix 平台的用户。

要安装 python-launcher，您可能可以使用您平台上的系统包管理器（[`github.com/brettcannon/python-launcher#installation`](https://github.com/brettcannon/python-launcher#installation)）。

手动安装 python-launcher

如果你的平台没有提供 python-launcher 包，或者你想要更精细的控制，你可以使用 Rust 手动安装它（[`www.rust-lang.org`](https://www.rust-lang.org)）。截至本文撰写时，推荐使用以下命令安装 Rust（有关最新安装说明，请参阅“安装 Rust”，[`www.rust-lang.org/tools/install`](https://www.rust-lang.org/tools/install)）：

```
$ curl --proto '=https' --tlsv1.2 -sSf https:/ /sh.rustup.rs | sh
```

安装 Rust 后，使用 Rust 的 `cargo` 工具通过以下命令安装 python-launcher：

```
$ cargo install python-launcher
```

现在，你可以通过启动一个新的 shell 会话并使用以下命令来列出 python-launcher 所知的所有 Python 版本，以验证你的安装：

```
$ py --list
```

你应该会看到类似以下输出，具体版本可能因操作系统和安装内容的不同而有所差异：

```
3.10 │ /Users/<you>/.asdf/shims/python3.10
3.9  │ /Users/<you>/.asdf/shims/python3.9
3.8  │ /Users/<you>/.asdf/shims/python3.8
3.7  │ /Users/<you>/.asdf/shims/python3.7
2.7  │ /usr/bin/python2.7
```

注意，这些版本中大多数提到了 asdf，这是通过 `asdf global python` 命令提供的。但最后一个版本指向了其他地方——那就是系统 Python。asdf 与你的 shell 的 `$PATH` 变量交互，这就是它能够切换 `python` 命令解析位置的方式。

python-launcher 默认会使用它找到的最高可用版本的 Python。例如，如果你安装了 Python 3.10、3.9 和 3.8，python-launcher 会默认选择使用 Python 3.10。你也可以使用 python-launcher 的版本标志来控制你想要的基础 Python 版本。例如，如果你已安装 Python 3.9，你应该能够使用 `-3.9` 标志调用 `py` 命令来获取 Python 3.9 解释器。

练习 A.1

如果你使用 asdf 安装了 Python 3.10、3.9 和 3.8，并运行了 `asdf global python 3.9 3.8`，以下命令会返回哪个版本？

```
$ py -V
```

## 练习 A.1 的答案

**A.1**—3.9\. 3.10 不在 `$PATH` 中，除非使用 asdf 配置，因此 python-launcher 不会知道它，并找到 3.9 是最高版本。
