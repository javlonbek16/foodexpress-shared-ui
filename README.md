# FoodExpress — Shared UI

> **Texnologiya:** Vue 3 · umumiy kutubxona · Storybook `:6006`
> **Markaziy hujjatlar:** [foodexpress-docs](https://github.com/javlonbek16/foodexpress-docs)

## 1. Maqsad
Mijoz va Admin web ilovalari uchun **umumiy** komponentlar, dizayn elementlari va eng muhimi — **markazlashgan auth/login oqimi va HTTP client**. Ikki frontend kodni takrorlamaydi.

## 2. Talablar
### Auth oqimi (asosiy mas'uliyat)
- [ ] Login/register funksiyalari (Auth `:3001` bilan).
- [ ] Token saqlash (access + refresh), avtomatik refresh.
- [ ] HTTP client (axios/fetch wrapper): har so'rovga `Authorization` header, `401` → refresh → retry interceptor.
- [ ] `permissions[]` ni tek'shiruvchi yordamchi (`hasPermission('order.create')`).
- [ ] Route guard yordamchilari (rol/permission asosida).

### UI komponentlar
- [ ] Tugma, input, modal, table, toast, loader kabi umumiy komponentlar.
- [ ] Login forma komponenti.
- [ ] Storybook bilan hujjatlash.

### Texnik
- [ ] npm package sifatida ulanadigan (local link yoki GitHub orqali) tuzilma.
- [ ] JWT tuzilishi [RBAC.md](https://github.com/javlonbek16/foodexpress-docs/blob/main/RBAC.md) ga mos parslanadi.

## 3. Acceptance criteria
- ✅ Mijoz va Admin ilovalari shu paketдан auth oqimini import qilib ishlatadi.
- ✅ `hasPermission()` JWT `permissions[]` asosida to'g'ri ishlaydi.
- ✅ 401 da avtomatik refresh + retry ishlaydi.
- ✅ Komponentlar Storybook'da ko'rinadi.

## 4. O'rganish maqsadi
Qayta ishlatiluvchi komponent kutubxonasi, markazlashgan auth/HTTP qatlami, interceptor pattern, monorepo bo'lmagan kod ulashish.
