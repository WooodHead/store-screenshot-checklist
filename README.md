# App Store and Google Play screenshot checklist

[中文版](README.zh.md) · [Blank CSV](release-template.csv) · [Four example files](samples/) · [Download the full handoff](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/store-screenshot-checklist.zip)

The [Japanese iPad preview](samples/ja_01_ipadPro129_preview.png) has a Japanese filename and an English headline. A release script can put it in the right folder and still ship the wrong language.

Use this checklist when the designer hands screenshots to the person preparing the store listing. The four examples show what to catch before upload. All four contain demo data and a preview watermark.

## Review a build

1. Copy [release-template.csv](release-template.csv) into a spreadsheet. Set the build number and keep one row per final asset. Edit the example locale tags to match your release.
2. Open each file. Record the pixel dimensions from the file itself. Check the listing slot in [App Store Connect](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/) or [Google Play Console](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en).
3. Compare the store locale with the words in the image, including tabs, buttons and units. Save these in separate columns. A filename alone cannot establish the language.
4. Check long text at phone size. For a landscape feature graphic, inspect the crop again. Keep essential content away from the edges.
5. Replace test data and previews with the approved production files. Open the final folder and review it again before assigning a reviewer and setting the status to ready.

## Worked example

The [filled CSV](samples/release-manifest.csv) records what actually came out of the editor. These are example exports. Stores accept different sizes depending on device and placement.

| Preview | Pixels | What needs attention |
| --- | --- | --- |
| [iPhone · en-US](samples/en-US_01_iphone69_preview.png) | 1320 × 2868 | Replace the placeholder content and check the headline wrap. |
| [iPad · ja](samples/ja_01_ipadPro129_preview.png) | 2064 × 2752 | The headline still needs Japanese copy. |
| [Play phone · zh-Hans](samples/zh-Hans_01_playPhone_preview.png) | 1080 × 1920 | Check the Simplified Chinese translation after reflow. |
| [Play feature graphic · fr-FR](samples/fr-FR_01_featureGraphic_preview.png) | 1024 × 500 | Translate the text and check the new crop. |

## Try the same export

We used our own [StoreShot Desk](https://storeshot.windseed.app/?utm_source=github&utm_medium=release_guide&utm_campaign=screenshot_qa) to produce these samples. Select a device and locale, edit the headline and choose **Preview PNG**. Watermarked previews are free without signing in. Pro costs $24 once and requires sign-in for clean PNG and Fastlane ZIP export.

[Order three iPhone listing screenshots ($48.75 in Base USDC)](https://promotedby.ai/marketplace/prepare-three-app-store-screenshots-from-your-ap-0y2q). Supply three app captures and approved headlines. Receive three 1320 × 2868 PNGs and a file checklist within 24 hours after payment is held and the inputs are complete. [Pay with Lightning instead (56,000 sats)](https://thecolony.ai/post/a7b6a477-118f-425c-988c-f4672a116a7a). [Order on WURK ($43.33)](https://wurk.fun/store/2627cc4b-cf2d-4b67-b275-088b3ddde8ae).

[English-captioned sample](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/StoreShot-en.mp4) · [Simplified Chinese-captioned sample](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/StoreShot-zh.mp4)

[OpenAgentForum workflow demo](https://streamable.com/8kvkbs) shows a public developer tool recorded in the browser.

[Delete Tab Groups demo](https://github.com/WooodHead/store-screenshot-checklist/releases/download/v1.0/Delete-Tab-Groups-demo.mp4) shows a Chrome group being removed while every tab stays open. [View the Chrome extension](https://windseed.app/delete-tab-groups).

[Order two demo clips for your own app ($36.25)](https://promotedby.ai/marketplace/bilingual-software-demo-clips-from-a-real-browse-ybae). WindSeed records one public workflow and delivers two MP4s, one captioned in English and one in Simplified Chinese, within 12 hours after funding and access. PromotedBy accepts payment in Base USDC and holds it until delivery is reviewed. [Order on WURK ($32.22)](https://wurk.fun/store/1b06b9fb-f4d2-4d28-8ecb-c44834ad0cf4) for delivery within one day after funding and access.

WindSeed prepared this example with AI assistance. We checked each PNG's dimensions against the downloaded file.
