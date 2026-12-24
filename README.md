# NOVA WORKERD — JavaScript & WebAssembly Runtime

<p align="center">
  <strong>محرك تشغيل للخدمات المبنية على بيئة Cloudflare Workers.</strong>
</p>

<p align="center">
  <a href="https://github.com/hazomi204-star/NOVA-WORKERD">المستودع</a> ·
  <a href="https://github.com/hazomi204-star/NOVA-WORKERD/tree/alexeagle/bazelrc">الفرع الحالي</a> ·
  <a href="https://github.com/cloudflare/workerd">المشروع الأصلي</a>
</p>

## ما هو NOVA WORKERD؟

هذا المستودع يحتوي على مصدر محرك `workerd`، وهو بيئة تشغيل لخدمات JavaScript وWebAssembly، ويستخدم الأساس التقني نفسه الذي يشغّل Cloudflare Workers.

يمكن استخدامه من أجل:

- تشغيل تطبيقات وخدمات مبنية على واجهات Cloudflare Workers.
- تطوير واختبار Workers محليًا.
- تشغيل خدمات HTTP قابلة للبرمجة وتوجيه الطلبات.
- بناء خدمات صغيرة مترابطة وفق نموذج capabilities.

**تنبيه:** هذا محرك تشغيل وخادم، وليس واجهة ويب ثابتة. لا يكفي تفعيل GitHub Pages على جذر المستودع لتشغيل المحرك أو توفير خدمة حماية للمواقع.

## متطلبات البناء

تعتمد متطلبات البناء على نظام التشغيل وإصدار المصدر. تشمل المتطلبات الأساسية:

- Bazel أو Bazelisk.
- أدوات C/C++ وLLVM/Clang المناسبة.
- الأدوات الإضافية الموضحة في وثائق النظام المستخدم.

راجع وثائق البناء الرسمية قبل البدء، فقد تختلف المتطلبات بين Linux وmacOS وWindows.

## البناء

الأمر الأساسي لبناء المحرك من جذر المشروع:

```bash
bazel build //src/workerd/server:workerd
```

قد تحتاج إلى تثبيت toolchain والاعتماديات أولًا. راجع تعليمات المشروع وملفات الإعداد الموجودة في المستودع.

## تشغيل Worker

يُشغّل المحرك باستخدام ملف إعداد Cap'n Proto:

```bash
workerd serve my-config.capnp
```

وللتطوير المحلي مع Wrangler يمكن ضبط `MINIFLARE_WORKERD_PATH` ليشير إلى الملف التنفيذي الناتج من البناء، ثم تشغيل:

```bash
wrangler dev
```

## النشر والاستضافة

يحتاج تشغيل NOVA WORKERD إلى بيئة خادم مناسبة، وموارد بناء وتشغيل متوافقة. GitHub Pages مخصص لاستضافة الملفات الثابتة ولا يشغّل هذا المحرك.

لا تستخدم هذا المشروع وحده بوصفه WAF أو CDN أو خدمة حماية DDoS؛ هذه وظائف منفصلة تتطلب بنية وخدمات وإعدادات إضافية.

## الأمان

لا تفترض أن `workerd` وحده يمثل عزلًا أمنيًا مكتملًا لتشغيل شيفرات غير موثوقة. اتبع إرشادات العزل والدفاع متعدد الطبقات في وثائق المشروع الأصلي قبل تشغيل أحمال غير موثوقة في الإنتاج.

## المصدر والحقوق

NOVA WORKERD يعتمد على مشروع [Cloudflare workerd](https://github.com/cloudflare/workerd). تبقى حقوق Cloudflare ومساهمي المشروع وإشعارات الترخيص الأصلية محفوظة. راجع ملف [LICENSE](LICENSE) ووثائق المصدر قبل إعادة الاستخدام أو التوزيع.
