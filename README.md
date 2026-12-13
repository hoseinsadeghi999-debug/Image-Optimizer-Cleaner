# Image Optimizer & Metadata Cleaner (`image-optimizer-cleaner`)

مجموعه ابزار و اسکیل جامع جهت حذف کامل و قطعی متادیتای تصاویر هوش مصنوعی، پاک‌سازی امضاهای دیجیتال C2PA (Content Credentials)، حذف داده‌های پرامپت و پارامترهای تولید، پاک‌سازی ردپای متادیتا (EXIF, XMP, IPTC) و فشرده‌سازی بهینه وب (WebP / JPEG).

**نویسنده و توسعه‌دهنده:** حسین صادقی (Hossein Sadeghi)  
**طراح:** milanstudio  
**پشتیبانی، آپدیت و کانال تلگرام:** [milanstudio_net](https://t.me/milanstudio_net)

---

## اهداف و ویژگی‌های اصلی

1. **حذف متادیتای EXIF، XMP و IPTC:**  
   پاک‌سازی کلیه تگ‌هایی که نشان می‌دهند عکس با چه ابزار، نرم‌افزار، دوربین یا مدلی ساخته یا ویرایش شده است.
2. **حذف کدهای C2PA (Content Credentials):**  
   حذف امضاهای دیجیتال مانیفست و گواهی‌نامه‌های استاندارد Coalition for Content Provenance and Authenticity که پلتفرم‌ها برای برچسب‌گذاری عکس‌های ساخته‌شده با AI تزریق می‌کنند (بلوک‌های JUMBF در JPEG/PNG/WebP).
3. **پاک‌سازی پرامپت و مشخصات فنی از هدرها:**  
   حذف چانک‌های متنی (`tEXt`، `zTXt`، `iTXt` در PNG، مارکرهای APP1 تا APP15 در JPEG و تکه‌های متادیتا در WebP) شامل پرامپت خام، پرامپت منفی، Seed، نام مدل، Sampler، CFG Scale، ابعاد اولیه و هش مدل (مربوط به Midjourney, Stable Diffusion, DALL-E, ComfyUI, Adobe Firefly).
4. **جلوگیری از واترمارک ظاهری (Visual Watermark Prevention):**  
   ارائه پرامپت‌ها و ساختار نگارش دستور به هوش مصنوعی جهت جلوگیری از تولید هرگونه لوگو، متن گوشه‌ای، نشانگر AI، مهر تاریخ یا امضای پیکسلی در حاشیه‌های تصویر.
5. **بازسازی بیت‌مپ خالص (Pure Raster Pixel Re-encoding):**  
   اسکریپت پایتون تصویر را مستقیماً به پیکسل‌های خام (Raw RGBA/RGB) دی‌کد کرده و بدون انتقال حتی یک بایت از کانتینر یا متادیتای قبلی، مجدداً در فایل جدید فشرده و بازنویسی می‌کند.
6. **فشرده‌سازی هوشمند و استانداردسازی ابعاد وب:**  
   - حداکثر بعد (Max Edge): 1200px (قابل تنظیم)
   - تصاویر محتوا/بلاگ: کمتر از 150KB
   - بنر و هدر: کمتر از 250KB
   - تصاویر بندانگشتی (Thumbnail): کمتر از 40KB
   - خروجی مدرن WebP با حفظ حداکثری شفافیت بصری و کاهش ۶۰ تا ۸۵ درصدی حجم.

---

## ساختار مخزن

```text
image-optimizer-cleaner/
├── .gitignore
├── README.md
├── SKILL.md
├── CHANGELOG.md
├── adapters/
│   ├── generic-prompt.md
│   └── python-script.py
└── references/
    ├── metadata-scrub-specs.md
    └── compression-standards.md
```

---

## راهنمای استفاده سریع

### اجرای اسکریپت پایتون

```bash
python adapters/python-script.py input.png -o output/clean.webp --preset blog
```

یا پردازش دسته‌جمعی یک پوشه:

```bash
python adapters/python-script.py /path/to/images/ --preset content --max-dim 1200
```

---
از اسکیل حسین صادقی استفاده شده است. جهت استفاده و اطلاع از آپدیت اسکیل‌ها کانال تلگرام milanstudio_net را دنبال کنید.
