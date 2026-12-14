# Solenne — متجر أحذية نسائية

موقع عرض وبيع، عربي RTL، HTML/CSS/JS بدون build وبدون سيرفر.
الصفحات: `index.html` (الرئيسية)، `shop.html` (كل المنتجات)، `admin/` (لوحة تحكم قابلة للتثبيت كتطبيق).

## التشغيل

مفيش build ومفيش `npm install`:

```bash
# افتح index.html في المتصفح، أو شغّل سيرفر محلي
python3 -m http.server 8080
# ثم http://localhost:8080
```

## النشر

- الموقع ثابت، فينفع على GitHub Pages أو Cloudflare Pages أو أي استضافة ملفات.
- ارفع محتويات الريبو كما هي (الصفحات في الجذر).
- لو استخدمت GitHub Pages: Settings → Pages → Deploy from a branch → main / root.

## الإعدادات (config.js)

| المفتاح | إيه هو |
|---|---|
| `whatsapp` | رقم واتساب صاحب المتجر (كود الدولة بدون +) |
| `instapay` | عنوان إنستاباي |
| `shipping` | مصاريف الشحن |
| `freeShippingOver` | حد الشحن المجاني |
| `demo` | `true` بيعرض شريط "تجريبي"؛ خليه `false` لما تحط أسعار حقيقية |

- المنتجات والأسعار في `products.js` (كلها placeholders لحد ما تحط منتجات المصنع).
- الصور في `img/`، والفيديو في `media/`.

## قاعدة البيانات (اختياري)

`supabase/schema.sql` فيه مخطط Supabase لتشغيل المتجر بطلبات حقيقية. الخطوات في `ADMIN-SETUP.md`.

- بدون Supabase، الموقع بيشتغل بالداتا المحلية في المتصفح (وضع تجريبي).
