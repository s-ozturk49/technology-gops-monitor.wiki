# Gün 13 — Salı, 25.08.2026
## Monorepo'ya geçiş + REST tasarımı + CRUD + validasyon

**Günün hedefi:** Önce iki repoyu (`technology-gops-monitor` frontend, `btth-api` backend) tek repoda birleştir. Sonra BTTH için tam CRUD (oluştur, listele, getir, güncelle, sil), doğrulama, düzgün hata cevapları ve Swagger arayüzü.

> **Plan değişikliği:** Dün ikinci repoyu (`btth-api`) plana göre açtın. Bugün bundan vazgeçip **monorepo**ya geçiyoruz — tek repo (`technology-gops-monitor`), içinde `frontend/` ve `backend/` klasörleri. Sebep: iki repo yönetmek (iki remote, iki PR akışı, iki yerde senkron kalma) bu boyuttaki bir proje için gereksiz yük. Bugün önce bu birleştirmeyi yapacaksın, sonra her zamanki gibi devam.
>
> **Bugün iki iş var, süre dar.** Birleştirme ~1 saat sürer. Yetişmezse REST/CRUD'un son adımlarını (Swagger, tüm senaryoları deneme) yarına sarkıt — birleştirmeyi asla yarıda bırakma, yarım kalmış bir repo taşıması güvensizdir.

---

## ÖĞREN (09:15 – 11:00)

### 1. REST ilkeleri — ~30 dakika

Video: **REST API Nedir? Nasıl Çalışır? HTTP Metotları Nelerdir?**
https://www.youtube.com/watch?v=XXdcuLV7QgQ

**URL kaynağı gösterir, fiil HTTP metodudur:**

| Metot | URL | Anlamı |
|---|---|---|
| GET | `/api/btth` | Hepsini listele |
| GET | `/api/btth/{id}` | Birini getir |
| POST | `/api/btth` | Yeni oluştur |
| PUT | `/api/btth/{id}` | Tamamen güncelle |
| PATCH | `/api/btth/{id}` | Kısmi güncelle |
| DELETE | `/api/btth/{id}` | Sil |

Yanlış: `/api/getBtthList`, `/api/createBtth` — URL'de fiil olmaz.

**Durum kodları:**

| Kod | Ne zaman |
|---|---|
| 200 OK | Başarılı GET/PUT |
| 201 Created | Başarılı POST (+ `Location` başlığı) |
| 204 No Content | Başarılı DELETE |
| 400 Bad Request | İstek hatalı/eksik |
| 404 Not Found | Kayıt yok |
| 409 Conflict | Çakışma (aynı kayıt zaten var) |
| 500 Internal Server Error | Sunucu patladı — bunu asla bilerek dönmezsin |

Kural: hata istemcinin suçuysa 4xx, sunucunun suçuysa 5xx.

**Path param vs query param:**
- `/api/btth/BTTH-2026-0001` → hangi kaynak (path)
- `/api/btth?durum=Yeni&sayfa=2` → nasıl filtreleyeyim (query)

### 2. DTO vs Entity — ~15 dakika

- **Entity** = veritabanı tablosunun karşılığı
- **DTO** = dışarıya gösterdiğin/aldığın veri

**Neden ayrı?**
1. Her alanı dışarı vermek istemezsin (parola, iç notlar)
2. Oluştururken alınan alanlar dönenlerden farklıdır (`id`yi sunucu üretir, istemci göndermez)
3. Veritabanı şeması değişince API sözleşmen kırılmasın

Bugün üç DTO yaz: `BtthDto` (dönen), `BtthOlusturRequest` (POST body), `BtthGuncelleRequest` (PUT body).

### 3. Bean Validation — ~20 dakika

Video: **147-Spring Boot Validasyon | MethodArgumentNotValidException Kodlamak**
https://www.youtube.com/watch?v=FYTbYhgtsxI

```java
public record BtthOlusturRequest(
    @NotBlank(message = "Başlık zorunludur")
    @Size(min = 5, max = 120, message = "Başlık 5-120 karakter olmalıdır")
    String baslik,

    @NotBlank @Size(min = 10) String aciklama,
    @NotBlank String talepEden,
    @NotBlank String birim,
    @NotNull  Oncelik oncelik,
    @FutureOrPresent(message = "Hedef tarih geçmişte olamaz") LocalDate hedefTarih
) {}
```

Controller'da `@Valid` yazmazsan bu annotation'lar **çalışmaz.** En sık yapılan hata.

### 4. Merkezi hata yönetimi — ~15 dakika

Video: **Spring Boot Hata Yönetimi — Custom Exception Handling @RestControllerAdvice @ExceptionHandler**
https://www.youtube.com/watch?v=fKK9KcVawQk

`@RestControllerAdvice` — tüm controller'ların hatalarını tek yerde yakalar. Her metoda try-catch yazmazsın ve tüm hatalar aynı formatta döner.

---

## UYGULA (11:00 – 17:00)

### Adım 0 — Monorepo'ya geçiş

Frontend reposunda başla:

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout main
git pull
git checkout -b chore/monorepo-birlestirme
```

**0a — Frontend kodunu `frontend/` klasörüne taşı.** `git mv` kullan — dosyayı sil-yeniden-ekle yerine taşıma olarak kaydeder, git geçmişi korunur:

```powershell
mkdir frontend
git mv src frontend\
git mv public frontend\
git mv index.html frontend\
git mv package.json frontend\
git mv package-lock.json frontend\
git mv vite.config.ts frontend\
git mv tsconfig.json frontend\
git mv tsconfig.app.json frontend\
git mv tsconfig.node.json frontend\
git mv eslint.config.js frontend\
git mv .gitignore frontend\
git mv README.md frontend\
```

`docs/` klasörünü **kökte bırak** — günlük notların tüm projeye ait, sadece frontend'e değil.

**Test et:**

```powershell
cd frontend
npm install
npm run dev
```

Tarayıcıda aç, her şey eskisi gibi görünmeli. `node_modules` neden yeniden kurmak gerekti? Zaten `.gitignore`'daydı, git'te hiç yoktu — taşıma onu etkilemedi, `frontend/` klasörü içinde henüz yoktu.

Çalışıyorsa commit at:

```powershell
cd ..
git add .
git commit -m "chore: move frontend code into frontend/ folder for monorepo"
```

Doğrula — geçmiş gerçekten korundu mu:

```powershell
git log --follow --oneline frontend\package.json
```

Dünkü ve önceki tüm commit'leri görmelisin, sadece bugünkü taşıma değil.

**0b — Backend kodunu `backend/` klasörü olarak içeri al.** Backend'in kendi git geçmişi bu repoya doğrudan taşınmıyor — iki ayrı geçmişi birleştirmek (`git subtree`) bu aşamada gereksiz karmaşıklık. Basit yol: dosyaları kopyala, tek commit'te ekle.

```powershell
Copy-Item -Recurse -Exclude @('.git','target') $env:USERPROFILE\Developer\btth-api $env:USERPROFILE\Developer\technology-gops-monitor\backend
```

`backend/.gitignore` geldi mi kontrol et (Spring Initializr'ın verdiği, `target/` içermeli). Gelmediyse `btth-api` reposundan elle kopyala.

```powershell
git add backend
git status
```

`backend/target/` görünmemeli — görünüyorsa `.gitignore` eksik demektir, önce onu düzelt.

```powershell
git commit -m "chore: fold backend into monorepo as backend/ (history not preserved, see btth-api repo)"
```

> Backend'in commit geçmişi burada görünmeyecek — bilerek. Eski `btth-api` reposu GitHub'da arşiv olarak kalıyor, geçmişe bakman gerekirse oradan bakarsın. Bu bir kayıp değil, bilinçli bir sadeleştirme; commit mesajında bunu açıkça yazman bu yüzden önemli.

**0c — Test et: ikisi de aynı anda çalışıyor mu?**

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Ayrı bir terminalde:

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor\frontend
npm run dev
```

İkisi de ayakta kalmalı, birbirini etkilememeli (farklı portlar: 5188 civarı frontend, 8080 backend).

**0d — Eski `btth-api` reposunu arşivle** (silme, arşivle — geri dönüş için). GitHub'da repo → Settings → en altta "Archive this repository".

**0e — Push ve PR:**

```powershell
git push -u origin chore/monorepo-birlestirme
```

PR aç, diff'ini oku — `frontend/` altındaki dosyaların "renamed" (taşındı) olarak göründüğünü, "deleted+added" olmadığını doğrula. Merge et, `main`'e dön, `git pull`.

**Bundan sonra tüm komutların önünde `backend/` veya `frontend/` olacak** — hangi klasörde olduğuna dikkat et.

### Adım 1 — Branch aç (REST/CRUD işi için)

```powershell
git checkout -b feat/btth-crud
```

### Adım 2 — Enum'ları yaz

`backend/src/main/java/com/sirket/btthapi/btth/` altında:

```java
public enum Oncelik { DUSUK, ORTA, YUKSEK, KRITIK }

public enum BtthDurum { YENI, INCELEMEDE, ONAY_BEKLIYOR, TAMAMLANDI, REDDEDILDI }
```

> Türkçe karakter ve boşluk enum isminde olmaz. Ekranda görünecek metni ayrı tut:
> ```java
> public enum BtthDurum {
>     YENI("Yeni"), INCELEMEDE("İncelemede"), ONAY_BEKLIYOR("Onay Bekliyor"),
>     TAMAMLANDI("Tamamlandı"), REDDEDILDI("Reddedildi");
>
>     private final String etiket;
>     BtthDurum(String etiket) { this.etiket = etiket; }
>     public String getEtiket() { return etiket; }
> }
> ```
> 15. günde frontend ile hangi biçimin konuşulacağına karar vereceksin. **Şimdiden düşün:** JSON'da `"YENI"` mi `"Yeni"` mi gidecek? (Öneri: `"YENI"` gitsin, ekranda gösterilecek metni frontend çevirsin.)

### Adım 3 — In-memory repository

Henüz veritabanı yok, yarın gelecek. Arada bir katman koy ki yarın sadece bu sınıfı değiştir:

```java
@Repository
public class BtthInMemoryRepository {

    private final Map<String, BtthDto> veriler = new ConcurrentHashMap<>();
    private final AtomicInteger sayac = new AtomicInteger(0);

    @PostConstruct
    void baslangicVerisi() {
        // 10-15 örnek kayıt ekle
    }

    public List<BtthDto> hepsi() { return List.copyOf(veriler.values()); }
    public Optional<BtthDto> bul(String id) { return Optional.ofNullable(veriler.get(id)); }
    public BtthDto kaydet(BtthDto kayit) { veriler.put(kayit.id(), kayit); return kayit; }
    public boolean sil(String id) { return veriler.remove(id) != null; }

    public String yeniId() {
        return "BTTH-2026-%04d".formatted(sayac.incrementAndGet());
    }
}
```

`ConcurrentHashMap` kullanıyoruz çünkü web sunucusu isteklere aynı anda cevap verir. Normal `HashMap` burada güvenli değil.

### Adım 4 — Service katmanı

```java
@Service
public class BtthService {

    private final BtthInMemoryRepository repository;

    public BtthService(BtthInMemoryRepository repository) {
        this.repository = repository;
    }

    public List<BtthDto> hepsiniGetir() { return repository.hepsi(); }

    public BtthDto getir(String id) {
        return repository.bul(id)
            .orElseThrow(() -> new KayitBulunamadiException("BTTH", id));
    }

    public BtthDto olustur(BtthOlusturRequest istek) {
        var yeni = new BtthDto(
            repository.yeniId(),
            istek.baslik(),
            istek.aciklama(),
            istek.talepEden(),
            istek.birim(),
            istek.oncelik(),
            BtthDurum.YENI,          // iş kuralı: yeni kayıt her zaman YENI
            null,                    // atanan
            LocalDate.now(),
            istek.hedefTarih()
        );
        return repository.kaydet(yeni);
    }
    // guncelle, sil ...
}
```

Durumu servis belirliyor, istemci değil. **İş kuralı service'te durur.**

### Adım 5 — Controller

```java
@RestController
@RequestMapping("/api/btth")
public class BtthController {

    private final BtthService service;

    public BtthController(BtthService service) { this.service = service; }

    @GetMapping
    public List<BtthDto> hepsiniGetir() {
        return service.hepsiniGetir();
    }

    @GetMapping("/{id}")
    public BtthDto getir(@PathVariable String id) {
        return service.getir(id);
    }

    @PostMapping
    public ResponseEntity<BtthDto> olustur(@Valid @RequestBody BtthOlusturRequest istek) {
        var olusan = service.olustur(istek);
        return ResponseEntity
            .created(URI.create("/api/btth/" + olusan.id()))
            .body(olusan);
    }

    @PutMapping("/{id}")
    public BtthDto guncelle(@PathVariable String id,
                            @Valid @RequestBody BtthGuncelleRequest istek) {
        return service.guncelle(id, istek);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void sil(@PathVariable String id) {
        service.sil(id);
    }
}
```

Controller ince: alıyor, servise veriyor, dönüyor. İş kuralı yok.

### Adım 6 — Hata yönetimi

```java
@RestControllerAdvice
public class GlobalHataYakalayici {

    public record HataCevabi(
        String hataKodu, String mesaj,
        Map<String, String> alanHatalari, String zaman
    ) {}

    @ExceptionHandler(KayitBulunamadiException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public HataCevabi bulunamadi(KayitBulunamadiException ex) {
        return new HataCevabi("KAYIT_BULUNAMADI", ex.getMessage(),
            Map.of(), Instant.now().toString());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public HataCevabi validasyon(MethodArgumentNotValidException ex) {
        var alanlar = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                f -> f.getDefaultMessage() == null ? "Geçersiz" : f.getDefaultMessage(),
                (a, b) -> a));
        return new HataCevabi("VALIDASYON_HATASI", "Girdi doğrulanamadı",
            alanlar, Instant.now().toString());
    }
}
```

Bu format 15. günde frontend'in hata gösterimini kolaylaştıracak — alan bazlı hatalar doğrudan form alanlarına basılabilir.

### Adım 7 — Swagger (OpenAPI)

`backend/pom.xml`e ekle:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

> Sürüm numarasını springdoc'un güncel dokümanından teyit et; Spring Boot sürümüyle uyumlu olmalı.

Yeniden başlat → `http://localhost:8080/swagger-ui.html`

Artık tüm endpoint'leri tarayıcıdan deneyebilirsin. Postman'a gerek yok.

### Adım 8 — Hepsini dene

Swagger üzerinden sırayla:
1. `GET /api/btth` → liste geliyor mu?
2. `POST /api/btth` boş gövde → 400 + alan hataları
3. `POST /api/btth` geçerli gövde → 201 + yeni id
4. `GET /api/btth/{yeni-id}` → 200
5. `GET /api/btth/OLMAYAN` → 404, format doğru mu?
6. `PUT` → 200
7. `DELETE` → 204, sonra `GET` → 404

### Adım 9 — Commit, push, PR

```powershell
git add backend
git commit -m "feat: add BTTH CRUD endpoints with validation and error handling"
git push -u origin feat/btth-crud
```

PR aç, merge et, `main`'e dön.

---

## GÖSTER (17:00 – 17:20)

Demoyu Swagger UI üzerinden yap.

- [ ] Repo kökünde `frontend/` ve `backend/` klasörlerini göster
- [ ] `git log --follow` ile frontend'in geçmişinin korunduğunu göster
- [ ] Eski `btth-api` reposunun arşivlendiğini göster
- [ ] Yukarıdaki 7 senaryoyu sırayla çalıştır
- [ ] Validasyon hatası cevabını göster, alan bazlı hataları anlat
- [ ] "POST neden 201 dönüyor, 200 değil?" sorusunu cevapla
- [ ] "durum alanını neden POST body'de kabul etmiyorum?" sorusunu cevapla
- [ ] DTO ile entity farkını anlat
- [ ] "İki repo yerine neden monorepo'ya geçtik?" sorusunu kendi cümlenle anlat
- [ ] `@Valid`i silsen ne olur, anlat

---

## TAMAMLANMA KRİTERİ

Repo birleşmiş (`frontend/` + `backend/`, tek repo), frontend hâlâ eskisi gibi çalışıyor, 5 endpoint çalışıyor, doğru durum kodları dönüyor, geçersiz istek 400 + anlamlı mesaj veriyor, Swagger açılıyor.

## YAPAY ZEKA İPUÇLARI

- "Bu REST API tasarımını incele, HTTP standartlarına uymayan yer var mı?"
- "Bean Validation'da tarih için hangi annotation'lar var?"
- "Bu controller'da iş kuralı sızmış mı?" — katman disiplini için iyi soru
- "10 adet gerçekçi başlangıç kaydı için Java kodu üret"
- "`git mv` ile klasöre taşımak, dosyayı silip yeniden eklemekten neden farklı, `git log --follow` bunu nasıl gösteriyor?"

## TAKILIRSAN

- `git mv` sonrası frontend çalışmıyor → `frontend/` içinde `npm install` çalıştırmayı unutmuşsun
- `git status` `backend/target/` gösteriyor → `.gitignore` kopyalanmamış, `btth-api` reposundan elle al
- İki uygulama aynı anda çalışmıyor, port çakışması → frontend ve backend farklı portlarda (5188 / 8080), ikisi de aynı anda açıksa birbirini etkilememeli; etkiliyorsa yanlışlıkla aynı porta yapılandırmış olabilirsin
- Validasyon çalışmıyor → `@Valid` eksik, veya `spring-boot-starter-validation` bağımlılığı yok
- 404 yerine 500 alıyorum → exception handler yazılmamış veya yanlış exception tipini yakalıyor
- `LocalDate` JSON'da garip görünüyor → `application.properties` içine `spring.jackson.serialization.write-dates-as-timestamps=false`
- Swagger açılmıyor → `/swagger-ui/index.html` dene, springdoc sürümü Spring Boot ile uyumlu mu bak
