# 🛒 Mon Coin - Automated WordPress & MySQL Infrastructure

مشروع احترافي لتهيئة وتشغيل بنية تحتية متكاملة لمتجر إلكتروني (WordPress) متصل بقاعدة بيانات (MySQL) بشكل معزول وآمن تماماً باستخدام تقنيات الـ DevOps الحديثة.

## 🚀 التقنيات المستخدمة (Tech Stack)
* **OS:** Ubuntu / Linux
* **Containerization:** Docker & Docker Compose
* **Version Control:** Git & GitHub

## 📐 الهندسة المعمارية للمشروع (Architecture)
تم تقسيم المشروع إلى حاويتين معزولتين تتواصلان عبر شبكة داخلية آمنة (Bridge Network):
1. **حاوية قاعدة البيانات (MySQL 8.0):** مخصصة لحفظ بيانات المنتجات والمستخدمين بشكل معزول ومحمية بكلمات مرور بيئية آمنة.
2. **حاوية الموقع (WordPress Latest):** واجهة المتجر الإلكتروني المفتوحة للمستخدمين عبر المنفذ `8000`.

## 🛠️ طريقة التشغيل (How to Run)
يمكن تشغيل هذا المشروع بالكامل على أي سيرفر سحابي بضغطة زر واحدة وأمر واحد فقط:

```bash
# 1. جلب المشروع
git clone https://github.com

# 2. دخول المجلد
cd mon-coin-shop

# 3. التشغيل في الخلفية
docker compose up -d
```

## 📧 للتواصل والعمل الحر (Contact Me)
أنا مهندس DevOps متخصص في أتمتة البنى التحتية وحوسبة المشاريع باستخدام Docker و Git. إذا كنت بحاجة لتهيئة سيرفراتك أو أتمتة مشاريعك، يسعدني تواصلك معي:
* **GitHub:** [docteur474](https://github.com)
* **Email:** touihriahmed48@gmail.com

