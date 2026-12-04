========================================
Python虚拟环境
========================================

pip
===============

升级 pip
---------------------------

.. code-block:: pycon

  >>> pip install --upgrade pip
  >>> pip install -U pip
  >>> python -m ensurepip --upgrade # 没有pip,安装pip
  >>> python -m ensurepip --default-pip # 没有pip,安装pip


查询软件包
---------------------------

查询当前环境安装的所有软件包

>>> pip list

查询pypi上含有某个名字的包

>>> pip search pkg 

查询当前环境中可升级的包

>>> pip list --outdated

查询一个包的详细内容

>>> pip show pkg

下载软件包
---------------------------

不安装软件包的情况下载软件到本地

>>> pip download --destination-directory /local/wheels -r requirements.txt 

指定目录中安装软件包,不从pypi上安装

>>> pip install --no-index --find-links=/local/wheels -r requirements.txt 

从下载的包中,自己构建生成wheel文件

.. code-block:: pycon

  >>> pip install wheel
  >>> pip wheel --wheel-dir=/local/wheels -r requirements.txt

安装软件
---------------------------

.. code-block:: shell
    
  # 下载非二进制的包
  pip download --no-binary=:all: pkg 

  # 安装非二进制的包
  pip install pkg --no-binary


安装用户私有软件包
---------------------------

>>> pip install --user pkg

升级软件包
---------------------------

>>> pip install --upgrade pkg 

更新所有从软件包
---------------------------

>>> pip list --outdated --format=columns | tail -n +3 | awk '{print $1}' | xargs -n1 pip install -U

这个命令的执行步骤如下：

1. pip list --outdated --format=columns：列出所有过时的包，并以列格式输出。
#. tail -n +3：跳过前两行（表头）。
#. awk '{print $1}'：从每一行中提取第一个字段，即包的名称。
#. xargs -n1 pip install -U：对每个包执行 pip install -U 命令来更新。

Virtualenv 
============================

.. code-block:: shell
   
  virtualenv -p /usr/bin/python3/bin/python3 venv 
  source /venv/bin/active
  deactivate

  python -m venv .venv

  pip freeze > requirements.txt # 导出当前环境的包列表
  pip install -r requirements.txt # 安装requirements.txt中的包
 
Virtualenvwrapper 
=============================

.. code-block:: shell

  pip install virtualenvrapper 
  # 配置.barshrc 
  export WORKON_HOME=$HOME/.virtualenvs  # 指定目录
  export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python
  export VIRTUALENVWRAPPER_VIRTUALENV_ARGS='--no-site-packages' # 隔离系统site-packages 
  export PIP_VIRTUALENV_BASE=$WORKON_HOME
  export PIP_RESPECT_VIRTUALENV=true
  if [[ -r /usr/local/bin/virtualenvwrapper.sh ]]; then
    source /usr/local/bin/virtualenvwrapper.sh
  else
    echo "WARNING: Can't find virtualenvwrapper.sh"
  fi 

  # 创建使用虚拟环境
  mkvirtualenv your_project #创建
  rmvitualenv your_project #删除
  workon  # 列出项目
  workon your_project # 进去某个项目

Pyenv 
==============================

.. code-block:: shell
    
  pip install pyenv 
  pip install pyenv-virtualenv 
  pip install pyenv-virtualenvwrapper 

  # 配置.barshrc 
  # ---pyenv---
  export PATH="$HOME/.pyenv/bin:$PATH"
  eval "$(pyenv init -)"
  eval "$(pyenv virtualenv-init -)"

  # pyenv 使用方式
  pyenv install -l # 获取安装列表
  pyenv install 3.7.1 # 安装python3.7
  pyenv global 3.7.1 # 设置全局python
  pyenv virtualenv test-pyenv-venv # 创建虚拟包
  pyenv activate test-pyenv-venv # 进入虚拟环境
  pyenv deactivate  # 退出

pipenv 
===============================

安装pipenv
--------------------------

使用命令 ``pipenv install``，可在当前目录下创建 ``Pipfile`` 、 ``Pipfile.lock`` 文件，在虚拟环境目录下新增一个虚拟环境

**Pipfile** 文件： 用于保存项目的python版本、依赖包等相关信息 。

.. literalinclude:: ./code/p03/Pipfile
  :encoding: utf-8
  :language: text
    

- source 用来设置仓库地址，即指定镜像源下载虚拟环境所需要的包
- packages 用来指定项目依赖的包，可以用于生产环境和生成requirements文件
- dev-packages 用来指定开发环境需要的包，这类包只用于开发过程，不用与生产环境。
- requires 指定目标Python版本
- scripts 添加自定义的脚本命令，并通过 pipenv run + 名称 的方式在虚拟环境中执行对应的命令 。
- pipenv run django 相当于 执行命令 pipenv run python manage.py runserver 0.0.0.0:8080
- Pipfile 文件可以复制到其他项目内，通过执行 ``pipenv install`` 命令， 根据这个 Pipfile 文件生成虚拟环境和依赖包的安装

指定目录存放虚拟环境
存放虚拟环境的目录默认指定是 ``C:\Users\zhengpanone\.virtualenvs`` 目录下。
如果不想将虚拟环境的安装目录放到C盘，也可以指定目录存放，只需要在电脑系统环境变量下面添加工作目录：

|image1|

指定python版本创建虚拟环境
>>>>>>>>>>>>>>>>>>>>>>>>>>>

>>> pipenv install --python +版本号

可指定python版本创建虚拟环境。
也可以通过：

>>> pipenv install --two           # 创建指定python2.x版本的虚拟环境
>>> pipenv install --three         # 创建指定python3.x版本的虚拟环境


安装到dev环境
>>>>>>>>>>>>>>>>>>>>

安装调试工具、性能测试工具、python语法工具，这些内容仅在本地环境有用，生产环境不需要这些。

比如单元测试相关的包unittest、pytest，只在开发阶段有用，为了和生产环境的包区分开来，可以通过命令 pipenv install --dev + 包名将其归类到【dev-packages】下。

例如安装pytest到开发环境

>>> pipenv install --dev pytest

.. code-block:: shell
   
  pip install pipenv

  pip install pipenv --user [username] 
  # -user 指定将pipenv 安装在该用户主目录下

  # 创建虚拟环境

  cd project1
  pipenv install

  # pipenv install 
  # 是安装已经提供的包并将它们加入到Pipfile中（Pipfile是python包依赖文件，列出了项目中所有包的依赖，
  # 这是pipenv相当大的创新，对应的是Pipfile.lock文件）(Pipfile和Pipfile.lock两个文件互相配合，完成虚拟环境的管理工作。)，这里同时创建了项目的虚拟环境。


pipenv install的时候有三种逻辑：

 - 如果目录下没有Pipfile和Pipfile.lock文件，表示创建一个新的虚拟环境；
 - 如果有，表示使用已有的Pipfile和Pipfile.lock文件中的配置创建一个虚拟环境；
 - 如果后面带诸如django这一类库名，表示为当前虚拟环境安装第三方库。

.. code-block:: shell
   
  # 激活虚拟环境
  pipenv shell
  # 退出虚拟环境
  exit
  # 安装和卸载第三方库
  pipenv install flask
  pipenv uninstall flask
  pipenv uninstall --all # 在项目所在虚拟环境中卸载所有包，并在Pipfile文件移除包名
  pipenv uninstall --all --dev	# 在项目所在虚拟环境中卸载所有dev环境的包，并在Pipfile文件移除包名
  pipenv update flask
  pipenv update  # 在项目所在虚拟环境中更新所有包
  pipenv update --outdated # 在项目所在虚拟环境中查看已过期的包的信息
  pipenv lock # 根据项目所在虚拟环境的Pipfile文件生成/更新Pipfile.lock文件中的依赖包信息
  pipenv --where # 查看项目位置
  pipenv --venv	 # 查看虚拟环境位置
  pipenv --py # 查看虚拟环境python解释器位置
  pipenv graph	 #查看依赖包信息
  pipenv --rm # 删除虚拟环境

  pipenv run python your_script.py #pipenv虚拟环境运行python命令


pipenv 具有下列的选项：

.. code-block:: bash
   
  pipenv
  Usage: pipenv [OPTIONS] COMMAND [ARGS]...

  Options:
  --update         更新Pipenv & pip
  --where          显示项目文件所在路径
  --venv           显示虚拟环境实际文件所在路径
  --py             显示虚拟环境Python解释器所在路径
  --envs           显示虚拟环境的选项变量
  --rm             删除虚拟环境
  --bare           最小化输出
  --completion     完整输出
  --man            显示帮助页面
  --three / --two  使用Python 3/2创建虚拟环境（注意本机已安装的Python版本）
  --python TEXT    指定某个Python版本作为虚拟环境的安装源
  --site-packages  附带安装原Python解释器中的第三方库
  --jumbotron      不知道啥玩意....
  --version        版本信息
  -h, --help       帮助信息

pipenv 可使用的命令参数：

.. code-block:: bash
   
  Commands:
    check      检查安全漏洞
    graph      显示当前依赖关系图信息
    install    安装虚拟环境或者第三方库
    lock       锁定并生成Pipfile.lock文件
    open       在编辑器中查看一个库
    run        在虚拟环境中运行命令
    shell      进入虚拟环境
    uninstall  卸载一个库
    update     卸载当前所有的包，并安装它们的最新版本





.. |image1| image:: ./image/p03/设置虚拟环境目录.png

uv
===============================

安装uv
--------------------------

.. code-block:: shell

  # 脚本安装
  # macOS 和 Linux
  curl -LsSf https://astral.sh/uv/install.sh | sh

  # Windows PowerShell
  powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

  # 包管理器安装
  # macOS (Homebrew)
  brew install uv

  # Windows (Scoop)
  scoop install uv

  # 通过 pip 安装
  pip install uv

镜像配置
-------------------

有几种方式

- 全局配置镜像
- 环境变量方式
- 项目级别
  

全局配置 pip 镜像
>>>>>>>>>>>>>>>>>>>>>>>>>>>

编辑 ``~/.config/uv/config.toml``

.. code-block:: shell

  mkdir -p ~/.config/uv
  nano ~/.config/uv/config.toml

写入 ``~/.config/uv/config.toml``

.. code-block:: toml
  :name:  ~/.config/uv/config.toml

  [python]
  index-url = "https://pypi.tuna.tsinghua.edu.cn/simple"

  [install]
  python-builds-url = "https://mirrors.tuna.tsinghua.edu.cn/uv/python/"

环境变量
>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  export UV_EXTRA_INDEX_URL=https://mirrors.aliyun.com/pypi/simple


项目级别配置
>>>>>>>>>>>>>>>>>>>>>>>>>>>

方式1: 在项目根目录创建： ``.uv/config.toml``

  内容同样可以写：

  .. code-block:: toml
    :name: .uv/config.toml

    [python]
    index-url = "https://pypi.tuna.tsinghua.edu.cn/simple/"

  这样不会影响其他项目。

方式2: 在pyproject.toml 中添加：

  .. code-block:: toml
    :name: pyproject.toml

    [[tool.uv.index]]
    url = "https://pypi.tuna.tsinghua.edu.cn/simple/"
    default = true

方式3: 在uv.toml 中添加：

  .. code-block:: toml
    :name: uv.toml

    [[index]]
    url = "https://pypi.tuna.tsinghua.edu.cn/simple/"
    default = true

uv.toml是什么
::::::::::::::::::

uv.toml是用于 工作区（workspace） 配置的，不是单个项目的配置

.. code-block:: bash

  # 创建工作区（包含多个项目）
  mkdir my-workspace && cd my-workspace
  touch uv.toml

示例 uv.toml（工作区配置）：

.. code-block:: toml

  [tool.uv.workspace]
  members = ["project-a", "project-b"]


项目模式
--------------------------

项目初始化
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  # 初始化一个新项目
  uv init my_uv_test
  cd my_uv_test
  # 查看项目结构
  tree .

  .
  ├── main.py
  ├── pyproject.toml
  └── README.md

项目中存在pyproject.toml创建虚拟环境

.. code-block:: shell

  uv venv

pyproject.toml 管理依赖

.. code-block:: toml

  [build-system]
  requires = ["uv"]
  build-backend = "uv"

  [project]
  name = "my_uv_test"
  version = "0.1.0"
  description = "Add your description here"
  readme = "README.md"
  requires-python = ">=3.12"
  dependencies = []

速查表
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

    uv init                # 建项目
    uv add pkg             # 加依赖
    uv add --dev pkg       # 加开发依赖
    uv remove pkg          # 删依赖
    uv sync                # 装环境
    uv run python x.py     # 跑脚本
    uv run pytest          # 跑测试
    uv python install 3.12 # 装解释器
    uv venv                # 建 venv
    uv tree                # 依赖树
    uvx ruff check .       # 临时跑工具

管理依赖
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell
  
  # 安装项目依赖（从 pyproject.toml）
  uv pip install -e .

  # 安装开发依赖
  uv pip install -e ".[dev]"

  # 安装所有可选依赖
  uv pip install -e ".[dev,docs,web]"

  # 生成锁定文件
  uv pip freeze > requirements.lock

  # 同步依赖（确保环境与 requirements.txt 完全一致）
  uv pip sync requirements.txt

  # 添加运行时依赖
  uv add requests

  # 添加指定版本
  uv add "requests>=2.31.0"

  # 添加开发依赖（pytest、ruff 等）
  uv add --dev pytest ruff

  # 从 requirements.txt 批量导入
  uv add -r requirements.txt

  # 移除依赖
  uv remove requests`

  uv tree                   # 看依赖树
  uv remove requests        # 删依赖
  uv lock                   # 只更新锁文件不装包

运行代码（免激活虚拟环境）
>>>>>>>>>>>>>>>>>>>>>>>

``uv run`` 是日常最常用的命令。它在执行前会自动校验锁文件与环境的一致性，确保依赖处于锁定版本：

.. code-block:: shell

  uv run main.py
  uv run pytest
  uv run python -c "print('hello')"

锁文件与同步
>>>>>>>>>>>>>>>>>>>>>>>

``uv.lock`` 是跨平台的精确锁文件，必须提交到版本控制，以确保任何机器上都能复现完全一致的环境。

.. code-block:: shell

  # 手动同步环境（通常在 CI 或拉取代码后使用）
  uv sync

  # 严格按锁文件安装，若不一致则报错（适合生产部署）
  uv sync --locked

  uv sync                   # 按 pyproject.toml + uv.lock 装环境
  uv sync --frozen          # CI 用：严格按 lock，不偷偷改 lock
  uv sync --locked          # lock 不一致就报错，不自动改
  uv sync --upgrade         # 升级全部依赖
  uv sync --upgrade-package fastapi

构建与发布
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  uv build                    # 构建 sdist 和 wheel 到 dist/
  uv publish                  # 发布到 PyPI（需配置凭据）

脚本模式：单文件依赖管理
-----------------------------

uv 支持 PEP 723 内联元数据，让单个 .py 文件自带依赖声明，无需项目结构。

为脚本添加依赖
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  uv add --script cities.py pandas

这会在``cities.py``顶部插入一段 TOML 注释：

.. code-block:: python

  # /// script
  # requires-python = ">=3.9"
  # dependencies = [
  #     "pandas>=2.3.3",
  # ]
  # ///
  import pandas
  # ...

直接运行
>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  uv run cities.py

uv 会自动创建临时环境，安装声明的依赖并执行脚本。这对于分享工具脚本、数据小任务非常方便。

工具管理：替代 pipx
--------------------------

uv 可以隔离运行或安装命令行工具，不污染全局环境。

临时运行（一次性）
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  uvx ruff check .
  uvx black --check .
``uvx`` 是 ``uv tool run`` 的别名，工具在临时环境中运行后即清理。

永久安装
>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  uv tool install ruff
  uv tool list
  uv tool uninstall ruff


Python 版本管理：替代 pyenvuv 
---------------------------------

可以自行下载和管理 Python 解释器，无需系统预装。

.. code-block:: shell

  # 安装指定版本
  uv python install 3.12

  # 查看可用与已安装版本
  uv python list

  # 为当前项目锁定 Python 版本（写入 .python-version）
  uv python pin 3.12

  
当项目目录存在 ``.python-version`` 时，uv 会自动使用对应版本创建环境。

pip 兼容接口：平滑迁移
---------------------------------

如果你有大量基于 ``pip`` 的现有工作流，可以使用 ``uv pip`` 子命令获得速度提升，而无需立即切换到项目模式。

.. code-block:: shell

  # 创建虚拟环境（替代 python -m venv / virtualenv）
  uv venv

  # 安装包（替代 pip install）
  uv pip install requests

  # 从 requirements.txt 安装
  uv pip install -r requirements.txt

  # 导出依赖
  uv pip freeze > requirements.txt

  # 编译锁定（替代 pip-compile）
  uv pip compile requirements.in -o requirements.txt

  # 精确同步（替代 pip-sync）
  uv pip sync requirements.txt

注意： ``uv pip`` 接口与原生 pip 并非 100% 等价，在复杂索引认证、构建隔离等场景下可能存在差异。建议新项目直接使用项目模式，旧项目逐步迁移。

进阶配置
---------------------

缓存管理
>>>>>>>>>>>>>>>>

uv 使用全局缓存来加速重复安装。缓存位置可通过环境变量 ``UV_CACHE_DIR`` 自定义（适合磁盘空间受限的服务器环境）。

.. code-block:: shell
    
  uv cache dir       # 查看缓存路径
  uv cache clean     # 清空缓存
  uv cache prune     # 清理过期条目

