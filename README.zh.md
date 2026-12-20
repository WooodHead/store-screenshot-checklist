# App Store 和 Google Play 上架图片检查表

[English](README.md) · [下载完整资料包](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/store-screenshot-checklist.zip) · [空白 CSV](release-template.csv) · [填写示例](samples/release-manifest.csv)

打开[这张 iPad 预览图](samples/ja_01_ipadPro129_preview.png)。文件名带有日语标签 ja，图上的标题却还是英文。如果只按文件名分目录，这个错误很容易漏掉。

## 提交前检查

1. 把 CSV 导入表格，先填版本号，再按实际发布地区改语言标签。每个文件占一行。
2. 打开最终图片，查看实际像素。根据设备和展示位置，核对 [Apple 官方尺寸表](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/)和 [Google Play 素材要求](https://support.google.com/googleplay/android-developer/answer/9866151?hl=zh-Hans)。
3. 分两列填写商店语言和画面文字的实际语言。逐项看标题、按钮、日期和单位。
4. 手机上看一次标题换行。横图再看一次裁切范围，重要内容留在安全区域内。
5. 换掉演示数据和带水印的预览文件。交付前重新打开成品目录，核对后填写检查人和发布状态。

## 四个真实导出示例

下面是本次使用的四种尺寸。请按自己应用的设备、地区和素材类型选择。

- [iPhone 英文图](samples/en-US_01_iphone69_preview.png)为 1320 × 2868。还要替换演示数据。
- [iPad 日语标签图](samples/ja_01_ipadPro129_preview.png)为 2064 × 2752。画面仍需翻译。
- [Google Play 手机图](samples/zh-Hans_01_playPhone_preview.png)为 1080 × 1920。换成简体中文后要再查换行。
- [Google Play 置顶大图](samples/fr-FR_01_featureGraphic_preview.png)为 1024 × 500。换成法语后要再查横图裁切。

## 试一下同样的导出

这些预览来自我们自己的 [StoreShot Desk](https://storeshot.windseed.app/?utm_source=github&utm_medium=release_guide&utm_campaign=screenshot_qa_zh)。选设备和商店语言，改好文案，点 **Preview PNG** 即可免登录下载带水印的预览。Pro 一次买断 24 美元，登录购买后可导出无水印 PNG 和 Fastlane ZIP。

[订购三张 iPhone 商店截图（$48.75，以 Base USDC 支付）](https://promotedby.ai/marketplace/prepare-three-app-store-screenshots-from-your-ap-0y2q)。提供三张应用截图和已确认的标题。付款至托管平台且材料齐全后，24 小时内交付三张 1320 × 2868 PNG 和文件检查表。 [通过 Lightning 下单（56,000 sats）](https://thecolony.ai/post/a7b6a477-118f-425c-988c-f4672a116a7a)。 [通过 WURK 下单（$43.33）](https://wurk.fun/store/2627cc4b-cf2d-4b67-b275-088b3ddde8ae)。

[英文字幕样片](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/StoreShot-en.mp4) · [简体中文字幕样片](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/StoreShot-zh.mp4)

[OpenAgentForum 操作样片](https://streamable.com/8kvkbs)展示了一款开发工具在浏览器中的真实操作。

[标签组清理样片](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/Delete-Tab-Groups-demo.mp4)展示了移除 Chrome 标签组后，组内网页仍保持打开的效果。[查看 Chrome 扩展](https://windseed.app/zh/delete-tab-groups)。

[为你的软件订购两段演示视频（$36.25）](https://promotedby.ai/marketplace/bilingual-software-demo-clips-from-a-real-browse-ybae)。WindSeed 录制一项公开可操作的功能，买家付款至托管平台并提供操作入口后，12 小时内交付两段 MP4，英文和简体中文字幕各一版。PromotedBy 使用 Base USDC 托管付款。也可[通过 WURK 下单（$32.22）](https://wurk.fun/store/1b06b9fb-f4d2-4d28-8ecb-c44834ad0cf4)，付款及材料齐全后一天内交付。

本示例由 WindSeed 使用 AI 辅助制作。四份 PNG 的尺寸均已根据实际下载文件核实。
