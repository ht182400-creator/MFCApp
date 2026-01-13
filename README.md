# MFC 应用程序项目

这是一个使用 Microsoft Foundation Classes (MFC) 创建的 Windows 桌面应用程序项目。

## 项目结构

```
MFCApp/
├── MFCApp.vcxproj          # Visual Studio 项目文件
├── MFCApp.vcxproj.filters  # 项目过滤器文件
├── stdafx.h                 # 预编译头文件
├── stdafx.cpp              # 预编译头实现
├── targetver.h             # 目标版本定义
├── resource.h              # 资源头文件
├── MFCApp.h                # 主应用程序类头文件
├── MFCApp.cpp              # 主应用程序类实现
├── MFCAppDlg.h             # 对话框类头文件
├── MFCAppDlg.cpp           # 对话框类实现
├── MFCApp.rc               # 资源脚本文件
└── res/                    # 资源文件夹
    ├── MFCApp.rc2          # 资源脚本包含文件
    └── MFCApp.ico          # 应用程序图标（需要添加）
```

## 编译要求

- Visual Studio 2019 或更高版本
- Windows SDK 10.0 或更高版本
- MFC 库（动态链接）

## 使用方法

1. 使用 Visual Studio 打开 `MFCApp.vcxproj`
2. 选择配置（Debug 或 Release）和平台（x64）
3. 生成解决方案（F7）
4. 运行应用程序（F5）

## 功能说明

这是一个基本的 MFC 对话框应用程序，包含：

- 主对话框窗口
- 示例按钮控件
- 示例编辑框控件
- 示例静态文本控件
- "关于"对话框

## 注意事项

1. 需要添加应用程序图标文件 `res/MFCApp.ico`
2. 可以根据需要修改对话框布局和控件
3. 项目使用 Unicode 字符集
4. 使用动态链接 MFC 库

## 扩展开发

可以在 `MFCAppDlg.cpp` 中的 `OnBnClickedButton1()` 函数中添加按钮点击事件的处理逻辑。

