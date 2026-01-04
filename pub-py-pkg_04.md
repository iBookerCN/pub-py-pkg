# 4 处理包依赖项、入口点和扩展

本章涵盖

+   定义你的包的依赖关系

+   将功能作为命令行工具提供

+   使用 C 编写的扩展包

当你正准备开始将你的开创性功能添加到为 CarCorp 的 Python 包中时，他们提出了几个最后时刻的要求。他们想要确保它真的*很快*，并且可以作为独立命令运行，因为他们的开发者对 Python 的了解不如你。你甚至还没有交付包的第一个版本，需求就已经在增长！在你恐慌之前，深呼吸并阅读本章以了解更多信息。

重要提示：你可以使用代码伴侣（[`mng.bz/Xa0M`](http://mng.bz/Xa0M)）来检查本章练习的工作。

## 4.1 用于计算车辆漂移的包

想象一下，你为 CarCorp 开发的软件将帮助他们引导车辆在道路上行驶。在他们的测试中，他们观察到车辆在道路上漂移比他们希望的要多，他们已经开始测量漂移。尽管他们有原始数据，但他们没有很好的方法来衡量他们所做的任何潜在改进的影响。

你正在构建的包将为 CarCorp 提供工具，以便他们能够了解这个问题。你将要做的第一件事是提供一个计算给定距离内平均漂移（以毫米/秒为单位）的方法。车辆在每次通过五公里测试课程时大约测量漂移率一百万次。你的包将消耗这些测量值作为浮点数列表，并计算它们的*调和平均值*。

调和平均值

*调和平均值*与更常见的算术平均值不同，当你想要平均速率而不是速率的平均值时，这是正确的计算方法。Peter A. Lindstrom 在*《速率的平均值和平均速率》*中提供了一些例子（[`mng.bz/19n1`](http://mng.bz/19n1)）。

你可以通过将测量值的总数除以测量值的倒数之和来计算漂移的调和平均值：

![方程式 4-1](img/04-00-equation_4-1.png)

当有百万个输入时，这个计算可能需要一些时间。你可以看到为什么 CarCorp 强调他们想要速度。在检查代码性能时，最好是分析代码而不是猜测改进的影响（参见 Dane Hillard 的“为高性能设计”，《Python Pro 实践》，Manning Publications，2020 年，第 72-76 页，[`mng.bz/m2N0`](http://mng.bz/m2N0)）。在你走得太远之前，你必须首先观察 Python 版本的表现。

练习 4.1

在你的项目根目录中创建一个`harmonic_mean.py`模块。在这个模块中，编写一个`harmonic_mean`函数，该函数接受任意长度的浮点数列表，并返回它们的调和平均值。

现在你已经编写了谐波平均计算的 Python 实现，你可以使用内置的`timeit`模块（[`docs.python.org/3/library/timeit.xhtml`](https://docs.python.org/3/library/timeit.xhtml)）来测量其性能。当你分析代码时，你应该将其减少到最小部分，以便在比较解决方案时获得准确的图像。`timeit`模块允许你通过将设置代码作为字符串传递给`--setup`选项来将设置代码与你要测量的代码分开。设置代码将只运行一次，并且不会计入你的代码测量中。你可以直接使用`py -m timeit`和任何你想要传递的参数来调用模块。你可以多次使用`--setup`选项来分隔多个表达式，或者使用分号将表达式分隔开，如以下代码片段所示：

```
$ py -m timeit \                                            ❶
    --setup '<SETUP EXPRESSION 1>' \
    --setup '<SETUP EXPRESSION 2>' \
    '<MEASURED CODE>`

$ py -m timeit \                                            ❷
    --setup '<SETUP EXPRESSION 1>; <SETUP EXPRESSION 2>' \
    '<MEASURED CODE>'
```

❶ 多个设置表达式可以被分成多个参数。

❷ 设置表达式也可以在单个参数中通过分号分隔。

为了避免在分析测量中的设置开销，你应该在设置步骤中执行任何导入和创建数据输入。因为你需要`harmonic_mean`函数和`random.randint`函数，所以这些应该作为设置步骤导入。你还需要测量`harmonic_mean`对一组真实数据的性能。你可以在设置步骤中创建一个随机整数的列表，并在执行步骤中将该列表传递给`harmonic_mean`函数。你的命令应该类似于以下代码片段：

```
$ py -m timeit \
    --setup 'from harmonic_mean import harmonic_mean' \   ❶
    --setup 'from random import randint' \                ❷
    --setup 'nums = [randint(1, 1_000_000) 
➥ for _ in range(1_000_000)]' \                          ❸
    'harmonic_mean(nums)'                                 ❹
```

❶ 导入你想要测量的函数

❷ 导入设置所需的辅助函数

❸ 提前创建数据输入

❹ 只在执行中使用你想要测量的函数

现在运行命令。`timeit`模块将打印出分析统计信息，包括

+   运行代码以获取平均执行时间的次数（测量循环）

+   运行了多少组测量循环

+   所有测量循环组中的最佳执行时间

以下代码片段显示了`harmonic_mean`函数在我的 16 GB 内存和 2.2 GHz 6 核心处理器的 MacBook Pro 上的性能统计：

```
5 loops, best of 5: 52.8 msec per loop
```

`timeit`模块运行了五组五次测量的循环，最终发现`harmonic_mean`的调用平均可以在 52.8 毫秒内完成。你可能看到类似的结果，但它们可能根据你的硬件以及测量时的计算机使用情况而有所不同。`timeit`模块试图通过测量循环来考虑这些因素。最终，重要的是要记住，分析应该用于以相对方式比较一个解决方案与另一个解决方案。

将你的分析结果保存到某个地方以供以后参考，因为现在你将看到如何将这个计算速度提升到 CarCorp 所期望的水平。

## 4.2 为 Python 创建 C 扩展

当你编写代码或安装第三方包时，你正在扩展你的软件功能，使其超越 Python 单独所能提供的功能。通常，尽管如此，你仍然使用 Python 来实现这种扩展。就像你可以使用包来扩展功能一样，你也可以创建和使用用其他语言编写的扩展来提高性能。因为参考 Python 解释器是用 C 编程语言编写的，C 是这些扩展的常见选择，但人们也用 C++ ([`mng.bz/M0om`](http://mng.bz/M0om))、Rust ([`mng.bz/aPwY`](http://mng.bz/aPwY))，甚至 Fortran ([`mng.bz/gRgn`](http://mng.bz/gRgn)) 编写扩展。

你在第三章学习了 Python 构建后端，并使用 Setuptools 开始构建你的包的骨架。Setuptools 在构建来自其他语言的扩展方面具有强大的功能。其他构建后端可能对扩展的支持程度不同。每次考虑切换构建后端时，都要考虑候选后端在此领域满足你需求的能力。现在，你将继续使用 Setuptools 将 C 扩展集成到你的包中。

### 4.2.1 创建 C 扩展源代码

深入介绍 C 级代码的编写以供 Python 使用超出了本书的范围，但鉴于扩展在数值编程中是一个常见需求，了解如何将它们集成到 Python 包中是很重要的。与 Python 构建后端和前端一样，扩展及其构建工具可以根据需要替换到你的项目中，具体细节取决于你决定投资的工具。

为了让你接触到一个既有低门槛又可用的选项，你将使用 *Cython* ([`cython.org/`](https://cython.org/)) 将你的 `harmonic_mean` 函数转换为一个 C 扩展。不要与 CPython 混淆，它是 Python 的参考实现，Cython 是一个用于创建 Python C 扩展的编译器和语言。Cython 语言是 Python 的超集，在最基本的情况下，可以用来加速一些 Python 代码，而不需要做出大的改动。Cython 编译器将 Cython 源代码转换为优化的 C 代码，这些代码将在包构建过程中进行编译（见图 4.1）。

![图片](img/04-01.png)

图 4.1 扩展被编译成共享库，这些库包含在二进制 wheel 分发中。

Cython 源文件以 .pyx 结尾，可以包含 Python 或 Cython 代码。因为 Cython 语言是 Python 的超集，一个有效的 Python 程序也是一个有效的 Cython 程序。将你的 `harmonic_mean.py` 模块重命名为 `harmonic_mean.pyx` 并将其移动到 src/imppkg/ 目录下。现在你已经有了一个 Cython 源代码文件，你需要将 Cython 集成到你的包构建过程中。

### 4.2.2 将 Cython 集成到 Python 包构建中

你在第三章中学到，你可以在 pyproject.toml 文件中指定 Python 包构建过程的依赖项。Cython 本身就是一个 Python 包，因此你可以将其添加到构建依赖项列表中。这将确保在构建开始之前安装 Cython，并在编译过程中可用以将你的 Cython 文件转换为 C 代码。现在更新 pyproject.toml 文件中 `build-system` 部分的 `requires` 值，以包含 `"cython"`。

接下来，你需要确保你的 Cython 源文件包含在你的包中。你也在第三章中学到，当使用 Setuptools 时，你可以使用 MANIFEST.in 文件将非 Python 文件包含在你的包中。你使用了 `graft` 指令来包含来自 src/ 目录的所有非 Python 源文件。该表达式也包括所有 .pyx 文件。使用 `pyproject-build` 命令运行构建过程，并确认你的 Cython 文件如预期那样包含在包中。

现在你已经创建并将你的 Cython 代码包含在包中，你需要告诉 Cython 将其转换为 C 代码，以便进行编译。如果不执行此步骤，CarCorp 的朋友们只会收到原始的 .pyx 文件，这可能会让他们感到困惑。要运行 Cython，你需要创建一个名为 setup.py 的另一个文件。

为什么我看到 `setup.py` 文件被如此广泛地使用？

`setup.py` 文件已经一直是 Python 打包生态系统的一部分——它甚至早于 Setuptools。它在 2000 年的 PEP 229 ([`www.python.org/dev/peps/pep-0229/`](https://www.python.org/dev/peps/pep-0229/)) 中被引入，其目标是集中化打包配置发生的地方。你可能会看到许多不同的包仍在使用它，尽管它对于某些用例仍然是必要的，但你在第二章和第三章中学到的新的构建工作流程和工具旨在长期替代 `setup.py`。对于不需要在构建时确定任何动态信息的纯 Python 包，你可以使用 pyproject.toml 来定义你的构建，并使用 setup.cfg 作为使用 Setuptools 作为构建后端时的配置。

练习 4.2

在你的项目根目录中创建 `setup.py` 模块。该模块必须执行以下操作：

1.  导入 `setuptools.setup` 函数以挂钩到构建过程

1.  导入 `Cython.Build.cythonize` 函数以识别哪些 Cython 文件需要被转换

1.  使用 `cythonize` 命令并指定你的 Cython 文件路径，该路径相对于项目的根目录

1.  使用 `cythonize` 调用的结果将 `ext_modules` 关键字参数设置给 `setup` 函数

现在你已经创建了 `setup.py` 模块，你有一个配置，它将在包构建过程中将你的 Cython 文件转换为 C 代码，然后进行编译。现在运行构建。你应该在输出中看到以下新行，这有助于验证一切是否按预期工作：

+   Cython 作为构建依赖项已安装。

+   你的 Cython 文件被拉入源分布。

+   `build_ext` 过程是由你调用 `setuptools.setup` 触发的。

+   扩展被编译为二进制文件（macOS 和 Linux 上的 .so，或 Windows 上的 .pyd）并添加到二进制轮分布中。

```
...
Collecting cython                                ❶
...
copying src/imppkg/harmonic_mean.pyx
➥ -> first-python-package-0.0.1/src/imppkg      ❷
...
running build_ext                                ❸
building 'harmonic_mean' extension
...
adding 'harmonic_mean.cpython-39-darwin.so'      ❹
```

❶ Cython 被安装为一个构建依赖项。

❷ 你的 Cython 文件被复制到源分布中。

❸ Setuptools 构建你的扩展。

❹ 创建的二进制文件被复制到二进制轮分布中。

此外，你应在 dist/ 目录中看到你的二进制轮分布文件已更改名称。之前，它名为 first_python_package-0.0.1-py3-none-any.whl。现在，其名称将取决于你使用的系统和 Python 版本。在我的 MacBook Pro 上，使用 Python 3.10，文件名为 first_python_package-0.0.1-cp310-cp310-macosx_11_0_x86_64.whl。你将在本章后面了解更多关于为什么是这样的原因。现在，继续到下一节，你将在那里安装和配置你的 `harmonic_mean` 函数的 C 扩展版本。

### 4.2.3 安装和配置你的 C 扩展

你已经多次投入了构建你的包的工作，但你还没有安装它。在第二章中，你在你的包目录的根目录下创建了一个名为 .venv/ 的虚拟环境。你可以使用这个环境来测试你的包的安装。使用以下命令从你的项目的根目录使用 `pip` 模块来安装它：The `.` 表示 pip 应该将当前目录作为包安装：

```
$ py -m pip install .    ❶
```

❶ 将当前目录安装为包

命令完成后，你的 `first-python-package` 包将像从 PyPI 安装一样安装！你应该仍然能够导入你的 `harmonic_mean` 模块并使用 `harmonic_mean` 函数，但这次，它将解析为已安装的包而不是直接从源代码中。在 Python 解释器中尝试，如下面的代码片段所示：

```
$ py
...
>>> from imppkg.harmonic_mean import harmonic_mean
>>> harmonic_mean([0.65, 0.7])
0.674074074074074
```

因为你的纯 Python 版本可以作为 `harmonic_mean.harmonic_mean` 导入，但 C 扩展是从 `imppkg.harmonic_mean.harmonic_mean` 导入的，所以你需要更新设置步骤来配置这个新的实现。

练习 4.3

运行命令来测量你的 `harmonic_mean` 函数的 C 扩展版本的性能。和之前一样，你的设置步骤应该执行以下操作：

+   导入 `harmonic_mean` 函数

+   导入 `random.randint`

+   使用内置的 `random.randint` 函数创建一个包含一百万个介于 1 和 1,000 之间的随机数的列表

你要测量的代码应该是调用你的 `harmonic_mean` 函数，并使用随机数列表作为输入。

你看到了什么？将结果与你的早期对纯 Python 实现的测量结果进行比较。记住，你没有改变你必须写的代码——你只改变了文件名，并告诉 Cython 如何处理它。在我的系统中，这个改变单独导致了以下统计结果：

```
20 loops, best of 5: 18.5 msec per loop
```

你读得对——代码的 C 扩展版本可以运行得像 18.5 毫秒一样快，几乎比纯 Python 实现快三倍。而 Cython 做了所有繁重的工作！现在，关于那个二进制轮分布文件呢？

### 4.2.4 二进制轮分布的构建目标

虽然使用 Cython 获得的成绩可能被认为是一个容易的胜利，但它并非没有代价。当你仅使用 Python 编写包时，它们极其便携——任何运行兼容 Python 版本的系统都可以运行你的代码。一旦引入必须编译的代码，一切都会改变。

一些性能最优秀的编程语言能够通过静态类型、预定义内存分配以及在运行前进行的编译步骤来达到它们的速度。这些特性在计算密集型环境中非常有价值。不幸的是，许多这些相同的特性也依赖于它们运行的计算机架构和操作系统的知识。性能通常是通过利用这些系统的特性和行为来获得的，所以在一个地方有效的方法不一定在另一个地方也有效。在最坏的情况下，如果在错误的环境中运行，这实际上可能导致内存损坏和执行失败。

由于执行细节，这些语言的源代码通常必须为它将使用的每个架构和操作系统分别编译。再次看看 dist/目录中的二进制轮分布文件。其文件名分为几个重要部分（见图 4.2）。前两部分是标准化包名和版本。这些可能后面跟着一个可选的构建号。最后三部分是标识二进制轮兼容性的标签，如下所示：

+   *Python 版本*—代码必须执行的 Python 实现

+   *应用程序二进制接口（ABI）*—编译代码的二进制组织方式

+   *平台*—代码必须执行的操作系统和 CPU 架构

![图片](img/04-02.png)

图 4.2 二进制轮分布文件的结构

当你安装包时，你的包管理器将确定哪些二进制轮分布可用，并使用这些标签来识别它应该为你的系统下载哪些。例如，二进制轮分布文件 first_python_package-0.0.1-cp310-cp310-macosx_11_0_x86_64.whl 与 CPython 3.10 实现、CPython 3.10 API 以及运行在 x86 64 位 CPU 架构上的 macOS 11 操作系统兼容。

你可能会注意到这三个文件名部分与构建覆盖所有可能目标所需的二进制 wheel 分布数量有关。幸运的是，前两个部分——Python 实现和 ABI 版本——通常是相同的。另一方面，一些操作系统可以在不同的 CPU 架构上运行，所以这个单一标签实际上是两块信息。这一切都归结为你想要支持的 Python 实现、操作系统和 CPU 架构。这意味着你需要构建的二进制 wheel 分布的数量大致如下：

*N*[Python 实现] ∙ *N*[操作系统] ∙ *N*[CPU 架构]

以一个例子来说，在撰写本文时，NumPy 项目([`numpy.org/`](https://numpy.org/))支持 CPython 3.7、3.8 和 3.9，以及 PyPy 3.7。它支持这些在不同架构上针对 macOS、Linux 和 Windows 的每个版本。总的来说，每个 NumPy 发布版本提供了二十七个 wheel。这听起来像是一项大量工作，作为一个单独的维护者，这可能确实是正确的。但是，由于 NumPy 对于构建高性能数值软件对科学社区来说如此关键，项目维护者愿意不定期地投入这份努力，以提供用户始终需要的性能。

### 4.2.5 指定所需的 Python 版本

你可能构建的包只与特定 Python 版本中可用的功能或语法兼容。在这种情况下，最好在 setup.cfg 文件中指定这一点，因为当你最终发布你的包时，它只有在用户尝试使用兼容的 Python 版本安装它时才会可用。这减少了混淆和惊喜。

你可以使用 setup.cfg 文件中[options]部分的`python _requires`关键字来指定所需的 Python 版本或版本范围，使用与指定包版本相同的 PEP 440 ([`peps.python.org/pep-0440/`](https://peps.python.org/pep-0440/))版本规范符。现在就将这个添加到你的 setup.cfg 文件中。它应该看起来像以下这样：

```
[options]
...
python_requires = >=3.9
```

当用户尝试使用 Python 3.8 或更早版本安装你的包时，他们会看到一个消息，表明没有可用的兼容版本。

到目前为止，你已经构建了一个纯 Python wheel 和一个针对你的 Python 实现和平台的特定 wheel。这可能与像 NumPy 这样的项目所运作的规模相去甚远。幸运的是，一些工具已经出现，可以减轻构建这些 wheel 的负担，你将在第七章中了解更多关于它们的信息。现在，庆祝你已经构建了一个工作的 Python 包，并准备好处理 CarCorp 的第二项请求。

## 4.3 从 Python 包提供命令行工具

CarCorp 希望能够运行一个独立的命令来快速计算调和平均值。他们熟悉使用 shell 运行命令，但不太熟悉使用 Python 编写和运行脚本。幸运的是，大多数 Python 构建系统也支持这一点。你可以告诉这些系统，作为安装过程的一部分，代码的一部分应该作为可运行的命令公开。在接下来的章节中，你将了解 Setuptools 如何处理这种用例。

### 4.3.1 使用 Setuptools 入口点创建命令

Setuptools 允许你通过它所说的 *入口点* 向用户提供命令。入口点就像一扇门——进入和离开的地方。Setuptools 入口点提供了一种以可发现的方式进入包功能的方法。命名命令是暴露这些入口点的一种方式。

你可能熟悉在许多用于命令行使用的 Python 脚本中使用的 `if __name__ == "__main__":` 语法。当你运行 `python some.py` 时，`some.py` 的 `__name__` 将是 `"__main__"`，条件语句中的代码将运行。命令是这种概念的更通用和更灵活的版本。从高层次来看，你通过将命令的名称映射到函数的点分模块路径来在 Setuptools 中创建一个命令。例如，假设你想要一个名为 `harmony` 的命令，它从 `imppkg.harmonic_mean .harmonic_mean` 函数提供计算行为。而不是要求你运行 `python harmonic_mean.py` 并在代码中响应 `if __name__ == "__main__"`，入口点允许你运行 `harmony` 命令并指向一个调用 `imppkg.harmonic_ mean.harmonic_mean` 并带有命令参数的函数（见表 4.1）。

表 4.1 从 Python 模块执行代码的不同方式

| 方法 | 命令 | 是否需要安装 | 优点 | 缺点 |
| --- | --- | --- | --- | --- |
| 直接执行模块 | `$ py /path/to/package/src/imppkg/harmony.py [args]` | 否 |  | 代码内部的导入可能无法工作 |
| 作为可导入模块执行 | `$ py -m imppkg.harmony [args]` | 否（适用于任何可导入的代码） | 代码内部的导入可以工作 | 命令行较长，需要了解包结构 |
| 作为入口点执行 | `$ harmony [args]` | 是 | 命令简短，不需要了解包结构 |  |

要创建一个命令入口点，首先需要创建处理函数。

练习 4.4

在你的 src/imppkg/ 目录中添加一个新的 Python 模块，名为 `harmony.py`。在该模块内部，创建一个 `main` 函数，

+   使用 `sys.argv` 从命令行获取参数

+   将参数转换为浮点数列表

+   调用 `imppkg.harmonic_mean.harmonic_mean`，传入数字列表

+   打印计算出的数值平均值

记得导入 `sys` 和 `imppkg.harmonic_mean.harmonic_mean`。

在你的处理函数就位后，你现在可以配置 Setuptools 使其作为一个命令可用。你告诉 Setuptools 在 setup.cfg 文件的 `[options.entry_points]` 部分查找命令。这个部分是一个将入口点组映射到（命令名称，处理函数）对的表格。对于命令，入口点组是 `console_scripts`。你已经在你的打包冒险中使用了其中一个控制台脚本：`build` 工具提供了一个控制台脚本 `pyproject-build` 命令（[`mng.bz/2nBX`](http://mng.bz/2nBX)）。

有哪些其他的入口点类型？

Setuptools 的入口点系统非常灵活。`console_scripts` 组是创建命令行工具的惯例，但组可以是任何其他有效的字符串。如果它们同意一个入口点的约定，这可以用来协调跨包的功能，使得基于插件的架构成为可能。pytest，你将在第五章中了解更多信息，使用这种方法，其他人可以编写测试插件（[`mng.bz/R4jP`](http://mng.bz/R4jP)）。

不同的包可以在不知道具体信息的情况下找到彼此的软件，这是扩展性的强大功能（参见 Dane Hillard，“扩展性和灵活性”，《Python 高手实践》，Manning 出版公司，2020 年，第 147-142 页，[`mng.bz/m2N0`](http://mng.bz/m2N0)）。如果你想构建一个其他人可以扩展而无需你参与的包，这是你需要进一步探索的领域。

现在编写入口点部分。它应该看起来像以下片段：

```
...

[options.entry_points]              ❶
console_scripts =                   ❷
    harmony = imppkg.harmony:main   ❸
```

❶ Setuptools 查找入口点的位置

❷ 创建可运行命令的组

❸ 命令名称到处理函数的映射

现在你已经有一个处理函数，并且 Setuptools 知道通过 `harmony` 命令使其可用，现在是时候验证它是否正常工作了。现在将你的包重新安装到你的虚拟环境中。一旦完成，从你项目的根目录运行以下命令：

```
$ ./.venv/bin/harmony 0.65 0.7
```

你应该看到以下输出：

```
0.674074074074074

```

小贴士 注意，你必须包含 `.venv/bin/` 前缀来执行命令。当用户将你的包安装到他们的活动虚拟环境或基础 Python 版本中时，安装的命令将自动添加到他们的 PATH 中，前缀将不再必要。

你现在有一个可构建、可安装的 Python 包，它可以快速计算调和平均值。自信你已经满足了 CarCorp 所要求的功能，你决定想要用一些他们不知道需要的东西来让他们印象深刻。因为通常在控制台中工作意味着在文本墙中找到感兴趣的行，你希望 `harmony` 的输出非常突出。你决定想要添加彩色文本，但你没有时间学习 ANSI 转义序列。你决定安装另一个包来为你处理这个问题。

## 4.4 指定 Python 包的依赖关系

到目前为止，您的包尚未依赖于任何第三方 Python 包。现在您想添加一个，可能会诱使您直接使用 pip 将其安装到您的虚拟环境中。不幸的是，这对您的用户来说是不行的，因为他们也需要自己安装该包。记住第一章中提到的，包管理系统的价值之一就是依赖项解析和安装。您真正想要做的是指定给 Python 包管理工具，您的包有一个依赖项，并让他们为您管理安装。这将帮助您获取依赖项，但也会帮助您的用户获取它。这是一个全赢的局面！

为包指定依赖项类似于使用类似 requirements.txt 文件列出依赖项的熟悉方法，但有以下两个关键区别：

+   依赖项需要指定在您的构建系统可以看到它们的地方，这样依赖项就可以被纳入包管理器使用的元数据中，以解析和安装依赖项。

+   依赖项应尽可能宽松地指定，以最大化用户的兼容性。

重要：强调最后一点：当包不需要时，应避免将其锁定到确切版本。想象一下，我和你各自创建了一个包，它们都依赖于`requests`包。现在想象一下，有人想在他们的项目中使用它们。他们安装了您的包，但当尝试安装我的包时，他们收到一个错误，说我的包依赖于`requests==2.1.1`，而您的包依赖于`requests==2.1.2`。这个问题没有前进的道路，因为解决一个包的问题会为另一个包创造问题。

如果我们双方都将我们的包依赖于`requests>=2.1.1,<3`，那么对于用户来说，任何大于 2.1.0 且小于 3.X 版本的 requests 都将适用。随着用户安装更多具有更多依赖项指定的包，这确保了我们不会不必要地缩小他们有效依赖项组合的空间。

使用更宽松的依赖定义对包的另一个好处是，您可以更快地发现由上游包引起的问题。如果您将版本锁定在确切版本上六个月，然后稍后尝试升级，您可能会发现一系列问题，并需要花费整整一天的时间来恢复速度。如果您宽松地定义依赖项，您将在开发测试过程中重新安装包的依赖项时发现这些问题。最初处理这些问题可能会感到令人畏惧，但您会欣赏定期对这些相对较小的更改进行迭代，而不是每隔几个月就要扑灭一场所谓的“大火”。

Setuptools 在 setup.cfg 文件的 `[options]` 部分的 `install_requires` 键中查找包依赖项。`install_requires` 的值是一个使用与 requirements.txt 文件中相同的语法指定的依赖项列表。为了给 `harmony` 命令的输出添加一些颜色，你将使用 `termcolor` 包。截至本文撰写时，termcolor 的最新版本是 1.1.0。因为你不会测试早期版本，并且你信任它们至少在 2.0.0 版本发布之前维护现有功能，你可以指定 `termcolor>=1.1.0,<2` 作为版本。

现在添加 `install_requires` 键。它应该看起来像以下片段：

```
[options]
...
install_requires =
    termcolor>=1.1.0,<2
```

现在，当你的包安装后，pip 也会下载并安装 `termcolor` 的最新 1.X 版本。有了这个，你就可以在你的 `harmony.py` 模块中使用 `termcolor`。不要使用内置的 `print` 函数来打印调和平均值的计算结果，而是导入并使用 `termcolor.cprint` 函数。这个函数比 `print` 函数接受更多的参数，如下所述：

+   可选的前景色指定符，例如 `'red'` 或 `'green'`

+   可选的背景颜色指定符，例如 `'on_cyan'` 或 `'on_red'`

+   样式列表的 `attrs`，例如 `['bold', 'italic']`

练习 4.5

将 `harmony.py` 模块中的 `print` 调用替换为对 `termcolor.cprint` 的调用。文本应该是粗体红色，背景为青色。重新安装你的包并重新运行 `harmony` 命令以确认输出看起来如你所预期。

看起来很壮观吗？如果不是，请尝试调整 `termcolor` 的值，找到你喜欢的配色方案。

你现在有一个相当完善的版本，可以考虑将其发送给 CarCorp。但你有一种不安的感觉，他们很快就会要求更多功能。当你准备好时，继续阅读第五章，了解如何将你的测试套件集成以验证你的更改，随着你的包的增长。

## 练习答案

**4.1**

```
def harmonic_mean(nums):
    return len(nums) / sum(1 / num for num in nums)
```

**4.2**

```
from setuptools import setup
from Cython.Build import cythonize

setup(
    ext_modules=cythonize("src/imppkg/harmonic_mean.pyx"),
)
```

**4.3**

```
$ py -m timeit \
    --setup 'from imppkg.harmonic_mean import harmonic_mean' \
    --setup 'from random import randint' \
    --setup 'nums = [randint(1, 1_000_000) for _ in range(1_000_000)]' \
    'harmonic_mean(nums)'
```

**4.4**

```
import sys

from imppkg.harmonic_mean import harmonic_mean

def main():
    nums = [float(arg) for arg in sys.argv[1:]]
    print(harmonic_mean(nums))
```

**4.5**

```
...

from termcolor import cprint

...

    cprint(harmonic_mean(nums), 'red', 'on_cyan', attrs=['bold'])
```

## 摘要

+   通过首先使用像 Cython 这样的高级翻译层来探索非 Python 扩展。

+   提供非 Python 扩展可以获得运行时性能，但会增加构建时间复杂度，无论是对你还是对你的消费者。

+   你的包的入口点提供了比仅仅导入代码更多与它的行为交互的方式。

+   利用包管理系统的力量来为你处理依赖项解析。
