# Gün 14 — Çarşamba, 26.08.2026
## Veritabanı (JPA + H2) + diğer modüller

**Günün hedefi:** Veriler artık gerçek bir veritabanında duracak. BGVL ve PR endpoint'leri de eklenecek. Filtreleme ve sayfalama sunucu tarafında yapılacak.

> **Not (13. gün kontrolü):** Backend kodun `backend/src/main/java/com/sirket/btth_api/` altında (paket adı `btth_api` — Spring Initializr `btth-api` artifact adından böyle üretti, alt çizgili hali doğru, dokunma). Aşağıdaki tüm yol ve paket örnekleri buna göre yazıldı. `BtthInMemoryRepository` şu an ayrı bir `repository/` paketinde — JPA'ya geçince o dosyayı sileceksin, yeni `BtthRepository` arayüzünü `btth/` paketine koy.
>
> Ayrıca CRUD+validasyon işin genel olarak sağlam (canlı test ettim: boş body → 6 alan hatası doğru dönüyor, PUT'ta `talepEden` değişmiyor — bu iş kuralını kendi başına eklemişsin, doğru). Küçük bir eksik var ama bugünün konusu değil, aklında tut: `BtthOlusturRequest`'te `oncelik` alanı `Oncelik` enum'ı yerine düz `String` — yazdığın enum hiç kullanılmıyor, geçersiz değer (`"GECERSIZ_DEGER"` gibi) gönderilince 201 dönüyor, reddetmiyor. Bugün dokunma, listene ekle — 16. gün temizliğinde düzelt.

---

## ÖĞREN (09:15 – 11:30)

### 1. ORM ve JPA — ~40 dakika

Video (6 dk): **Spring Data JPA Tutorial - #1 - What is Spring Data JPA?**
https://www.youtube.com/watch?v=7BCq6MQPsVc

- **ORM** = Object-Relational Mapping. Java nesnesi ↔ veritabanı satırı çevirisi.
- **JPA** = Java'nın ORM standardı (arayüz). **Hibernate** = en yaygın uygulaması.
- **Neden?** SQL'i elle yazmak yerine nesnelerle çalışırsın. Ama SQL'i bilmen gerekmediği anlamına gelmez — Hibernate'in ürettiği sorguyu okuyabilmelisin.

### 2. Entity tanımı — ~30 dakika

`backend/src/main/java/com/sirket/btth_api/btth/BtthEntity.java`:

```java
package com.sirket.btth_api.btth;

@Entity
@Table(name = "btth_talep")
public class BtthEntity {

    @Id
    private String id;

    @Column(nullable = false, length = 120)
    private String baslik;

    @Column(nullable = false, length = 2000)
    private String aciklama;

    @Enumerated(EnumType.STRING)     // ÖNEMLİ
    @Column(nullable = false)
    private BtthDurum durum;

    private LocalDate olusturmaTarihi;

    protected BtthEntity() {}        // JPA boş constructor ister

    // getter/setter'lar
}
```

**`@Enumerated(EnumType.STRING)` neden kritik?** Varsayılan `ORDINAL`, yani enum'un sırasını (0,1,2) veritabanına yazar. Enum'a ortadan bir değer eklediğin gün tüm eski kayıtların anlamı kayar. **Her zaman `STRING` yaz.**

**Entity neden `record` olamaz?** JPA nesneleri değiştirebilmeli ve boş constructor istiyor; `record` değişmezdir (immutable). DTO'lar `record`, entity'ler normal sınıf.

### 3. Spring Data JPA repository — ~30 dakika

```java
public interface BtthRepository extends JpaRepository<BtthEntity, String> {
    List<BtthEntity> findByDurum(BtthDurum durum);
    Page<BtthEntity> findByBaslikContainingIgnoreCase(String q, Pageable pageable);
}
```

Gövde yazmıyorsun. Spring metot adından SQL üretiyor. Buna **query method** denir. `findBy` + alan adı + koşul.

### 4. Sayfalama ve H2 — ~20 dakika

- `Pageable`, `Page<T>`, `PageRequest.of(sayfa, boyut, Sort.by(...))`
- **H2:** Bellekte çalışan veritabanı. Uygulama kapanınca veri gider (`mem` modunda). Geliştirme için ideal, canlı için değil. H2 konsolu ile tabloları tarayıcıdan görebilirsin.

---

## UYGULA (11:30 – 17:00)

### Adım 0 — Branch aç

```powershell
git checkout -b feat/jpa-ve-diger-moduller
```

### Adım 1 — H2 ayarı

`backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:h2:mem:btthdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

> `ddl-auto=update` tabloları entity'lerden otomatik üretir. **Geliştirme için pratik, canlı ortamda kullanılmaz** — canlıda Flyway/Liquibase gibi migration araçları kullanılır. Not al, ilerisi için bilmen gereken bir ayrım.

Başlat → `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:btthdb`, kullanıcı `sa`, şifre boş)

### Adım 2 — BtthEntity ve repository

Entity'yi yaz, `BtthRepository` arayüzünü oluştur.

### Adım 3 — Mapper

Entity ↔ DTO çevirisi. Ayrı bir sınıfa koy:

```java
@Component
public class BtthMapper {

    public BtthDto toDto(BtthEntity e) {
        return new BtthDto(e.getId(), e.getBaslik(), /* ... */);
    }

    public BtthEntity toEntity(BtthOlusturRequest r, String id) {
        var e = new BtthEntity();
        e.setId(id);
        e.setBaslik(r.baslik());
        e.setDurum(BtthDurum.YENI);
        e.setOlusturmaTarihi(LocalDate.now());
        return e;
    }
}
```

Sıkıcı ama açık kod. MapStruct gibi araçlar var, şimdilik elle yaz — ne olduğunu görürsün.

### Adım 4 — Service'i JPA'ya geçir

`BtthService` artık `BtthInMemoryRepository` yerine `BtthRepository` kullansın. **Controller'a hiç dokunma.**

Dokunmadan geçirebiliyorsan katmanlama doğru çalışmış demektir. Bu günün gizli sınavı bu.

In-memory repository sınıfını sil. Commit at.

### Adım 5 — Başlangıç verisi

```java
@Component
public class VeriYukleyici implements CommandLineRunner {

    private final BtthRepository btthRepo;
    // diğer repo'lar

    @Override
    public void run(String... args) {
        if (btthRepo.count() > 0) return;   // iki kez yüklemeyi engelle
        btthRepo.saveAll(List.of(/* 25-30 kayıt */));
    }
}
```

**İpucu:** Frontend'deki `src/mock/btth.json` dosyan zaten hazır. AI'a ver: "Bu JSON'u `BtthEntity` nesneleri üreten Java koduna çevir." Böylece iki tarafta aynı veri olur, karşılaştırma kolaylaşır.

### Adım 6 — Filtreleme ve sayfalama

```java
@GetMapping
public Page<BtthDto> ara(
    @RequestParam(required = false) String q,
    @RequestParam(required = false) BtthDurum durum,
    @RequestParam(required = false) Oncelik oncelik,
    @RequestParam(defaultValue = "0")  int sayfa,
    @RequestParam(defaultValue = "10") int boyut,
    @RequestParam(defaultValue = "olusturmaTarihi,desc") String sirala
) {
    return service.ara(q, durum, oncelik, PageRequest.of(sayfa, boyut, ...));
}
```

Birden çok opsiyonel filtre için `Specification` kullanmak temiz çözümdür. Karmaşık gelirse basit tut: service içinde koşullara göre farklı repository metotları çağır. **Çalışan basit kod, çalışmayan zarif koddan iyidir.**

Dönen `Page<T>` şu yapıda JSON üretir:

```json
{ "content": [...], "totalElements": 30, "totalPages": 3, "number": 0, "size": 10 }
```

Bu yapıyı not al — yarın frontend bunu okuyacak.

### Adım 7 — BGVL ve PR modülleri

`bgvl/` ve `pr/` paketleri altında aynı yapıyı kur:
- Entity, Repository, DTO'lar, Mapper, Service, Controller
- Endpoint'ler: `/api/bgvl`, `/api/pr`

BTTH'yi bir kez yazdığın için bu hızlı gitmeli. Frontend'de gün 09'da yaşadığın hızlanmanın backend'deki karşılığı.

BGVL'ye özgü:
- `cvssSkoru` → `@DecimalMin("0.0") @DecimalMax("10.0")`
- SLA gecikmesi hesabı: **DTO'da türetilmiş alan olarak dön** (`gecikmisMi: boolean`). Veritabanında tutma — hesaplanabilen şey saklanmaz. Bu, frontend'deki "türetilmiş state" kuralının backend hali.

PR'a özgü:
- `iliskiliKayitlar` bir liste. Ayrı tabloda `@ElementCollection` ile tut, ya da basitçe virgüllü string olarak sakla. Süre azsa ikincisi yeterli; kararını yorum satırıyla açıkla.

### Adım 8 — Commit, push, PR

```powershell
git add .
git commit -m "feat: persist BTTH with JPA and add BGVL/PR endpoints"
git push -u origin feat/jpa-ve-diger-moduller
```

---

## GÖSTER (17:00 – 17:20)

- [ ] H2 konsolunu aç, üç tablodaki satırları göster
- [ ] Swagger'dan yeni kayıt oluştur → H2'de satırın belirdiğini göster
- [ ] `GET /api/btth?durum=YENI&sayfa=0&boyut=5` → sayfalı cevabı göster
- [ ] Konsoldaki Hibernate SQL çıktısını göster, ne yaptığını anlat
- [ ] "Service'i JPA'ya geçirirken controller'a dokundum mu?" sorusunu cevapla
- [ ] `@Enumerated(EnumType.STRING)` neden şart, anlat
- [ ] Uygulamayı kapat/aç → verinin gittiğini göster ve nedenini açıkla

---

## TAMAMLANMA KRİTERİ

Üç modül de veritabanından okuyor/yazıyor, filtreleme ve sayfalama çalışıyor, H2 konsolunda veriler görülüyor.

## YAPAY ZEKA İPUÇLARI

- "Bu JSON mock veriyi JPA entity oluşturan Java koduna çevir" — büyük zaman kazancı
- "Spring Data JPA'da opsiyonel filtreler için Specification örneği ver"
- "Bu entity'de `@Enumerated` eksik mi, başka eksiğim var mı?"
- "Hibernate'in ürettiği bu SQL'i açıkla"

## TAKILIRSAN

- `Table not found` → `ddl-auto` ayarı yok ya da sınıf `@Entity` almamış
- `LazyInitializationException` → ilişkili veriyi servis dışında okumaya çalışıyorsun; DTO'ya servis içinde çevir
- H2 konsolu boş → JDBC URL'i `application.properties` ile birebir aynı yaz
- Sayfalama JSON'u beklemediğin şekilde → `Page` nesnesinin yapısını Swagger'dan gör ve yarın için not al
- Süre yetmiyor → BGVL'yi tam yap, PR'da sadece `GET` endpoint'leri yeterli. Yarın frontend bağlantısı daha önemli.
