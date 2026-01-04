# 附录 B. 安装 pipx、build、tox、pre-commit 和 cookiecutter

在这本书中，您将频繁使用一些工具，并且最终您可能需要在多个项目中使用它们。本附录涵盖了这些工具的安装，您将在各章节中了解更多关于它们的内容。您可以从系统上的几乎任何位置运行安装命令。

## B.1 安装 pipx

一些工具作为 Python 包可用，但如果它们是通用性质的，您不希望在您使用它们的每个项目中都安装它们。尽管如此，您仍然应该单独安装这些工具，以免它们与不必要的其他已安装软件混合。pipx ([`github.com/pypa/pipx/`](https://github.com/pypa/pipx/)) 是一个受 JavaScript 世界 npx ([`docs.npmjs.com/cli/v8/commands/npx`](https://docs.npmjs.com/cli/v8/commands/npx)) 启发的在隔离环境中运行其他 Python 工具的管理工具。您将使用 pipx 安装一些通用工具，并且您可以使用它来安装您未来想要的“系统级”工具。

使用以下命令安装 pipx，可选地提供要安装它的所需基本 Python 版本：

```
$ py -3.10 -m pip install pipx
```

安装 pipx 以便 pipx 可以管理自身

pipx 专注于隔离工具，但自身并不隔离。您可以使用 pipx-in-pipx 项目 ([`github.com/mattsb42-meta/pipx-in-pipx`](https://github.com/mattsb42-meta/pipx-in-pipx)) 安装 pipx，这样甚至 pipx 本身也是隔离的。pipx 还将能够管理自身进行版本升级等。为此，安装`pipx-in-pipx`而不是`pipx`。文档中提到了一些尖锐的边缘；我自己还没有遇到任何实质性的问题。

安装完成后，启动一个新的 shell 会话，以确保包提供的`pipx`命令在您的`$PATH`上可用。

## B.2 安装构建工具

build ([`github.com/pypa/build`](https://github.com/pypa/build)) 是 Python 打包权威机构（PyPA）提供的一个用于构建 Python 包的工具。因为您可能最终会想用它来构建多个不同的包，所以使用 pipx 安装它将使其在任何可能需要的地方可用。您将使用`build`来构建您在本书过程中开发的 Python 包。使用以下命令安装 build：

```
$ pipx install build
```

您应该看到类似以下输出，表明`pyproject-build`应用程序已安装：

```
installed package build 0.4.0, Python 3.10.0
  These apps are now globally available
    - pyproject-build
done! ✨ 🌟 ✨
```

要验证您的配置，请运行以下命令：

```
$ pyproject-build --version
```

版本应与`pipx install`命令输出中的版本相匹配。

## B.3 安装 tox

tox ([`tox.wiki/en/latest/`](https://tox.wiki/en/latest/)) 是一个用于 Python 项目的测试和任务管理工具。使用以下命令安装 tox：

```
$ pipx install tox
```

您应该看到类似以下输出的内容：

```
installed package tox 3.23.1, Python 3.10.0
  These apps are now globally available
    - tox
    - tox-quickstart
done! ✨ 🌟 ✨
```

要验证您的配置，请运行以下命令：

```
$ tox --version
```

版本应与`pipx install`命令输出中的版本相匹配。

## B.4 安装 pre-commit

pre-commit ([`pre-commit.com`](https://pre-commit.com)) 是一个用于管理和执行 Git 仓库的 pre-commit 钩子的工具。使用以下命令安装 pre-commit：

```
$ pipx install pre-commit
```

您应该看到类似以下输出：

```
installed package pre-commit 2.17.0, Python 3.10.0
  These apps are now globally available
    - pre-commit
    - pre-commit-validate-config
    - pre-commit-validate-manifest
done! ✨ 🌟 ✨
```

要验证您的配置，请运行以下命令：

```
$ pre-commit --version
```

版本应与 `pipx install` 命令输出中的版本匹配。

## B.5 安装 cookiecutter

cookiecutter ([`cookiecutter.readthedocs.io`](https://cookiecutter.readthedocs.io)) 是一个从项目模板创建项目的工具。使用以下命令安装 cookiecutter：

```
installed package cookiecutter 1.7.3, Python 3.10.0
  These apps are now globally available
    - cookiecutter
done! ✨ 🌟 ✨
```

要验证您的配置，请运行以下命令：

```
$ cookiecutter --version
```

版本应与 `pipx install` 命令输出中的版本匹配。
