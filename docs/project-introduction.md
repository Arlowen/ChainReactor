# ChainReactor 项目介绍

## 概述

ChainReactor 是一个面向 IntelliJ IDEA 的工具窗插件，目标是把多模块项目中原本分散的构建脚本组织成一条可视化、可复用、可串行执行的流水线。

它主要解决下面几类问题：

- 多模块项目需要按固定顺序依次构建，但手工切换目录执行脚本效率低。
- 构建步骤分散在多个子项目中，缺少统一的状态反馈和日志输出。
- 同一套构建链路需要反复复用，希望能保存为模板并一键运行。

当前版本的核心能力包括：

- 自动扫描项目根目录下的 Maven / Gradle 子模块。
- 支持拖拽排序、启用/禁用模块、为单个模块配置自定义命令。
- 按顺序串行执行流水线，并在 IDE 内输出统一日志和状态。
- 支持保存 Profile，用于复用常见构建链路。
- 支持执行超时、失败即停或失败继续两种策略。
- 支持手动添加不在当前项目根目录下的外部目录。

项目定位可以理解为：把“多模块脚本编排”嵌入到 IntelliJ IDEA 中，用一个轻量的插件替代频繁切换终端、手工维护命令顺序和重复执行脚本的过程。

## 快速开始

### 环境要求

- IntelliJ IDEA 2024.2 及以上版本
- JDK 21
- 项目自带 Gradle Wrapper
- 可用的 `/bin/bash` 环境

注意：当前脚本执行逻辑直接通过 `/bin/bash -c` 启动命令，因此更适合 macOS、Linux 或带 Bash 环境的系统。

### 1. 本地启动插件开发环境

在项目根目录执行：

```bash
./gradlew runIde
```

该命令会启动一个用于调试插件的 IntelliJ IDEA 沙箱实例，你可以在其中直接验证工具窗、设置页和脚本执行逻辑。

### 2. 构建可安装插件包

```bash
./gradlew buildPlugin
```

构建完成后，插件包位于：

```text
build/distributions/
```

然后在 IntelliJ IDEA 中通过 `Settings/Preferences -> Plugins -> Install Plugin from Disk...` 安装生成的 zip 包。

### 3. 在项目中使用 ChainReactor

1. 打开 `View -> Tool Windows -> ChainReactor`。
2. 点击刷新按钮扫描当前项目下的构建模块。
3. 确保每个模块目录中存在默认脚本 `./all_build.sh`，或者双击模块为其设置自定义命令。
4. 按需要拖拽调整顺序，或通过左侧复选框启用/禁用模块。
5. 点击运行按钮执行整条流水线。
6. 如果这套配置需要重复使用，可以保存为 Profile，后续一键运行。

### 4. 默认脚本约定

当前代码中的默认执行入口是模块目录下的：

```bash
./all_build.sh
```

仓库根目录自带了一个示例脚本 [`all_build.sh`](../all_build.sh)，用于完成插件自身的清理和打包：

```bash
./gradlew clean
./gradlew buildPlugin
```

如果你的模块不使用 `all_build.sh` 这一约定，推荐直接给模块配置自定义命令，例如：

```bash
./gradlew clean test
```

```bash
mvn clean package -DskipTests
```

### 5. 常用开发命令

```bash
./gradlew test
./gradlew buildPlugin
./gradlew runIde
```

## 实现原理

### 总体架构

ChainReactor 的实现可以分成 4 个层次：

1. 插件入口与注册层：负责把工具窗、设置页、动作注册到 IntelliJ 平台。
2. 模块与状态层：负责扫描模块、抽象构建对象、持久化顺序和 Profile。
3. 执行引擎层：负责按顺序执行模块、处理失败策略、停止和超时。
4. UI 展示层：负责列表交互、状态刷新、日志控制台和 Profile 操作。

对应关系如下：

```mermaid
flowchart LR
    A["plugin.xml 注册入口"] --> B["Tool Window Panel"]
    B --> C["ModuleScanner 扫描模块"]
    B --> D["ModuleOrderState 读取顺序和 Profile"]
    B --> E["PipelineExecutor 串行执行"]
    E --> F["ScriptRunner 执行 Bash 命令"]
    F --> G["ConsoleView 实时输出日志"]
    B --> H["ChainReactorSettings 读取全局设置"]
```

### 1. 插件入口与扩展注册

插件元数据定义在 `src/main/resources/META-INF/plugin.xml` 中，主要完成以下注册：

- 注册 `ChainReactor` 工具窗。
- 注册 `Settings -> Tools -> ChainReactor` 配置页。
- 注册应用级设置服务 `ChainReactorSettings`。
- 注册项目级状态服务 `ModuleOrderState`。
- 注册两个动作：
  - `RunScriptAction`：从 Tools 菜单执行任意 Shell 脚本。
  - `AddToChainReactorAction`：在项目目录右键菜单中把某个目录加入待编排列表。

这意味着 ChainReactor 不是独立应用，而是完全依附于 IntelliJ Platform 生命周期运行。

### 2. 模块发现与数据模型

模块扫描由 `ModuleScanner` 完成，扫描逻辑非常直接：

- 读取当前 IntelliJ 项目的根目录。
- 遍历一级子目录。
- 只要子目录中包含 `pom.xml`、`build.gradle`、`build.gradle.kts`、`settings.gradle` 或 `settings.gradle.kts` 中任意一种文件，就把它识别为可构建模块。
- 再把用户通过右键手动添加的目录合并进来。
- 过滤掉已经被用户移除的模块。

每个模块会被抽象成一个 `BuildModule`，主要字段包括：

- `id`：基于路径哈希生成的唯一标识。
- `name`：目录名，用于 UI 显示。
- `workingDir`：脚本执行目录。
- `scriptPath`：默认脚本路径，当前固定为 `./all_build.sh`。
- `customCommand`：用户为某个模块覆盖的实际命令。
- `enabled`：是否参与流水线执行。

这里的设计重点是：扫描阶段只负责“找到模块”，真正执行什么命令则由默认脚本约定和用户配置共同决定。

### 3. 状态持久化

ChainReactor 把持久化分成两类：

- 项目级状态：`ModuleOrderState`
- 应用级状态：`ChainReactorSettings`

`ModuleOrderState` 保存到 IntelliJ 的 workspace 文件中，主要记录：

- 模块顺序
- 模块自定义命令
- 模块启用/禁用状态
- 手动添加的项目路径
- 已移除项目
- 已保存的 Profile

Profile 本质上就是一份流水线快照，内部包含：

- 模块顺序
- 禁用模块集合
- 模块级命令覆盖

`ChainReactorSettings` 保存全局配置，当前包含：

- `timeoutSeconds`
- `continueOnFailure`
- `scriptName`

其中前两个已经接入执行链路；`scriptName` 已在设置页中暴露，但当前默认执行入口在代码里仍然是 `./all_build.sh`，因此如果需要不同命令，现阶段更可靠的方式是直接配置模块级自定义命令。

### 4. 工具窗与交互流程

工具窗主界面由 `ChainReactorToolWindowPanel` 负责组装，界面上主要有三块：

- 模块列表
- Profile 列表
- 日志控制台

模块列表支持：

- 刷新扫描
- 拖拽排序
- 单击启用/禁用
- 双击编辑自定义命令

当列表变化时，界面会把最新顺序写回 `ModuleOrderState`，因此用户下次打开项目时仍能恢复上次的编排结果。

Profile 列表则用于保存和运行预设流水线。运行 Profile 时不会直接改写当前主列表，而是基于保存时的快照重建一份待执行模块集合，并在独立日志页签中输出结果。

### 5. 串行执行引擎

流水线执行由 `PipelineExecutor` 负责。它的核心思路是“单线程顺序调度 + 状态回调驱动 UI 刷新”：

1. 启动前先读取全局设置。
2. 把待执行模块状态初始化为 `PENDING`。
3. 按列表顺序逐个执行模块。
4. 每个模块开始前切换为 `RUNNING`。
5. 执行成功后标记为 `SUCCESS`。
6. 执行失败后标记为 `FAILED`，再根据 `continueOnFailure` 决定是继续后续模块还是把后续模块标记为 `SKIPPED`。
7. 用户触发停止时，当前执行被终止，剩余模块标记为 `SKIPPED`。

为了避免阻塞 UI，真正的命令执行会切换到协程的 `Dispatchers.IO` 线程池中完成，而 UI 状态刷新则通过 IntelliJ 的 UI 线程回调处理。

### 6. 脚本执行与日志输出

真正落地执行命令的是 `ScriptRunner`。它基于 IntelliJ 平台提供的 `GeneralCommandLine` 和 `OSProcessHandler` 封装了一个同步执行器，关键步骤如下：

1. 校验工作目录是否存在。
2. 如果没有自定义命令，则解析默认脚本路径，并在需要时自动补可执行权限。
3. 使用 `/bin/bash -c <command>` 启动进程。
4. 监听标准输出、标准错误和系统输出。
5. 将输出实时写入 `ConsoleView`。
6. 使用 `CountDownLatch` + 超时控制等待执行完成。
7. 超时或用户停止时销毁当前进程。

这种实现方式的优点是：

- 与终端脚本的兼容性较好。
- 可以把日志直接复用 IntelliJ 的控制台组件展示。
- 便于后续继续扩展超时、终止、分级输出等能力。

### 7. 一次完整执行链路

下面是一条典型的运行路径：

```text
打开工具窗
-> 扫描模块
-> 从项目状态恢复顺序 / 启用状态 / 自定义命令
-> 用户调整列表或选择 Profile
-> PipelineExecutor 串行调度
-> ScriptRunner 调用 /bin/bash -c 执行命令
-> ConsoleView 实时展示日志
-> UI 更新每个模块的状态
-> 执行结束后输出最终结果
```

## 适用场景

ChainReactor 适合下面几类项目：

- 需要按固定顺序构建多个模块的单仓项目
- 同一开发者经常重复执行同一套模块构建流程
- 希望在 IDE 内完成脚本编排、执行和日志查看，而不是频繁切换终端

如果未来要继续演进，这个项目也很适合往以下方向扩展：

- 支持递归扫描更深层的模块目录
- 支持并行或带依赖关系的任务编排
- 把 `scriptName` 正式接入扫描和执行逻辑
- 支持更多构建系统或更丰富的 Profile 元数据
