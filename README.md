# Кино театрын тасалбарын үнийн тооцоолол

**Л. Ирмүүн · B232270021** · Программ хангамжийн чанарын баталгаа ба тест

[![CI](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/actions/workflows/ci.yml)

Анхны найман тест кодын бүх мөрийг ажиллуулсан ч зургаан настай хүүхдэд үнэгүй тасалбар олгож, 65 настай үйлчлүүлэгчээс 6 000 ₮ илүү авдаг байв. Амралтын өдрийн нэмэгдэл ч буруу байлаа. Үнийн дүрмээс хүлээгдэх дүнг тооцож шалгаснаар **гурван алдааг илрүүлж засав**. Эцсийн 42 тест бүгд тэнцэж, PIT-ийн үүсгэсэн 32 өөрчлөлтийг бүгдийг илрүүлсэн.

<details>
<summary>Локал орчин · Java болон Maven-ийн хувилбарын бүрэн гаралт</summary>

```text
openjdk version "21.0.13.1" 2026-11-17
OpenJDK Runtime Environment (build 21.0.13.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.8.7
Maven home: /usr/share/maven
Java version: 21.0.13.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-44-generic", arch: "amd64", family: "unix"
```

[Хадгалсан гаралт](results/versions.txt) · [Maven тохиргоо](pom.xml)

</details>

## Хэмжилтийн үр дүн

| Хувилбар | Тэнцсэн тест | Мөрийн хамралт | Салаалалтын хамралт | PIT · илрүүлсэн / үүсгэсэн |
|---|---:|---:|---:|---:|
| Анхны хувилбар | [8/8](results/mvn-verify-start.txt) | [18/18](results/jacoco-start.csv) · 100% | 15/16 · 93.75% | [23/31](results/pit-start.txt) · 74% |
| Гурван засварын дараа | [39/39](results/mvn-verify-fixed.txt) | [18/18](results/jacoco-fixed.csv) · 100% | 16/16 · 100% | [32/32](results/pit-before.txt) · 100% |
| Хосолсон нөхцөл нэмсний дараа | [42/42](results/mvn-verify-final.txt) | [18/18](results/jacoco-final.csv) · 100% | 16/16 · 100% | [32/32](results/pit-after.txt) · 100% |

## Үнийн дүрмээс тест гаргасан нь

[TicketPricing-ийн дүрэм](src/main/java/mn/edu/must/sqat/TicketPricing.java#L6-L24) нэг хүний тасалбарын үнийг тодорхойлно. 0–5 насанд үнэ төлбөргүй, 6–17 насанд 5 000 ₮, 18–64 насанд 10 000 ₮, 65–120 насанд 4 000 ₮ байна. Нас энэ хүрээнээс гарвал эсвэл бүлэг нэгээс цөөн хүнтэй бол `IllegalArgumentException` үүснэ.

**Жишээ.** 30 настай үйлчлүүлэгч амралтын өдөр 10 хүний бүлгээр ирвэл 10 000 ₮ дээр 20% нэмж 12 000 ₮ болгоно. Дараа нь 15% буюу 1 800 ₮ хасахад нэг тасалбар **10 200 ₮** болно. Анхны код 8 925 ₮ тооцсон тул нэг тасалбар тутамд 1 275 ₮ дутуу авч байв.

[Тестийн дизайн](test-design.md)-д нас, өдөр, бүлгийн хэмжээг ижил үр дүнтэй ангиллуудад хувааж (EP), тариф солигдох цэг бүрийн хоёр талын утгыг сонгосон (BVA). Жишээлбэл, 9 болон 10 хүний бүлгийг ижил нас, ижил өдөртэй харьцуулж хөнгөлөлт хаанаас эхлэхийг шалгав.

[Дизайныг бүртгэсний](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/commit/709dc9f815a00f082a576c6ffba7ae2ae027f3e9) дараа [JUnit тестүүдийг нэмсэн](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/commit/edee3f9480fd67c53249e831beb65c2f61f80d05). Анхны R01–R08 тестийг хадгалж, T01–T31 тохиолдолд хүлээгдэх үнэ эсвэл алдааны төрлийг урьдчилан заасан. [Тестийн код](src/test/java/mn/edu/must/sqat/TicketPricingTest.java) үр дүнг тооцоолохдоо үндсэн кодын томьёог давтаагүй.

## Долоон тест яагаад унав?

[PR #1](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/pull/1)-д шинэ тестүүдийг засварын өмнөх код дээр ажиллуулахад [39 тестээс 7 нь унав](results/mvn-test-red.txt). Бүгд хүлээгдсэн болон бодит үнийн зөрүүг илрүүлсэн. Доорх мөрийн холбоосууд засварын өмнөх хувилбарыг нээнэ.

| Алдаа, төрөл | Анхны мөр ба код | Үнийн дүрэм | Тест ба логийн гаралт | Засвар |
|---|---|---|---|---|
| DEF-01 · Насны зааг | [36](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/blob/edee3f9480fd67c53249e831beb65c2f61f80d05/src/main/java/mn/edu/must/sqat/TicketPricing.java#L36) · `age <= 6` | 6 наснаас 5 000 ₮ төлнө | `basePriceAtBoundaries` T05 · `expected: <5000> but was: <0>` | [`age <= 5`](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/commit/d5c12a090908ec18a270acc3635b75eaa61a3770) |
| DEF-02 · Насны зааг | [42](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/blob/edee3f9480fd67c53249e831beb65c2f61f80d05/src/main/java/mn/edu/must/sqat/TicketPricing.java#L42) · `age > 65` | 65 наснаас 4 000 ₮ төлнө | `basePriceAtBoundaries` T13 · `expected: <4000> but was: <10000>` | [`age >= 65`](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/commit/ca5a0dfb529afd7efbf12406f63d1a917e25f751) |
| DEF-03 · Буруу хувь | [55](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/blob/edee3f9480fd67c53249e831beb65c2f61f80d05/src/main/java/mn/edu/must/sqat/TicketPricing.java#L55) · `price + price / 20` | Амралтын өдөр 20% нэмнэ | `finalPriceByDayAndGroup` T24, T25 · `expected: <12000> but was: <10500>` | [`price + price * 20 / 100`](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/commit/d3be9f2976df01b978cf8881fda890f53214ad31) |

DEF-03 нь бүлгийн хөнгөлөлт тооцох суурийг мөн бууруулжээ. Ижил шалтгаанаар `finalPriceByDayAndGroup` тестийн гурван тохиолдол нэмж унав.

| Тохиолдол | Амралтын өдөр, 10 хүний бүлэг | Логийн гаралт |
|---|---|---|
| T26 | 30 настай | `expected: <10200> but was: <8925>` |
| T28 | 12 настай | `expected: <5100> but was: <4462>` |
| T29 | 70 настай | `expected: <4080> but was: <3570>` |

Алдаа бүрийг тусдаа commit-оор зөвхөн `TicketPricing.java` файлд засав. Тестийн хүлээгдэх утгууд хэвээр үлдэж, [анх унасан CI](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/actions/runs/50524210975) [засварын дараа амжилттай дууссан](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/actions/runs/50628668793).

## Тестийн алдаа илрүүлэх чадвар

PIT кодын нэг үйлдэл эсвэл нөхцөлийг зориудаар өөрчилж, тестүүд уг өөрчлөлтийг илрүүлэх эсэхийг шалгадаг. Аль нэг тест унавал өөрчлөлтийг илрүүлсэн (killed), бүх тест тэнцвэл илрээгүй (survived) гэж тооцно.

| Хэмжилт | Generated | Killed | Survived | Mutation score |
|---|---:|---:|---:|---:|
| [Анхны код, 8 тест](results/pit-start.txt) | 31 | 23 | 8 | 74% |
| [Зассан код, 39 тест](results/pit-before.txt) | 32 | 32 | 0 | 100% |
| [Зассан код, 42 тест](results/pit-after.txt) | 32 | 32 | 0 | 100% |

Анхны хэмжилтээс хойш код өөрчлөгдсөн тул PIT-ийн үүсгэсэн өөрчлөлтийн тоо 31-ээс 32 болсон. [PR #2](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/pull/2)-ын өмнөх ба дараах хэмжилтэд үндсэн код ижил байв.

39 тест зааг шилжүүлсэн 7, нөхцөлийг арилгасан 16, буцаах утгыг сольсон 4, арифметик үйлдлийг өөрчилсөн 5 тохиолдлыг бүгдийг илрүүлсэн. Зааг дээрх оролтууд харьцуулах операторын өөрчлөлтөд мэдрэмтгий байв. Яг дүнг шалгасан тестүүд үнэ өссөн хэвээр байсан ч тооцооны зөрүүг илрүүлэх боломжтой болсон.

### Өөрийн кодын хяналт

[Хяналтын зургаан чиглэл](review-checklist.md)-ээр PR #1-ийг шалгав. PIT-ийн оноо аль хэдийн 100% байсан тул хяналтаар олсон гурван эрсдэлийг [тестийн төлөвлөгөөнд нэмж](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/commit/14bd59259bfcb7deeb46ff1032a9b243d4fd43e5), тус бүрийг регрессийн тестээр баталгаажуулав.

| Кодын мөр дээрх санал | Шийдвэр |
|---|---|
| [Оролтын шалгалт](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/pull/1#discussion_r4993108896) | T32 · 5 настай хүүхдийн тасалбар үнэгүй ч бүлгийн хэмжээ 0 бол `IllegalArgumentException` үүснэ. |
| [Ахмадын тарифын зааг](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/pull/1#discussion_r4993115093) | T33 · 65 настай хүн амралтын өдөр 10 хүний бүлгээр ирэхэд 4 080 ₮ төлнө. |
| [Хөнгөлөлтийн босгоос давсан бүлэг](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/pull/1#discussion_r4993104111) | T34 · 11 хүний бүлэгт хөнгөлөлт үргэлжлэн үйлчилж, 30 настай хүний амралтын өдрийн үнэ 10 200 ₮ байна. |
| [Тоон тогтмолын нэршил](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/pull/1#discussion_r4993100414) | Нэртэй тогтмолууд руу шилжүүлэх саналыг тусдаа өөрчлөлтөд үлдээв. |

## Шалгалтыг давтан ажиллуулах

[GitHub Actions](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/actions/workflows/ci.yml) нь PR бүрд болон `main` салбарт өөрчлөлт ороход Temurin 17 дээр `mvn -B verify` ажиллуулдаг. Checkstyle, JUnit болон JaCoCo-ийн мөрийн хамралтын 80%-ийн босгыг шалгана. [Салбарын хамгаалалт](results/direct-push-rejected.txt) PR болон `build` шалгалт шаардсан тул шууд push хүсэлтийг GitHub `GH013` кодоор татгалзсан. [PR #2-ыг нэгтгэсний дараах CI](https://github.com/Irmuun0/Software-Quality-Assurance-Testing/actions/runs/50637600917) дээр 42 тест тэнцэж, Checkstyle зөрчил илрээгүй.

Локал хэмжилтэд OpenJDK 21 болон Maven 3.8.7 ашигласан. Maven Compiler Plugin 3.13.0 төслийг Java 17-д зориулан хөрвүүлнэ. PIT-ийг үндсэн шалгалт амжилттай дууссаны дараа тусад нь ажиллуулна.

```bash
git clone https://github.com/Irmuun0/Software-Quality-Assurance-Testing.git
cd Software-Quality-Assurance-Testing
mvn -B -Dstyle.color=never clean verify &&
  mvn -B -Dstyle.color=never test-compile org.pitest:pitest-maven:mutationCoverage
```

JaCoCo-ийн тайлан `target/site/jacoco/index.html`, PIT-ийн тайлан `target/pit-reports/index.html` замд үүснэ. [Хадгалсан хэмжилтүүд](results/) нь тухайн хувилбарын үр дүнг харуулна.

## Дүгнэлт

Анхны найман тест бүх мөрийг ажиллуулсан ч үнэ буруу тооцсон гурван тохиолдлыг илрүүлээгүй.
Хүүхэд болон ахмадын жишээнд 12, 70 насыг сонгосон тул тариф солигдох цэгүүд шалгагдаагүй байв.
Заагийн утгын шинжилгээгээр яг 6 болон 65 насыг шалгахад хоёр алдаа илэрсэн.
Амралтын өдрийн үнэ өссөн эсэхийг л шалгахад 5%-ийн нэмэгдэл ч хангалттай байжээ.
Үнийн дүрмээр тооцсон дүнтэй тулгахад 20%-ийн нэмэгдлийг буруу хэрэглэснийг тогтоов.
Эквивалент ангиудаас сонгосон жишээнүүд энэ зөрүү хүүхэд, насанд хүрэгч, ахмадын бүлгийн үнэд хэрхэн нөлөөлөхийг харуулсан.
Мөрийн хамралт анхнаасаа 100% байсан ч PIT-ийн эхний 31 өөрчлөлтөөс наймыг нь тестүүд илрүүлээгүй.
Эцсийн 100%-ийн оноо зөвхөн PIT-ийн үүсгэсэн өөрчлөлтүүдэд хамаарах тул бизнесийн дүрмүүдийн хослолыг тусад нь шалгах хэрэгтэй.
Бодит системд тариф өөрчлөгдөх бүрд шинэ зааг, хүлээгдэх үнийг эхлээд тестэд тусгаж, засварыг нэгтгэхээс өмнө CI дээр өмнөх тарифуудыг давхар шалгана.
