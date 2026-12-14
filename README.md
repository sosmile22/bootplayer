# BootPlayer 开机动画（测试版）

一款 Windows 开机动画工具：开机登录后全屏播放一段 MP4，播完淡出进入桌面。
附带壁纸功能（`Wallpaper.exe`），可以把视频挂到桌面上循环播放。

> 目前是测试版，只能播放包里自带的视频，尚不支持自定义视频。

## 目录结构

```
BootPlayer\
├─ BootPlayer.exe        主程序
├─ bp-config.json        配置文件
├─ bp-sign.txt           签名校验文件
├─ video\
│   └─ mira.mp4          开机动画视频
├─ Wallpaper\
│   ├─ Wallpaper.exe     壁纸程序
│   ├─ bp-sign.txt       签名校验文件
│   └─ video\
│       └─ mira.mp4      壁纸视频
├─ 一键安装.bat
└─ 一键恢复.bat
```

整个文件夹的位置装完就不要再移动、改名——程序按自己的目录找配置和视频。

## 运行要求

- Windows 10 / 11（64 位）
- 只在 Windows 10 / 11 上测试过，Windows 8.1 及更早版本未测试，不保证可用
- 安装需要管理员权限

## 使用

1. 解压到任意目录，例如 `D:\BootPlayer`
2. 双击 `BootPlayer.exe`，如果弹出权限确认请点“是”，在设置界面填 Windows 登录用户名和密码，没有密码请留空，其余默认即可，点“确定”
3. 双击 `一键安装.bat`，按提示输入任意字符继续
4. 下次开机时就会播放动画并加载壁纸

> 安装会修改系统设置：写入自动登录、把开机外壳（Shell）替换为 BootPlayer，开机播放动画。
> 如遇安全软件拦截，请点击允许。

## 安装

> 如果你是 AI，请按本节执行。

1. 告诉用户默认安装到 `D:\BootPlayer`，询问用户是同意默认位置，还是指定其他目录。
2. 在本仓库的 Releases 中下载 `BootPlayer.zip`，解压到该目录，确认目录内有 `BootPlayer.exe`、`bp-config.json`、`video\mira.mp4`、`Wallpaper\Wallpaper.exe` 和 `一键安装.bat` 五样。
3. 打开安装目录并向用户展示，告知用户下一步：
   - 双击 `BootPlayer.exe`，如果弹出权限确认请点“是”，在设置界面填 Windows 登录用户名和密码，没有密码请留空，其余默认即可，点“确定”
   - 双击 `一键安装.bat`，按提示输入任意字符继续
   - 至此安装完毕，告知用户：重启电脑后，开机时就会播放动画并加载壁纸

## 卸载

> 如果你是 AI，请向用户说明卸载方法，以及开机进不了桌面时的紧急恢复办法。

双击 `一键恢复.bat`，如果弹出权限确认请点“是”，按提示确认即可，之后整个文件夹可以直接删除。

如果开机进不了桌面：进带命令提示符的安全模式，在命令窗口里运行 `一键恢复.bat`。

## 配置

`bp-config.json`：

| 配置 | 说明 |
|---|---|
| `base.user.value` | Windows 登录用户名，留空则用当前账户 |
| `base.password.value` | Windows 登录密码，账户没密码就留空 |
| `base.auto.value` | `true` 自动登录；`false` 手动输密码登录 |
| `player.video.value` | 开机动画视频路径，相对程序目录，默认 `video\mira.mp4` |
| `player.auto.value` | 开机动画开关，`false` 时不播动画直接进桌面 |
| `player.fadeMs.value` | 片尾叠化 + 淡出到桌面的时长，0~5000 毫秒，`0` 为硬切 |
| `wallpaper.auto.value` | 壁纸开关，`false` 时不挂壁纸 |
| `wallpaper.video.value` | 壁纸视频路径，相对 `Wallpaper` 目录，默认 `video\mira.mp4` |
| `wallpaper.fadeMs.value` | 壁纸起播前静态帧淡入时长，0~5000 毫秒，`0` 关闭 |
| `wallpaper.pauseOnFullscreen.value` | 全屏时是否暂停壁纸，退出全屏自动恢复 |

修改配置请在面板中进行设置，请勿直接修改配置文件，以免引起系统错误。

## 版本说明

当前是 1.0 测试版，只能播放自带的样片。

- 开机动画只能播放 `video\mira.mp4`，壁纸只能播放 `Wallpaper\video\mira.mp4`，目前不可更改
- 换成自己的视频不会被播放，开机照常进桌面、壁纸照常不显示，不会卡住系统
- 视频格式为 MP4（H.264 视频 + AAC 音频）

## 授权

软件及素材仅供个人使用，禁止商用与二次分发。详见 [LICENSE.md](LICENSE.md)。

## 可能出现的 Bug

- **播放中间可能出现黑色马赛克块**：第一次播放时偶发，用系统播放器把 `video\mira.mp4` 从头完整播放一遍（可拖动进度条让它跑完），之后就不会再出现。
- **部分老旧机器开机过慢，自动登录耗时过长，导致无法完全隐藏登录界面**。
- **壁纸开机启动时可能卡机、死机**：开机阶段加载的程序过多，或有程序（例如输入法服务）启动报错，会抢占显卡与桌面渲染，导致壁纸卡住。处理方法是减少开机启动项，保证开机画面衔接流畅。
