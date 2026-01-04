# 6 自动化代码质量工具

本章涵盖

+   使用静态分析工具在开发早期阶段发现常见问题

+   自动化依赖和命令管理以提升代码质量工具

+   在代码提交时强制执行标准

随着你继续向各种汽车制造商推广你的工具，你开始感觉到你需要一些帮助。你需要雇佣另一位开发者来承担大部分的开发工作，这样你才能继续发展业务。你也意识到你需要找到一种方法，有效地但快速地让新伙伴加入，以便他们可以从第一天开始就变得高效。看看你最新编写的代码，你会发现它将受益于一些基本的质量标准和约定，以便继续为 CarCorp 和你的未来更多客户创造价值。

如果你注意到了上一章的内容，你可能想知道你可以自动化多少代码质量工具，而不是全部手动完成。审查代码的质量和格式问题会分散你试图交付的核心价值，并且它可能会在开发者之间造成紧张关系，尤其是当意见不同时。在最坏的情况下，关于不重要细节的争论可能会导致你在感知盲视的状态下忽视更紧迫的性能或安全问题（参见 Steven B. Most 的“如何不被看到：相似性和选择性忽视对持续注意盲的贡献”，[`doi.org/10.1111/1467-9280.00303`](https://doi.org/10.1111/1467-9280.00303)）。对于不直接为你的工作创造有影响的结果的事情，对所有人来说，让机器做繁琐的工作，并达成一致，认为一致性比完美更重要，通常是更好的选择。在本章中，你将了解拥有一系列代码质量工具的价值，以及如何有效地将它们集成到你的包中。

重要提示：你可以使用代码伴侣（[`mng.bz/69A5`](http://mng.bz/69A5)）来检查本章中的练习。

## 6.1 tox 环境的真正力量

tox 不仅仅是一个测试工具。在本章的整个过程中，你将使用 tox 来管理几个不同的代码质量工具。

在上一章中，你学习了如何使用 `envlist` 键和 `[testenv]` 部分来配置 tox 创建和运行的多个环境列表。`envlist` 的值定义了当你运行 `tox` 命令而不指定特定环境时应默认运行的 tox 环境，而 `[testenv]` 部分定义了这些环境的默认配置。当你运行 `tox` 命令时，默认使用 `envlist` 中的环境。这些环境对于你将最常检查的事情非常有用——通常，是单元测试。如果你在谨慎开发和重构方面非常勤奋，你几乎会在每次更改后运行你的测试。由于它们的速度和使用频率，这些测试环境作为默认环境非常有意义。

你也看到了，你可以使用 `-e` 参数来指定一个单独的环境。除了 `envlist` 中的环境之外，你还可以为除了测试之外的任务配置任意环境：你可以创建一个用于构建你的项目文档、格式化代码等的环境。这些活动并不总是像单元测试那样快，而且它们也不是你在每次更改后都需要验证的事情。将它们添加到默认环境列表中可能会在尝试快速开发时减慢你的反馈周期。

你需要一个可以以统一方式配置的方法，使你能够在尽可能低的周转时间内管理你所有的不同维护活动。再次证明，tox 在这个方面是一个无价的工具。如果你还没有认识到 tox 在自动化方面的力量，以下章节将展示它可以为你节省多少时间。

### 6.1.1 创建非默认的 tox 环境

在上一章中，你在 setup.cfg 文件中添加了一个 `[testenv]` 部分，其中包含了要安装的依赖项和要运行的命令。这些是创建任何环境的基本成分。默认情况下，`[testenv]` 部分用于 `envlist` 中指定的任何环境，但你也可以为具有自己部分的特定环境进行配置。

当配置一个你不想默认运行的 tox 环境时，你需要在 setup.cfg 文件中添加一个名为 `[testenv:<name>]` 的部分，其中 `name` 是你想要的环境名称。当你运行 `tox -e <name>` 时，tox 使用该环境的 `[testenv:<name>]` 部分。此环境接受与 `[testenv]` 相同的所有选项，包括 `deps` 和 `commands` 键。你还可以为 `envlist` 中的环境提供显式的配置；在这种情况下，tox 使用 `[testenv]` 部分作为配置的基础，通过在 `[testenv:<name>]` 中找到的任何键添加到或覆盖基本配置（见图 6.1）。

练习 6.1

添加一个新的名为 `get_my_ip` 的 tox 环境，该环境执行以下操作：

1.  安装 `requests` 包作为依赖项

1.  执行一个使用 requests 获取 tox 运行所在机器的 IP 地址并打印出来的命令

你可以使用`requests.get("https:/ /canhazip.com").text`来获取 IP 地址，并且你可以使用`python -c "# some python code here"`来作为命令运行 Python 代码。当你完成时，命令`tox -e get_my_ip`应该会打印出你的 IP 地址。

![图 6.1](img/06-01.png)

图 6.1 tox 环境可以通过默认和显式配置部分以分层方式配置。

现在，你可以运行`tox`命令来使用`envlist`中列出的环境，它使用`[testenv]`部分进行配置。你也可以运行`tox -e get_my_ip`来使用`get_my_ip`环境，它使用`[testenv:get_my_ip]`部分进行配置。

你可能已经注意到，即使`get_my_ip`环境不需要你的包来执行其活动，它仍然会安装你的包。在未来，你也可能需要管理几个需要相同基础依赖集但每个需要不同附加依赖的环境。tox 为这些情况提供了一些额外的配置选项。

### 6.1.2 在 tox 环境中管理依赖关系

与单元测试执行你的真实代码并需要在环境中安装以运行不同，你进行的某些维护活动超越了代码，并且不需要安装即可成功运行。想象一下，你的维护活动之一是生成变更日志或打印有关项目的某些诊断统计信息。这些活动可能根本不依赖于你的包代码，因此安装包只会妨碍任务的完成。在这些情况下，你可以跳过将你的包安装到相关的 tox 环境中。

当你想要在给定的 tox 环境中跳过安装步骤时，你必须将`skip_install`键添加到该环境的配置部分，并设置值为`True`。你仍然可以安装该环境活动所需的任何额外依赖项，但你的包不会安装到环境中。这提供了速度提升，并且也清楚地表明哪些活动依赖于或不需要安装你的包。

虽然`skip_install`主要是关于减少已安装的依赖项，但你可能也想要在某些环境中安装额外的依赖项，而不污染其他环境。想象一下，你的维护活动之一使用一个工具来验证你的导入语句是否全部有效。用于分析导入的环境应该安装你的包，以便它可以验证导入它的代码。该环境还需要安装分析工具的包。如果你想让工具检查你的测试，它还需要安装你在测试中导入的任何包。你如何在不重复自己的情况下完成这项任务？你将使用一个特殊的 tox 语法，允许你引用其他配置部分和键。

注意：你可以在 tox 文档中找到完整的配置规范（[`tox.wiki/en/latest/config.xhtml`](https://tox.wiki/en/latest/config.xhtml)）。

假设导入分析工具在一个名为 `shipyard`（船坞是检查导入的地方）的包中。你可以配置 tox 来安装你的包和测试中导入的其他包，但这会导致随着项目增长而出现大量的重复。注意在列表 6.1 中显示的环境的依赖项列表中 `pytest` 和 `requests` 的重复。在具有许多依赖项的大项目中，这种重复可能会增长，导致你“以防万一”将任何新的依赖项添加到每个环境中，因为这样做比确定需要依赖项来运行的具体环境要容易。

列表 6.1 具有相当多重复的依赖项的简单配置

```
[testenv]
deps =
    pytest                  ❶
    pytest-cov              ❷
    requests                ❸
commands =
    pytest {posargs}

[testenv:check-imports]
deps =
    pytest                  ❹
    requests
    shipyard                ❺
commands =
    python -m shipyard verify
```

❶ 这是在测试中导入的。

❷ 这没有导入，因此不需要安装来检查导入。

❸ 你可能在代码的各个部分有额外的导入依赖项。

❹ 在简单的配置中，你最终会重复依赖项。

❺ 这仅适用于检查导入的环境。

而不是在每个环境中列举所有依赖项，你可以使用 tox 提取并给依赖项的子集命名。这减少了重复并集中了依赖项列表，使得每次更新依赖项列表时，每个环境更有可能接收到它需要的所有依赖项。要使用 tox 从另一个章节引用配置，你指定完整的章节名称——包括方括号——后跟键名，所有这些都放在大括号中（见图 6.2）。

![](img/06-02.png)

图 6.2 从 setup.cfg 中的另一个章节引用配置键的 tox 语法

你可以从 `testenv` 环境在 `testenv:check-imports` 环境中引用依赖项列表，这将安装检查代码和测试中导入所需的所有必要依赖项。但这也将安装 `pytest-cov` 包，它没有被导入任何地方，因此有点浪费。为了最大限度地提高你安装的效率，你可以将所需的最小依赖项集分离到自己的命名章节中，并在其他地方引用它。列表 6.2 展示了如何通过提取 `[testimports]` 章节来更新配置。

新的章节包含一个名为 `deps` 的键，其中列出了依赖项，就像之前的章节一样。它只列出了所有其他环境中需要的依赖项。然后，每个章节都使用 `{[testimports]deps}` 引用来引用新章节的依赖项。这使得每个环境需要 `pytest` 和 `requests`，以及每个环境需要额外的、独特的依赖项变得清晰。

列表 6.2 提取和引用命名配置以减少重复

```
[testimports]               ❶
deps =
    pytest
    requests

[testenv]
deps =
    {[testimports]deps}     ❷
    pytest-cov              ❸
commands =
    pytest {posargs}

[testenv:check-imports]
deps =
    {[testimports]deps}     ❹
    shipyard
commands =
    python -m shipyard verify
```

❶ 本节列出了在测试中导入的包。

❷ 此环境依赖于在 `testimports` 中列出的相同事项。

❸ 此环境还进一步扩展了依赖项列表。

❹ 从 `testimports` 获取的列表可以在许多地方重用。

此配置比简单方法多几行，但这并不总是正确的。如果你的测试导入了大量包，它们只会在 `[testimports]` 部分列出，其他部分不需要更改。随着你的包随着时间的推移变得更加复杂，你将继续获得节省。

练习 6.2

给定以下配置，以下哪些是正确的？

```
[tox:tox]
envlist = py39,py310
isolated_build = True
[testimports]
deps =
    pytest
    requests

[testenv]
deps =
    {[testimports]deps}
    pytest-cov
commands =
    pytest {posargs}

[testenv:myenv]
skip_install = True
deps =
    requests
commands =
    python -c "print(requests.get('https:/ /canhazip.com').text)"

[testenv:check-imports]
deps =
    {[testimports]deps}
    shipyard
commands =
    python -m shipyard verify
```

A) 运行 `tox` 命令使用两个环境。

B) 运行 `tox` 命令使用三个环境。

C) 运行 `tox` 命令使用四个环境。

D) `py39` 环境已安装了 `requests` 包。

E) `myenv` 环境已安装了 `requests` 包。

F) `check-imports` 环境已安装了 `requests` 包。

G) `myenv` 环境是唯一一个跳过安装你的包的环境。

H) 将包添加到 `[testimports]deps` 影响三个环境。

I) 将包添加到 `[testimports]deps` 影响四个环境。

现在你已经掌握了在几个 `tox` 环境中管理依赖项的方法，你就可以深入挖掘它用于代码质量任务的应用了。

## 6.2 分析类型安全

Python 是一种 *动态类型语言*——对象的类型在运行时评估，因此对象可能对于预期的操作是错误的类型。此外，Python 有 *鸭子类型*。如果一个对象“看起来像鸭子，叫起来像鸭子，那么它就是鸭子”——也就是说，如果一个对象可以成功执行预期的操作，那么它可以被视为作者意图的操作类型。这种灵活性使得 Python 成为当今最具生产力的语言之一。类型系统大部分时间都不会妨碍你，让你可以专注于快速完成的事情。考虑以下函数，该函数如果传入的参数太长则返回 `True`：

```
def too_long(some_list):
    return len(some_list) > 100
```

此函数的作者可能希望调用者传入一个列表，但该函数在没有错误的情况下也可以在集合、字典、字符串等上正常工作。实际上，任何定义了 `__len__` 方法的对象都可以在调用 `too_long` 时传入而不会出错。

这种灵活性也带来了挑战。随着代码库的扩展，越来越有可能有人在某个地方以不期望的数据类型调用函数、方法或初始化器。在最坏的情况下，这可能在编写时工作，但后来当你以不再适应意外用例的方式更新被调用的代码时，可能会出错。当你创建一个希望其他人使用的包时，他们对向后兼容性的期望就更加重要了。

类型提示，首次在 2014 年提出，并于 Python 3.5 中添加（[`www.python.org/dev/peps/pep-0484/`](https://www.python.org/dev/peps/pep-0484/)），为函数、方法等签名中的类型提供了更强烈建议的方式。有了这些提示，阅读代码库并尝试使用函数的人可以轻松地看到函数作者对其使用的期望。此外，IDE 等工具通常使用这些提示来向用户建议他们可能错误地使用了函数，当使用的类型与提供的类型提示不一致时。您的新同事将从类型提示和类型检查中受益匪浅，尤其是在他们熟悉项目早期。

`too_long`的一个更安全的版本可能明确地将输入参数定义为列表，如下所示：

```
def too_long(some_list: list) -> bool:
    return len(some_list) > 100
```

或者，如果作者意识到他们确实希望函数对定义了`__len__`方法的任何对象都可用，他们可能会选择指定任何`Sized`类型的输入参数都足够，如下所示：

```
from typing import Sized

def too_long(some_object: Sized) -> bool:
    return len(some_object) > 100
```

然后集合、字典和字符串将被接受，但整数或浮点数这样的标量值则不行。类型检查工具可以找到调用不匹配调用函数类型提示的情况，并向开发者显示错误以修复调用。

这类*静态分析*，或者不需要执行您的代码的分析，是有帮助的，因为您可以在开发过程中快速频繁地运行它们。它们也可以集成到您的持续集成管道中，您将在第七章中了解更多关于持续集成的内容。

Python 代码质量权威机构

代码质量，特别是无需运行代码即可进行检查的静态分析工具，是一个快速增长的领域。Python 代码质量权威机构（PyCQA）([`pycqa.org`](https://pycqa.org)）采用并维护该领域的项目，以确保它们随着 Python 和其他生态系统领域的演变而保持更新。本章中建议的一些工具由 PyCQA 维护。

要检查您的代码的类型提示，您将使用`mypy`包。

### 6.2.1 为类型检查创建 tox 环境

mypy ([`github.com/python/mypy`](https://github.com/python/mypy)) 是可用于验证代码库中类型安全性的多种静态分析工具之一。mypy 可以在没有类型提示的 Python 代码中检测到常见错误，并验证所有调用是否与您或您的任何依赖项添加的类型提示一致。这使得将其添加到现有代码库中的体验更加流畅，因为您可以通过增量添加和检查类型提示来使代码更安全，而不是一次性尝试更新它。

首先，在`setup.cfg`文件中添加一个名为`typecheck`的新 tox 环境部分。此环境需要安装以下内容：

+   您的包，这样您的代码导入可以被正确地跟踪

+   `pytest`包，以便在测试中正确导入

+   `mypy`包，以便你可以用它来检查类型安全

+   `types-termcolor`包，以便 mypy 能更好地验证你对`termcolor`包的使用

配置环境以运行以下命令：

```
mypy --ignore-missing-imports {posargs:src test}
```

这告诉 mypy 尽可能多地跟随导入，忽略它无法分析类型的导入。mypy 默认分析 src/和 test/目录中的所有代码，但如果你想检查项目的一部分，你可以将特定文件作为位置参数传递给`tox`命令。回想一下，你可以使用 tox 的`-e`标志后跟一个 tox 环境名称来仅运行该环境。现在使用以下命令运行环境：

```
$ tox -e typecheck
```

命令输出的末尾你应该看到以下类似的内容：

```
typecheck run-test: commands[0] | mypy --ignore-missing-imports src test
Success: no issues found in 4 source files
_________________________ summary _________________________
  typecheck: commands succeeded
  congratulations :)
```

这确认了你的代码在类型方面目前是安全的。从测试驱动开发的角度来看，你处于“绿色”状态，你可以用它来重构你的代码。

练习 6.3

`src/imppkg/harmony.py`模块中的`main`函数有点长，处理了多个问题，如下所示：

+   将命令行输入解析为浮点数列表

+   如果可能，计算调和平均值，否则默认为`0.0`

+   格式化并打印输出

目前，也没有合适的时机进行类型检查，因为`main`函数不接受任何参数也不返回任何值。将`main`函数的主体拆分为三个具有以下签名的辅助函数：

```
def _parse_nums(inputs: str) -> list[float]:
    ...

def _calculate_results(nums: list[float]) -> float:
    ...

def _format_output(result: float) -> str:
    ...
```

然后`main`函数应该使用这三个函数并打印最终结果。你可以使用`termcolor.colored`而不是`termcolor.cprint`来获取格式化文本作为字符串，而不打印它。

完成后，`typecheck`环境仍然应该成功运行。你的单元测试应该保持不变并继续通过。完成后，更改一些类型提示以相互矛盾，并重新运行类型检查以查看其响应；mypy 应该为每个类型矛盾引发错误。

现在你已经让 mypy 工作，你将配置它以获得额外的生产力。

### 6.2.2 配置 mypy

你可以通过在`setup.cfg`文件中添加一个`[mypy]`部分来配置 mypy。mypy 配置文档([`mng.bz/096E`](http://mng.bz/096E))涵盖了广泛的可用配置选项。以下是一些最重要的选项：

+   `python_version`—将此设置为你的包支持的最低 Python 版本。例如，如果你想支持 Python 3.8、3.9 和 3.10，则将其设置为`3.8`。

+   `warn_unused_configs`—将此设置为`True`，以便 mypy 在添加了没有效果的其它配置部分时提醒你。

+   `show_error_context`—将此设置为`True`，以便 mypy 显示它发现问题的代码周围的代码；这有助于在不反复在命令行和文件之间切换的情况下理解问题。

+   `pretty`—将此设置为 `True` 以使 mypy 输出更多易于阅读的错误信息。特别是，mypy 会显示你代码中错误发生的列，这可以帮助你更快地识别出现的问题。

+   `namespace_packages`—将此设置为 `True` 以使 mypy 能够找到更广泛的潜在包配置——即，它找到 PEP 420 中定义的隐式命名空间包（[`www.python.org/dev/peps/pep-0420/`](https://www.python.org/dev/peps/pep-0420/)）。随着你安装更多可能成为隐式命名空间包的包，这为你的类型检查配置提供了未来保障。

+   `check_untyped_defs`—默认情况下，mypy 只会检查你明确添加了类型注解的项的类型。它可能会错过你忘记添加类型注解并错误使用函数的情况。将此设置为 `True` 以使 mypy 在尽可能多的地方检查类型一致性。

将这些键添加到你的 setup.cfg 文件中的 `[mypy]` 部分。

类型安全案例研究

`urllib3` 包是一个广泛使用的 Python 包；GitHub 的依赖关系图表明，超过 5,000 个其他包依赖于它 ([`mng.bz/K0xg`](http://mng.bz/K0xg))。`urllib3` 团队努力在尽可能广泛和严格的项目中引入类型注解，而不破坏其消费者的代码。他们发现添加类型注解揭示了他们广泛的测试覆盖范围没有发现的错误和设计缺陷。关于他们在野外大型项目中能够识别的不同类型的改进，请参阅 [`mng.bz/82Ez`](http://mng.bz/82Ez)。

到目前为止，你已经设置好了捕捉你包中出现的任何类型相关问题的功能。你还可以帮助使用你包的人确保他们使用正确的类型。为此，在 src/imppkg/ 目录中创建一个空的 py.typed 文件。当这个文件存在于一个项目安装的包的内容中时，它会告诉 mypy 检查该包代码的使用情况，以查找类型相关问题。这扩展了你为任何在其应用程序中使用你工作的人添加的类型安全性。

注意：由于你在第四章中添加到 MANIFEST.in 文件的 `graft` 指令，py.typed 文件将自动包含在你的包中。

接下来，你将创建一个 tox 环境，以自动检查和更新你代码的格式。

替代类型检查器

mypy，最初在 Dropbox 开发，是最广泛使用的类型检查工具之一，但还有许多其他工具。如果你想进一步探索这个领域，可以查看这些各自有相应公司支持的类型检查器：

+   来自 Microsoft 的 pyright ([`github.com/Microsoft/pyright`](https://github.com/Microsoft/pyright))

+   来自 Facebook 的 pyre ([`github.com/facebook/pyre-check`](https://github.com/facebook/pyre-check))

+   来自 Google 的 pytype ([`google.github.io/pytype/`](https://google.github.io/pytype/))

## 6.3 为代码格式化创建 tox 环境

代码被阅读的次数远多于被编写的次数，因此代码应该是*可读的*。通常，一个开发者认为可读的代码并不一定与另一个开发者认为的可读性一致。这可能导致在审查过程中浪费时间讨论缩进级别、换行位置、是否使用单引号或双引号等问题。尽管在某些情况下，给定代码的可读性可能是相当客观的，但即使在这种情况下，你也会在编写代码时浪费时间记住以这种方式格式化代码。PEP 8（[`www.python.org/dev/peps/pep-0008/`](https://www.python.org/dev/peps/pep-0008/））为 Python 代码定义了一个风格指南。大多数 Python 代码格式化工具都遵循 PEP 8 中提出的建议，但 PEP 8 并不涵盖 Python 开发者需要做出的所有格式化决策。每个格式化器都引入了自己的附加规则，其中一些可能难以记住并手动处理。

为了减轻这些压力，让自动化过程为你进行格式化。许多开发者使用他们的集成开发环境（IDE）来执行此任务。一些开发者甚至让 IDE 在每次保存文件时自动格式化他们的代码，从而在正在工作的代码上形成一个更紧密的循环。不同的 IDE 之间或使用相同 IDE 但设置不同偏好的两个开发者之间，格式化风格可能不同。使用一致的格式化风格可以确保你的团队的拉取请求不会因为哪个开发者最近更新了代码而不断地包括来回重新格式化代码。

`black` 包（[https://black.readthedocs.io/en/stable/](https://black.readthedocs.io/en/stable/））旨在以很少的配置选项对 Python 代码进行统一格式化，以便在格式化后，绝大多数 Python 项目代码都是可读的。它可以自动更新不符合风格的代码，使整个代码库和新代码的重新格式化变得快速。`black` 还更喜欢在更改时产生短差异的代码，例如在多行列表或字典中始终使用尾随逗号。考虑以下将字符串列表赋值给变量的代码：

```
a = [
    "one",
    "two",
    "three"   ❶
]
```

❶ 最后一个项目没有包含尾随逗号。

因为这段代码在列表的最后一个项目后没有使用尾随逗号，向列表中添加第四个字符串会导致以下差异：

```
--- before.py    ...
+++ after.py    ...
@@ -1,5 +1,6 @@
 a = [
     "one",
     "two",
-    "three"     ❶
+    "three",    ❷
+    "four"      ❸
 ]
```

❶ 因为添加了逗号，这一行显示为已删除。

❷ 添加的行包含了逗号。

❸ 包含新字符串的新行显示为已添加。

注意到差异显示删除了一行并添加了两行，尽管变化的本质是向列表中添加一个新项目。`black` 倾向于使用尾随逗号，以便差异更忠实地反映这一点。现在考虑在第三个列表项之后包含尾随逗号的情况。当添加带有自己尾随逗号的第四个项目时，差异将看起来像这样：

```
--- before.py    ...
+++ after.py    ...
@@ -2,4 +2,5 @@
     "one",
     "two",
     "three",   ❶
+    "four",    ❷
 ]
```

❶ 如果存在现有的尾随逗号，则此行保持不变。

❷ 只有新的字符串显示为已添加。

由于代码的标点符号没有改变，diff 现在变得更简单。在修改代码时，这些小的简化可以大大简化团队的审查工作。

`black` 包最好的特性之一是，默认情况下，它确保格式化前后的代码具有相同的*抽象语法树* ([https://docs.python.org/3/library/ast.xhtml](https://docs.python.org/3/library/ast.xhtml))。也就是说，格式化前后的代码在功能上保持等效。你可以有很高的信心，`black` 所做的更改完全是功能性的。

练习 6.4

在你的 setup.cfg 文件中，配置一个新的 tox 环境，称为`format`，用于检查和格式化你的代码。此环境有一个依赖项——`black`包。环境应运行一个命令`black`，使用以下默认选项，并使用你之前学到的 tox 的`posargs`语法：

+   `--check`—检查代码的格式，而不实际更改格式

+   `--diff`—输出`black`格式化代码时所做的更改

+   `src test`—需要检查格式的代码区域

当你完成时，你应该能够运行`tox -e format`来检查你的包代码的格式，并运行`tox -e format src test`来重新格式化代码。运行检查以确定`black`是否发现任何可以更改你的代码格式的机会。如果发现了，请使用该环境自动进行更改。

### 6.3.1 配置 black

你可以使用新创建的`[tool.black]`部分中的 pyproject.toml 文件来配置`black`包。请注意，`black`不支持使用 setup.cfg 文件。如本章前面所述，`black`的配置选项非常少 ([`mng.bz/9V5q`](http://mng.bz/9V5q))。最值得注意的是以下两点：

+   `line-length`—允许的最大行长度，默认为`80`。如果行长度超过这个值，则尽可能将行重新格式化，使其跨越两个或更多行。

+   `target-version`—你的代码应与之兼容的 Python 版本列表。这阻止`black`使用对于你支持的 Python 版本来说太新的语法。

你应该将`line-length`设置为大多数代码中最易读的长度。例如，我更喜欢使用 100 或 120 的行长度，因为 80 的长度在大项目中会导致很多多行换行，而在这些项目中，使用了更长、更具描述性的变量和方法名。

为了保持一致性，`target-version`列表应与您支持的 Python 版本列表相匹配。在第五章中，你指定了一个包含至少两个 Python 版本的`envlist`。这些相同的 Python 版本也应反映在你的`black`配置中。例如，如果你需要支持 Python 3.8 和 3.9，你的`black`配置可能看起来如下：

```
[tool.black]
line-length = 120
target-version = ["py38", "py39"]
```

再次运行`format`环境，使用这个新的配置来查看`black`是否应该使用新配置重新格式化任何内容，如果是，则重新格式化代码。

最后，您可以通过跳过包安装步骤来加快`format`环境。因为`black`对您的代码进行静态检查，并不基于`import`语句或其他关于代码功能的知识执行任何工作，所以您可以在 tox 环境中避免安装包。在您之前创建的`[testenv:format]`部分中添加 tox 的`skip_install`键，并将其值设置为`True`以跳过包安装。

替代代码格式化工具

`black`正迅速成为最受欢迎的格式化工具之一，并且已被 Python 软件基金会采用以进行进一步开发。尽管如此，它的主观性和缺乏可配置性并不适合每个人。如果您想进一步探索，请查看这些其他流行的格式化工具：

+   autopep8 ([`github.com/hhatto/autopep8`](https://github.com/hhatto/autopep8))

+   yapf ([`github.com/google/yapf`](https://github.com/google/yapf))，来自谷歌

现在您可以使用单个命令保持代码的一致格式。在下一节中，您将学习如何配置对代码中常见错误的自动检查。

## 6.4 创建用于 linting 的 tox 环境

Python 中的一些错误和多余的代码非常常见。那些可以通过其抽象语法树或其他静态分析检测到的错误可以自动扫描。考虑以下使用空字典作为输入参数默认值的函数，该值在函数体中被更新：

```
def remove_params(
        param_names: list[str],
        all_params: dict = {"default_key": 
➥ "default_value"}                        ❶
) -> dict:
    for param in param_names:
        all_params.pop(param)              ❷
    return all_params
```

❶ 如果未提供，则使用默认字典

❷ 无论提供与否，字典都会被更新并返回。

这可能看起来无害，但结果是可变默认参数值是危险的。可变默认参数值在模块导入时初始化一次，并在整个 Python 进程期间保持不变。这意味着您可以调用一次`remove_params(["default_key"])`，从默认字典参数中删除`"default_key"`键。但随后的`remove_params`函数调用将因`KeyError`而失败，因为默认参数不会重新初始化，且`"default_key"`键已经被从字典中删除。

就像代码格式化一样，在 IDE 中检查这类常见问题通常是默认行为，但根据你的 IDE，如果它们目前没有导致运行时异常或测试失败，可能会很容易忽略错误或警告。为了确保这些情况不会被人忽视，你可以在 tox 设置中集成一个进行此类扫描的工具——通常称为 *linting*。Linting 可以保持你的项目没有未使用的代码，例如未使用的导入。Linting 还可以识别那些可能不会立即引起错误或异常，但可能在以后以难以识别的方式引起，比如在长字典中使用重复键。

flake8 包 ([`flake8.pycqa.org/en/latest/`](https://flake8.pycqa.org/en/latest/)) 是 PyCQA 维护的另一个项目，它将几个较小的代码质量工具组合成一个命令行界面。flake8 因其提供强大的覆盖范围且管理起来不繁琐而受到赞誉。flake8 结合了以下工具的力量：

+   pyflakes ([`github.com/PyCQA/pyflakes`](https://github.com/PyCQA/pyflakes))

+   pycodestyle ([`github.com/PyCQA/pycodestyle`](https://github.com/PyCQA/pycodestyle))

+   mccabe ([`github.com/PyCQA/mccabe`](https://github.com/PyCQA/mccabe))

小贴士：`mccabe` 包测量代码复杂度。对我来说，自动化代码复杂度阈值在最好情况下也很棘手。当我确实想测量复杂度时，我喜欢使用 radon ([`radon.readthedocs.io/en/latest/`](https://radon.readthedocs.io/en/latest/))，因为它除了 McCabe 指标外，还测量了更广泛的指标。尽管 flake8 包含它，但你不需要处理 mccabe，除非你想要这样做。

flake8 也构建为基于插件的架构，社区提供了许多对代码行为的扩展。例如，flake8-bugbear ([`github.com/PyCQA/flake8-bugbear`](https://github.com/PyCQA/flake8-bugbear)) 捕获了一些 flake8 默认不捕获的常见问题，例如使用可变默认参数（参见“可变默认参数”，*Real Python*，[`mng.bz/jA28`](http://mng.bz/jA28)）。只要安装了 flake8-bugbear，flake8 就会使用 flake8-bugbear 的功能。flake8 和其扩展一起发现了许多常见问题，并以可操作的形式列出。flake8 识别的每个问题都会打印以下信息：

+   找到错误的文件名

+   问题出现的文件中的行号和列号

+   问题错误代码

+   一个指示出了什么问题的消息，通常提供足够的信息以进行纠正操作

练习 6.5

在你的 setup.cfg 文件中，为你的项目代码配置一个新的 tox 环境，称为`lint`，用于代码风格检查。此环境有两个依赖项——`flake8`和`flake8-bugbear`包。该环境应运行一个命令`flake8`，使用你之前学到的 tox 的`posargs`语法，以下为默认选项：`src test`。这将指示 flake8 要检查哪些代码区域。

当你完成时，你应该能够运行`tox -e lint`来对你的包代码进行代码风格检查。运行检查以确定 flake8 是否发现了你的代码中的任何问题。如果你看到与行长度相关的问题，在修复之前继续到下一节。修复 flake8 识别出的任何其他问题。

### 6.4.1 配置 flake8

你可以使用 setup.cfg 文件中的新`[flake8]`部分来配置 flake8。flake8 的主要配置选项（[`mng.bz/WMxl`](http://mng.bz/WMxl)）包括对它执行的一些检查进行微调，以及完全忽略一些检查。你应该从运行所有检查并学习其中哪些对你来说没有价值开始。

目前，首先确保 flake8 配置为允许与`black`设置相同的最大行长度。`black`的选项是`line-length`，而 flake8 的选项是`max-line-length`。一旦你配置了行长度，再次运行 flake8 并确保它没有发现任何剩余的问题。

其他代码风格检查工具

你可能会发现 flake8 正好适合你的需求，但它可以稍作扩展以满足你的需求。如果你在寻找更加强大、不那么干扰你的工具，或者只是想尝试不同的工具，你可以查看以下代码风格检查工具：

+   pylint ([`github.com/PyCQA/pylint/`](https://github.com/PyCQA/pylint/))

+   prospector ([`github.com/PyCQA/prospector`](https://github.com/PyCQA/prospector))

+   bandit ([`github.com/PyCQA/bandit`](https://github.com/PyCQA/bandit))，它专注于安全性

+   vulture ([`github.com/jendrikseipp/vulture`](https://github.com/jendrikseipp/vulture))，它专注于清理未使用的代码

你也可以单独使用 pyflakes、pycodestyle 或 mccabe。

通过在单元测试中增加代码风格检查，你可以开发出高度自信的代码，确保你的代码按照预期运行，而不会出现任何潜伏的问题等待在后续阶段跳出来。

如果你已经到达这里，你已经成功配置了 tox 环境来检查代码的类型、格式和代码风格。尽管你已经放置了一些重要的配置，为你提供了一个执行静态分析的一致方式，但你可能会发现定期运行这些检查仍然很繁琐。每次对你的代码进行更改时，你都需要运行以下命令来完全执行你构建的所有检查：

+   使用`tox`来测试代码

+   使用`tox -e typecheck`来检查代码的类型

+   使用`tox -e format`和有时使用`tox -e format src test`来格式化代码

+   使用`tox -e lint`来检查代码中的常见错误

你可以通过使用以下命令之类的命令并行运行所有命令来加快这个过程：

```
$ tox -p -e py39,py310,typecheck,format,lint
```

但即使这样也可能很繁琐，你有时可能还是会忘记一个步骤。持续集成实践通过在每个更改上运行重要检查来帮助解决这些差距。当你准备好时，继续到下一章。

## 练习答案

**6.1**

```
[testenv:get_my_ip]
deps =
  requests
commands =
  python -c "import requests; print(requests.get('https:/ /canhazip.com').text)"
```

**6.2**—答案：A, D, E, F, G, I

+   (A), B, 和 C: tox 默认使用 `envlist` 中的环境。`envlist` 列出了两个环境。

+   (D): 是的，因为它在 `[testimports]deps` 中，而 `[testenv]deps` 扩展了它，并且 `py39` 使用 `[testenv]` 进行配置。

+   (E): 是的，因为它被明确列出。

+   (F): 是的，因为它在 `[testimports]deps` 中，而 `[testenv:check-imports] deps` 扩展了它。

+   (G): 是的，因为安装总是发生，除非你明确选择退出。

+   H 和 (I): 总共有四个环境——`envlist` 中的两个环境（使用 `[testenv]deps`，它扩展了 `[testimports]deps`），`myenv` 环境，以及 `check-imports` 环境。`myenv` 环境不引用 `[testimports]deps`，因此不受影响，总共影响三个环境。

**6.3**—答案：参见本章的代码伴侣。

**6.4**—答案：参见本章的代码伴侣。

**6.5**—答案：参见本章的代码伴侣。

## 摘要

+   虽然通常用于测试，但 tox 是一个多用途的生产力任务管理工具。

+   类型检查可以增加对代码预期接口被正确使用的信心。

+   自动化或消除与您想要交付的核心价值无关的决策。

+   利用代码检查工具来查找单元测试可能未发现的常见问题。
