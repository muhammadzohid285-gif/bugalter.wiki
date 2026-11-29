
#!/usr/bin/env python3
"""
Kirim-chiqim hisobi va foyda/zarar tahlili dasturi.
Ma'lumotlar 'malumotlar.json' faylida saqlanadi.
"""

import json
import os
from collections import defaultdict
from datetime import date, datetime

FAYL = "malumotlar.json"


# ---------- Ma'lumotlarni saqlash ----------
def yuklash():
    if not os.path.exists(FAYL):
        return []
    try:
        with open(FAYL, "r", encoding="utf-8") as f:
            return json.load(f)
    except (json.JSONDecodeError, OSError):
        print("Ogohlantirish: fayl o'qilmadi, bo'sh ro'yxat bilan boshlandi.")
        return []


def saqlash(yozuvlar):
    with open(FAYL, "w", encoding="utf-8") as f:
        json.dump(yozuvlar, f, ensure_ascii=False, indent=2)


# ---------- Yordamchi funksiyalar ----------
def pul(summa):
    """12345678.5 -> '12 345 678.50'"""
    return f"{summa:,.2f}".replace(",", " ")


def son_kiritish(matn):
    while True:
        qiymat = input(matn).strip().replace(" ", "").replace(",", ".")
        try:
            son = float(qiymat)
            if son <= 0:
                print("  Summa 0 dan katta bo'lishi kerak.")
                continue
            return son
        except ValueError:
            print("  Iltimos, raqam kiriting.")


def sana_kiritish():
    bugun = date.today().isoformat()
    while True:
        s = input(f"Sana (YYYY-MM-DD) [Enter = {bugun}]: ").strip()
        if not s:
            return bugun
        try:
            datetime.strptime(s, "%Y-%m-%d")
            return s
        except ValueError:
            print("  Format noto'g'ri. Masalan: 2026-11-29")


# ---------- Asosiy amallar ----------
def yozuv_qoshish(yozuvlar, turi):
    nom = "Kirim" if turi == "kirim" else "Chiqim"
    print(f"\n--- {nom} qo'shish ---")
    summa = son_kiritish("Summa: ")
    kategoriya = input("Kategoriya (masalan: savdo, ijara, maosh): ").strip() or "Boshqa"
    izoh = input("Izoh (ixtiyoriy): ").strip()
    sana = sana_kiritish()

    yangi_id = max((y["id"] for y in yozuvlar), default=0) + 1
    yozuvlar.append({
        "id": yangi_id,
        "turi": turi,
        "summa": summa,
        "kategoriya": kategoriya.capitalize(),
        "izoh": izoh,
        "sana": sana,
    })
    saqlash(yozuvlar)
    print(f"✔ {nom} saqlandi: {pul(summa)}")


def royxat(yozuvlar):
    if not yozuvlar:
        print("\nHozircha yozuvlar yo'q.")
        return
    print("\n" + "=" * 78)
    print(f"{'ID':<4} {'Sana':<11} {'Turi':<8} {'Kategoriya':<14} {'Summa':>16}  Izoh")
    print("-" * 78)
    for y in sorted(yozuvlar, key=lambda x: (x["sana"], x["id"])):
        belgi = "+" if y["turi"] == "kirim" else "-"
        print(f"{y['id']:<4} {y['sana']:<11} {y['turi']:<8} {y['kategoriya']:<14} "
              f"{belgi + pul(y['summa']):>16}  {y['izoh']}")
    print("=" * 78)


def ochirish(yozuvlar):
    royxat(yozuvlar)
    if not yozuvlar:
        return
    try:
        i = int(input("\nO'chiriladigan yozuv ID si (bekor qilish: 0): "))
    except ValueError:
        print("Noto'g'ri ID.")
        return
    if i == 0:
        return
    for y in yozuvlar:
        if y["id"] == i:
            yozuvlar.remove(y)
            saqlash(yozuvlar)
            print("✔ Yozuv o'chirildi.")
            return
    print("Bunday ID topilmadi.")


def hisobot(yozuvlar):
    if not yozuvlar:
        print("\nHisobot uchun ma'lumot yo'q.")
        return

    davr = input("\nDavr (YYYY-MM masalan 2026-11, yoki Enter = hammasi): ").strip()
    tanlangan = [y for y in yozuvlar if y["sana"].startswith(davr)] if davr else yozuvlar
    if not tanlangan:
        print("Bu davrda yozuvlar topilmadi.")
        return

    kirim = sum(y["summa"] for y in tanlangan if y["turi"] == "kirim")
    chiqim = sum(y["summa"] for y in tanlangan if y["turi"] == "chiqim")
    foyda = kirim - chiqim

    print("\n" + "=" * 50)
    print(f"  HISOBOT: {davr if davr else 'barcha davr'}")
    print("=" * 50)
    print(f"  Jami kirim : {pul(kirim):>20}")
    print(f"  Jami chiqim: {pul(chiqim):>20}")
    print("-" * 50)

    if foyda > 0:
        print(f"  FOYDA      : {pul(foyda):>20}  ✅")
    elif foyda < 0:
        print(f"  ZARAR      : {pul(abs(foyda)):>20}  ❌")
    else:
        print(f"  NATIJA     : {pul(0):>20}  (nol)")

    if kirim > 0:
        rentabellik = foyda / kirim * 100
        print(f"  Rentabellik: {rentabellik:>19.1f}%")
    if kirim > 0 and chiqim > 0:
        print(f"  Chiqim/Kirim nisbati: {chiqim / kirim * 100:.1f}%")

    # Kategoriyalar bo'yicha tahlil
    for turi, sarlavha, jami in (("chiqim", "CHIQIMLAR", chiqim), ("kirim", "KIRIMLAR", kirim)):
        kat = defaultdict(float)
        for y in tanlangan:
            if y["turi"] == turi:
                kat[y["kategoriya"]] += y["summa"]
        if kat:
            print(f"\n  {sarlavha} kategoriya bo'yicha:")
            for nom, s in sorted(kat.items(), key=lambda x: -x[1]):
                foiz = s / jami * 100
                bar = "█" * int(foiz / 5)
                print(f"   {nom:<14} {pul(s):>16}  {foiz:5.1f}%  {bar}")

    # Oylik dinamika (faqat hamma davr tanlanganda)
    if not davr:
        oylar = defaultdict(lambda: [0.0, 0.0])
        for y in tanlangan:
            oy = y["sana"][:7]
            oylar[oy][0 if y["turi"] == "kirim" else 1] += y["summa"]
        if len(oylar) > 1:
            print("\n  OYLIK NATIJA:")
            print(f"   {'Oy':<9} {'Kirim':>14} {'Chiqim':>14} {'Natija':>14}")
            for oy in sorted(oylar):
                k, c = oylar[oy]
                print(f"   {oy:<9} {pul(k):>14} {pul(c):>14} {pul(k - c):>14}")

    # Maslahat
    print("\n  TAHLIL:")
    if foyda < 0:
        print("   ⚠ Chiqim kirimdan oshib ketgan. Eng katta chiqim kategoriyasini ko'rib chiqing.")
    elif kirim > 0 and foyda / kirim < 0.1:
        print("   ⚠ Foyda past (10% dan kam). Xarajatlarni kamaytirish yoki narxni oshirishni o'ylang.")
    elif kirim > 0:
        print("   ✔ Natija yaxshi. Foyda barqaror ko'rinadi.")
    print("=" * 50)


# ---------- Menyu ----------
def menyu():
    yozuvlar = yuklash()
    while True:
        print("\n===== KIRIM-CHIQIM HISOBI =====")
        print("1. Kirim qo'shish")
        print("2. Chiqim qo'shish")
        print("3. Barcha yozuvlarni ko'rish")
        print("4. Hisobot (foyda/zarar tahlili)")
        print("5. Yozuvni o'chirish")
        print("0. Chiqish")
        tanlov = input("Tanlang: ").strip()

        if tanlov == "1":
            yozuv_qoshish(yozuvlar, "kirim")
        elif tanlov == "2":
            yozuv_qoshish(yozuvlar, "chiqim")
        elif tanlov == "3":
            royxat(yozuvlar)
        elif tanlov == "4":
            hisobot(yozuvlar)
        elif tanlov == "5":
            ochirish(yozuvlar)
        elif tanlov == "0":
            print("Xayr!")
            break
        else:
            print("Noto'g'ri tanlov, qaytadan urinib ko'ring.")


if __name__ == "__main__":
    menyu()
