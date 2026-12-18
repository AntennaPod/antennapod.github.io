آیا می‌خواهید افزودن پادپخش‌های خود به آنتناپاد را برای شبکه یا مخاطبان‌تان آسان کنید؟ کافی است پیوندی شبیه نمونه زیر را در وبگاه یا هر جای دیگری قرار دهید. حتماً `xyz` را با نشانی خوراک RSS و `abc` را با عنوان پادپخش خود جایگزین کنید. اگر نشانی یا عنوان شامل نویسه‌های خاص مثل `&` باشد، باید [کدگذاری URL](https://en.wikipedia.org/wiki/Percent-encoding) شوند.

`https://antennapod.org/deeplink/subscribe?url=xyz&title=abc`

می‌توانید همان پیوند را به دکمه تبدیل کنید، مثلاً با استفاده از کد زیر:

```
<style>.antennapod-subscribe{ color: #fff; background: #007bff; display: inline-block; padding: 0.5em; text-decoration:none; border-radius:0.5em; font-family: sans-serif;} .antennapod-subscribe:hover {background: #0069d9;}</style>
<a href="https://antennapod.org/deeplink/subscribe?url=xyz&title=abc" class="antennapod-subscribe">Subscribe in AntennaPod</a>
```

# آن‌چه کاربران خواهند دید

کاربرانی که آنتناپاد نصب کرده‌اند و آن پیوند را باز کنند، می‌توانند قسمت‌ها را پیش‌نمایش ببینند و مستقیم در برنامه به پادپخش شما اشتراک بپیوندند، مثل تصاویر زیر.

{% include image.html alt= "


     Browser asking to open a link in AntennaPod
    
     "

loc="/assets/images/documentation" file="open-in-ap1.png" max-width="400px" %}

{% include image.html alt= "


     The same link displayed in AntennaPod
    
     "

loc="/assets/images/documentation" file="open-in-ap2.png" max-width="400px" %}

از سوی دیگر، کاربرانی که آنتناپاد نصب نکرده‌اند صفحه‌ای با دستورالعمل بارگیری برنامه یا اشتراک دستی به پادپخش شما می‌بینند، مثل این [صفحه نمونه](/deeplink/subscribe?url=https://antennapod.org/rss.xml&title=Blog+Posts).

# ویژندگی

آیا می‌خواهید از نشان ما برای ساخت دکمه «باز کردن در آنتناپاد» برندشده استفاده کنید؟ آن را در [مخزن برندینگ](https://github.com/AntennaPod/branding) ما پیدا کنید.
