# Gün 09 — Çarşamba, 19.08.2026
## Ortak yapıya geçiş + BGVL modülü

**Günün hedefi:** BTTH için yazdığın liste/filtre/form mantığını tekrar kullanılabilir hale getir, sonra BGVL modülünü çok daha az kodla kur.

> Bu haftanın en önemli günü. Bugün öğreneceğin şey "kod yazmak" değil, **kod yazmamak.**

---

## ÖĞREN (09:15 – 11:30)

### 1. Neden refactor? — ~20 dakika

Şu an `TaleplerPage.tsx` tek dosyada şunları taşıyor: URL'den filtre okuma, arama/durum/öncelik/tarih filtreleme mantığı, sütun tanımları, `Table` bağlantısı, `YeniTalepModal` bağlantısı. BGVL ve PR için de aynısı lazım.

İki yol var:
- **A)** `TaleplerPage.tsx`'i kopyala, isimleri değiştir → 3 kat kod, bir hata bulunca 3 yerde düzeltirsin
- **B)** Ortak parçaları çıkar, farkları parametre yap → BGVL ve PR neredeyse bedava gelir

B'yi seçiyoruz. Ama **dikkat:** refactor'ü şimdi yapıyoruz, gün 05'te değil. Çünkü ortak olanın ne olduğunu ancak bir tanesini bitirdikten sonra biliyorsun. **Erken soyutlama yanlış soyutlamadır.**

> Not: `src/store/kayitlar.ts` içindeki `useBtthDeposu` hook'unu gün 08'de yazmıştın ama `TaleplerPage` onu hiç kullanmadı — kendi `useState`'ini yazmıştı. Bugün bu hook'u gerçekten kullanacağız, generic hale getirerek.

### 2. Custom hook — ~30 dakika

Video: **50) Custom Hooks Oluşturma | REACT Dersleri**
https://www.youtube.com/watch?v=irbqIHMpTwY

Kendi hook'unu yazmak = `use` ile başlayan, içinde başka hook kullanan bir fonksiyon yazmak. Sihir yok.

```ts
export function useKayitlar<T extends { id: string }>(kaynak: T[]) {
  const [kayitlar, setKayitlar] = useState<T[]>(kaynak);
  function ekle(yeni: T) {
    setKayitlar((oncekiler) => [yeni, ...oncekiler]);
  }
  return { kayitlar, ekle };
}
```

Hook kuralları: sadece component'in veya başka bir hook'un en üst seviyesinde çağrılır, `if` içinde çağrılmaz.

### 3. TypeScript generics — ~40 dakika

Video: **#14 - TypeScript Dersleri / Tip Parametreleri (Generics)**
https://www.youtube.com/watch?v=Wg5HbUt8P_k

Bugünün en zor konusu. Videoyu izle, ama asıl anlaman uygulama sırasında olacak — takılırsan sor.

```ts
function useKayitlar<T extends { id: string }>(kaynak: T[]) { ... }
```

`T` = "hangi tip gelirse gelsin". `T extends { id: string }` = "ama en azından `id` alanı olsun" (TakeoffUI `Table`'ın `getRowId` prop'u için gerekli — hatırlarsın, gün 05'te zorunluydu).

**Zaten kullandığın bir generic var:** `TableColumnDef<Btth>` — `Table` component'i baştan beri generic. Bugün onu farklı bir `T` ile (`Bgvl`) tekrar kullanacaksın, sıfırdan yazmayacaksın.

### 4. React Context — ~30 dakika

Video: **React Context İle Detaylı State Yönetimi - Context API En Basit Anlatım**
https://www.youtube.com/watch?v=NvmTLhYCNto

Veri deposunu her sayfaya prop olarak geçmek yerine tek yerde tutup her yerden okumak. `createContext`, `Provider`, `useContext`.

Bugün buna **gerek yok** — BTTH ve BGVL birbirinden bağımsız veri, aynı Context'te tutmanın faydası yok. PR modülünde (gün 10) "ilişkili kayıtlar" BTTH/BGVL'ye referans verince gerekebilir, o zaman değerlendireceğiz. Zamansız soyutlama yapma.

---

## UYGULA (11:30 – 17:00)

> Bu günün riski: refactor sırasında BTTH'yi bozmak. Her adımdan sonra uygulamayı aç ve BTTH'nin hâlâ çalıştığını kontrol et. Adım adım commit at ki geri dönebilesin.

### Adım 0 — Branch aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout main
git pull
git checkout -b refactor/ortak-yapi-ve-bgvl
npm run dev
```

Bugün branch kullanmak gerçekten işe yarayacak: refactor kötü giderse `main` temiz duruyor, branch'i silip yeniden başlayabilirsin.

### Adım 1 — `useKayitlar` hook'unu generic yap ve gerçekten kullan

`src/store/kayitlar.ts`'i güncelle:

```ts
import { useState } from "react";

export function useKayitlar<T extends { id: string }>(kaynak: T[]) {
  const [kayitlar, setKayitlar] = useState<T[]>(kaynak);

  function ekle(yeni: T) {
    setKayitlar((oncekiler) => [yeni, ...oncekiler]);
  }

  return { kayitlar, ekle };
}
```

`TaleplerPage.tsx` içindeki `const [kayitlar, setKayitlar] = useState<Btth[]>(btthKayitlari);` satırını sil, yerine:

```tsx
const { kayitlar, ekle: handleTalepEkle } = useKayitlar<Btth>(btthKayitlari);
```

**Kontrol et:** BTTH sayfası eskisiyle birebir aynı çalışıyor mu? (Liste, filtre, yeni talep ekleme.) Evet ise commit at:

```powershell
git add . && git commit -m "refactor: make useKayitlar hook generic and actually use it"
```

### Adım 2 — Filtre çubuğunu ortaklaştır

`TaleplerPage.tsx` içinde arama input'u + 2 select + 2 tarih input'u elle yazılmıştı. Bunu config-driven bir component'e çıkar.

`src/components/FiltreCubugu.tsx`:

```tsx
import { Input, Select, Field } from "@takeoff-ui/react-spar";

export type FiltreTanimi =
  | { tip: "arama"; anahtar: string; placeholder: string }
  | { tip: "secim"; anahtar: string; etiket: string; secenekler: string[] }
  | { tip: "tarihAraligi"; anahtar: string; etiket: string };

type FiltreDegerleri = Record<string, string>;

type Props = {
  tanimlar: FiltreTanimi[];
  degerler: FiltreDegerleri;
  onDegisiklik: (anahtar: string, yeni: string) => void;
};

export function FiltreCubugu({ tanimlar, degerler, onDegisiklik }: Props) {
  return (
    <div style={{ display: "flex", gap: 12, flexWrap: "wrap" }}>
      {tanimlar.map((t) => {
        if (t.tip === "arama") {
          return (
            <Input key={t.anahtar}>
              <Input.Field
                placeholder={t.placeholder}
                value={degerler[t.anahtar] ?? ""}
                onChange={(e) => onDegisiklik(t.anahtar, e.target.value)}
              />
            </Input>
          );
        }
        if (t.tip === "secim") {
          return (
            <Select
              key={t.anahtar}
              value={degerler[t.anahtar]}
              onChange={(v) => onDegisiklik(t.anahtar, v ?? "")}
            >
              <Select.Trigger placeholder={t.etiket} />
              <Select.Content>
                {t.secenekler.map((s) => (
                  <Select.Item key={s} value={s}>{s}</Select.Item>
                ))}
              </Select.Content>
            </Select>
          );
        }
        return (
          <input
            key={t.anahtar}
            type="date"
            value={degerler[t.anahtar] ?? ""}
            onChange={(e) => onDegisiklik(t.anahtar, e.target.value)}
          />
        );
      })}
    </div>
  );
}
```

`FiltreTanimi` bir **ayrık birleşim (discriminated union)** — `tip` alanına göre TypeScript diğer alanları otomatik daraltıyor (`t.tip === "secim"` sonrası `t.secenekler` var olduğunu biliyorsun, `t.tip === "arama"` içinde `t.placeholder` biliniyor).

`TaleplerPage.tsx`'te kullanım:

```tsx
const filtreTanimlari: FiltreTanimi[] = [
  { tip: "arama", anahtar: "arama", placeholder: "Talep no, başlık, kişi veya birim ara..." },
  { tip: "secim", anahtar: "durum", etiket: "Durum", secenekler: ["Yeni", "İncelemede", "Onay Bekliyor", "Tamamlandı", "Reddedildi"] },
  { tip: "secim", anahtar: "oncelik", etiket: "Öncelik", secenekler: ["Düşük", "Orta", "Yüksek", "Kritik"] },
  { tip: "tarihAraligi", anahtar: "baslangic", etiket: "Başlangıç" },
  { tip: "tarihAraligi", anahtar: "bitis", etiket: "Bitiş" },
];
```

Filtre değerlerini hâlâ `useSearchParams`'tan okuyorsun — `FiltreCubugu`'na `degerler` olarak URL'den okunan değerleri, `onDegisiklik`'e URL'i güncelleyen fonksiyonu ver. URL senkronizasyon mantığın değişmiyor, sadece görsel kısmı ortaklaştırdın.

**Kontrol et, commit at:**

```powershell
git add . && git commit -m "refactor: extract config-driven FiltreCubugu component"
```

### Adım 3 — Ölç ve karşılaştır (BGVL'den önce)

```powershell
git diff --stat main
```

Kaç dosya, kaç satır değişti bu refactor için? Not al — Cuma günkü demonun malzemesi bu.

### Adım 4 — BGVL modülünü kur

Şimdi ödül zamanı. Yeni yazacakların:

- `src/config/bgvlSutunlar.tsx` — `TableColumnDef<Bgvl>[]`, dünkü BTTH sütunlarıyla aynı desende
- `ZafiyetlerPage.tsx` — `useKayitlar<Bgvl>`, `FiltreCubugu`, `Table` — üçünü birleştiren ince bir sayfa
- `SeverityBadge` — kritiklik rozeti (`StatusBadge`'in kritiklik versiyonu, aynı desen)

BGVL'ye özgü noktalar:

- **CVSS skoru** sayısal, `8.7` gibi bir ondalık göster sütunda.
- **CVE numarası** varsa göster, yoksa "—".
- **SLA tarihi:** geçmişse kırmızı "Gecikmiş" etiketi çıksın:

```ts
const gecikmisMi = kayit.durum !== "Kapandı" && kayit.slaTarihi < bugun;
```

- **Varsayılan sıralama:** kritikliğe göre azalan (Kritik en üstte). Gün 05'teki öncelik ağırlığı mantığının aynısı — `accessor`'ı sayısal ağırlık fonksiyonu yap, `cell`'i gerçek rozeti göstersin.

BGVL'de şimdilik yeni kayıt formu **yok** — bugünün odağı ortaklaştırma ve liste/filtre. Form ihtiyacı çıkarsa `YeniTalepModal`'ın nasıl generic'e çevrilebileceğini not al, yazma.

### Adım 5 — Tekrar ölç

```powershell
git diff --stat main
```

BGVL için kaç satır yazdın? BTTH'nin liste+filtre kısmı kaç gün sürmüştü (gün 05+06)? Bu farkı not al — cuma günkü demonun en güçlü kısmı bu olacak.

### Adım 6 — Push ve PR

```powershell
git push -u origin refactor/ortak-yapi-ve-bgvl
```

PR açıklamasına şunu yaz: "BTTH davranışı değişmedi, sadece iç yapı değişti. BGVL bu yapı üzerine kuruldu." PR'ın diff'ini dikkatle oku — refactor PR'larında gözden kaçan hata çok olur.

---

## GÖSTER (17:00 – 17:20)

- [ ] BTTH'nin refactor sonrası **bozulmadığını** göster (filtre, sırala, sayfala, yeni talep ekle)
- [ ] BGVL listesi: filtrele, sırala
- [ ] SLA'sı geçmiş bir zafiyetin "Gecikmiş" etiketini göster
- [ ] `git diff --stat` çıktısını göster: BTTH'nin liste+filtre'si kaç gün sürmüştü, BGVL kaç saatte bitti
- [ ] "Bu refactor'ü neden gün 05'te yapmadım?" sorusunu cevapla
- [ ] `FiltreTanimi`'nin discriminated union olmasının faydasını bir örnekle anlat

---

## TAMAMLANMA KRİTERİ

BTTH ve BGVL aynı `useKayitlar` hook'unu ve `FiltreCubugu` component'ini kullanıyor, ikisi de çalışıyor, iş merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- "Bu iki sayfa arasındaki ortak kodu nasıl çıkarırım?"
- "Bu generic hook'un TypeScript tipleri doğru mu?"
- "Discriminated union nedir, örnekle anlat"
- Generic TypeScript zor bir konu — takılınca sormaktan çekinme

## TAKILIRSAN

- Generic tiplerde kayboldun → önce `any` ile çalıştır, sonra tipleri sıkılaştır. İkisini aynı anda yapma.
- Refactor sonrası BTTH bozuldu → `git diff` ile son commit'ten farkına bak, adım adım geri al
- `useKayitlar<T extends { id: string }>` hatası veriyor → verdiğin tip (`Bgvl` gibi) gerçekten `id: string` alanına sahip mi kontrol et
- Soyutlama çok karmaşıklaştı → dur, sor. Bazen 2 kez kopyalamak 1 kötü soyutlamadan iyidir.
- Branch tamamen çıkmaza girdi → `git checkout main` yap, branch'i sil, öğrendiklerinle baştan başla. Bu bir başarısızlık değil, branch'in var olma sebebi.
