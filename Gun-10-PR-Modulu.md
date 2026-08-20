# Gün 10 — Perşembe, 20.08.2026
## PR (Problem) modülü

**Günün hedefi:** Üçüncü ve son modül. Dünkü ortak yapı (`useKayitlar`, `FiltreCubugu`, `Table`) üzerine kurulacak, hızlı gitmeli.

---

## ÖĞREN (09:15 – 11:00)

Bugün öğrenme bloğu kısa — dünkü yapıyı kullanacaksın, yeni kavram az. Kalan süreyi uygulamaya ayır.

### 1. Kayıtlar arası ilişki — ~30 dakika

PR kaydının `iliskiliKayitlar: string[]` alanı var: `["BTTH-2026-0004", "BGVL-2026-0012"]`.

Bu id'leri ekranda tıklanabilir link yapacaksın. Hangi modüle gideceğini id'nin ön ekinden anla:

```ts
function kayitYolu(id: string): string {
  if (id.startsWith("BTTH-")) return `/talepler/${id}`;
  if (id.startsWith("BGVL-")) return `/zafiyetler/${id}`;
  if (id.startsWith("PR-"))   return `/problemler/${id}`;
  return "/";
}
```

### 2. Tarih hesaplamaları — ~30 dakika

Video: **Javascript'de iki tarih arasındaki gün sayısını hesaplamak**
https://www.youtube.com/watch?v=t6R22kdMh8Y

Bir problemin kaç gündür açık olduğunu hesaplayacaksın:

```ts
const gun = Math.floor(
  (Date.now() - new Date(kayit.olusturmaTarihi).getTime()) / 86_400_000
);
```

`86_400_000` = bir gündeki milisaniye. Alt çizgi okunabilirlik için, JavaScript görmezden gelir.

### 3. Kod tekrarını fark etme — ~30 dakika

Bugün PR modülünü yazarken şuna dikkat et: **nerede kopyala-yapıştır yapmak istedin?**

Dünkü `useKayitlar`/`FiltreCubugu` ortaklaştı ama `YeniTalepModal` BTTH'ye özel kaldı (Btth tipine bağlı). Bugün `YeniProblemModal` diye ayrı bir dosya yazman muhtemelen en hızlı yol — bunu generic'e çevirmeye kalkma, süre kaybı olur. Kopyaladığın yerleri not al, cuma demoda "şunu da ortaklaştırabilirdim ama vakit yetmezdi" demek de değerli bir gözlemdir.

---

## UYGULA (11:00 – 17:00)

### Adım 0 — Branch aç + dünden kalan bir hatayı düzelt

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout main
git pull
git checkout -b feat/pr-modulu
npm run dev
```

**Önce şunu düzelt:** `bgvlSutunlar.tsx`'te "Zafiyet No" sütunu `/zafiyetler/${id}` adresine link veriyor ama bu route `App.tsx`'te tanımlı değil — tıklayınca "Not Found" ekranına düşüyor. BGVL için henüz detay sayfası yazılmadı (bilerek, dünkü kapsamın dışındaydı), o yüzden şimdilik linki kaldır — `cell` fonksiyonunu düz metin dönecek şekilde sadeleştir:

```tsx
{
  id: "id",
  header: "Zafiyet No",
  accessor: "id",
  sortable: true,
  // cell yok — düz metin basılır, id sütununda link'e gerek yok henüz
}
```

**Ayrıca:** `ProblemlerPage.tsx` şu an sadece `<p>Toplam {prKayitlari.length} zafiyet</p>` yazıyor — "zafiyet" kelimesi yanlış, "problem" olmalıydı (eski bir kopyala-yapıştır kalıntısı). Bugün zaten bu dosyanın üzerine yazacaksın, elle düzeltmene gerek yok ama fark et — bu tür küçük metin hataları neden tehlikeli, bir düşün.

### Adım 1 — Sütun config dosyası

`src/config/prSutunlar.tsx` — dünkü `bgvlSutunlar.tsx`'in aynı deseni:

```tsx
import type { TableColumnDef } from "@takeoff-ui/react-spar";
import type { Problem } from "../types";
import { PriorityChip } from "../components/PriorityChip";
import { StatusBadge } from "../components/StatusBadge"; // ya da PR'a özel bir durum rozeti

const tarihFormat = new Intl.DateTimeFormat("tr-TR");

export function getPrSutunlar(): TableColumnDef<Problem>[] {
  const bugun = Date.now();

  return [
    { id: "id", header: "Problem No", accessor: "id", sortable: true },
    { id: "baslik", header: "Başlık", accessor: "baslik", sortable: true },
    {
      id: "oncelik",
      header: "Öncelik",
      accessor: (row) => ({ Kritik: 4, Yüksek: 3, Orta: 2, Düşük: 1 }[row.oncelik]),
      cell: (ctx) => <PriorityChip oncelik={ctx.row.original.oncelik} />,
      sortable: true,
    },
    { id: "durum", header: "Durum", accessor: "durum", sortable: true },
    { id: "sorumlu", header: "Sorumlu", accessor: (row) => row.sorumlu ?? "—" },
    {
      id: "acikGun",
      header: "Açık Gün Sayısı",
      accessor: (row) => Math.floor((bugun - new Date(row.olusturmaTarihi).getTime()) / 86_400_000),
      cell: (ctx) => {
        const gun = Math.floor((bugun - new Date(ctx.row.original.olusturmaTarihi).getTime()) / 86_400_000);
        const uzunSure = gun > 30 && ctx.row.original.durum !== "Kapandı";
        return <span style={{ color: uzunSure ? "#dc2626" : undefined, fontWeight: uzunSure ? 600 : undefined }}>{gun}</span>;
      },
      sortable: true,
    },
  ];
}
```

`StatusBadge` `BtthDurum` tipine göre yazılmıştı (`Yeni`/`İncelemede`/... ), PR'ın durumları farklı (`Yeni`/`Kök Neden Analizi`/`Kalıcı Çözüm`/`Kapandı`). `StatusBadge`'i olduğu gibi kullanamazsın — ya PR'a özel küçük bir rozet yaz, ya da `StatusBadge`'i generic hale getir (`Record<string, string>` renk haritası alan bir prop ile). Süre azsa PR'a özel küçük bir component yaz, generic'e çevirmeyi not al.

### Adım 2 — Liste sayfası

`ProblemlerPage.tsx` — dünkü `ZafiyetlerPage.tsx`'in aynı deseni: `useKayitlar<Problem>`, `FiltreCubugu`, `Table`. Bu sayfa ince olmalı; kalınlaşıyorsa bir şey ortaklaştırılmamış demektir.

Filtre tanımları: arama (başlık/id), durum seçimi, öncelik seçimi.

### Adım 3 — Detay sayfası

`ProblemDetayPage.tsx` — dünkü `TalepDetayPage.tsx`'in deseni (`Tabs`, `Card`, önceki/sonraki navigasyon varsa onu da taşı):

- **Detay** — `aciklama`, `etki`
- **Kök Neden** — `kokNeden` ve `geciciCozum`. `kokNeden` boşsa: "Kök neden analizi henüz tamamlanmadı"
- **İlişkili Kayıtlar** — `iliskiliKayitlar` dizisindeki her id, `kayitYolu()` fonksiyonuyla ilgili modüle `Link`

İlişkili kayıt linki, üç modülü birbirine bağlayan tek yer. Demoda etkileyici duruyor. **Ama BGVL detay sayfası henüz yok** (Adım 0'da kaldırdın) — `iliskiliKayitlar` içinde `BGVL-` ile başlayan bir id varsa link kırık olur. Ya BGVL linkini de şimdilik devre dışı bırak (sadece metin göster), ya da PR'daki mock veriyi BGVL id'si içermeyecek şekilde kontrol et. Bu tutarlılık senin kararın, ikisi de kabul edilebilir — hangisini seçtiğini not al.

Route ekle: `<Route path="problemler/:id" element={<ProblemDetayPage />} />`

### Adım 4 — Yeni Problem formu

`YeniProblemModal.tsx` — dünkü `YeniTalepModal.tsx`'in deseni (`Dialog`, `react-hook-form`, `Controller` Select alanları için, `Field.ErrorMessage`).

| Alan | Kural |
|---|---|
| Başlık | Zorunlu, 5-120 karakter, `register` |
| Açıklama | Zorunlu, en az 10 karakter, `register` |
| Etki | Zorunlu, `register` |
| Öncelik | Zorunlu, varsayılan "Orta", `Controller` + `Select` |
| Sorumlu | Opsiyonel, `register` |
| İlişkili Kayıtlar | Opsiyonel, virgülle ayrılmış id listesi, `register` + gönderirken `.split(",").map(s => s.trim()).filter(Boolean)` |

`durum` yine formda yok — yeni problem her zaman `"Yeni"`.

### Adım 5 — Üç modülü birlikte gözden geçir

Şimdi üçü de var. Uygulamayı gez ve tutarsızlıkları bul:

- [ ] Üç listede de sütun başlıkları aynı üslupta mı?
- [ ] Üç detay sayfası da aynı düzende mi (üstte başlık, altta özet kart, sonra sekmeler)?
- [ ] Boş durum mesajları tutarlı mı?
- [ ] Tarih formatı her yerde aynı mı (`tr-TR`)?
- [ ] Rozet renkleri anlamlı ve tutarlı mı (kırmızı hep kötü, yeşil hep iyi)?
- [ ] `ZafiyetlerPage`'in başlığı "BGVL Zafiyet Yönetimi" yazıyordu, `TaleplerPage` "Talepler (BTTH)" yazıyor — iki farklı başlık deseni var, birleştir

Bulduklarını düzelt. Bu tür tutarlılık, bir arayüzü "amatör" ile "profesyonel" arasında ayıran şeydir.

### Adım 6 — Commit, push, PR

```powershell
git add .
git commit -m "feat: add PR problem module"
git push -u origin feat/pr-modulu
```

PR aç, diff'ini oku, merge et, `main`'e dön.

---

## GÖSTER (17:00 – 17:20)

- [ ] PR listesi: filtrele, sırala, detaya gir
- [ ] 30 günden uzun açık kalmış bir problemi göster (kırmızı işaretli gün sayısı)
- [ ] İlişkili kayıt linkine tıkla → BTTH detayına atlasın
- [ ] Yeni problem oluştur
- [ ] Dünkü kırık BGVL linkini nasıl bulduğunu ve nasıl düzelttiğini anlat
- [ ] "PR modülü kaç saatte bitti? BTTH'nin liste+filtre+detay+form kısmı kaç gün sürmüştü?" — farkı anlat
- [ ] "Nerede kopyala-yapıştır yapmak istedim?" — bulduklarını anlat (özellikle `StatusBadge`/`YeniTalepModal`)
- [ ] Üç modülde bulduğun tutarsızlıkları ve düzeltmelerini göster

---

## TAMAMLANMA KRİTERİ

Üç modül de var: BTTH tam (liste+filtre+detay+form), BGVL liste+filtre, PR tam (liste+filtre+detay+form). Dünkü kırık link düzeltilmiş. Tutarsızlıklar düzeltilmiş, iş merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- "Bu üç sayfa arasında hâlâ tekrar eden kod var mı?"
- "StatusBadge'i generic hale nasıl getiririm, farklı durum tipleri için renk haritası alacak şekilde?"
- Mock PR kayıtlarında `kokNeden` alanlarını doldurmak için kullan

## TAKILIRSAN

- PR sayfası beklediğinden uzun sürüyor → dünkü soyutlama eksik kalmış olabilir. Ortaklaştırmaya devam etmek yerine kopyala, not al, cuma günü demoda söyle. Süre daha önemli.
- İlişkili kayıt linkleri kırık → mock veride olmayan id'lere referans var, ya da BGVL detay sayfası henüz yok (Adım 3'teki notu oku)
- `StatusBadge` PR durumlarıyla çalışmıyor → `BtthDurum`'a özel yazılmıştı, PR için ayrı bir rozet yaz ya da generic'e çevir
