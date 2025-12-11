# غرف المذاكرة - Study Rooms

تطبيق ويب متكامل للمذاكرة الجماعية مع مؤقتات متزامنة ومهام وتصويتات.

## 🚀 البدء السريع

### 1. تثبيت المتطلبات

```bash
cd "c:\Users\win 10\Desktop\مشروع غرف"
npm install
```

### 2. إعداد قاعدة البيانات (مهم جداً!)

1. افتح [Supabase Dashboard](https://supabase.com/dashboard/project/eteugwcwdljtsbelcczo)
2. اذهب إلى **SQL Editor** من القائمة الجانبية
3. انسخ محتوى ملف `lib/database.sql`
4. الصق الكود في SQL Editor واضغط **Run**

### 3. تشغيل التطبيق

```bash
npm run dev
```

افتح المتصفح على: http://localhost:3000

---

## 👥 نظام الأدوار

| الدور | الكود | الصلاحيات |
|-------|-------|-----------|
| **سوبر أدمن** | `002006` | إنشاء وإدارة جميع الأكواد |
| **أدمن** | يبدأ بـ `#` | إنشاء مهام، غرف، تصويتات |
| **طالب** | يبدأ بـ `@` | عرض المهام، المشاركة في الغرف والتصويتات |

---

## 📁 هيكل المشروع

```
مشروع غرف/
├── app/
│   ├── api/           # Vercel Functions
│   │   ├── users/
│   │   ├── codes/
│   │   ├── tasks/
│   │   ├── rooms/
│   │   └── polls/
│   ├── dashboard/     # الصفحة الرئيسية
│   ├── tasks/         # صفحة المهام
│   ├── rooms/         # غرف المذاكرة
│   ├── polls/         # التصويتات
│   ├── admin/         # لوحة السوبر أدمن
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx       # شاشة الترحيب
├── hooks/
│   ├── useAuth.tsx    # إدارة المستخدمين
│   └── useRealtime.ts # اتصال Supabase Realtime
├── lib/
│   ├── database.sql   # مخطط قاعدة البيانات
│   ├── supabase.ts    # Supabase Client
│   ├── storage.ts     # LocalStorage + IndexedDB
│   └── utils.ts       # أدوات مساعدة
└── package.json
```

---

## 🌐 النشر على Vercel

```bash
# بناء المشروع
npm run build

# النشر
npx vercel
```

---

## ⚡ الميزات

- ✅ شاشة ترحيب مع اختيار أيقونة
- ✅ 3 أنواع مستخدمين (طالب، أدمن، سوبر أدمن)
- ✅ نظام مهام Real-time
- ✅ غرف مذاكرة بمؤقتات متزامنة
- ✅ تصويتات مثل واتساب
- ✅ رسائل تحفيزية
- ✅ تصميم حديث مع Glassmorphism
- ✅ دعم اللغة العربية (RTL)

---

## 🔑 ملاحظات مهمة

1. **أول استخدام**: ادخل بكود `002006` لتصبح سوبر أدمن
2. أنشئ أكواد أدمن من لوحة التحكم
3. أنشئ أكواد طلاب وربطها بالأدمن المناسب
4. البيانات تحفظ في LocalStorage و IndexedDB

---

## 🛠️ التقنيات

- **Frontend**: Next.js 14, React, TailwindCSS, Framer Motion
- **Backend**: Vercel Functions (API Routes)
- **Database**: Supabase (PostgreSQL + Realtime)
- **Storage**: LocalStorage + IndexedDB
