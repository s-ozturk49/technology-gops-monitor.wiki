# Gün 11 — Cuma, 21.08.2026
## Dashboard + 2. hafta demosu

**Günün hedefi:** Üç modülü tek ekranda özetleyen bir ana sayfa. Frontend'in mock veriyle tamamlandığı gün.

> Demo günü. 15:30'da kod yazmayı bırak.

---

## ÖĞREN (09:15 – 10:30)

### 1. Dashboard tasarımı — ~30 dakika

Video: **12 Dashboard design tips for better data visualization**
https://www.youtube.com/watch?v=t3cAUt7sOQg

İyi bir dashboard'un kuralları:
- **En fazla 4-6 metrik.** Fazlası hiçbirinin okunmamasına yol açar.
- Her metrik bir **soruya cevap** vermeli: "Bugün neye bakmalıyım?"
- Her metrik **tıklanabilir** olmalı — kullanıcı detayına inebilmeli
- Grafik, sayıdan daha az önemli. Önce sayılar, sonra grafik.

### 2. Grafik kütüphanesi — ~45 dakika

TakeoffUI'de grafik component'i yok (component listesinde `Chart`/`Graph` diye bir şey geçmiyor — `Table`, `Tabs`, `Dialog` gibi atomik parçalar var, veri görselleştirme değil). `recharts` kullanacağız:

Video: **Build Charts in React With Recharts in 7 Minutes**
https://www.youtube.com/watch?v=Fu_YFp-9xoQ

```powershell
npm install recharts
```

Tek bir grafik yapacağız, basit tut.

---

## UYGULA (10:30 – 15:30)

### Adım 0 — Branch aç + önce build'i onar

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout main
git pull
git checkout -b feat/dashboard
```

**Önce şunu çalıştır:**

```powershell
npm run build
```

**Bu hata verecek** — dünden kalma iki kullanılmayan değişken var:

- `src/config/bgvlSutunlar.tsx` — `getBgvlSutunlar(currentSearch: string)` fonksiyonu artık `currentSearch`'ü kullanmıyor (id sütunundaki linki kaldırırken parametre silinmemiş)
- `src/config/prSutunlar.tsx` — `tarihFormat` tanımlanmış ama hiç kullanılmamış

Her ikisini de sil (parametreyi ve değişkeni), çağıran tarafları da (`ZafiyetlerPage.tsx`, `ProblemlerPage.tsx`) buna göre güncelle. `npm run build` temiz geçene kadar devam etme.

**Neden önemli:** `npm run dev` bu hataları göstermiyordu çünkü Vite'ın dev sunucusu (esbuild) tip kontrolü yapmadan direkt derliyor — sayfa açılıyor gibi görünüyordu. `npm run build` ise `tsc -b` ile gerçek tip kontrolünü çalıştırıyor. **Bundan sonra her PR öncesi `npm run build` çalıştır, sadece `npm run dev` ile "çalışıyor" deme.** Bu bugünün en değerli dersi olabilir — kod yazmadan önce bunu içine sindir.

```powershell
git add . && git commit -m "fix: remove unused params causing build failure"
npm run dev
```

### Adım 1 — Route ve menü

Yeni route: `/` → `DashboardPage`. Sidebar'a "Ana Sayfa" ekle, en üste.

`App.tsx`'teki `<Route index element={<Navigate to="/talepler" replace />} />` satırını kaldır, yerine `<Route index element={<DashboardPage />} />` koy — artık kök adres dashboard'u göstersin.

### Adım 2 — KPI kartları

Üst sıra, 4 kart (`Card` component'i ile):

| Kart | Değer | Tıklanınca |
|---|---|---|
| Açık Talepler | `durum !== "Tamamlandı" && durum !== "Reddedildi"` sayısı | `/talepler?durum=Yeni` |
| Kritik Zafiyetler | `kritiklik === "Kritik" && durum !== "Kapandı"` | `/zafiyetler?kritiklik=Kritik` |
| Açık Zafiyetler | `durum !== "Kapandı"` sayısı | `/zafiyetler` |
| Açık Problemler | `durum !== "Kapandı"` | `/problemler` |

> **Dikkat:** Dünkü/önceki plan "SLA Gecikmiş" diye bir kart öneriyordu (`/zafiyetler?gecikmis=true`). Kontrol ettim — `ZafiyetlerPage`'in `FiltreCubugu` tanımları sadece `arama`/`durum`/`kritiklik` destekliyor, `gecikmis` diye bir filtre **yok**. O linke gidersen URL'de anlamsız bir parametre durur, hiçbir şey filtrelenmez. Bunu bugün eklemeye kalkma (kapsam büyür, demo günü riskli) — "Kritik Zafiyetler" kartını ikinci slot olarak kullan, SLA gecikmesini bilinen eksikler listesine yaz.

> KPI kartlarını tıklanabilir yapmak, gün 06'da filtreleri URL'e taşımanın ikinci ödülü. Filtreler state'te olsaydı bu mümkün olmazdı. Demoda bunu söyle.

### Adım 3 — Grafik

Durum bazında talep dağılımı — pasta veya çubuk grafik.

```tsx
const veri = useMemo(() => {
  const sayaclar = new Map<string, number>();
  btthKayitlari.forEach((k) =>
    sayaclar.set(k.durum, (sayaclar.get(k.durum) ?? 0) + 1)
  );
  return [...sayaclar].map(([durum, adet]) => ({ durum, adet }));
}, []);
```

Grafik renkleri rozet renkleriyle **aynı** olsun. Tutarlılık.

### Adım 4 — Son kayıtlar listesi

"Son 5 kayıt": üç modülden en yeniler, tarihe göre karışık sıralı. Her satırda modül rozeti (BTTH/BGVL/PR) olsun, tıklanınca detaya gitsin. PR'da yazdığın `kayitYolu()` fonksiyonunu buraya da taşı — üç modülün id'sinden doğru sayfaya gitmeyi zaten çözmüştün.

### Adım 5 — Son temizlik (~45 dakika)

- [ ] Tarayıcı konsolunda hiç kırmızı hata/uyarı yok
- [ ] `npm run build` hatasız geçiyor — **gerçekten çalıştır, sadece dev sunucusuna güvenme**
- [ ] Kalan `console.log` satırları silindi
- [ ] Kullanılmayan import'lar temizlendi
- [ ] Üç modülde de "Yeni kayıt" formu çalışıyor
- [ ] Sidebar'daki her link doğru sayfaya gidiyor
- [ ] BGVL'nin "Zafiyet No" sütununda link var mı tekrar kontrol et — dün kaldırmıştın, biri yanlışlıkla geri eklemiş olabilir

### Adım 6 — Commit, push, PR, merge

```powershell
git add .
git commit -m "feat: add dashboard with KPI cards and status chart"
git push -u origin feat/dashboard
```

PR aç, merge et, `main`'e dön, `git pull`. Demo `main` branch'inden yapılacak.

---

## 2. HAFTA DEMOSU (16:00 – 17:00, 30 dakika)

Bu demo daha resmi. Frontend teslim ediliyor.

### Demo akışı

**1. Giriş (2 dk)**
"İki haftada üç modüllü bir BT operasyon portalı yaptım. Şu an sahte veriyle çalışıyor, önümüzdeki hafta gerçek backend'e bağlayacağım."

**2. Dashboard (3 dk)**
Ana sayfa, KPI kartları. Bir karta tıkla → filtrelenmiş listeye düşsün.

**3. BTTH — tam akış (7 dk)**
- Liste, sıralama, sayfalama
- Arama + filtre kombinasyonu
- URL'i kopyala, yeni sekmede aç
- Bir kayda gir, sekmeleri gez, geri dön (filtreler duruyor)
- Yeni talep oluştur: önce boş gönder (validasyon), sonra doğru doldur

**4. BGVL ve PR (5 dk)**
Hızlı gez. CVSS, kritiklik sıralaması. PR'da: açık gün sayısı vurgusu, ilişkili kayıt linki ile BTTH'ye atlama.

**5. Mimari (7 dk)** — demonun en önemli kısmı
- Klasör yapısını göster
- `Table` (TakeoffUI) + `FiltreCubugu` — üç modül de aynısını kullanıyor
- Sütun config dosyasını aç (`bgvlSutunlar.tsx` veya `prSutunlar.tsx`): "yeni bir modül eklemek istesek bir config dosyası ve bir sayfa yazmak yeterli, tablo/filtre altyapısı hazır"
- `git diff --stat`: BTTH'nin liste+filtre+detay+form'u günler sürdü (gün 5-8), BGVL yarım günde (gün 9), PR bir günde (gün 10) bitti

**6. Git akışı (2 dk)**
GitHub'da PR listesini göster. "Her özellik kendi branch'inde geldi, PR ile merge edildi."

**7. Bilinen eksikler (2 dk)** — kendin söyle, sormalarını bekleme
- Veri sahte, sayfa yenilenince yeni kayıtlar gidiyor
- Kimlik doğrulama yok
- BGVL'nin detay sayfası yok (liste+filtre var, form da yok)
- SLA gecikmesi filtresi yok (dashboard'da bilerek atlandı)
- Dosya ekleme arayüzü var, yükleme yok
- Otomatik test yok (16. gün eklenecek)
- `StatusBadge`/`YeniTalepModal` gibi bazı parçalar hâlâ BTTH'ye özel, generic değil (gün 10'da not aldıysan söyle)

**8. Soru-cevap (2 dk)**

### Demo öncesi kontrol

- [ ] Uygulamayı sıfırdan başlat, ısınmış sekmeyle demo yapma
- [ ] `git status` temiz, her şey `main`'de
- [ ] `npm run build` çalıştır, hatasız olduğunu **demodan önce** doğrula
- [ ] Demoda kullanacağın 2-3 örnek kaydı önceden belirle (iyi görünen veri seç)
- [ ] Ekran çözünürlüğü/yazı boyutu paylaşım için uygun
- [ ] Süreyi bir kez kendi kendine prova et

### 2. hafta retrospektifi

- 1. haftaya göre hızın nasıl değişti, neden?
- Refactor günü (gün 09) değdi mi?
- Bugün bulduğun build hatası nasıl fark edilmeden merge olabildi? Bir sonraki PR'da bunu nasıl önlersin?
- 3. hafta backend: neyi bilmiyorsun, neye önceden bakman lazım?

---

## HAFTANIN TAMAMLANMA KRİTERİ

**Frontend kilometre taşı tamam.** Üç modül de: BTTH (liste+filtre+arama+detay+form), BGVL (liste+filtre), PR (liste+filtre+detay+form). Dashboard var. Ortak component'ler (`useKayitlar`, `FiltreCubugu`) paylaşılıyor. Build temiz. Tüm iş GitHub'da PR akışıyla merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- "Bu dashboard'da hangi 4 metrik bir BT operasyon ekibi için en anlamlıdır?"
- "recharts ile durum dağılımı pasta grafiği örneği ver"
- Demo öncesi: "Bu projeye bakan bir teknik lider hangi soruları sorar?"

## TAKILIRSAN

- `npm run build` hâlâ hata veriyor → hatanın gösterdiği dosya/satırı oku, `tsc` mesajları genelde tam olarak nerede sorun olduğunu söyler
- Grafik render olmuyor → container'a sabit yükseklik ver, yüzde yükseklik genelde çalışmaz
- Dashboard yavaş → aynı hesaplamayı 4 kez yapıyorsundur, tek `useMemo` içinde topla
- Süre daralıyor → grafiği at, KPI kartları ve son kayıtlar listesi yeterli. Demo daha önemli.
