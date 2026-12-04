# 3-mavzu: Huquq va etika (Konspekt)

## 1. Etika va ruxsat asoslari
* **Oq vs Qora shlyapa:** Texnika bir xil bo'lishi mumkin, asosiy farq — **rasmiy yozma ruxsat** va maqsadda. Oddiy skanerlash (masalan, Nmap) ham ruxsatsiz holatda muammo tug'dirishi mumkin.
* **Scope chegaralari:**
  * **In-Scope:** Tekshirishga ruxsat berilgan nishonlar.
  * **Out-of-Scope:** Taqiqlangan manzillar.
  * **Third-Party:** Uchinchi tomon servislari (masalan, ulangan to'lov yoki pochta tizimlari — ruxsat bo'lmasa tegilmaydi).
  * **Wildcard (`*.example.com`):** Kengaytirilgan domenlar; istisno qilingan manzillarga ehtiyot bo'lish shart.
* **RoE (Rules of Engagement):** Ish vaqti cheklovlari, taqiqlangan hujumlar (DoS/DDoS, ijtimoiy muhandislik), haqiqiy ma'lumotlarni ko'chirib olmaslik (faqat minimal PoC) va kritik holatda tezkor (masalan, 15 daqiqa ichida) xabar berish.
* **Authorization Letter & Safe Harbor:** Og'zaki ruxsat yuridik jihatdan ishonchli emas — yozma ruxsat xati kerak. *Responsible Disclosure* va *Safe Harbor* tadqiqotchini qoidaga amal qilgan holda himoya qiladi.

---

## 2. O'zbekiston Respublikasi Jinoyat Kodeksi (qisqa eslatma)

### XX¹ bob (Axborot texnologiyalari sohasidagi jinoyatlar)
* **JK 278¹-modda:** Axborotlashtirish qoidalarini buzish (himoya choralarisiz foydalanish ko'p/juda ko'p zarar keltirsa).
* **JK 278²-modda:** Kompyuter axborotidan qonunga xilof ravishda (ruxsatsiz) foydalanish.
* **JK 278³-modda:** Ruxsatsiz foydalanish uchun maxsus dasturiy/apparat vositalarini tayyorlash yoki tarqatish.
* **JK 278⁴-modda:** Kompyuter axborotini modifikatsiyalashtirish (o'zgartirish, shikast yetkazish, o'chirish, yolg'on axborot kiritish).
* **JK 278⁵-modda:** Kompyuter sabotaji (shu jumladan DoS / DDoS hujumlar va uskunani ishdan chiqarish).
* **JK 278⁶-modda:** Zarar keltiruvchi dasturlarni yaratish, ishlatish yoki tarqatish (virus, troyan, ransomware).
* **JK 278⁷-modda:** Telekommunikatsiya tarmog'idan qonunga xilof ravishda foydalanish.
* **JK 278⁸-modda:** Kripto-aktivlar aylanmasi sohasidagi qonunchilikni buzish.
* **JK 278⁹-modda:** Mayning faoliyatini qonunga xilof ravishda amalga oshirish (shu jumladan yashirin mayning).

### Mulkka qarshi jinoyatlar (IT vositalari orqali)
* **JK 168-modda 3-qism "v" bandi:** Axborot tizimi/texnologiyalaridan foydalanib firibgarlik.
* **JK 169-modda 3-qism "b" bandi:** Axborot tizimiga qonunga xilof kirib yoki undan foydalanib o'g'rilik qilish.
```[cite: 1, 2]

Agar konspektga o'zingizning shaxsiy qoidalaringiz yoki eslatmalaringizni ham qo'shib, to'liq tayyor `.md` ko'rinishida yig'ib berishni xohlasangiz, ayting.
