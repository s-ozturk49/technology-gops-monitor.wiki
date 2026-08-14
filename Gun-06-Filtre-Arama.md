# Gün 06 — Cuma, 14.08.2026
## Arama ve filtreleme + 1. hafta demosu

**Günün hedefi:** Talep listesinde arama kutusu ve filtreler çalışacak, TakeoffUI `Input`/`Select` ile. Filtrelenmiş görünümün URL'i kopyalanıp başkasına gönderilebilecek.

> Demo günü. 15:30'da kod yazmayı bırak, demoya hazırlan.

---

## ÖĞREN (09:15 – 11:00)

### 1. Türetilmiş state (derived state) — ~30 dakika

En önemli konu.

Video: **Derived State in React.js: Improving State Management and Remove Redundancy**
https://www.youtube.com/watch?v=znqCY_lpAQU

**Yanlış yaklaşım:**
```tsx
const [tumKayitlar, setTumKayitlar] = useState(btthKayitlari);
const [filtreliKayitlar, setFiltreliKayitlar] = useState(btthKayitlari); // yanlış
```
İki state'i senkron tutmak zorunda kalırsın, er geç kaçırırsın.

**Doğru yaklaşım:** Filtrelenmiş liste state değildir, **hesaplanan bir değerdir.**
```tsx
const [arama, setArama] = useState("");
const filtreliKayitlar = tumKayitlar.filter((k) =>
  k.baslik.toLowerCase().includes(arama.toLowerCase())
);
```

Kural: **Var olan state'ten hesaplanabilen şey state olmamalı.**

### 2. useMemo — ~30 dakika

Video: **useMemo nedir ve neden kullanılır? React Hooks -1**
https://www.youtube.com/watch?v=z2INtz6DPX4

- Hesaplama pahalıysa `useMemo` ile önbelleğe alınır: `useMemo(() => hesapla(), [bagimliliklar])`
- **Erken optimizasyon yapma.** Önce çalıştır, sonra gerekiyorsa `useMemo` ekle.

### 3. Debounce — ~20 dakika

Video: **Debounce Tekniği + React ile Kullanımı**
https://www.youtube.com/watch?v=XomgYj7ukLw

Her tuşa basışta filtreleme çalışır. 30 kayıtta sorun yok, 10.000 kayıtta ekran donar.

```tsx
const [arama, setArama] = useState("");
const [gecikmisArama, setGecikmisArama] = useState("");

useEffect(() => {
  const t = setTimeout(() => setGecikmisArama(arama), 300);
  return () => clearTimeout(t);   // temizlik: önceki timer'ı iptal et
}, [arama]);
```

`useEffect`'in **temizlik fonksiyonu** (`return () => ...`) burada kritik. Olmazsa her harfte bir timer birikir.

### 4. URL'de state tutma — ~20 dakika

```tsx
const [searchParams, setSearchParams] = useSearchParams();
const durum = searchParams.get("durum") ?? "";

function durumDegistir(yeni: string) {
  const p = new URLSearchParams(searchParams);
  if (yeni) p.set("durum", yeni);
  else p.delete("durum");
  setSearchParams(p);
}
```

**Neden URL'de tutuyoruz?** Filtrelenmiş görünüm paylaşılabilir olur, sayfa yenilenince kaybolmaz, geri tuşu mantıklı çalışır. Kurumsal uygulamalarda beklenen davranış budur.

### 5. TakeoffUI Input ve Select — ~15 dakika

`node_modules/@takeoff-ui/react-spar/dist/index.d.ts` içinde `InputProps`, `SelectProps` tanımlarına bak.

**Önemli tespit:** `Table`'ın kendi sütun-bazlı filtre sistemi var (`TableColumnFilter`) ama **global arama desteklemiyor** — filtreler her zaman tek bir sütuna bağlı, "id/başlık/talep eden'de birlikte ara" gibi bir arama Table'ın native özelliği değil. Bu yüzden bugün de dünkü gibi: filtrelemeyi kendin (`useMemo` ile) yapıp, sonucu `Table`'ın `data` prop'una vereceksin. Table'ın kendi `filtering` mekanizmasını **kullanmayacaksın**, sadece giriş component'lerini (`Input`, `Select`) ondan alacaksın.

**İkinci tespit:** TakeoffUI'de tarih seçici (`DatePicker`/`Calendar`) component'i **yok** — component listesinde geçmiyor. Tarih aralığı için native `<input type="date">` kullanacaksın, kütüphaneden değil.

---

## UYGULA (11:00 – 15:30)

### Adım 0 — Projeyi aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout -b feat/filtre-arama
npm run dev
```

### Adım 1 — Arama kutusu

`Input`, compound bir component — kendisi bir kapsayıcı, gerçek giriş `Input.Field` alt-component'inde. `Input.Field` native `<input>` element'inin tüm attribute'larını miras alıyor, yani `value`/`onChange` **native event** ile çalışıyor (Checkbox'taki gibi doğrudan değer değil):

```tsx
import { Input } from "@takeoff-ui/react-spar";

<Input>
  <Input.Field
    value={arama}
    onChange={(e) => setArama(e.target.value)}
    placeholder="Talep no, başlık veya talep eden ara..."
  />
</Input>
```

`id`, `baslik` ve `talepEden` alanlarında arasın:

```ts
const q = gecikmisArama.toLocaleLowerCase("tr");
const sonuc = kayitlar.filter((k) =>
  k.baslik.toLocaleLowerCase("tr").includes(q) ||
  k.id.toLocaleLowerCase("tr").includes(q) ||
  k.talepEden.toLocaleLowerCase("tr").includes(q)
);
```

> `toLocaleLowerCase("tr")` kullan. Normal `toLowerCase()` Türkçede "I" harfini yanlış çevirir ("ISTANBUL" araması "istanbul" kaydını bulamaz).

### Adım 2 — Filtreler

Tablonun üstünde bir filtre çubuğu:

**Durum ve Öncelik — `Select` ile.** `Select`'in `onChange`'i, `Checkbox` gibi native event değil, **doğrudan seçilen değeri** (`string`) veriyor:

```tsx
import { Select } from "@takeoff-ui/react-spar";

<Select value={durum} onChange={setDurum}>
  <Select.Trigger placeholder="Durum seç" />
  <Select.Content>
    <Select.Item value="">Tümü</Select.Item>
    <Select.Item value="Yeni">Yeni</Select.Item>
    <Select.Item value="İncelemede">İncelemede</Select.Item>
    <Select.Item value="Onay Bekliyor">Onay Bekliyor</Select.Item>
    <Select.Item value="Tamamlandı">Tamamlandı</Select.Item>
    <Select.Item value="Reddedildi">Reddedildi</Select.Item>
  </Select.Content>
</Select>
```

Öncelik için aynı desen, `Oncelik` tipinin değerleriyle.

**Tarih aralığı — native input, kütüphaneden değil:**

```tsx
<input type="date" value={baslangic} onChange={(e) => setBaslangic(e.target.value)} />
<input type="date" value={bitis} onChange={(e) => setBitis(e.target.value)} />
```

Bunu bilerek çıplak native olarak bırakıyoruz — TakeoffUI'de tarih seçici yok, olmayan bir şeyi bulmaya vakit harcama.

### Adım 3 — Filtreleri zincirle

Hepsi aynı anda çalışmalı:

```tsx
const filtreliKayitlar = useMemo(() => {
  return btthKayitlari
    .filter((k) => !q || eslesiyorMu(k, q))
    .filter((k) => !durum || k.durum === durum)
    .filter((k) => !oncelik || k.oncelik === oncelik)
    .filter((k) => !baslangic || k.olusturmaTarihi >= baslangic)
    .filter((k) => !bitis || k.olusturmaTarihi <= bitis);
}, [q, durum, oncelik, baslangic, bitis]);
```

> `YYYY-AA-GG` formatındaki tarihler string olarak karşılaştırılabilir — bu formatın güzel yanı bu.

Bu sonucu dünkü `Table`'ın `data` prop'una ver — sütun tanımlarına dokunmuyorsun, sadece `data={filtreliKayitlar}` oluyor.

### Adım 4 — Filtreleri URL'e taşı

Tüm filtre state'lerini `useState` yerine `useSearchParams` üzerinden oku/yaz.

Hedef URL:
```
/talepler?arama=yazici&durum=Yeni&oncelik=Yüksek
```

### Adım 5 — "Filtreleri temizle" butonu

Aktif filtre varsa görünsün (`Button` component'i, `appearance="text"`), basınca tüm parametreleri silsin. Aktif filtre sayısını da göster: "3 filtre aktif".

### Adım 6 — Boş durum mesajı

`Table`'ın `emptyState` prop'unu güncelle: "Aradığınız kriterlere uygun talep bulunamadı." + temizle butonu.

### Adım 7 — Sayfalama davranışını kontrol et

Dün `pagination={{ pageSize: 10 }}` verdin ve `Table` sayfa durumunu kendi içinde tutuyor (uncontrolled). **Test et:** 2. sayfadayken bir filtre değiştir — sayfa otomatik 1'e dönüyor mu?

Dönmüyorsa (TanStack'in bazı sürümlerinde bu otomatik olmaz), `pagination`'ı controlled yap:

```tsx
const [sayfa, setSayfa] = useState(0);

useEffect(() => { setSayfa(0); }, [q, durum, oncelik, baslangic, bitis]);

<Table
  ...
  pagination={{ pageSize: 10, pageIndex: sayfa, onChange: (p) => setSayfa(p.pageIndex) }}
/>
```

Bu adımda **kesin bir davranış iddia etmiyoruz** — kendi ekranında dene, hangi yolun gerektiğine kendin karar ver. Bulduğun sonucu Teams özetine de yaz, bu değerli bir gözlem.

### Adım 8 — Commit, push, PR, merge

```powershell
git add .
git commit -m "feat: add search and filters with URL state on BTTH list"
git push -u origin feat/filtre-arama
```

PR aç, merge et, `main`'e dön.

---

## 1. HAFTA DEMOSU (16:00 – 17:00, 30 dakika)

Bugün normal günlük gösterimden farklı. Ekibe baştan sona anlat.

### Demo akışı

1. **Ne yaptım?** (2 dk) — Bir cümlelik özet
2. **Canlı gezinti** (10 dk):
   - Uygulamayı sıfırdan başlat (`npm run dev`)
   - Menüden gez, 3 sayfayı göster
   - Talepler sayfasında: arama, filtre, sırala, sayfa değiştir
   - **URL'i kopyala, yeni sekmede aç → aynı görünüm**
   - Adres çubuğundan gezin, yenile, geri tuşu
3. **Kod turu** (8 dk):
   - Klasör yapısı: `components/`, `pages/`, `types/`, `mock/`, `layouts/`
   - Bir component'i aç, prop'ları anlat
   - Route tanımlarını göster
   - `TableColumnDef`'te `accessor`/`cell` ayrımını anlat
4. **Git geçmişi** (3 dk):
   - GitHub'da commit listesini ve açtığın PR'ları göster
   - "Branch → commit → PR → merge" akışını anlat
5. **Neyi zor öğrendim?** (4 dk) — Dürüst ol. Takıldığın 2 şeyi ve nasıl çözdüğünü anlat
6. **Soru-cevap** (3 dk)

### Demo öncesi kontrol listesi

- [ ] `git status` temiz mi? Commit edilmemiş kod kalmasın
- [ ] Her şey `main`'e merge edilmiş ve push edilmiş mi?
- [ ] Tarayıcı konsolunda kırmızı hata var mı? Varsa çöz
- [ ] `npm run build` çalışıyor mu? (TypeScript hatalarını yakalar)
- [ ] Ekran paylaşımında yazılar okunacak kadar büyük mü?

### Hafta sonu retrospektifi

Şunları yaz, ekiple konuş:
- Bu hafta en çok ne zaman kaybettirdi?
- 2. haftada neyi farklı yapmalıyım?
- Hangi konuyu tam anlamadım ve tekrar bakmam lazım?

---

## HAFTANIN TAMAMLANMA KRİTERİ

- Uygulama iskeleti (sidebar + navbar) TakeoffUI ile çalışıyor
- 3 route + 404
- BTTH listesi: `Table` component'i, sütunlar, rozetler, sıralama, sayfalama, arama, filtreler, boş durum
- Filtreler URL'de saklanıyor
- 25+ gerçekçi mock kayıt, 3 modül için de
- `npm run build` hatasız
- Tüm iş GitHub'da, PR akışıyla merge edilmiş

## YAPAY ZEKA İPUÇLARI

- "Bu filtreleme kodunda gereksiz state var mı?"
- "useMemo'yu burada kullanmalı mıyım, yoksa gereksiz mi?"
- Demoya hazırlanırken: "Bu koda bakan bir senior hangi 3 soruyu sorar?"
- `Select`/`Input` compound component'lerinin **kesin** iç yapısını AI'a sorma — `node_modules`'daki `.d.ts` dosyasına bak, gerekirse küçük bir dosyada deneyip `tsc --noEmit` ile doğrula

## TAKILIRSAN

- Her harfte input odağı kayboluyor → component'i başka bir component'in **içinde** tanımlamışsın, dışarı taşı
- Filtre URL'e yazılıyor ama okunmuyor → `searchParams.get()` her render'da çalışmalı, `useState` başlangıç değerine koymamalısın
- Türkçe arama bulmuyor → `toLocaleLowerCase("tr")`
- `Select`'in `onChange`'inde `e.target.value` yazınca TypeScript hata veriyor → `Select`'in `onChange`'i native event değil, doğrudan `string` verir, `Checkbox` ile aynı aile
- `Input.Field` bulunamıyor → `Input`'u tek başına kullanmışsın, alt-component `Input.Field` olmadan `value`/`onChange` çalışmaz
