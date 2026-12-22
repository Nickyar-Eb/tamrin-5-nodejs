# Chapter 5: Next.js Exercise

این پروژه مربوط به تمرین فصل پنجم (**Next.js**) از کتاب **The Complete Developer** (نوشته‌ی Martin Krause) است که در آن اپلیکیشن Express.js و React فصل‌های قبل به فریم‌ورک Next.js منتقل (Refactor) شده است.

## پیش‌نیازها (Prerequisites)
- Node.js
- npm

## نصب و راه‌اندازی (Getting Started)

۱. ابتدا وابستگی‌های پروژه را نصب کنید:
```bash
npm install
```

۲. سپس سرور توسعه را اجرا کنید:
```bash
npm run dev
```

۳. پروژه روی آدرس `http://localhost:3000` در دسترس خواهد بود.

## مسیرهای پروژه (Routes)

این پروژه با استفاده از **Pages Router** پیاده‌سازی شده است:

### صفحات (Pages)
- **`/hello`** (`pages/hello.tsx`): صفحه‌ی ساده Hello World با استفاده از کامپوننت‌های داخلی `next/head`، `next/link` و `next/image`.
- **`/components/weather`** (`pages/components/weather.tsx`): نمایش کامپوننت تعاملی آب‌وهوا با استفاده از هوک‌های `useState` و `useEffect`.

### API Routeها
- **`/api/names`** (`pages/api/names.ts`): دریافت لیست کاربران از یک API خارجی و برگرداندن آن به صورت JSON.
- **`/api/weather/[zipcode]`** (`pages/api/weather/[zipcode].ts`): یک مسیر داینامیک (Dynamic Route) که کد پستی (`zipcode`) را از URL می‌گیرد و اطلاعات آب‌وهوا را به صورت JSON برمی‌گرداند.

## ساختار فایل‌های اصلی

```text
chapter-5/
├── pages/
│   ├── api/
│   │   ├── names.ts
│   │   └── weather/
│   │       └── [zipcode].ts
│   ├── components/
│   │   └── weather.tsx
│   └── hello.tsx
├── custom.d.ts
├── package.json
├── tsconfig.json
└── next.config.ts
```
