# TA-A — نسخه Premium آماده Cloudflare Pages

## محتویات
- صفحه اصلی استاتیک دوزبانه فارسی/انگلیسی با حفظ بخش‌ها و متن‌های قبلی
- لوگوی ارسالی در هدر و بخش پایانی سایت
- لینک مستقیم جلسه: https://join.freeconferencecall.com/20iranta20
- کانال تلگرام: https://t.me/ta12iran
- چهار فایل PDF اصلی بدون تغییر
- طراحی سرمه‌ای، طلایی مات و سفید؛ افکت‌های ظریف و ریسپانسیو
- SEO پایه فارسی/انگلیسی، canonical روی دامنه اصلی، Open Graph، داده ساختاریافته، robots و sitemap
- ریدایرکت www و HTTP به https://ta-a.ir در فایل _redirects
- هدرهای امنیتی و کش استاتیک در _headers

## انتشار بدون Build
1. ZIP را Extract کنید.
2. در Cloudflare Dashboard به Workers & Pages → Create → Pages → Upload assets بروید.
3. تمام محتویات همین پوشه را مستقیماً بارگذاری کنید؛ `index.html` باید در ریشه خروجی باشد.
4. دامنه‌های `ta-a.ir` و `www.ta-a.ir` را در Custom Domains اضافه کنید و DNS را مطابق راهنمای Cloudflare تنظیم کنید.
5. پس از انتشار، بررسی کنید که `https://www.ta-a.ir/` به `https://ta-a.ir/` ریدایرکت شود.

## نکات فنی
- هیچ Build، Node، SQL، دیتابیس یا بک‌اندی لازم نیست.
- زمان جلسات همچنان طبق اطلاعیه‌های FreeConference و تلگرام اعلام می‌شود.
- بخش مدیریت آنلاین نشریات در نسخه استاتیک وجود ندارد؛ فایل‌های PDF داخل پوشه publications قرار دارند.
- لینک‌های جلسه و تلگرام در تب جدید باز می‌شوند.
