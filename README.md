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
