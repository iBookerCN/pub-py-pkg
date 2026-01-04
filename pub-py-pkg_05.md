# 5 构建和维护测试套件

本章涵盖

+   使用 pytest 运行单元测试

+   使用 pytest-cov 创建测试覆盖率报告

+   使用参数化减少重复的测试代码

+   使用 tox 自动化测试打包

+   创建测试矩阵

测试是任何计划维护的项目的重要方面。它们可以确保新的功能表现如你所预期，并且现有的功能没有退化。测试是重构代码的护栏——随着项目的成熟，这是一个常见的活动。

虽然测试提供了所有这些价值，你可能会认为所有开源软件包都会经过彻底的测试。但许多项目因为维护负担而放弃了诸如代码覆盖率或针对多个目标平台的测试。一些维护者甚至没有意识到，由于他们设计和运行测试套件的方式，他们甚至*创造*了维护负担。在本章中，你将了解测试的一些有益方面以及如何将它们引入你的软件包测试套件，着眼于自动化和可扩展性。

如果你仍然对单元测试的概念感到陌生，你可以在 Roy Osherove 的《单元测试的艺术》（第 3 版）（Manning Publications，预计 2023 年出版，[`mng.bz/YKGj`](http://mng.bz/YKGj)）中了解所有相关信息。

重要提示：你可以使用代码伴侣 ([`mng.bz/69A5`](http://mng.bz/69A5)) 来检查本章练习中的工作。

## 5.1 集成测试设置

构建健壮测试套件的第一步是配置一个*测试运行器*来运行项目的任何测试。如果你过去使用过内置的`unittest`模块，你很可能使用过类似`python -m unittest discover`的命令作为你的测试运行器。`unittest`是一个功能齐全的软件，但，就像任何 Python 内置模块一样，当你想要扩展或改变其行为时，它需要你进行一些工作。此外，`unittest`框架所采用的框架在功能和语义上都受到 xUnit ([`xunit.net/`](https://xunit.net/)) 测试框架家族的启发，这可能会感觉有些不自然，因为它的约定并不总是遵循 PEP 8 ([`www.python.org/dev/peps/pep-0008/`](https://www.python.org/dev/peps/pep-0008/)) 风格。

对于一个与 Python 运行时代码更紧密对齐的测试体验，并且可以随着测试套件的扩展而提高生产效率，pytest ([`docs.pytest.org`](https://docs.pytest.org)) 是一个强大的替代方案。你将在本章的其余部分使用 pytest，并了解它相对于`unittest`模块的一些优势。

### 5.1.1 pytest 测试框架

pytest 旨在使编写简单的测试更加容易，并支持随着项目的增长而变得越来越复杂的测试。它可以直接运行基于`unittest`的测试套件，但也提供了自己的断言语法和基于插件的架构，以扩展和改变其行为以满足你的需求。该框架还提供了一些设计可扩展测试的实用工具，例如

+   *测试固定装置*—提供额外依赖项给测试的函数，例如数据或数据库连接

+   *参数化测试*—能够编写一个单一的测试函数和多个输入参数集，为每组输入创建一个独特的测试

提示：要深入了解 pytest 及其所有功能，请查看 Brian Okken 的 *Python Testing with pytest*，第 2 版（Pragmatic Bookshelf，2022，[`mng.bz/1olg`](http://mng.bz/1olg)）。

你*必须*在安装你的包及其依赖项的同一虚拟环境中安装 pytest。单元测试执行你的真实代码，并且该代码必须是可导入的。例如，如果你使用 pipx 全局安装 pytest，pytest 将不知道在哪里找到你的项目依赖项，并且无法导入它们。通过以下命令将 pytest 安装到你的项目虚拟环境中，直接跳入 pytest：

```
$ py -m pip install pytest
```

安装 pytest 使得 `pytest` 模块可用。在第四章中，你将你的包代码安装到虚拟环境中，以便可以导入。pytest 在运行测试时以相同的方式导入你的代码。现在使用以下命令运行 pytest：

```
$ py -m pytest
```

这会导致 pytest 发现它能够发现的任何测试并执行它们。因为你还没有任何测试，你将看到如下输出：

```
=============== test session starts ===============
platform darwin -- Python 3.10.0b2+,
➥ pytest-6.2.4, py-1.10.0, pluggy-0.13.1             ❶
rootdir: /path/to/first-python-package                ❷
collected 0 items                                     ❸

============== no tests ran in 0.00s ==============   ❹
```

❶ 显示 Python 版本、pytest 版本和插件版本的概要环境

❷ 用于配置、测试发现等的目录

❸ 没有发现测试。

❹ 没有执行任何测试。

记住，在第三章中，你为你的项目创建了一个布局，将源代码与测试代码分开。你将实现代码添加到 src/ 目录中，并创建了一个空的 test/ 目录。为了避免将测试包含在打包的代码中，并保持你的测试在一个易于找到的地方，你应该将你的测试放在 test/ 目录中。默认情况下，pytest 会发现项目中可能存在的任何测试。这包括项目根目录中的测试或在 src/ 目录中的测试，这并不理想。你将配置 pytest 以确保它只运行放置在正确位置的测试。

练习 5.1

在项目的根目录中创建一个 `test_harmonic_mean.py` 模块，并添加一个名为 `test_always_passes` 的测试函数，该函数总是通过。如果你不熟悉 pytest，你可以直接使用 Python `assert` 语句进行测试断言；例如，`assert True` 将总是通过。

在创建测试模块后，再次运行 pytest。这次你将看到如下输出：

```
=============== test session starts ===============
...
collected 1 item                                        ❶

test_harmonic_mean.py .                                 ❷

================ 1 passed in 0.04s ================     ❸
```

❶ 发现了一个测试。

❷ 发现的测试模块列表以及每个通过测试的点

❸ 一个测试在 0.04 秒内执行并通过。

这表明 pytest 正在项目根目录下的所有位置寻找测试。为了鼓励将测试放置在适当的位置，你应该配置 pytest 仅在其`test/`目录中查找测试。你可以通过在包的`setup.cfg`文件中使用一个名为`[tool:pytest]`的新部分来添加 pytest 的配置。`testpaths`键映射到一个包含查找测试的路径列表。你需要只有一个：`test`。添加此配置后，pytest 应在其输出中确认它正在使用`setup.cfg`作为配置文件，并且找到了`testpaths`配置。

练习 5.2

在`setup.cfg`中添加 pytest 配置，使其仅在`test/`目录中查找测试。添加配置后，执行以下操作：

+   再次运行 pytest，并确认它没有发现和运行任何测试。

+   将`test_harmonic_mean.py`模块移动到它所属的`test/`目录。

+   再次运行 pytest，并确认它发现了并运行了你编写的测试。

现在你处于添加更多测试的好位置。pytest 会根据其命名约定，自动识别你添加到`test/`目录中的任何新的测试模块，如下所示（见图 5.1）：

1.  从`testpaths`中的任何目录开始。

1.  查找名为`test_*.py`的模块。

1.  在这些模块中查找名为`Test*`的类。

1.  在这些模块中查找名为`test_*`的函数，或在这些类中查找名为`test_*`的方法。

![图片](img/05-01.png)

图 5.1 pytest 使用递归模式匹配发现项目中的单元测试。

现在你已经创建了一个编写和运行测试的机制，下一步是确定要编写哪些测试。在下一节中，你将集成测试覆盖率并编写更多测试，以确保你覆盖了你的包的所有代码路径。

### 5.1.2 添加测试覆盖率测量

在开始测试覆盖率之前，你必须首先明白这并不是万能的解决方案。测试覆盖率会告诉你你的运行时代码在测试执行期间执行了多少，甚至可以测量执行了多少条件分支。但是测试覆盖率并不能保证所有这些行和分支都有相应的断言来验证它们的行为。一个执行了整个代码库但以`assert True`结束的测试将拥有 100%的覆盖率，但毫无价值。

话虽如此，如果你在正确设计测试用例方面非常勤奋，覆盖率是一个有用的工具，可以帮助你找到那些肯定没有断言的代码区域。你可以利用这一点添加有价值的测试，并重构你的测试套件以获得更好的运行时代码覆盖率。要开始测量覆盖率，请在项目的虚拟环境中安装`pytest-cov`包，如下所示：

```
$ py -m pip install pytest-cov
```

此包提供了一个 pytest 插件，该插件集成了 Coverage.py 项目([`coverage.readthedocs.io/`](https://coverage.readthedocs.io/))，以便您可以使用 pytest 运行它。Coverage.py 是测量 Python 代码覆盖率的事实标准。安装了`pytest-cov`后，使用`--cov`选项运行 pytest 以收集覆盖率测量值。您将在执行结束时看到额外的输出，在您通常看到的 pytest 报告之后，列出了许多您从未听说过的文件，如下所示：

```
$ py -m pytest --cov
=============== test session starts ===============
...

-- coverage: platform darwin, python 3.10.0-beta-2       ❶
Name                Stmts   Miss Branch BrPart  Cover    ❷
-----------------------------------------------------
... A lot of files ...                                   ❸
-----------------------------------------------------
TOTAL                                                    ❹
================ 1 passed in 0.04s ================
```

❶ 与 pytest 一样，Coverage.py 会打印一些环境信息。

❷ 每个文件的名字、行号、分支和整体覆盖率

❸ Coverage.py 正在测量许多不属于您的文件。

❹ 整个代码库的整体覆盖率

Coverage.py 测量它能够找到的所有已安装 Python 代码的覆盖率，包括您包的依赖项代码甚至 pytest 本身。要仅测量您包的覆盖率，您可以指定您的导入包的名称作为`--cov`选项的值。您的测试甚至还没有导入您的包，因此您应该期望覆盖率为零。再次运行 pytest 以指定覆盖率，并确认这是否如此。Coverage.py 将生成如下输出：

```
$ py -m pytest --cov=imppkg
=============== test session starts ===============
...

Coverage.py warning: Module imppkg was never imported.     ❶
➥ (module-not-imported)
Coverage.py warning: No data was collected.                ❷
➥ (no-data-collected)
WARNING: Failed to generate report: No data to report.

/path/to/first-python-package/.venv/lib/python3.10/
➥ site-packages/pytest_cov/plugin.py:285:
➥ PytestWarning: Failed to generate report:
➥ No data to report.

  warnings.warn(pytest.PytestWarning(message))

-- coverage: platform darwin, python 3.10.0-beta-2 --

================ 1 passed in 0.04s ================
```

❶ 确认您的包在测试中没有被导入

❷ 确认您的运行时代码完全没有被覆盖

您可以通过在测试中导入您的代码来快速修复`module-not-imported`问题。在`test_harmonic_mean.py`模块的顶部，导入`harmonic_mean`函数和`main`函数，后者支持`harmony`命令。添加导入后，再次使用覆盖率运行 pytest。这次，您将在覆盖率输出中看到`__init__.py`和`harmony.py`模块，类似于以下内容：

```
$ py -m pytest --cov=imppkg
...

-- coverage: platform darwin, python 3.10.0-beta-2 --
Name                Stmts   Miss   Cover
----------------------------------------
.../__init__.py         0      0   100%     ❶
.../harmony.py          6      2    67%     ❷
---------------------------------------
TOTAL                   6      2    67%
```

❶ 这个模块中没有代码，因此它完全被覆盖。

❷ 此模块中有六个语句，其中两个没有被测试执行。

您现在应该清楚地看到测试覆盖率并不一定与测试值相关。您已经编写了一个不执行任何代码的测试，而您的 Python 模块已经有了 67%的覆盖率。

非 Python 扩展的覆盖

Coverage.py 通常覆盖 Python 源代码，但对于某些非 Python 扩展，通过在编译时启用行跟踪并使用理解行跟踪信息的 Coverage.py 插件，可能覆盖它们的源代码。例如，您可以在 Cython 的.pyx 文件中指定额外的指令以启用行跟踪，并使用`Cython.Coverage`插件来测量覆盖率。

启用分支覆盖率

除了行覆盖率外，测试的一个重要方面是了解有多少可能的替代执行路径以及哪些路径没有被测试。一段代码的*循环复杂度*（托马斯·J·麦卡贝，《复杂性度量》。*IEEE Transactions on Software Engineering* 4 [1976]: 308–20., doi:10.1109/tse.1976.233837）衡量了代码中的路径数量，为了全面覆盖代码的行为，您需要对每个路径进行测试。在 Coverage.py 中，这被称为*分支覆盖率*。

要为测试配置分支覆盖率，请向 setup.cfg 添加一个名为`[coverage:run]`的新部分。在这个部分中，添加一个值为`True`的`branch`键（参见列表 5.1）。这会在覆盖率输出中产生两列新数据：

+   `Branch`—代码中存在的分支数量

+   `BrPart`—测试仅部分覆盖的分支数量

练习 5.3

当您添加`[coverage:run]`部分时，添加一个值为`imppkg`的`source`键。这是一种方便的方法，可以停止每次在 pytest 的`--cov`选项中指定`imppkg`，并确保运行带有覆盖率测试的任何人都会看到相同的输出。您还可以通过在`[tool:pytest]`部分添加一个值为`--cov`的`addopts`键来完全避免指定`--cov`。您可以在命令行上使用相应的`--no-cov`选项来覆盖它。

在添加了这些配置后，您应该运行什么命令才能获得迄今为止的行为？

A)   `pytest`

B)   `pytest --cov`

C)   `py -m pytest --cov`

D)   `py -m pytest --no-cov`

E)   `py -m pytest`

F)   `py -m pytest --cov=imppkg`

列表 5.1 配置覆盖率以测量分支

```
[coverage:run]
branch = True
```

启用分支覆盖率后，可能的分支被添加到语句计数中，以确定总覆盖率。再次运行 pytest。注意，您的代码覆盖率从 67%下降到 50%，如下所示：

```
$ py -m pytest
...

-- coverage: platform darwin, python 3.10.0-beta-2 --
Name                Stmts   Miss Branch BrPart  Cover
-----------------------------------------------------
.../__init__.py         0      0      0      0   100%
.../harmony.py          6      2      2      0    50%     ❶
-----------------------------------------------------
TOTAL                   6      2      2      0    50%
```

❶ 找到两个分支，且都没有部分覆盖。

注意：当考虑分支覆盖率时，总覆盖率将严格小于或等于不考虑分支的覆盖率。考虑分支的覆盖率百分比可能难以手工计算，因为它考虑了代码在执行过程中可能采取的所有不同路径。您可以在 Coverage.py 文档中了解更多关于分支测量的具体信息（[`mng.bz/G1EA`](http://mng.bz/G1EA)）。

现在您已经清楚地了解了测试如何覆盖您的代码及其执行路径，了解哪些路径没有被覆盖是非常有用的。

启用缺失覆盖率

Coverage.py 可以跟踪测试未覆盖的确切行和分支，这在尝试编写提高代码覆盖率测试时非常有帮助。你可以通过在 setup.cfg 中添加一个新的部分来启用此功能，该部分称为 `[coverage :report]`，并添加一个新键 `show_missing`，将其值设置为 `True`（参见列表 5.2）。这将产生一个新列 `Missing` 在覆盖率输出中。`Missing` 列列出以下内容：

+   未覆盖的行或行范围。例如，`9` 表示第 9 行未覆盖，而 `10-12` 表示第 10、11 和 12 行未覆盖。

+   表示未覆盖分支的逻辑流程从一个行到另一个行。例如，`13->19` 表示从第 13 行开始的执行路径将接下来执行第 19 行，这部分路径未覆盖。

列表 5.2 配置覆盖率以显示未覆盖的代码

```
[coverage:report]
show_missing = True
```

再次运行 pytest 来查看覆盖率报告显示你遗漏了哪些内容。报告中列出的行将与 `harmony.py` 模块中 `main` 函数体的行相对应，如下所示：

```
$ py -m pytest
...

-- coverage: platform darwin, python 3.10.0-beta-2 --
Name             Stmts Miss Branch BrPart Cover Missing
----------------------------------------------------------
.../__init__.py      0    0      0      0  100%
.../harmony.py       6    2      2      0   50%    9-10      ❶
----------------------------------------------------------
TOTAL                6    2      2      0   50%
```

❶ 第 9 行和第 10 行未覆盖。

你可以使用未覆盖行的报告快速识别需要编写更多测试的焦点区域。

仔细查看 Coverage.py 输出中的文件路径。它们指向你在安装你的包时在虚拟环境中创建的文件，前缀类似于 .venv/lib/python3.10/site-packages/imppkg/。这是完全正确的，但有时由于每个文件前都有长前缀，阅读起来可能会有点困难。为了简化这些路径并将覆盖率映射回相关的源代码，你可以告诉 Coverage.py 它应考虑哪些文件路径是等效的。

简化覆盖率报告输出

在你的项目中，你已安装的包的 .venv/lib/python3.10/site-packages/imppkg/ 目录大致等同于包源代码的 src/imppkg/ 目录。通过在 setup.cfg 中添加一个新的部分来告诉 Coverage.py 这一点，该部分称为 `[coverage:paths]`。向此部分添加一个 `source` 键，其值为等效文件路径的列表。Coverage.py 将使用列表中的第一个条目来替换输出中的任何后续条目。此列表中的路径可以包含通配符字符 (`*`)，以允许路径该部分的任何名称匹配。完成时，新部分应类似于以下列表。

列表 5.3 配置覆盖率以输出与源代码相关的路径

```
[coverage:paths]
source =
    src/imppkg/
    */site-packages/imppkg/
```

再次运行 pytest。输出中的文件路径将以 src/imppkg 为前缀，而不是 .venv/lib/python3.10/site-packages/imppkg，如下所示：

```
$ py -m pytest
...

-- coverage: platform darwin, python 3.10.0-beta-2 --
Name                       Stmts Miss Branch BrPart Cover Missing
-----------------------------------------------------------------
src/imppkg/__init__.py         0    0      0      0  100%
src/imppkg/harmony.py          6    2      2      0   50%    9-10
-----------------------------------------------------------------
TOTAL                          6    2      2      0   50%
```

随着你的项目增长和你在测试上花费更多的时间，从覆盖率报告中挑选出未覆盖的模块可能会变得更加困难。如果你为几个文件达到了 100%的覆盖率，那么在报告输出中忽略它们可能会有所帮助。你可以在`[coverage:report]`部分添加一个`skip_covered`键，其值为`True`来过滤它们（参见下一列表）。被过滤的文件仅从列表中删除；它们的覆盖率仍然被考虑在代码的总覆盖率计算中。

列表 5.4 配置覆盖率以跳过已覆盖的文件

```
[coverage:report]
...
skip_covered = True
```

再次运行 pytest。`__init__.py`模块将被从报告中过滤出来，有一条消息确认了这一点，如下所示：

```
$ py -m pytest
...

-- coverage: platform darwin, python 3.10.0-beta-2 --
Name                       Stmts Miss Branch BrPart Cover Missing
-----------------------------------------------------------------
src/imppkg/harmony.py          6    2      2      0   50%    9-10
-----------------------------------------------------------------
TOTAL                          6    2      2      0   50%

1 file skipped due to complete coverage.    ❶
```

❶ 这确认了完全覆盖的文件被过滤出来。

现在覆盖率报告只显示当你旨在增加测试覆盖率时需要你注意的文件。

### 5.1.3 增加测试覆盖率

你现在有一种简化的方式可以看到你的项目中哪些文件可能需要测试关注，报告可以快速让你知道你做的更改如何影响覆盖率。这是一个编写真正的测试来替换你之前写的`assert True`的好时机。

在`test_harmonic_mean.py`模块中，你需要编写一个测试来测试`harmony.py`模块中的代码。那里的代码包括`main`函数，它执行以下操作：

1.  从`sys.argv`读取参数

1.  将这些参数转换为浮点数

1.  使用`harmonic_mean`函数计算数字的调和平均值

1.  以彩色文本打印结果

你可以通过将`sys.argv`修补到受控值并断言输出是你期望的来编写一个测试，这将促进所有这些操作。这将导致`harmony.py`模块的 100%覆盖率。然而，这被称为*愉快的路径测试*。

揭示不愉快的路径

不愉快的路径测试会练习在测试代码中较少出现、容易出错的路径。当你想要使你的代码更加健壮时，你应该冒险走出愉快的路径测试，以找到可能破坏你代码的边缘情况（见图 5.2）。

![图片](img/05-02.png)

图 5.2 测试可能覆盖常见的、期望的执行路径或较少见的边缘和错误情况

你可能会想知道如何编写具有 100%行和分支覆盖率的测试，同时仍然可能错过代码故障。如果你有针对每个执行路径的测试并且所有测试都通过，那么代码如何失败呢？原因通常归结于代码接受的输入，特别是如果该输入可以直接来自用户。在`harmony`控制台脚本的情况下，它直接从命令行接收用户输入并将其传递到`harmony.py`模块的`main`函数。如果该输入无效，你的代码可能会以意想不到的方式处理它。这作为一个很好的提醒，即完整的测试覆盖率仍然不是完全防止错误的完美保护。

尝试运行已安装的`harmony`命令。请注意，你需要使用`.venv/bin/harmony`来运行它，因为你没有全局安装你的包，并且`harmony`命令不在你的`$PATH`中。当你传递无法转换为数字的参数时会发生什么？当你一个参数都不传递时会发生什么？你可以产生`ZeroDivisionError`或`ValueError`。所以即使传递数字的愉快路径工作正常，仍然有可能通过精心选择的输入产生不期望的结果。在这些情况下，选择记录正确的用法、忽略边缘情况或更新代码以适应取决于你。

目前，假设任何导致除以零或无法转换为数字的输入都应该导致输出为`0.0`。在代码中实现这一点的 一种方式是使用每个潜在危险操作的`try`和相应的`catch`来处理异常（参见列表 5.5）。这可能会开始感觉像*防御性编程*，其中你防范所有可能的风险，无论它们可能多么不可能发生。但对于某些应用，你希望提供一个无错误的输出，无论是为了用户体验还是安全性。你希望 CarCorp 感到满意，并且根据你与他们已经进行的来回交流，这似乎值得覆盖你的基础。

列表 5.5 主函数的一个更安全的版本，可以处理较差的输入

```
def main():
    result = 0.0                     ❶

    try:
        nums = [float(num) for num in sys.argv[1:]]
    except ValueError:               ❷
        nums = []

    try:
        result = harmonic_mean(nums)
    except ZeroDivisionError:        ❸
        pass

    cprint(result, 'red', 'on_cyan', attrs=['bold'])
```

❶ 结果将在稍后成功计算之前为零。

❷ 如果任何输入无法转换为数字，则按没有输入处理。

❸ 如果没有输入或输入仅为零，则使用默认结果继续。

这会在代码中创建更多的行和分支，因此你可以预期覆盖率会进一步下降。但现在你的覆盖率测量可以指导你编写测试，以断言更广泛输入的正确行为。更新`harmony.py`模块中的源代码以捕获`ValueError`和`ZeroDivisionError`情况。然后使用`py -m pip install .`命令将你的包重新安装到虚拟环境中。

练习 5.4

以下测试覆盖了`main`函数的愉快路径，模拟用户输入并对打印的输出进行断言：

```
import sys

from termcolor import colored
from imppkg.harmony import main

def test_harmony_happy_path(monkeypatch, capsys):       ❶
    inputs = ["1", "4", "4"]                            ❷
    monkeypatch.setattr(sys, "argv", ["harmony"] 
➥ + inputs)                                            ❸

    main()                                              ❹

    expected_value = 2.0
    assert capsys.readouterr().out.strip() == colored(  ❺
        expected_value,
        "red",
        "on_cyan",
        attrs=["bold"]
    )
```

❶ pytest fixtures 用于设置状态和获取命令输出

❷ 要计算调和平均值的值，作为字符串

❸ 将值作为如果它们是提供给 harmony 的参数传递

❹ 从 sys.argv 读取并执行计算

❺ 断言输出为 2.0，并以彩色文本显示

将此测试添加到`test_harmonic_mean.py`模块中并运行 pytest。你会看到覆盖率增加。为了覆盖不愉快的路径，你会调整哪些内容进行额外的测试？你需要多少额外的测试？为代码中考虑到的每个不愉快的路径添加一个测试，以达到 100%的覆盖率。确保每个测试都有一个独特的名称，以便 pytest 可以运行它们。

在本章的早期，你配置了 Coverage.py 以跳过列出完全覆盖的文件。当你达到 100%的覆盖率时，所有文件都将从输出中消失，因为它们已经被完全覆盖。Coverage.py 的输出也显示了 100%覆盖率的指示，如下所示：

```
--- coverage: platform darwin, python 3.9.5-final-0 ---
Name    Stmts   Miss Branch BrPart  Cover   Missing
---------------------------------------------------
---------------------------------------------------
TOTAL      14      0      2      0   100%            ❶

2 files skipped due to complete coverage.            ❷
```

❶ 表示没有遗漏的语句或分支，并且 100%的覆盖率

❷ 表示报告中由于完全覆盖而跳过了两个文件

现在你已经达到了 100%的覆盖率，包括一些不愉快的路径，你处于非常好的状态。pytest 会告诉你代码的行为是否因为失败的测试而退化，而 Coverage.py 会告诉你是否有任何明显的额外测试机会。这让你可以自由地进入测试思维模式，发现只有你能识别的不愉快路径。现在你已经解决了这些问题，你将采取一些额外的措施来进一步减少未来的测试工作量。

## 5.2 解决测试的乏味

当你刚开始接触测试时，它可能感觉像是一个巨大的障碍，阻碍你完成任务。当你只想交付新的特性和价值时，测试可能会感觉像是一项附带的工作。减少测试的工作量是鼓励其采用的好方法，随着你的测试套件的增长，这种投资将在未来带来回报。

### 5.2.1 解决重复的、数据驱动的测试

你可能已经注意到，你为覆盖`main`函数编写的测试看起来非常相似。它们都有相同的基本形状，只是改变了一些值。pytest 有一个很好的工具来解决这种重复的、数据驱动的测试。`@pytest.mark.parametrize` 装饰器将一个值列表映射到装饰的测试函数的参数上，为每一组值创建一个单独的测试。然后你可以使用这些参数来构建一个单一的测试函数，该函数将正确断言所有不同值的行为。

`@pytest.mark.parametrize` 装饰器接受以下参数：

1.  将值映射到参数的逗号分隔字符串

1.  一个列表，其中每个项都是一个映射到参数的值的元组

装饰的测试函数必须接受与第一个`parametrize`参数对应的参数，但它可以以任何顺序接受额外的参数。将参数化的参数放在前面，将像 fixtures 这样的额外参数放在最后是一种常见的做法。

假设你已经编写了一个接受两个数值参数并返回其乘积的`mul`函数。你想要编写一些测试来确保它在输入为正数、零和负数时都能正常工作。你可以使用 pytest 的参数化来实现这一点，如下面的代码片段所示：

```
import pytest

from ... import mul

@pytest.mark.parametrize(
    "input_one, input_two, expected",               ❶
    [                                               ❷
        (2, 3, 6),
        (-2, 3, -6),
        (-2, -3, 6),
        (0, 3, 0),
    ]
)
def test_mul(input_one, input_two, expected):       ❸
    assert mul(input_one, input_two) == expected    ❹
```

❶ 映射到值的参数名称

❷ 一个元组的列表，每个元组都得到映射

❸ 与参数化规范匹配的参数名称

❹ 使用映射参数构建的测试

这个参数化测试函数将产生四个测试；每个测试在 pytest 输出中都有自己的状态。如果一个失败了，其他的仍然可以通过。如果你想添加更多的情况，只需在参数列表中添加一个新的元组即可。这可以使处理数据密集型测试套件中的重复测试变得更快。

练习 5.5

使用`@pytest.mark.parametrize`，将`harmony.py`模块的`main`函数的测试转换为单个参数化测试。别忘了导入`pytest`。完成之后，你应该仍然有 100%的覆盖率，以及相同数量的通过测试。

现在你已经使你的测试变得更加精简，你将更仔细地查看测试过程本身。

### 5.2.2 解决频繁安装包的问题

你现在至少已经将你的包安装到你的虚拟环境中两次了。因为你设置了你的包以确保你总是测试安装的包，所以每次你进行任何功能更改时，都需要重新安装包。这确保了你看到的内容与别人看到的一致，但这也为你创造了手动工作。到目前为止，你只对源代码做了一两个小的更改，但想象一下，当你从 CarCorp 收到第十个功能请求时，你会是什么感觉。

你还了解到，使你的包与多个依赖项和系统兼容可以帮助更多的人成功使用它。如果你想用那些不同的依赖项测试你的包，这会成倍增加你的手动工作；每个新的依赖项范围都会导致进一步的*组合增长*（见图 5.3）。组合增长发生在系统中，随着系统新增每个新维度，可能的状态数量显著增加。在你的测试系统中，只有几个依赖变量，你就可以快速达到需要测试的数十种组合。

![](img/05-03.png)

图 5.3 在多个依赖项的多个版本范围内进行测试会迅速增长。

tox ([`tox.readthedocs.io`](https://tox.readthedocs.io)) 自动安装测试包，并为依赖项组合创建测试矩阵。这显著减少了你需要进行的手动工作，因此，它减少了你在测试中的人为错误机会。

开始使用 tox

tox 为每个测试的依赖项组合创建一个新的虚拟环境。由于这种隔离方法，你可以将 tox 设置为全局可用，并在多个项目中使用它，而不是在每个项目中单独安装。

注意：如果你还没有安装 tox，请转到附录 B，完成安装后返回本节。

从你的项目根目录运行`tox`命令。因为你还没有配置 tox，你会看到以下输出：

```
$ tox

ERROR: tox config file (either pyproject.toml, tox.ini, setup.cfg) not found
```

现在向 setup.cfg 文件添加一个名为 `[tox:tox]` 的新部分。这部分是你将放置测试矩阵以及 tox 本身的高级配置的地方。首先添加一个 `isolated_build` 键，其值为 `True`，如下所示：

```
...

[tox:tox]
isolated_build = True
```

这告诉 tox 使用你在第三章中学到的 PEP 517 和 PEP 518 标准来构建你的包。再次运行 tox 以确认它看到了配置。tox 产生以下友好的输出：

```
$ tox

------------------
congratulations :)
```

确认 tox 正在读取你的配置后，你就可以开始创建测试矩阵了。

tox 环境模型

tox 运作在 *环境* 的概念上。tox 环境是一个执行一组命令的隔离场所，它有自己的安装依赖和环境变量集。每个 tox 环境都包含一个包含 Python 解释器副本的虚拟环境（见图 5.4）。tox 配置语言为你提供了对所有这些内容的精细控制，其语法克服了你测试矩阵组合性质带来的大多数挑战。

![图 5.4](img/05-04.png)

图 5.4 tox 环境是构建、安装和测试你的代码的隔离场所。

你可以创建任何你想要的任意环境，但 tox 对一些环境名称有特殊处理。名称如 `py37` 或 `py310` 的环境将创建一个包含相应版本 Python 解释器的虚拟环境。tox 配置中的 `envlist` 键定义了 tox 在运行 `tox` 命令时默认创建和执行哪些环境。`envlist` 中的环境也可以通过使用 `tox` 命令的 `-e` 参数并指定环境名称来单独运行。

要开始，请在 setup.cfg 文件中的 `tox:tox` 部分添加一个 `envlist` 键，其值为 `py310`，如下所示：

```
[tox:tox]
...
envlist = py310   ❶
```

❶ tox 环境列表是你的测试矩阵。

下次你运行 tox 时，它将

1.  创建一个隔离的包构建

1.  创建一个包含 Python 3.10 复制品的虚拟环境

1.  在虚拟环境中安装你的包

1.  将 `PYTHONHASHSEED` 设置为新值以为测试创建更多随机性

再次运行 `tox` 命令。你将看到类似以下输出：

```
.package create: .../first-python-package/.tox/.package    ❶
.package installdeps: setuptools, wheel, cython            ❷
py310 create: .../first-python-package/.tox/py310          ❸
py310 inst: .../first-python-package-0.0.1.tar.gz          ❹
py310 installed: first-python-package @
➥ file:/ /.../first-python-package-0.0.1.tar.gz,          ❺
➥ termcolor==1.1.0                                        ❻
py310 run-test-pre: PYTHONHASHSEED='3663842017'            ❼
____________________ summary ____________________
  py310: commands succeeded                                ❽
  congratulations :)
```

❶ 使用 tox 作为构建前端进行隔离的包构建

❷ 构建后端依赖

❸ 创建虚拟环境

❹ 安装你的包

❺ 成功安装你的包

❻ 成功安装包依赖

❼ 为 Python 的随机化设置种子

❽ 环境中执行的所有命令都成功。

只需少量配置，tox 就能为你完成所有这些工作。你还没有告诉 tox 在环境中要运行哪些命令，但你的环境已经存在并准备好了。如果你想为多个 Python 版本做同样的事情呢？`envlist` 键接受一个以逗号分隔的环境列表。例如，你可以指定 `py39,py310` 来创建 Python 3.9 和 Python 3.10 的环境。

更新你的`envlist`值以包括一个额外的 Python 版本。虽然你指定了要创建的新环境，但 tox 会跳过构建你的包，因为它知道自上次构建以来源代码没有变化。类似于你已创建的`py310`环境，在`py39`环境中，tox 将

1.  创建虚拟环境

1.  将你的包安装到其中

1.  设置 `PYTHONHASHSEED`

tox 将再次执行`py310`环境。因为它已经存在，tox 不会重新创建它或重新安装依赖项，除非它检测到依赖项已更改。再次运行 tox。你将看到类似以下输出的内容：

```
py39 create: .../first-python-package/.tox/py39             ❶
py39 inst: .../first-python-package-0.0.1.tar.gz
py39 installed: first-python-package @
➥ file:/ /.../first-python-package-0.0.1.tar.gz,
➥ termcolor==1.1.0
py39 run-test-pre: PYTHONHASHSEED='973215353'
py310 inst-nodeps: .../first-python-package-0.0.1.tar.gz    ❷
py310 installed: first-python-package @
➥ file:/ /.../first-python-package-0.0.1.tar.gz,
➥ termcolor==1.1.0
py310 run-test-pre: PYTHONHASHSEED='973215353'
____________________ summary ____________________
  py39: commands succeeded                                  ❸
  py310: commands succeeded
  congratulations :)
```

❶ 添加了 py39 环境。

❷ inst-nodeps 跳过了安装依赖项。

❸ 确认每个环境都已执行

通过在 tox 配置中添加几个字符，你将测试矩阵的大小翻倍了。随着你需要测试的依赖组合的扩展，这变得越来越有价值，因为你不需要单独指定这些组合。tox 还将确保为每个组合执行测试，从而最大限度地提高发现特定组合的 bug 的机会。

因为添加新的依赖组合将使测试额外执行一次，所以你的测试套件的总体执行时间会增长。在你更改代码或测试时，使用`-e`选项在单个环境中运行测试可能会有所帮助，然后在你做出更改后不指定任何参数运行`tox`，以确保所有环境中没有出现任何问题。你还可以并行运行多个环境，这将在本章后面介绍。

现在你有两个测试环境，但它们目前都还没有做任何事情。下一步是告诉 tox 在每个环境中要做什么。

### 5.2.3 配置测试环境

到目前为止，你已经在 `[tox:tox]` 部分配置了 tox，以指示如何构建你的包以及要创建哪些环境。为了配置测试环境本身，添加一个新的 `[testenv]` 部分。这个部分默认用于任何配置的测试环境。在这个部分中，你使用 `commands` 键告诉 tox 要运行哪些命令。这个键接受一个要运行的命令列表，并提供一些特殊语法来传递参数给命令。

在每个命令中，你可以使用 `{posargs}` 占位符，它将传递任何指定给 `tox` 命令的参数到测试环境命令中。例如，如果你指定 `python -c 'print("{posargs}")'` 作为命令，运行 `tox hello world` 将在环境中执行 `python -c 'print("hello world")'`。

你也可以通过使用两个短横线（`--`）将选项与 `tox` 命令及其任何选项分开来传递测试命令的选项。例如，如果你指定 `python` 作为命令，运行 `tox -- -V` 将在环境中执行 `python -V`。

练习 5.6

你的测试环境应该能够执行 `pytest` 命令，并在运行 tox 时能够传递额外的参数。以下哪个显示了有效的测试命令和相应的 tox 命令？

A) `pytest {posargs}`, `tox`

B) `pytest {posargs}`, `tox --no-cov`

C) `pytest {posargs}`, `tox -- --no-cov`

D) `pytest --no-cov {posargs}`, `tox`

E) `pytest {posargs} --no-cov`, `tox`

F) `{posargs} pytest`, `tox -- --no-cov`

在你将 `pytest` 命令添加到 `commands` 列表后，再次运行 tox。你会看到在之前看到的步骤之后，tox 尝试执行 pytest 并失败，如下面的输出所示：

```
py39 run-test: commands[0] | pytest     ❶
ERROR: InvocationError for command
➥ could not find executable pytest     ❷
```

❶ 尝试执行正确的命令

❷ 命令在测试环境中找不到。

尽管你之前已经将 pytest 安装到你的项目的虚拟环境中，但请记住，tox 为每个测试环境创建并使用一个独立的虚拟环境。这意味着 tox 不会使用你一直在运行的 pytest 的副本。你没有告诉 tox 在这些环境中安装 pytest，所以它也找不到副本。你可以在 `[testenv]` 部分使用 `deps` 键指定依赖项。`deps` 的值是一个要安装的 Python 包列表，其语法类似于 `requirements.txt` 或 `install_requires`。现在，像这样将 `pytest` 和 `pytest-cov` 作为依赖项添加：

```
[testenv]
...
deps =
    pytest
    pytest-cov
```

再次运行 tox。这次它将安装额外的依赖项，并且 `pytest` 命令将成功运行测试和覆盖率报告，输出类似于以下内容：

```
...
py39 installdeps: pytest, pytest-cov
...
py39 run-test: commands[0] | pytest
<PYTEST OUTPUT>
<COVERAGE OUTPUT>
...
py310 installdeps: pytest, pytest-cov
...
py310 run-test: commands[0] | pytest
<PYTEST OUTPUT>
<COVERAGE OUTPUT>
____________________ summary ____________________
  py39: commands succeeded
  py310: commands succeeded
  congratulations :)
```

现在，你在两个不同的 Python 版本上成功地在隔离环境中运行了 pytest 和覆盖率，而不必手动安装你的包。每次你更改源代码、依赖项或测试时，你都可以运行 tox 来查看一切是否仍然正常工作。这种对基础设施的早期投资——特别是对于那些喜欢测试驱动开发的人来说——将在整个包的生命周期中带来回报。

在继续之前，阅读下一节以获取一些额外的测试和配置技巧。

### 5.2.4 更快、更安全的测试技巧

随着你的项目增长，你面临的风险是你在测试上花费的时间也会随之增长。为了保持你的生产力，你希望尽可能快地完成测试，并尽可能减少人为错误。以下章节讨论了一些保持你的测试套件执行受控的建议。

并行运行测试环境

你可能已经注意到，你的 Python 3.9 和 Python 3.10 环境一直在顺序执行。每个环境都需要几秒钟，所以这不是什么大问题。现在想象一下，在一个项目中，你需要测试三个 Python 版本和三个不同版本的依赖项。你有足够的耐心等待九个环境顺序运行吗？

tox 提供了并行模式（[`mng.bz/z546`](http://mng.bz/z546)），可以在一次执行多个环境。要自动并行运行你的两个环境，在运行 tox 时传递 `-p` 选项，如下一个代码片段所示。此模式默认将隐藏每个单独环境的输出，只显示活动环境的进度指示器和每个环境的整体通过或失败状态：

```
$ tox -p
⠹ [2] py39 | py310

...
✔ OK py39 in 9.533 seconds
✔ OK py310 in 9.96 seconds
__________ summary ___________
  py39: commands succeeded
  py310: commands succeeded
  congratulations :)
```

揭露状态测试

考虑以下包含两个测试的片段，这两个测试对 Python 列的工作方式提出断言：

```
FRUITS = ["apple"]

def test_len():
    assert len(FRUITS) == 1

def test_append():
    FRUITS.append("banana")
    assert FRUITS == ["apple", "banana"]
```

你能发现这个问题吗？它可能很微妙，但第二个测试改变了系统的状态。尽管 `FRUITS` 开始时只包含一个项目，即 `"apple"`，但测试通过添加 `"banana"` 改变了列表。这些测试按原样编写时将通过，但如果将它们按相反顺序排列（见图 5.5），它们将失败：

```
FRUITS = ["apple"]

def test_append():
    FRUITS.append("banana")
    assert FRUITS == ["apple", "banana"]

def test_len():
    assert len(FRUITS) == 1
```

![](img/05-05.png)

图 5.5 依赖于其他测试创建的状态的测试在重新排序或移动时可能会失败。

虽然可能很容易发现并修复这个例子，但状态测试通常是多个层次和交互的结果，你在编写代码时可能不会注意到。为了增加你发现并揭露这些情况的可能性，你应该以随机顺序运行你的测试。`pytest-randomly` 插件（[`github.com/pytest-dev/pytest-randomly`](https://github.com/pytest-dev/pytest-randomly)）正是这样做的。它不需要对随机顺序测试的基本行为进行配置；将其添加到 `[testenv]` 部分的 `deps` 列表，你就可以设置好了。

通过交换测试模块、类、方法和函数的顺序，`pytest-randomly` 揭示了由于依赖于早期测试中创建的状态而失败的测试（见图 5.6）。它是通过在每个运行中将随机种子更改为可重复的值来做到这一点的。此信息添加到了此处显示的 pytest 输出中：

```
Using --randomly-seed=1966324489
```

![](img/05-06.png)

图 5.6 `pytest-randomly` 在每次运行中都以打乱顺序运行你的测试。

当测试运行产生测试失败时，你可以通过将 `--randomly-seed` 选项传递给 `pytest` 命令，并使用原始运行中输出的相同值来强制未来的运行以产生失败时的相同顺序执行。因为 pytest 是由 tox 运行的，所以你可以使用 `--` 来将 tox 选项与 pytest 选项分开，并将选项传递给底层的 `pytest` 命令，如下所示：

```
$ tox -- --randomly-seed=1966324489    ❶
```

❶ tox 将参数传递给 pytest。

安装了 `pytest-randomly` 后，每次运行 tox 时，你的测试将以不同的顺序运行。如果你注意到一个测试偶尔会没有明显原因地失败，那么测试或被测试的代码可能是状态化的。你可以使用这些提示作为寻找状态化问题的良好起点。

确保 pytest 标记有效

在本章的早期，你使用了 `@pytest.mark.parametrize` 标记来参数化一个数据驱动的测试。尽管 pytest 提供了内置的标记，如 `parametrize`，但你也可以设计自己的任意标记；从某种意义上说，你可以把它们看作是你测试的标签或标记。这是一个强大的功能，但由于你可以创建任意的标记，所以有可能记错或拼错标记的名称，这可能会在将来引起无声的问题。

默认情况下，pytest 会温和地警告你无效的标记，如下所示：

```
... PytestUnknownMarkWarning: Unknown pytest.mark.fake - is this a typo?
```

如果你想确保所有标记都是已知且有效的——也就是说，它们由插件或配置文件 `setup.cfg` 中的 `[tool:pytest]` 部分的 `markers` 键注册——请在 `setup.cfg` 文件中将 `--strict-markers` 选项添加到 `addopts` 键中。启用严格标记后，pytest 如果发现未知标记，将失败测试运行，如下面的输出所示：

```
'fake' not found in `markers` configuration option
```

这将确保只有在你定义了有效的标记集时，你的测试才会运行。无效的标记本身并不可怕，但它最小化了意外行为的机会。

确保预期的失败不会意外通过

pytest 提供了一个名为 `xfail` 的标记，用于标记一个测试为预期失败。一个测试可能因为各种原因而预期失败——环境问题、你正在等待的上游问题，或者简单地没有时间处理它。偶尔，一个预期失败在做出更改后可能会再次开始通过。虽然更多的通过测试听起来不错，但行为的不预期变化应该总是引起一些审查。

默认情况下，pytest 会通过将测试标记为 `XPASS` 来警告你这种情况。如果你想对此情况大声警告，以便检查为什么预期的失败开始通过，请在 `[tool:pytest]` 部分添加 `xfail_strict` 键，并将其值设置为 `True`。这将导致任何预期失败的通过测试在测试运行中失败，这样你必须在继续之前处理它们。

当你的精简、高效的测试机器已经准备好应对你抛出的任何变化时，你就可以开始添加和自动化更多代码质量流程了。

## 练习答案

**5.3**—答案：E

**5.4**—答案：添加两个新的测试，分别调整`inputs`为`[]`和例如`["foo", "bar"]`，并将`expected_value`都调整为`0.0`。

**5.5**

```
@pytest.mark.parametrize(
    "inputs, expected",
    [
        (["1", "4", "4"], 2.0),
        ([], 0.0),
        (['foo', 'bar'], 0.0),
    ]
)
def test_harmony_parametrized(inputs, expected, monkeypatch, capsys):
    monkeypatch.setattr(sys, 'argv', ['harmony'] + inputs)
    main()
    assert capsys.readouterr().out.strip() == colored(
        expected,
        'red',
        'on_cyan',
        attrs=['bold']
    )
```

**5.6**—答案：A, C, D, E

B 会将`--no-cov`选项传递给 tox 自身而不是 pytest。F 会将任何传递的参数放在命令之前。

## 摘要

+   pytest 框架有一个丰富的插件生态系统，你可以使用它比使用内置的`unittest`模块更高效地进行测试。

+   使用测试覆盖率通过识别现有测试未执行的代码区域来指导你编写的测试。

+   测试你代码中不常见的路径，因为覆盖率是有用的，但不足以理解你的测试如何确保代码的正确行为。

+   测试许多依赖关系的组合既繁琐又容易出错，但 tox 通过自动化大多数涉及步骤来减少这种努力并提高安全性。

+   为了最大化安全性，利用插件和工具选项的优势，将你的项目限制在只有有效的配置。
