# BAZAR layihəsinin başlanğıc vəziyyəti

- Mənbə: istifadəçinin təqdim etdiyi `Versiya_Yeniləməsi__v1.9.5_.html`
- Repozitoriyada adı: `index.html`
- İlkin yanaşma: orijinal prototipi dəyişmədən qorumaq.
- Yoxlama: HTML faylının ölçüsü 246,646 baytdır; daxilində təxminən 4,900 sətir var.
- Aşkar edilən inteqrasiya: Tailwind CDN və Google Fonts CDN.
- Aşkar edilməyən inteqrasiya: Supabase və server API çağırışları.
- Məlumat saxlama: `localStorage`.
- Media seçimi: FileReader/Data URL.

Növbəti texniki iş: prototipin funksional inventarını çıxarmaq, ekranları modullara ayırmaq və backend sxemini hazırlamaq. Mövcud davranışlar test edilmədən silinməməli və ya əvəzlənməməlidir.


## 2026-12-12 — Backend integration, phase 1

- Connected the v1.9.5 frontend to the existing BAZAR Supabase project using the public publishable key.
- Added email/password registration and login, session restoration, logout, profile creation after authenticated login, and pending shop creation for store registrations.
- Removed localStorage-based automatic demo sign-in and the visible quick-test login panel.
- Added `docs/BACKEND_INTEGRATION.md` with the verified database footprint, security findings, and scope limitations.
- Validation: browser JavaScript syntax checked after retrieving the committed file from GitHub. Full interactive browser/auth test still pending.
- Not yet migrated: feed/posts/comments/follows/products/cart/orders/messages and media uploads; video storage is not configured.
