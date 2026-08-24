# Gün 12 — Pazartesi, 24.08.2026
## Java 21 + Spring Boot projesi ayağa kaldırma

**Günün hedefi:** Çalışan bir Spring Boot uygulaması, tarayıcıdan/curl'den erişilebilen ilk REST endpoint'i, ve ikinci bir GitHub reposu.

> **Önemli:** Frontend bu hafta boyunca mock veriyle çalışmaya devam edecek. Backend'e ancak 15. günde bağlayacağız. Yani backend bozulsa bile demo yapabilir durumdasın. Frontend'e bu hafta dokunma.

---

## ÖĞREN (09:15 – 11:30)

### 1. Java 21 yenilikleri — ~30 dakika

Video: **"record" Kullanımı | Java**
https://www.youtube.com/watch?v=LbXUXIazSHY

**`record`** — bu hafta çok kullanacaksın:

```java
public record BtthDto(String id, String baslik, String durum) {}
```

Bu tek satır sana şunları verir: private final alanlar, constructor, getter'lar (`id()` şeklinde, `getId()` değil), `equals`, `hashCode`, `toString`. Veri taşımak için birebir.

Bir de bak: **sealed interface**, **switch pattern matching**, **text block** (`"""`), **virtual threads**. Bugün kullanmayacaksın ama "Java 21" deyince bunlar kastediliyor.

### 2. Maven — ~30 dakika

Video: **Maven nedir? Ne işe yarar? pom.xml nedir? Maven Projesi Nasıl Oluşturulur?**
https://www.youtube.com/watch?v=F2JMDw04opY

- `pom.xml` — projenin kimliği ve bağımlılıkları. Frontend'deki `package.json`ın karşılığı.
- `groupId`, `artifactId`, `version`, `<dependencies>`
- `mvn clean`, `mvn compile`, `mvn test`, `mvn package`, `mvn spring-boot:run`
- `%USERPROFILE%\.m2\repository` — indirilen jar'ların yeri, `node_modules`ın karşılığı

### 3. Spring Boot temelleri — ~1 saat

Video: **1) Spring Boot Nedir? | SPRİNG Dersleri**
https://www.youtube.com/watch?v=O5kiRSstExQ

Bu bir seri — sadece ilk videoyu izle, tüm seriye girme. Spring Boot'ta 8 saatlik kurs serileri var. Genel bakış yeter, gerisi uygulamada gelecek.

Öğrenmen gerekenler:

- **Dependency Injection (DI):** Bir sınıf ihtiyacı olan nesneyi kendisi `new` ile üretmez, dışarıdan alır. Spring bu nesneleri üretip yerleştirir.

  **Neden?** Test ederken gerçek servisi sahtesiyle değiştirebilmek için, ve bağımlılıkları tek yerden yönetmek için.

- **Bean:** Spring'in yönettiği nesne.
- **Annotation'lar:** `@SpringBootApplication`, `@RestController`, `@Service`, `@Repository`, `@GetMapping`, `@RequestMapping`
- **Katmanlar:**

```
Controller  →  HTTP'yi bilir. İstek alır, cevap döner. İş kuralı YAZILMAZ.
    ↓
Service     →  İş kuralları burada. HTTP'yi bilmez.
    ↓
Repository  →  Veriye erişim. İş kuralı bilmez.
```

Bu ayrımı bozmamak bu haftanın en önemli disiplini.

---

## UYGULA (11:30 – 17:00)

### Adım 1 — JDK 21 kur

```powershell
winget install EclipseAdoptium.Temurin.21.JDK
```

**Terminali kapat ve yeniden aç.** Sonra:

```powershell
java --version
```

`21` görmelisin.

Farklı bir sürüm görüyorsan makinede birden fazla JDK var demektir. Kontrol et:

```powershell
$env:JAVA_HOME
```

Boşsa veya yanlış sürümü gösteriyorsa kalıcı olarak ayarla (yol kendi kurulumuna göre değişir, önce klasörün var olduğunu doğrula):

```powershell
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Eclipse Adoptium\jdk-21", "User")
```

Sonra terminali yine kapat/aç. Spring Boot yanlış JDK ile derlenirse anlaşılmaz hatalar verir — bu adımı atlama.

### Adım 2 — İkinci GitHub reposu

GitHub'da yeni **private** repo: `btth-api`

Frontend ve backend ayrı repo. Neden: farklı dil, farklı build aracı, farklı çalışma döngüsü. İleride farklı sunuculara deploy edilirler.

### Adım 3 — Projeyi oluştur

[start.spring.io](https://start.spring.io) aç:

| Ayar | Değer |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | Önerilen kararlı sürüm |
| Group | `com.sirket` |
| Artifact | `btth-api` |
| Packaging | Jar |
| Java | **21** |

**Bağımlılıklar (Dependencies):**
- Spring Web
- Spring Boot DevTools
- Validation
- Spring Data JPA
- H2 Database

Generate → zip'i frontend projesinin **yanına** aç (içine değil):

```
C:\Users\<sen>\Developer\
  btth-portal\     ← frontend
  btth-api\        ← backend
```

### Adım 4 — Çalıştır

```powershell
cd $env:USERPROFILE\Developer\btth-api
.\mvnw.cmd spring-boot:run
```

> Windows'ta `mvnw.cmd` kullanılır, `./mvnw` değil. `mvnw` = "Maven Wrapper": Maven'i ayrıca kurmana gerek kalmadan projenin kendi Maven sürümünü indirip çalıştırır.

İlk çalıştırma bağımlılıkları indireceği için uzun sürer. Konsolda "Started BtthApiApplication in X seconds" görmelisin.

`http://localhost:8080` → şu an 404 (Whitelabel Error Page) normal, henüz endpoint yok.

> JPA + H2 ekli ama henüz veritabanı ayarı yok. Uygulama başlamıyorsa hata mesajını oku; 14. günde detaylı yapacağız.

### Adım 5 — Git'e bağla ve push

```powershell
git init
git add .
git commit -m "chore: bootstrap Spring Boot API with Java 21"
git remote add origin git@github.com:<kullanıcıadın>/btth-api.git
git push -u origin main
```

`.gitignore` içinde `target/` olmalı — Spring Initializr koymuş olmalı, kontrol et. `target/` derlenmiş çıktı, `node_modules` gibi repoya girmez.

### Adım 6 — Paket yapısını kur

```
src/main/java/com/sirket/btthapi/
├── BtthApiApplication.java
├── btth/
│   ├── BtthController.java
│   ├── BtthService.java
│   └── BtthDto.java
└── common/
    └── HealthController.java
```

> Modüle göre paketleme (`btth/`, `bgvl/`, `pr/`) — katmana göre paketlemekten (`controllers/`, `services/`) daha iyi. Bir özelliğe dokunurken tek klasörde kalırsın.

### Adım 7 — Health endpoint

```java
package com.sirket.btthapi.common;

import org.springframework.web.bind.annotation.*;
import java.time.Instant;

@RestController
@RequestMapping("/api")
public class HealthController {

    @GetMapping("/health")
    public HealthResponse health() {
        return new HealthResponse("UP", Instant.now().toString());
    }

    public record HealthResponse(String status, String timestamp) {}
}
```

Test:

```powershell
curl.exe http://localhost:8080/api/health
```

> PowerShell'de mutlaka **`curl.exe`** yaz, düz `curl` değil. PowerShell'de `curl`, `Invoke-WebRequest` için bir takma addır ve farklı davranır. `.exe` uzantısı gerçek curl'ü çağırır.

JSON'u okunaklı görmek istersen PowerShell'in kendi komutu daha iyi:

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```

`{"status":"UP","timestamp":"2026-08-24T..."}` görmelisin.

**Ne oldu?** Java nesnesi döndürdün, Spring onu otomatik JSON'a çevirdi (Jackson kütüphanesi). Bu `@RestController`'ın işi.

### Adım 8 — İlk BTTH endpoint'i

`BtthDto.java`:

```java
package com.sirket.btthapi.btth;

import java.time.LocalDate;

public record BtthDto(
    String id,
    String baslik,
    String aciklama,
    String talepEden,
    String birim,
    String oncelik,
    String durum,
    String atanan,
    LocalDate olusturmaTarihi,
    LocalDate hedefTarih
) {}
```

`BtthService.java`:

```java
package com.sirket.btthapi.btth;

import org.springframework.stereotype.Service;
import java.time.LocalDate;
import java.util.List;

@Service
public class BtthService {

    public List<BtthDto> hepsiniGetir() {
        return List.of(
            new BtthDto("BTTH-2026-0001", "Yeni kullanıcı hesabı açılması",
                "İK biriminde işe başlayan personel için hesap talebi",
                "Ayşe Yıldız", "İnsan Kaynakları", "Orta", "Yeni", null,
                LocalDate.of(2026, 8, 3), LocalDate.of(2026, 8, 15)),
            new BtthDto("BTTH-2026-0002", "Yazıcı sürücüsü kurulumu",
                "3. kat yazıcısı için sürücü kurulumu gerekiyor",
                "Mehmet Demir", "Muhasebe", "Düşük", "İncelemede", "Selim Öztürk",
                LocalDate.of(2026, 8, 5), null)
        );
    }
}
```

`BtthController.java`:

```java
package com.sirket.btthapi.btth;

import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/btth")
public class BtthController {

    private final BtthService service;

    // Constructor injection — Spring service nesnesini buraya kendisi verir
    public BtthController(BtthService service) {
        this.service = service;
    }

    @GetMapping
    public List<BtthDto> hepsiniGetir() {
        return service.hepsiniGetir();
    }
}
```

Test:

```powershell
curl.exe http://localhost:8080/api/btth
```

### Adım 9 — Commit ve push

```powershell
git add .
git commit -m "feat: add health and BTTH list endpoints"
git push
```

---

## GÖSTER (17:00 – 17:20)

- [ ] `.\mvnw.cmd spring-boot:run` ile uygulamayı başlat
- [ ] `curl.exe /api/health` ve `curl.exe /api/btth` çıktılarını göster
- [ ] Üç katmanı anlat: controller, service, ve neden ayrı oldukları
- [ ] "`BtthController` neden `new BtthService()` yazmıyor?" sorusunu cevapla
- [ ] `record` ile normal sınıf farkını anlat
- [ ] `pom.xml`i aç, eklediğin bağımlılıkların ne işe yaradığını söyle
- [ ] İkinci GitHub reposunu göster

---

## TAMAMLANMA KRİTERİ

Uygulama ayakta, iki endpoint JSON dönüyor, katman ayrımı doğru, kod ikinci repoda.

## YAPAY ZEKA İPUÇLARI

- "Spring Boot'ta dependency injection'ı yeni başlayana anlat"
- "Bu hatayı açıkla: `<Spring stack trace>`" — Spring hataları uzundur, AI özetlemede iyidir
- "`record` ile Lombok `@Data` farkı ne?"
- Dikkat: AI eski Spring sürümlerinin kodunu verebilir (`javax.*` vs `jakarta.*`). Import hatası alırsan sebebi budur.

## TAKILIRSAN

- `Port 8080 already in use` → `application.properties` içine `server.port=8081`. Portu kimin tuttuğunu bulmak için: `netstat -ano | findstr :8080`, sonra `taskkill /PID <numara> /F`
- `UnsatisfiedDependencyException` → sınıfa `@Service`/`@Repository` koymayı unutmuşsun
- Uygulama açılır açılmaz kapanıyor → JPA veritabanı ayarını arıyor olabilir, log'un son satırlarını oku
- `mvnw` tanınmıyor → Windows'ta `.\mvnw.cmd` yaz, `./mvnw` değil
- `JAVA_HOME is not set` veya yanlış Java sürümü hatası → Adım 1'deki `JAVA_HOME` ayarını yap, terminali yeniden aç
- `curl` beklenmedik çıktı veriyor → `curl.exe` yaz veya `Invoke-RestMethod` kullan
