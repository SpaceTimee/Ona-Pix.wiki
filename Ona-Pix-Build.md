## 0. 前期准备
1. 安装较新版本的 [Windows](https://www.microsoft.com/zh-cn/software-download) & [Visual Studio](https://visualstudio.microsoft.com/zh-hans/downloads/) & [.Net5 开发环境](https://dotnet.microsoft.com/zh-cn/download/dotnet/5.0) 并适当配置
2. 克隆本项目

## 1. 构建 Ona-Pix-Smms.exe (也可参考步骤2获取)
1. 克隆本项目
2. 使用 PyInstaller 将 Ona-Pix-Smms 项目下的 MainPy.py 打包为 Ona-Pix-Smms.exe
3. 将 Ona-Pix-Smms.exe 放置在 Ona-Pix.exe 的生成目录下

## 2. 获取 Ona-Core.dll & Ona-Pix-Secret.dll & Sheas-Core.dll
1. 下载克隆文件对应版本的 Ona Pix Setup.exe 并运行
2. 在安装目录下找到 Ona-Core.dll, Ona-Pix-Secret.dll 以及 Sheas-Core.dll
3. 在 Ona-Pix 项目的依赖项中引用这些文件

## 3. 构建 Ona-Pix.exe
1. 还原 Ona-Pix 项目所需的 Nuget 包
2. 编译 Ona-Pix 项目并生成即可