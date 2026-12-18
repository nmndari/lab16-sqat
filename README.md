# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

# Оюутны код: B232270037
# Оюутны нэр: Б. Намуундарь

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Кино театрын тасалбарын үнийн логик (TicketPricing) — спецификацитай,
гэхдээ хэрэгжүүлэлтэд ХЭД ХЭДЭН алдаа нуугдсан.

## Урсгал

1. **Тест дизайн** — `test-design.md`-д EP/BVA хүснэгт бөглөх
2. **Репо + CI** — branch protection, гурван хаалгатай `mvn -B verify`
3. **PR #1** — спецификациас тестүүд бичих → улаан → алдаа баримтжуулж засах → ногоон
4. **PR #2** — PIT mutation score хэмжиж сайжруулах
5. **Review** — `review-checklist.md`-ээр

## Командууд

```bash
mvn verify                                     # 3 хаалга: checkstyle + тест + хамралт(80%)
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # тайлан: target/pit-reports/index.html (test-compile-гүй бол «No mutations found»)
```

Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

## Олдсон алдаанууд (PR #1)

`results/mvn-test-red.txt`: `Tests run: 23, Failures: 4`. 4 унасан тест, гэхдээ **3 алдаа**: #3 хоёр тестийг унагаасан.

| Алдаа № | Мөр/код (`TicketPricing.java`) | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | 36: `if (age <= 6)` | 0-5 нас = 0, 6-17 нас = 5000 | `basePriceAtBoundaries` [3] `basePrice(6)`: `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | 42: `if (age > 65)` | 65-120 нас = 4000 | `basePriceAtBoundaries` [7] `basePrice(65)`: `expected: <4000> but was: <10000>` | Зааг (off-by-one) |
| 3 | 55: `price = price + price / 20;` | weekend бол 20% нэмэгдэл (`/ 20` = 5%) | `finalPriceAtBoundaries` [4] `finalPrice(30, true, 1)`: `expected: <12000> but was: <10500>`; [5] `finalPrice(30, true, 10)`: `expected: <10200> but was: <8925>` | Тогтмол (буруу хувь) |
