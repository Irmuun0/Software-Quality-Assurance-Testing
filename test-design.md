# Кино театрын тасалбарын үнийн тест дизайн

[TicketPricing-ийн Javadoc](src/main/java/mn/edu/must/sqat/TicketPricing.java#L6-L24)-т заасан дүрмээр нэг тасалбарын хүлээгдэх үнийг тооцсон. Бүх үнэ төгрөгөөр илэрхийлэгдэнэ. Бүлгийн хэмжээ нь хөнгөлөлт эдлэх эсэхийг шийднэ.

## 1. Оролтын эквивалент ангиуд (EP)

### Нас ба суурь үнэ

| ID | Ангилал | Нас | `basePrice(age)` |
|---|---|---|---:|
| E1 | Доод хязгаараас бага | `age < 0` | `IllegalArgumentException` |
| E2 | Бага насны хүүхэд | 0–5 | 0 |
| E3 | Хүүхэд | 6–17 | 5 000 |
| E4 | Насанд хүрэгч | 18–64 | 10 000 |
| E5 | Ахмад | 65–120 | 4 000 |
| E6 | Дээд хязгаараас их | `age > 120` | `IllegalArgumentException` |

### Өдрийн төрөл ба бүлгийн хэмжээ

`finalPrice(age, weekend, groupSize)` нь насны E1–E6 дүрмийг мөн хэрэглэнэ. Хүчинтэй оролтод суурь үнийг тодорхойлж, амралтын өдрийн нэмэгдлийг тооцсоны дараа бүлгийн хөнгөлөлтийг хэрэглэнэ. Тооцоолол бүхэл тоогоор хийгдэнэ.

| ID | Хэмжигдэхүүн | Утга | Үнэд үзүүлэх нөлөө |
|---|---|---|---|
| F1 | Өдөр | `weekend = false` | Нэмэгдэлгүй |
| F2 | Өдөр | `weekend = true` | Суурь үнэд 20% нэмнэ |
| F3 | Бүлэг | `groupSize < 1` | `IllegalArgumentException` |
| F4 | Бүлэг | `1 ≤ groupSize ≤ 9` | Хөнгөлөлтгүй |
| F5 | Бүлэг | `groupSize ≥ 10` | Тухайн өдрийн үнээс 15% хасна |

Жишээ нь 30 настай хүн амралтын өдөр 10 хүний бүлгээр үйлчлүүлэхэд суурь үнэ 10 000 ₮, нэмэгдэлтэй үнэ 12 000 ₮ болно. Хөнгөлөлт 1 800 ₮ тул нэг тасалбар 10 200 ₮ байна. Зөвхөн үнэ өссөн эсэхийг шалгавал буруу хувь хэрэглэснийг илрүүлэхгүй.

## 2. Заагийн утгын шинжилгээ (BVA)

| ID | Шилжилт | Шалгах утгууд | Ялгах зан төлөв |
|---|---|---|---|
| B1 | E1 → E2 | −1, 0, 1 | Хүчингүй наснаас үнэгүй тасалбарт шилжинэ |
| B2 | E2 → E3 | 4, 5, 6, 7 | 6 наснаас төлбөртэй болно |
| B3 | E3 → E4 | 16, 17, 18, 19 | 18 наснаас үндсэн тариф үйлчилнэ |
| B4 | E4 → E5 | 63, 64, 65, 66 | 65 наснаас ахмадын тариф үйлчилнэ |
| B5 | E5 → E6 | 119, 120, 121 | 120 нас хүчинтэй хэвээр байна |
| B6 | F3 → F4 | −1, 0, 1, 2 | Хамгийн бага хүчинтэй бүлэг нэг хүнтэй |
| B7 | F4 → F5 | 8, 9, 10, 11 | Яг 10 хүнээс хөнгөлөлт эхэлнэ |

`weekend` нь хоёр боломжит утгатай. Ижил нас, бүлгийн хэмжээтэй тохиолдлуудад өдрийн төрлийг сольж, нэмэгдлийг хөнгөлөлттэй болон хөнгөлөлтгүй үед тус тус шалгана.

## 3. JUnit тестийн төлөвлөгөө

Мөр бүр JUnit-ийн нэг гүйцэтгэлтэй тохирно. R дугаартай найман тестийг регрессийн багцад хэвээр хадгална. T дугаартай тохиолдлуудыг параметржүүлж, ID-г тестийн тайланд харуулна. Хүлээгдэх үнийг тогтмол утгаар өгнө.

### Регрессийн тестүүд

| ID | Дуудлага | Шалгах үр дүн | EP / BVA | JUnit метод |
|---|---|---|---|---|
| R01 | `basePrice(3)` | 0 | E2 | `toddlerFree` |
| R02 | `basePrice(12)` | 5000 | E3 | `childPrice` |
| R03 | `basePrice(30)` | 10000 | E4 | `adultPrice` |
| R04 | `basePrice(70)` | 4000 | E5 | `seniorPrice` |
| R05 | `basePrice(-1)` | `IllegalArgumentException` | E1, B1 | `negativeAgeThrows` |
| R06 | `finalPrice(30, false, 0)` | `IllegalArgumentException` | E4, F1, F3, B6 | `zeroGroupThrows` |
| R07 | `finalPrice(30, true, 1)` | Ажлын өдрийн үнээс их. Яг дүнг T24 шалгана | E4, F2, F4 | `weekendCostsMore` |
| R08 | `finalPrice(30, false, 10)` | 8500 | E4, F1, F5, B7 | `groupDiscountWeekday` |

### Спецификациас гаргасан тестүүд

| ID | Дуудлага | Хүлээгдэх үр дүн | EP / BVA | JUnit метод |
|---|---|---|---|---|
| T01 | `basePrice(0)` | 0 | E2, B1 | `basePriceAtBoundaries` |
| T02 | `basePrice(1)` | 0 | E2, B1 | `basePriceAtBoundaries` |
| T03 | `basePrice(4)` | 0 | E2, B2 | `basePriceAtBoundaries` |
| T04 | `basePrice(5)` | 0 | E2, B2 | `basePriceAtBoundaries` |
| T05 | `basePrice(6)` | 5000 | E3, B2 | `basePriceAtBoundaries` |
| T06 | `basePrice(7)` | 5000 | E3, B2 | `basePriceAtBoundaries` |
| T07 | `basePrice(16)` | 5000 | E3, B3 | `basePriceAtBoundaries` |
| T08 | `basePrice(17)` | 5000 | E3, B3 | `basePriceAtBoundaries` |
| T09 | `basePrice(18)` | 10000 | E4, B3 | `basePriceAtBoundaries` |
| T10 | `basePrice(19)` | 10000 | E4, B3 | `basePriceAtBoundaries` |
| T11 | `basePrice(63)` | 10000 | E4, B4 | `basePriceAtBoundaries` |
| T12 | `basePrice(64)` | 10000 | E4, B4 | `basePriceAtBoundaries` |
| T13 | `basePrice(65)` | 4000 | E5, B4 | `basePriceAtBoundaries` |
| T14 | `basePrice(66)` | 4000 | E5, B4 | `basePriceAtBoundaries` |
| T15 | `basePrice(119)` | 4000 | E5, B5 | `basePriceAtBoundaries` |
| T16 | `basePrice(120)` | 4000 | E5, B5 | `basePriceAtBoundaries` |
| T17 | `basePrice(121)` | `IllegalArgumentException` | E6, B5 | `basePriceRejectsAgeAboveLimit` |
| T18 | `finalPrice(30, false, -1)` | `IllegalArgumentException` | E4, F1, F3, B6 | `finalPriceRejectsInvalidInput` |
| T19 | `finalPrice(30, false, 1)` | 10000 | E4, F1, F4, B6 | `finalPriceByDayAndGroup` |
| T20 | `finalPrice(30, false, 2)` | 10000 | E4, F1, F4, B6 | `finalPriceByDayAndGroup` |
| T21 | `finalPrice(30, false, 8)` | 10000 | E4, F1, F4, B7 | `finalPriceByDayAndGroup` |
| T22 | `finalPrice(30, false, 9)` | 10000 | E4, F1, F4, B7 | `finalPriceByDayAndGroup` |
| T23 | `finalPrice(30, false, 11)` | 8500 | E4, F1, F5, B7 | `finalPriceByDayAndGroup` |
| T24 | `finalPrice(30, true, 1)` | 12000 | E4, F2, F4, B6 | `finalPriceByDayAndGroup` |
| T25 | `finalPrice(30, true, 9)` | 12000 | E4, F2, F4, B7 | `finalPriceByDayAndGroup` |
| T26 | `finalPrice(30, true, 10)` | 10200 | E4, F2, F5, B7 | `finalPriceByDayAndGroup` |
| T27 | `finalPrice(5, true, 10)` | 0 | E2, F2, F5, B2, B7 | `finalPriceByDayAndGroup` |
| T28 | `finalPrice(12, true, 10)` | 5100 | E3, F2, F5, B7 | `finalPriceByDayAndGroup` |
| T29 | `finalPrice(70, true, 10)` | 4080 | E5, F2, F5, B7 | `finalPriceByDayAndGroup` |
| T30 | `finalPrice(-1, false, 1)` | `IllegalArgumentException` | E1, F1, F4, B1 | `finalPriceRejectsInvalidInput` |
| T31 | `finalPrice(121, false, 1)` | `IllegalArgumentException` | E6, F1, F4, B5 | `finalPriceRejectsInvalidInput` |
| T32 | `finalPrice(5, false, 0)` | `IllegalArgumentException` | E2, F1, F3, B6 | `finalPriceRejectsInvalidInput` |
| T33 | `finalPrice(65, true, 10)` | 4080 | E5, F2, F5, B4, B7 | `finalPriceByDayAndGroup` |
| T34 | `finalPrice(30, true, 11)` | 10200 | E4, F2, F5, B7 | `finalPriceByDayAndGroup` |

### Кодын review-ээс гарсан нэмэлт тестүүд

PR #1-ийн өөрийн кодын хяналтаар оролтын хүчинтэй байдал, насны тарифын зааг болон үнийн хөнгөлөлтийн хосолсон нөхцөлүүдийг нэмэлтээр шалгах шаардлагатай гэж үзэв.

- **T32** — Үнэгүй тасалбар авах насны хэрэглэгчийн хувьд бүлгийн хэмжээ хүчингүй бол оролтын шалгалт хэвээр үйлчлэхийг баталгаажуулна.
- **T33** — Ахмадын тариф эхлэх 65 насны зааг дээр амралтын өдрийн нэмэгдэл болон бүлгийн хөнгөлөлт зөв тооцогдохыг шалгана.
- **T34** — Бүлгийн хэмжээ хөнгөлөлтийн доод хязгаараас давсан үед амралтын өдрийн нэмэгдэлтэй хамт хөнгөлөлт үргэлжлэн үйлчлэхийг шалгана.