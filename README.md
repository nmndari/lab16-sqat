# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

- **Овог нэр:** Б. Намуундарь
- **Оюутны код:** B232270037

`results/versions.txt`:

```text
openjdk version "17.0.17" 2025-10-21
OpenJDK Runtime Environment Homebrew (build 17.0.17+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.17+0, mixed mode, sharing)
Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
Maven home: /opt/homebrew/Cellar/maven/3.9.12/libexec
Java version: 17.0.17, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.17/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "15.6", arch: "aarch64", family: "mac"
```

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

## Тест дизайн

Бөглөсөн EP/BVA хүснэгт ба тестийн төлөвлөгөө (T1–T20): [test-design.md](test-design.md).
Дизайныг кодоос өмнө тусдаа commit хийсэн: `3c0a115 docs: complete test design before tests` нь PR #1-ийн эхний commit,
тестүүд (`d28d47b`) ба засварууд үүний дараа орсон (`git log --reverse main`).

## Олдсон алдаанууд (PR #1)

`results/mvn-test-red.txt`: `Tests run: 23, Failures: 4`. 4 унасан тест, гэхдээ **3 алдаа**: #3 хоёр тестийг унагаасан.

| Алдаа № | Мөр/код (`TicketPricing.java`) | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | 36: `if (age <= 6)` | 0-5 нас = 0, 6-17 нас = 5000 | `basePriceAtBoundaries` [3] `basePrice(6)`: `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | 42: `if (age > 65)` | 65-120 нас = 4000 | `basePriceAtBoundaries` [7] `basePrice(65)`: `expected: <4000> but was: <10000>` | Зааг (off-by-one) |
| 3 | 55: `price = price + price / 20;` | weekend бол 20% нэмэгдэл (`/ 20` = 5%) | `finalPriceAtBoundaries` [4] `finalPrice(30, true, 1)`: `expected: <12000> but was: <10500>`; [5] `finalPrice(30, true, 10)`: `expected: <10200> but was: <8925>` | Тогтмол (буруу хувь) |

## Mutation score (PR #2)

PIT, `STRONGER` mutator, `TicketPricing`:

| Хувилбар | Файл | Generated | Killed | Score |
|---|---|---|---|---|
| Эхлэл (8 тест, алдаатай код) | `results/pit-start.txt` | 31 | 23 | 74% |
| PR #2-оос өмнө (PR #1-ийн дараа, 23 тест) | `results/pit-before.txt` | 31 | 31 | 100% |
| PR #2-ын дараа | `results/pit-after.txt` | 31 | 31 | 100% |

**Яагаад бүгд үхсэн бэ:** PR #2-оос өмнө амьд мутант 0 байсан тул шинэ тест нэмээгүй.
Эхлэлд амьд үлдсэн 8 мутантыг PR #1-ийн зааг утгын тестүүд алсан
(эхлэлийн код дээр PIT-ийг XML гаралттай ажиллуулж, `SURVIVED` мутантуудыг гаргаж тулгав):

| Мөр | Мутант (эхлэлд амьд) | Одоо алсан тест |
|---|---|---|
| 33 | `age < 0` → `age <= 0` (ConditionalsBoundary) | `basePriceAtBoundaries` `basePrice(0)` |
| 33 | `age > 120` → `age >= 120` (ConditionalsBoundary) | `basePriceAtBoundaries` `basePrice(120)` |
| 33 | `age > 120` → `false` (RemoveConditional ORDER_ELSE) | `basePriceRejectsInvalidAge` `basePrice(121)` |
| 36 | `age <= 5` → `age < 5` (ConditionalsBoundary; эхлэлд `<= 6` → `< 6`) | `basePriceAtBoundaries` `basePrice(5)` |
| 39 | `age <= 17` → `age < 17` (ConditionalsBoundary) | `basePriceAtBoundaries` `basePrice(17)` |
| 42 | `age >= 65` → `age > 65` (ConditionalsBoundary; эхлэлд `> 65` → `>= 65`) | `basePriceAtBoundaries` `basePrice(65)` |
| 55 | weekend мөрийн `/` → `*` (MathMutator; эхлэлд `price / 20` → `price * 20`) | `finalPriceAtBoundaries` `finalPrice(30, true, 10)` |
| 57 | `groupSize >= 10` → `true` (RemoveConditional ORDER_IF) | `finalPriceAtBoundaries` `finalPrice(30, false, 9)` |

Товчоор: эхлэлийн 8 тест ангийн ДУНД утгыг шалгадаг байсан тул boundary мутантуудын 5/7 амьд үлдсэн
(`results/pit-start.txt`: `ConditionalsBoundaryMutator` Generated 7 Killed 2). Зааг утга бүрийн хоёр талыг
шалгах + сул `assertTrue(... > ...)`-ийн оронд яг утга (`12000`, `10200`) шалгах нь 100% болгосон.

## Дүгнэлт

BVA буюу зааг утгын шинжилгээ хоёр алдааг барьсан: `basePrice(6)` (алдаа #1, `age <= 6`) ба `basePrice(65)` (алдаа #2, `age > 65`) —
off-by-one алдаа зөвхөн ангийн ирмэг дээр илэрдэг. Гурав дахь алдаа (weekend нэмэгдэл 20%-ийн оронд 5%) нь зааг биш, буруу тогтмол
бөгөөд хүлээгдэх утгыг спецификациас яг тооцсон тест (`finalPrice(30, true, 1)` = 12000) түүнийг барьсан. Starter-ын 8 "ногоон" тест
юу ч олоогүй нь EP-ийн ангийн дунд утгуудыг (3, 12, 30, 70) л шалгаж, алдаа амьдардаг 5/6, 64/65 заагийг огт хөндөөгүйтэй холбоотой.
Мөн `weekendCostsMore` нь зөвхөн чиглэлийг (`>`) шалгадаг сул assert байсан тул 5% ч "нэмэгдсэн" гэж ногоон гарсан.
Үүний үр дүнд starter дээр мөрийн хамралт 100% (`results/jacoco-start.csv`: `LINE_MISSED = 0`) байсан ч код 3 алдаатай байв.
Хамралт нь "мөр ажилласан уу" гэдгийг, mutation score нь "кодыг өөрчлөхөд тест унах уу" гэдгийг хэмждэг: starter 100% хамралттай
атлаа 31 мутантын 8 нь амьд (74%) байсан бөгөөд тэдний 5 нь boundary нөхцлүүд дээр, үүний дотор алдаа #1, #2-ын мөр (36, 42) байв.
Тест дизайныг кодоос өмнө спецификациас хийж тусдаа commit болгосон нь кодын буруу зан төлөвийг "үнэн" гэж хуулахаас сэргийлсэн.
Бодит ажилд энэ урсгалыг шаардлагаас EP/BVA хүснэгт гаргах → тест түрүүлж бичих (улаан CI) → алдаа бүрийг тусдаа commit-оор засах →
хамгаалагдсан main, CI хаалга, PR review гэсэн дарааллаар хэрэглэж, хамралтын зэрэгцээ mutation score-ыг тестийн чанарын хэмжүүр болгоно.
Гэхдээ 100% mutation score ч бүрэн баталгаа биш — жишээ нь хүүхэд/ахмадын үнэ дээрх weekend + бүлгийн хослол тестлэгдээгүй хэвээр
(PR #1-ийн self-review-д тэмдэглэсэн).
