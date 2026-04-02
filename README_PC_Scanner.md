# 🖥️ PC Scanner Pro

## 📋 الوصف
برنامج C++ لفحص كامل للجهاز وتوليد تقرير مفصل بكل المعلومات.

## 🚀 كيفية التشغيل
```bash
# الترجمة
g++ -o pc-scanner.exe pc-scanner.cpp

# التشغيل
./pc-scanner.exe
```

## 📊 ما يفحصه البرنامج
- **معلومات النظام** - systeminfo
- **الهاردوير** - CPU, RAM, BIOS, Motherboard
- **كارت الشاشة** - GPU info
- **التخزين** - Hard drives, disk space
- **المستخدمين** - Users, sessions
- **العمليات** - Running processes
- **البرامج** - Installed programs
- **الشبكة** - IP config, ARP table
- **البورتات** - Open ports
- **DNS Cache** - DNS records
- **الواي فاي** - WiFi profiles
- **الخدمات** - System services

## 📄 المخرجات
- يعرض النتائج على الشاشة
- يحفظ التقرير الكامل في `FULL_REPORT.txt`
- يضيف الطابع الزمني للتقرير

## ⚡ المميزات
- ✅ واجهة بسيطة
- ✅ فحص شامل
- ✅ حفظ التقرير
- ✅ عرض مباشر
- ✅ إصلاح مشاكل التوافق

## 🔧 المتطلبات
- Windows OS
- C++ compiler (g++)
- صلاحيات Administrator لبعض الأوامر
