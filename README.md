# Cafe Sales: Data Quality, Cleaning va Matplotlib Vizualizatsiyasi

## Loyiha maqsadi
Ushbu loyihada 2023-yil davomida kafe kassasidan o'tgan **10 000 ta savdo cheki** (`dirty_cafe_sales.csv`) ma'lumotlar sifati jihatidan tekshirildi, mantiqiy qoidalar asosida tozalandi va Matplotlib yordamida biznes qarorlar uchun vizual tahlil qilindi[cite: 2, 3].

## Tozalash natijalari
* **Boshlang'ich hajm:** `10 000` qator va `8` ta ustun[cite: 2, 3].
* **Mantiqiy tiklash:** formula va narx/mahsulot mantiqi orqali `1 882` ta katak tiklandi (narxi bir xil bo'lgan mahsulotlar taxmin qilinmadi, `Payment Method` va `Location` eng ko'p uchraydigan qiymat bilan to'ldirilmadi, sanadagi `460` ta bo'sh qiymat `NaT` qoldirildi)[cite: 2, 3].
* **Yakuniy natija:** `9 974` qator (`99.74%` ma'lumot saqlandi) `data/clean/clean_cafe_sales.csv` fayliga saqlandi[cite: 3].

## Vizualizatsiyalar
![Tozalashdan oldin va keyin sifat grafigi](images/01_quality_before_after.png)
![Mahsulotlar bo'yicha tushum grafigi](images/02_item_revenue.png)
![To'lov usuli va joylashuv bo'yicha tushum](images/04_payment_location.png)[cite: 1, 3]

## Asosiy biznes xulosalar
1. **Yetakchi mahsulotlar:** Eng ko'p tushum **Salad** mahsulotidan tushgan bo'lib, **Sandwich** va **Smoothie** bilan birga asosiy tushumni shakllantiradi[cite: 3, 16].
2. **Kassa (POS) intizomi:** `Location` (~39.7%) va `Payment Method` ustunlarida `Unknown` ulushi yuqori — POS tizimida ushbu maydonlarni majburiy kiritishni yo'lga qo'yish kerak[cite: 3, 16].
3. **Mavsumiy dinamika:** 2023-yil oylari bo'yicha savdo hajmi o'zgaruvchan bo'lib, talab pasaygan oylarda maxsus aksiyalar va kombo takliflar orqali tushumni barqarorlashtirish mumkin[cite: 3, 16].