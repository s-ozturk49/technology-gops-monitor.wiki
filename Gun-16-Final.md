# Gün 16 — Cuma, 28.08.2026
## Temizlik, test, README + final demo

**Günün hedefi:** Projeyi başkasının devralabileceği hale getir ve ekibe sun.

---

## ÖĞREN (09:15 – 10:30)

### 1. Neden test yazıyoruz? — ~20 dakika

Video (19 dk): **Unit Test Nedir? | Nasıl Unit Test Yazılır?**
https://www.youtube.com/watch?v=Qe0DFbzJ1WI

"Kod çalışıyor" ile "kod çalıştığını kanıtlayabiliyorum" farklı şeyler. Test:
- Bir şeyi bozduğunda **hemen** haber verir
- Kodun nasıl kullanılacağının canlı dokümantasyonudur
- Refactor cesareti verir (gün 09'daki refactor'ü testle yapsaydın çok daha rahat olurdu)

Bugün 2 test yazacağız. Amaç kapsam değil, **nasıl yazıldığını öğrenmek.**

### 2. Backend testi — ~25 dakika

Video (17 dk): **Spring Boot | Controller Unit Testing | Mockito | MockMVC**
https://www.youtube.com/watch?v=9-mX5MACs5U

`@WebMvcTest` sadece web katmanını ayağa kaldırır, veritabanı açmaz. Servis sahtelenir (`@MockBean`). Hızlı çalışır.

### 3. Frontend testi — ~25 dakika

Video (38 dk, sadece giriş kısmına bak — kurulum + ilk test yeter): **React Vite Testing Tutorial For Beginners - Vitest Testing Crash Course**
https://www.youtube.com/watch?v=CxSL0knFxAs

Temel felsefe: **kullanıcının gördüğü gibi test et.** İç state'i değil, ekrandaki metni kontrol et.

```tsx
render(<StatusBadge durum="TAMAMLANDI" />);
expect(screen.getByText("Tamamlandı")).toBeInTheDocument();
```

---

## UYGULA (10:30 – 15:00)

### Adım 0 — Branch aç

```powershell
git checkout -b chore/temizlik-test-dokuman
```

### Adım 1 — Hata avı (~1 saat)

Uygulamayı bir kullanıcı gibi kullan, bulduklarını listele:

- [ ] Üç modülde de: liste → filtre → detay → oluştur akışı
- [ ] Sayfalamada son sayfaya git
- [ ] Filtreyi sonuç dönmeyecek şekilde ayarla
- [ ] Geçersiz id ile detay sayfası aç
- [ ] Formu boş gönder, sonra doğru doldur
- [ ] Backend kapalıyken uygulamayı aç
- [ ] Tarayıcı konsolunda hata/uyarı var mı?
- [ ] Geri/ileri tuşları her sayfada mantıklı mı?

Bulduklarını yaz, **etkiye göre sırala**, üstten aşağı düzelt. Hepsini düzeltemezsen kalanı "bilinen eksikler" listesine yaz — sessizce bırakmak kötü, yazılı bırakmak profesyonel.

### Adım 2 — Kod temizliği (~45 dakika)

- [ ] `console.log` kalmadı
- [ ] Kullanılmayan import ve dosyalar silindi
- [ ] Yorum satırına alınmış ölü kod silindi (git'te duruyor, korkma)
- [ ] `any` tipleri mümkün olduğunca daraltıldı
- [ ] Dosya/klasör isimleri tutarlı
- [ ] `frontend`de `npm run build`, `backend`de `.\mvnw.cmd clean package` hatasız
- [ ] `BtthOlusturRequest`'teki `oncelik` alanını `String`den `Oncelik` enum'ına çevir — 13. günden kalan bilinen eksik, bugün düzeltmek için doğru zaman (bkz. `@FutureOrPresent` ve `@Size` eksikleri de aynı dosyada)

### Adım 3 — Backend testi (~45 dakika)

`backend/src/test/java/com/sirket/btth_api/btth/BtthControllerTest.java`:

```java
package com.sirket.btth_api.btth;

@WebMvcTest(BtthController.class)
class BtthControllerTest {

    @Autowired MockMvc mockMvc;
    @MockBean BtthService service;

    @Test
    void gecersizIstek400Doner() throws Exception {
        mockMvc.perform(post("/api/btth")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"baslik": "kısa"}
                    """))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.hataKodu").value("VALIDASYON_HATASI"));
    }

    @Test
    void olmayanKayit404Doner() throws Exception {
        when(service.getir("YOK")).thenThrow(new KayitBulunamadiException("BTTH", "YOK"));
        mockMvc.perform(get("/api/btth/YOK"))
            .andExpect(status().isNotFound());
    }
}
```

`"""` text block — Java 21 özelliği, JSON yazarken kaçış karakterlerinden kurtarır.

```powershell
cd backend
.\mvnw.cmd test
```

### Adım 4 — Frontend testi (~30 dakika)

```powershell
cd frontend
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

`StatusBadge` için bir test yaz: her durum için doğru Türkçe etiketi basıyor mu?

`package.json`'a script ekle: `"test": "vitest"`

### Adım 5 — README (~1 saat)

**En önemli teslimat bu.** Monorepo olduğu için üç dosya yazacaksın: kök README (proje geneli, ikisini nasıl birlikte çalıştıracağını anlatır) + `frontend/README.md` + `backend/README.md`.

Kök `README.md` kısa olsun: proje ne, iki klasör ne, hangi sırayla çalıştırılır (`backend` önce, sonra `frontend`), her birinin kendi README'sine link.

`frontend/README.md`:

````markdown
# BTTH Portal — Frontend

BT operasyon portalı arayüzü. Üç modül: Talepler (BTTH), Zafiyetler (BGVL), Problemler (PR).

## Gereksinimler
- Node.js 22+
- Çalışan backend (bkz. `../backend/README.md`)

## Kurulum
```powershell
npm install
Copy-Item .env.example .env.development
npm run dev
```
Uygulama: http://localhost:5173

## Ortam değişkenleri
| Değişken | Açıklama | Örnek |
|---|---|---|
| `VITE_API_URL` | Backend API adresi | `http://localhost:8080/api` |

## Klasör yapısı
| Klasör | İçerik |
|---|---|
| `src/api/` | Backend istemcisi |
| `src/components/` | Paylaşılan component'ler (KayitTablosu, FiltreCubugu, rozetler) |
| `src/config/` | Modül bazlı sütun ve filtre tanımları |
| `src/pages/` | Sayfa component'leri |
| `src/types/` | TypeScript tipleri |

## Yeni modül eklemek
1. `src/types/` içine tipi ekle
2. `src/config/` içine sütun + filtre tanımı yaz
3. `src/api/` içine API fonksiyonlarını ekle
4. Sayfayı oluştur, `KayitTablosu` ve `FiltreCubugu` component'lerini kullan
5. Route ve sidebar linkini ekle

## Bilinen eksikler
- Kimlik doğrulama yok
- Dosya ekleme arayüzü var, yükleme uçtan uca çalışmıyor
- Test kapsamı düşük (örnek amaçlı 1 test)
````

`backend/README.md`: çalıştırma komutu, Swagger adresi, H2 konsol bilgileri, endpoint tablosu, paket yapısı (`com.sirket.btth_api`), aynı şekilde bilinen eksikler.

### Adım 6 — Son commit ve merge

```powershell
git add .
git commit -m "docs: add setup and architecture documentation"
git push -u origin chore/temizlik-test-dokuman
```

PR aç, merge et, `main`'e dön, `git pull`. Demo `main`'den yapılacak.

---

## FİNAL DEMO (15:30 – 16:15, 45 dakika)

### Akış

**1. Ne yaptım (3 dk)**
Üç haftalık işin bir slaytlık özeti. Rakamlarla: 3 modül, kaç endpoint, kaç component, kaç commit.

**2. Sıfırdan çalıştırma (5 dk)**
README'yi aç, adımları **canlı uygula.** Backend'i başlat, frontend'i başlat. Bu, dokümanın gerçekten çalıştığının kanıtı — en ikna edici kısım.

**3. Uçtan uca akış (12 dk)**
- Dashboard → KPI kartına tıkla → filtrelenmiş liste
- BTTH: filtre + arama, URL paylaş, detay, sekmeler, geri (filtreler duruyor)
- Yeni talep oluştur → H2 konsolunda satırı göster → sayfayı yenile, kayıt duruyor
- BGVL: CVSS, SLA gecikmesi
- PR: ilişkili kayıt linki ile modüller arası geçiş

**4. Mimari (10 dk)**
- Frontend: paylaşılan component'ler + config dosyaları
- Backend: controller / service / repository ayrımı, DTO vs entity
- API sözleşmesi: Swagger'ı canlı aç
- Hata yönetimi: backend'in ürettiği alan hatasının form alanının altında nasıl belirdiğini göster

**5. Çalışma şekli (4 dk)**
- Tek GitHub reposu (monorepo, `frontend/` + `backend/`), branch → commit → PR → merge akışı
- Commit geçmişini göster: düzenli, açıklayıcı mesajlar. `git log --follow -- frontend/package.json` ile 12. günden beri geçmişin frontend için korunduğunu göster
- "Her akşam push ettim, hiçbir gün kod sadece bilgisayarımda kalmadı"

**6. Öğrendiklerim (5 dk)**
Dürüst ol, en değerli kısım burası:
- En zor konu neydi?
- Hangi kararı geri alırdın?
- Gün 09'daki refactor sonrasında ne değişti?

**7. Sonraki adımlar (3 dk)**
Yazılı bir liste sun:
- Kimlik doğrulama ve yetkilendirme (Spring Security + JWT)
- Kalıcı veritabanı (PostgreSQL) + Flyway migration
- Dosya yükleme
- Test kapsamını artırma
- Durum geçiş kuralları (hangi durumdan hangisine geçilebilir)
- Bildirimler (e-posta / uygulama içi)
- Gerçek kurumsal API entegrasyonları
- CI/CD

**8. Soru-cevap (3 dk)**

### Demo öncesi kontrol

- [ ] Push edilmiş, `git status` temiz, her şey `main`'de
- [ ] **Temiz bir klasöre klonlayıp README ile çalıştırmayı bir kez denedin** — atlanmaması gereken adım
- [ ] Swagger ve H2 konsolu sekmeleri açık ve hazır
- [ ] Demoda göstereceğin örnek kayıtlar seçilmiş
- [ ] Süreyi bir kez prova ettin

---

## ÜÇ HAFTANIN ÇIKTISI

- ReactJS + TakeoffUI ile üç modüllü çalışan arayüz
- Java 21 + Spring Boot ile REST API, veritabanı destekli
- İkisi canlı bağlı
- Tek GitHub reposu (monorepo), düzenli commit geçmişi, PR akışı
- Kök + `frontend/` + `backend/` için çalıştırılabilir README
- Örnek testler
- Yazılı "sonraki adımlar" listesi

## PROJENİN DEVRİ

Repo private ve senin hesabında. Devir için ekiple konuş:
- Repoyu şirket organizasyonuna transfer et, veya
- Ekip üyelerini collaborator olarak ekle

Bunu demo günü halletmeye çalışma, ayrıca planla.

## YAPAY ZEKA İPUÇLARI

- "Bu README'yi projeyi hiç bilmeyen biri okusun; hangi adım eksik veya belirsiz?"
- "Bu projeye bakan bir teknik lider hangi 5 soruyu sorar?"
- "Bu controller için MockMvc testi örneği yaz" — sonra satır satır anla, kopyalayıp geçme

## DEMO SONRASI

Not dosyana son bir giriş yaz:
- Hangi 3 konuyu iyi öğrendim?
- Hangi 3 konuya tekrar bakmam gerek?
- Bir sonraki projede ilk günden farklı yapacağım şey ne?

Bu notu sakla. 6 ay sonra okuduğunda ne kadar yol aldığını göreceksin.
