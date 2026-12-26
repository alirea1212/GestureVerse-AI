<div align="center">

# ✋ GestureVerse AI

**Your hand. Your emoji. In real time.**

[![Live demo](https://img.shields.io/badge/Live%20demo-Try%20it-6857F5?style=for-the-badge)](https://alirea1212.github.io/gmail-viewer-alireza/)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-00A67E)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

[English](#english) · [فارسی](#فارسی) · [简体中文](#简体中文)

</div>

## English

GestureVerse AI is an interactive browser-based hand-tracking experiment. It uses MediaPipe Hands to detect 21 hand landmarks, then applies geometric rules to turn hand poses into animated emoji reactions. No account or app installation is required.

### What you can do

- See a live, mirrored camera view with a hand-skeleton overlay.
- Try poses such as 👍, ✌️, ✊, 🖐️ and 🤙.
- Hold a pose to add an emoji to your recent detections (up to 20).
- Explore the built-in 26-entry gesture guide, live FPS and detection status.
- Choose desktop or mobile mode; mobile requests a lighter model and lower camera resolution.

### Try it

1. Open the [live demo](https://alirea1212.github.io/gmail-viewer-alireza/) in a modern browser.
2. Choose computer (کامپیوتر) or mobile (موبایل).
3. Allow camera access and place one hand in view under good lighting.
4. Hold a pose steady; use the guide (راهنما) to discover more poses.
5. Select Back (برگشت) or close the tab when finished.

If the device options are below the fold, scroll down. If the camera fails, check browser permissions, use HTTPS or localhost, and close other camera apps.

### Privacy & limitations

The reviewed application code processes camera frames with MediaPipe in the browser and contains no application endpoint for uploading video or audio. Camera access is requested only after choosing a mode; audio is not requested. Recent detections are kept in session memory. The application loads libraries/model assets from jsDelivr and fonts from Google Fonts, so initial loading requires internet access and makes requests to those providers.

This is an experimental single-hand demo, not a sign-language translator. The gesture guide catalogs 26 entries; not every entry is reliably distinguishable by the current rules. Displayed confidence values are heuristic scores, not measured accuracy. Speed and recognition vary with lighting, hand orientation and device performance.

### Run the existing demo locally

The repository includes a prebuilt static site (`index.html` and `assets/`). With Python installed, open a terminal in the cloned repository:

```bash
git clone https://github.com/alirea1212/gmail-viewer-alireza.git
cd gmail-viewer-alireza
python -m http.server 8000
```

Visit http://localhost:8000. Internet access is still required for external dependencies. Editable React/TypeScript source is in `src/`; the package manifest lists Vite and Tailwind CSS. The source rebuild workflow has not yet been verified.

---

## فارسی

**ژست دستت را به ایموجی تبدیل کن!**

GestureVerse AI یک تجربه تعاملی تحت وب برای ردیابی دست است. مدل MediaPipe Hands با تشخیص ۲۱ نقطه دست و الگوریتم هندسی پروژه، شکل دست را به واکنش‌های تصویری تبدیل می‌کند.

### امکانات و روش استفاده

- نمایش زنده دوربین به‌صورت آینه‌ای همراه با اسکلت دست.
- تشخیص ژست‌هایی مانند علامت صلح، مشت، شست بالا و دست باز.
- نگهداری حداکثر ۲۰ تشخیص اخیر، نمایش FPS و راهنمای ۲۶ ژست.
- حالت کامپیوتر و موبایل با تنظیمات متفاوت پردازش و وضوح دوربین.

[نسخه آنلاین را باز کن](https://alirea1212.github.io/gmail-viewer-alireza/)، دستگاهت را انتخاب کن و اجازه استفاده از دوربین را بده. یک دست را در نور مناسب مقابل دوربین بگیر و ژست را چند لحظه ثابت نگه دار. برای خروج، دکمه برگشت یا بستن صفحه را انتخاب کن. اگر گزینه‌های انتخاب دستگاه دیده نشدند، کمی پایین برو.

### حریم خصوصی و محدودیت‌ها

در کد بررسی‌شده، پردازش تصویر در مرورگر انجام می‌شود و مسیر اختصاصی برای ارسال ویدئو یا صدا به سرور وجود ندارد. برنامه درخواست دسترسی به میکروفون نمی‌دهد. مدل‌ها و کتابخانه‌ها از jsDelivr و فونت از Google Fonts بارگیری می‌شوند؛ بنابراین اینترنت برای بارگیری اولیه لازم است.

این پروژه آزمایشی و مخصوص یک دست است؛ مترجم زبان اشاره نیست. همه ۲۶ مورد راهنما الزاماً با دقت یکسان تشخیص داده نمی‌شوند و درصد نمایش‌داده‌شده یک امتیاز تخمینی الگوریتم است. برای اجرای محلی نسخه آماده، از دستورهای بخش انگلیسی استفاده کن.

---

## 简体中文

**用手势表达自己，让表情实时出现！**

GestureVerse AI 是一个基于浏览器的交互式手部追踪实验。它使用 MediaPipe Hands 检测 21 个手部关键点，并通过几何规则将手势转换为动态表情符号。

### 功能与使用方法

- 实时镜像摄像头画面及手部骨架可视化。
- 识别点赞、胜利手势、握拳、张开手掌等姿势。
- 显示帧率、识别状态、最近 20 次识别记录及包含 26 项的手势指南。
- 提供电脑与手机模式，手机模式使用较轻量的模型和较低的摄像头分辨率。

打开[在线体验](https://alirea1212.github.io/gmail-viewer-alireza/)，选择电脑或手机，允许摄像头访问。在光线充足的环境中，将一只手放入画面并保持姿势片刻。结束后点击返回按钮或关闭页面。若设备选项不在屏幕内，请向下滚动。

### 隐私与限制

已检查的应用代码在浏览器内处理摄像头图像，没有专门上传视频或音频的应用接口，也不请求麦克风权限。模型和库通过 jsDelivr 加载，字体通过 Google Fonts 加载，因此首次加载需要联网。

这是单手识别实验，并非手语翻译器。指南中的 26 项不一定都能被当前规则可靠区分；显示的置信度是启发式分数，而非实测准确率。若要本地运行已构建的网页，请参阅英文部分的命令。

---

<div align="center">

**Built by Alireza Namdari + AI**

[Report a bug or suggest an improvement](https://github.com/alirea1212/gmail-viewer-alireza/issues)

</div>
