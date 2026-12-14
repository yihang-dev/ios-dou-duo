# iOS 18 兼容

最低运行版本为 iOS / iPadOS 18.0。`project.yml` 和已提交的 Xcode 工程均设置为 18.0，重新运行 XcodeGen 后仍会保持该版本。

## 界面回退

- 聊天输入框、表情面板、聊天标题、分享反馈、作者定位按钮和下载按钮：iOS 18 使用 `ultraThinMaterial`，保留形状与着色；iOS 26 及以上使用系统玻璃效果。
- 储存空间清理按钮：iOS 18 使用 `borderedProminent`，iOS 26 及以上使用 `glassProminent`。
- 隐藏滚动边缘效果只在 iOS 26 及以上调用。
- 折叠屏、经典布局等 iOS 27.1 分支继续由原有版本判断保护。

## 构建要求

最低运行版本与编译 SDK 是两件事。源码保留 iOS 27.1 的新系统功能，编译仍需包含这些 API 的 Xcode / SDK；降低部署版本不代表可以改用 Xcode 16 编译全部源码。现有 CI 的 SDK 检查仍然保留。

## 验证状态

Windows 环境已通过默认模式的 16 项回归检查、部署配置一致性检查、共享界面玻璃调用检查、Info.plist / 隐私清单解析和 `git diff --check`。

Windows 无 Xcode / Swift 编译器，未完成 iOS 编译、模拟器测试或真机验证。消息侧栏脚本在写入受限临时目录时停止；侧栏和消息导航脚本都依赖 Swift 编译器，因此当前环境无法执行这些测试。

## Mac 验证步骤

1. 下载 VLCKit：`sh scripts/fetch-vlckit.sh`，然后运行 `xcodegen generate`。
2. 使用包含源码所需新 API 的 Xcode，执行以下构建，确认所有源文件在 iOS 18 部署目标下通过可用性检查：

   ```sh
   xcodebuild -project DouDuo.xcodeproj -scheme DouDuo \
     -configuration Debug -destination 'generic/platform=iOS' \
     IPHONEOS_DEPLOYMENT_TARGET=18.0 CODE_SIGNING_ALLOWED=NO build
   ```

3. 在 iOS 18 iPhone 与 iPad 上检查冷启动、登录、推荐翻页、视频 / 直播播放、评论、私信输入 / 表情 / 键盘避让、分享成功提示、下载与清理缓存。
4. 检查深浅色模式、横竖屏和 iPad 分屏中的材质可读性；在新系统上复查玻璃效果及经典布局。

上述设备验收完成前，兼容修改仍需要 Apple 平台构建和运行结果确认。
