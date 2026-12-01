Оюутан : С. Энхбаяр /b232270153/

# Лаборатори 11 — PIT mutation testing

## Орчин

Ubuntu WSL2 дээр ажиллуулсан.

```text
$ java -version
openjdk version "21.0.12.1" 2026-08-18
OpenJDK Runtime Environment (build 21.0.12.1+1-1-24.04.4-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.12.1+1-1-24.04.4-Ubuntu, mixed mode, sharing)

$ mvn -version
Apache Maven 3.8.7
Maven home: /usr/share/maven
Java version: 21.0.12.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.6.87.2-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

## Эхний хэмжилт

```bash
mvn clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

| Хэмжилт | Эхний үр дүн |
| --- | ---: |
| JUnit тест | 6/6 амжилттай |
| JaCoCo Line Coverage | 25/25 (100%) |
| JaCoCo Branch Coverage | 38/41 (92%) |
| PIT Generated | 63 |
| PIT Killed | 17 (27%) |

JaCoCo-ийн мөр, салааны тоо зааврын дүнтэй таарсан. PIT кодод өөрчлөлт оруулаад тест тухайн өөрчлөлтийг илрүүлж байгаа эсэхийг шалгадаг. Жишээ нь `assertNotNull` нь үсгэн дүнгийн оронд хоосон тэмдэгт мөр буцаасан ч амжилттай өнгөрнө.

[Maven лог](results/mvn-verify-start.txt) · [JaCoCo CSV](results/jacoco-start.csv) · [PIT лог](results/pit-start.txt)

![JaCoCo-ийн эхний хэмжилт](results/jacoco-start.png)

## Хэсэг A — Амьд мутантуудыг ангилах

PIT-ийн эхний тайланд амьд үлдсэн **46 мутант бүгд «Тест дутуу»** ангилалд орсон. Доорх оролт бүр дээр мутантын буцаах утга эсвэл алдаа эх кодынхоос зөрснийг шалгасан тул `Equivalent` ангилалд орох мутант гараагүй.

`Мөр / индекс` нь Java кодын мөр болон PIT-ийн instruction index. Эх кодын хүлээгдсэн утгыг `assertEquals`-оор, `IllegalArgumentException`-ийг `assertThrows`-оор шалгана.

### `letterGrade()`

| Мөр / индекс | PIT-ийн тайлбар | Ангилал | Шалгах оролт | Эх код → мутант |
| --- | --- | --- | --- | --- |
| 20 / 6 | changed conditional boundary (`score < 0` → `score <= 0`) | Тест дутуу | `0` | `"F"` → `IllegalArgumentException` |
| 20 / 10 | changed conditional boundary (`score > 100` → `score >= 100`) | Тест дутуу | `100` | `"A"` → `IllegalArgumentException` |
| 23 / 26 | changed conditional boundary (`score >= 90` → `score > 90`) | Тест дутуу | `90` | `"A"` → `"B"` |
| 23 / 26 | removed conditional (A салааг алгассан) | Тест дутуу | `95` | `"A"` → `"B"` |
| 23 / 26 | removed conditional (A салааны нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `85` | `"B"` → `"A"` |
| 23 / 28 | replaced return value | Тест дутуу | `95` | `"A"` → `""` |
| 24 / 35 | changed conditional boundary (`score >= 80` → `score > 80`) | Тест дутуу | `80` | `"B"` → `"C"` |
| 24 / 35 | removed conditional (B салааг алгассан) | Тест дутуу | `85` | `"B"` → `"C"` |
| 24 / 35 | removed conditional (B салааны нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `75` | `"C"` → `"B"` |
| 24 / 37 | replaced return value | Тест дутуу | `85` | `"B"` → `""` |
| 25 / 44 | changed conditional boundary (`score >= 70` → `score > 70`) | Тест дутуу | `70` | `"C"` → `"D"` |
| 25 / 44 | removed conditional (C салааг алгассан) | Тест дутуу | `75` | `"C"` → `"D"` |
| 25 / 44 | removed conditional (C салааны нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `65` | `"D"` → `"C"` |
| 25 / 46 | replaced return value | Тест дутуу | `75` | `"C"` → `""` |
| 26 / 53 | changed conditional boundary (`score >= 60` → `score > 60`) | Тест дутуу | `60` | `"D"` → `"F"` |
| 26 / 53 | removed conditional (D салааг алгассан) | Тест дутуу | `65` | `"D"` → `"F"` |
| 26 / 53 | removed conditional (D салааны нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `30` | `"F"` → `"D"` |
| 26 / 55 | replaced return value | Тест дутуу | `65` | `"D"` → `""` |
| 27 / 60 | replaced return value | Тест дутуу | `30` | `"F"` → `""` |

### `gpa()`

| Мөр / индекс | PIT-ийн тайлбар | Ангилал | Шалгах оролт | Эх код → мутант |
| --- | --- | --- | --- | --- |
| 36 / 88 | changed switch default to be first case (`F` дүнг 4.0 гэж тооцсон) | Тест дутуу | `[40]` | `0.0` → `4.0` |
| 38 / 102 | replaced double addition with subtraction (`total += 3` → `total -= 3`) | Тест дутуу | `[85]` | `3.0` → `-3.0` |
| 40 / 118 | replaced double addition with subtraction (`total += 1` → `total -= 1`) | Тест дутуу | `[65]` | `1.0` → `-1.0` |
| 44 / 134 | replaced return value | Тест дутуу | `[85]` | `3.0` → `0.0` |

### `scholarship()`

| Мөр / индекс | PIT-ийн тайлбар | Ангилал | Шалгах оролт | Эх код → мутант |
| --- | --- | --- | --- | --- |
| 48 / 6 | changed conditional boundary (`gpa < 0` → `gpa <= 0`) | Тест дутуу | `0.0, 1, false` | `0` → `IllegalArgumentException` |
| 48 / 6 | removed conditional (`gpa < 0` шалгалтыг алгассан) | Тест дутуу | `-0.1, 1, false` | `IllegalArgumentException` → `0` |
| 48 / 12 | changed conditional boundary (`credits < 0` → `credits <= 0`) | Тест дутуу | `3.1, 0, false` | `50` → `IllegalArgumentException` |
| 51 / 25 | removed conditional (Сахилгын зөрчлийг үл тоосон) | Тест дутуу | `4.0, 20, true` | `0` → `100` |
| 51 / 25 | removed conditional (Бүгдийг зөрчилтэй гэж үзсэн) | Тест дутуу | `3.9, 16, false` | `100` → `0` |
| 52 / 34 | changed conditional boundary (`gpa >= 3.8` → `gpa > 3.8`) | Тест дутуу | `3.8, 15, false` | `100` → `70` |
| 52 / 34 | removed conditional (`gpa >= 3.8` нөхцөлийг үргэлж худал болгосон) | Тест дутуу | `3.9, 16, false` | `100` → `70` |
| 52 / 34 | removed conditional (`gpa >= 3.8` нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `3.7, 15, false` | `70` → `100` |
| 52 / 37 | changed conditional boundary (`credits >= 15` → `credits > 15`) | Тест дутуу | `3.8, 15, false` | `100` → `70` |
| 52 / 37 | removed conditional (`credits >= 15` нөхцөлийг үргэлж худал болгосон) | Тест дутуу | `3.9, 16, false` | `100` → `70` |
| 52 / 37 | removed conditional (`credits >= 15` нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `3.9, 14, false` | `70` → `100` |
| 52 / 39 | replaced return value | Тест дутуу | `3.9, 16, false` | `100` → `0` |
| 53 / 46 | changed conditional boundary (`gpa >= 3.4` → `gpa > 3.4`) | Тест дутуу | `3.4, 12, false` | `70` → `50` |
| 53 / 46 | removed conditional (`gpa >= 3.4` нөхцөлийг үргэлж худал болгосон) | Тест дутуу | `3.5, 13, false` | `70` → `50` |
| 53 / 46 | removed conditional (`gpa >= 3.4` нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `3.3, 12, false` | `50` → `70` |
| 53 / 49 | changed conditional boundary (`credits >= 12` → `credits > 12`) | Тест дутуу | `3.4, 12, false` | `70` → `50` |
| 53 / 49 | removed conditional (`credits >= 12` нөхцөлийг үргэлж худал болгосон) | Тест дутуу | `3.5, 13, false` | `70` → `50` |
| 53 / 49 | removed conditional (`credits >= 12` нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `3.5, 11, false` | `50` → `70` |
| 53 / 51 | replaced return value | Тест дутуу | `3.5, 13, false` | `70` → `0` |
| 54 / 58 | changed conditional boundary (`gpa >= 3.0` → `gpa > 3.0`) | Тест дутуу | `3.0, 5, false` | `50` → `0` |
| 54 / 58 | removed conditional (`gpa >= 3.0` нөхцөлийг үргэлж худал болгосон) | Тест дутуу | `3.1, 5, false` | `50` → `0` |
| 54 / 58 | removed conditional (`gpa >= 3.0` нөхцөлийг үргэлж үнэн болгосон) | Тест дутуу | `2.0, 1, false` | `0` → `50` |
| 54 / 60 | replaced return value | Тест дутуу | `3.1, 5, false` | `50` → `0` |

## Хэсэг B — Тестүүдээ хүчтэй болгох

### B1 — Assertion-уудыг хүчтэй болгох

Үсгэн дүн, голч, тэтгэлгийг `assertEquals`-оор яг утгаар нь шалгав. `mvn test` ажиллуулахад 6 тест амжилттай дууссан. PIT өмнөхөөс 28-аар илүү мутант илрүүлсэн.

[B1-ийн PIT лог](results/pit-B1.txt)

### B2 — Зааг утгын тестүүд

Үсгэн дүнгийн босго бүр дээр болон яг доор нь шалгаж, 0 ба 100 оноог хамруулав. Үсгэн дүн бүрийн голчийг тусад нь шалгав. Тэтгэлгийн хувьд голч, кредитийн босго, оролтын хязгаар болон сахилгын зөрчлийг шалгав. `mvn test` ажиллуулахад 11 тест амжилттай дууссан.

### PIT-ийн гурван хэмжилт

| Үе | Generated | Killed | Mutation Coverage |
| --- | ---: | ---: | ---: |
| Эхний хэмжилт | 63 | 17 | 27% |
| B1 | 63 | 45 | 71% |
| B2 | 63 | 63 | 100% |

B2 дээр үлдсэн 18 мутантыг бүгдийг нь илрүүлж, 85%-ийн зорилтыг давсан. [B2-ийн PIT лог](results/pit-B2.txt)

![PIT-ийн эцсийн хэмжилт](results/pit-B2.png)

## Хэсэг C — Гар мутаци

`scholarship()` доторх `gpa >= 3.8` нөхцөлийг түр `gpa > 3.8` болгож `mvn test` ажиллуулав. `scholarship_checksFullScholarshipThresholds()` тестийн 78-р мөрөнд `scholarship(3.8, 15, false)`-ийн хүлээсэн утга 100, бодит утга 70 байв. Нийт 11 тестээс нэг нь унав.

```text
[ERROR]   ScholarshipCalculatorTest.scholarship_checksFullScholarshipThresholds:78 expected: <100> but was: <70>
```

Эх кодыг `git restore -- src/main` командаар сэргээгээд `mvn test` дахин ажиллуулахад 11 тест бүгд тэнцэв. [Гар мутацийн лог](results/mvn-test-manual-mutant.txt)

### Ижил зан төлөвтэй мутаци

`gpa >= 3.4 && credits >= 12`-ыг `credits >= 12 && gpa >= 3.4` гэж солиход хоёр нөхцөл хоёулаа үнэн үед 70 хувийн тэтгэлэг олгоно. Хоёр харьцуулалт нь зөвхөн параметрийн утгыг уншдаг тул аль нэгийг нь түрүүлж шалгасан ч буцаах утга адил байна.

## Дүгнэлт

Эхний тестүүд кодын 25 мөрийг бүгдийг ажиллуулсан ч PIT 63 мутантаас 17-г нь илрүүлсэн. Мөрийн хамралт нь кодын хэдэн мөр ажилласныг, mutation score нь кодод зориуд оруулсан өөрчлөлтийн хэдэн хувийг тест илрүүлснийг харуулдаг. Хүлээгдсэн утгыг `assertEquals`-оор яг таг шалгахад 45 мутант илэрч, mutation score 71% болсон. Зааг утгын тестүүдийг нэмэхэд 63 мутант бүгд илэрч, mutation score 100% болсон. Гар мутацийн үед `gpa >= 3.8` нөхцөлийг `gpa > 3.8` болгож өөрчлөхөд тест унасан.  AI-аар бичүүлсэн тест кодын бүх мөрийг ажиллуулсан ч буцаах утгыг дутуу шалгах эсвэл зааг утгыг орхих боломжтой. Тиймээс ийм тестийг mutation score-оор үнэлж, амьд үлдсэн мутантуудыг харахад ямар шалгалт дутуу байгааг мэдэж болно.
