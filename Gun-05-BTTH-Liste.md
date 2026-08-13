# Gün 05 — Perşembe, 13.08.2026
## BTTH liste ekranı: TakeoffUI Table ile sıralama ve sayfalama

**Günün hedefi:** Gerçek bir talep listesi ekranı: sütunlar, durum rozetleri, sıralama, sayfalama, boş durum — hepsi TakeoffUI'nin `Table` component'i üzerinden.

---

## ÖĞREN (09:15 – 12:00)

### 1. TakeoffUI Table component'i — ~45 dakika

Bugünün en önemli kısmı. `node_modules/@takeoff-ui/react-spar/dist/index.d.ts` dosyasını aç, `TableProps`, `TableColumnDef`, `TableSortingConfig`, `TablePaginationConfig` tanımlarını bul ve oku.

**Önemli tespit — bu günün planını değiştiriyor:** TakeoffUI'nin `Table`'ı `@tanstack/react-table` üzerine kurulu, **gerçek** bir tablo component'i. Sıralama ve sayfalama **kütüphanenin kendisi tarafından** yapılıyor — sen elle `sort()` çağırıp `slice()` yapmayacaksın. Yapman gereken: `data`, `columns`, `getRowId` vermek, sıralanabilir sütunlara `sortable: true` işaretlemek, `pagination={true}` yazmak.

Cevaplaman gereken sorular — notuna yaz:

1. `TableProps`'ta zorunlu olan 3 prop hangileri? (`data`, `columns`, `getRowId`)
2. Bir sütunun **sıralamada kullanılacak değeri** ile **ekranda gösterilecek görünümü** hangi iki farklı alanla ayrılıyor? (`accessor` ve `cell`)
3. `pagination` prop'u `true` verilince varsayılan sayfa boyutu kaç? (`TablePaginationConfig.pageSize` varsayılanına bak)
4. Boş durum için hangi prop var? (`emptyState`)
5. Yükleniyor durumu için hangi prop var? (`loading`) — bugün kullanmayacaksın ama ileride lazım olacak, not al

### 2. sort() kavramı (yine de bilmen gerekiyor) — ~20 dakika

Video: **JavaScript .sort() Metodu İncelikleri**
https://www.youtube.com/watch?v=9x1avgLLlxk

Table senin yerine sıralama yapıyor ama **nasıl** sıralayacağını bilmiyor — "Kritik" mi "Yüksek"ten önce gelir bilemez, alfabetik sıralar. Bunu düzeltmek için hâlâ sıralama mantığının nasıl çalıştığını anlaman gerekiyor; bugün `sort()` yazmayacaksın ama `accessor`'a ne vereceğini bu kavram belirleyecek.

### 3. Tarih formatlama — ~20 dakika

Video: **toLocaleString Methods — Tarihi ve Saati Yerel Formata Çevirme**
https://www.youtube.com/watch?v=HE6nSKpZB34

`"2026-08-03"` ekranda `03.08.2026` görünmeli:

```ts
new Intl.DateTimeFormat("tr-TR").format(new Date(tarih));
```

Bunu bir sütunun `cell` render-prop'unun içinde kullanacaksın.

### 4. accessor vs cell ayrımı — ~15 dakika

Bugünün kavramsal özü. Bir sütunun **iki farklı görevi** var ve `TableColumnDef` bunları bilerek ayırmış:

- **`accessor`** — bu sütun **neye göre sıralanacak**. Bir alan adı (`"baslik"`) ya da bir fonksiyon (`(row) => oncelikAgirlik[row.oncelik]`) olabilir.
- **`cell`** — bu sütunda **ne görünecek**. Bir render-prop, istediğin JSX'i dönebilir (`<PriorityChip />` gibi).

Bu ayrım sayesinde "Kritik/Yüksek/Orta/Düşük" sütununda görsel olarak rozet gösterip, arkada sayısal bir ağırlığa göre sıralayabilirsin. İkisi birbirinden bağımsız.

---

## ÖĞLE ARASI (12:00 – 13:00)

---

## UYGULA (13:00 – 17:00)

### Adım 0 — Projeyi aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout -b feat/btth-liste
npm run dev
```

### Adım 1 — Sayfa başlığı ve özet

`TaleplerPage.tsx` üstüne: başlık "Talepler (BTTH)", yanında toplam kayıt sayısı, sağda (henüz çalışmayan) "Yeni Talep" butonu — `Button` component'i kullan (`variant="primary"`).

### Adım 2 — Sütun tanımları

Sütun listesini bileşenin dışında, ayrı bir sabit olarak tanımla — component her render'da yeniden oluşturmasın:

```tsx
import type { TableColumnDef } from "@takeoff-ui/react-spar";
import type { Btth, Oncelik } from "../types";

const oncelikAgirlik: Record<Oncelik, number> = {
  "Kritik": 4, "Yüksek": 3, "Orta": 2, "Düşük": 1,
};

const tarihFormat = new Intl.DateTimeFormat("tr-TR");

const sutunlar: TableColumnDef<Btth>[] = [
  {
    id: "id",
    header: "Talep No",
    accessor: "id",
    sortable: true,
  },
  {
    id: "baslik",
    header: "Başlık",
    accessor: "baslik",
    sortable: true,
  },
  {
    id: "talepEden",
    header: "Talep Eden",
    accessor: "talepEden",
  },
  {
    id: "birim",
    header: "Birim",
    accessor: "birim",
  },
  {
    id: "oncelik",
    header: "Öncelik",
    accessor: (row) => oncelikAgirlik[row.oncelik],  // sıralama buna göre
    cell: (ctx) => <PriorityChip oncelik={ctx.row.original.oncelik} />,  // görünüm buna göre
    sortable: true,
  },
  {
    id: "durum",
    header: "Durum",
    accessor: "durum",
    cell: (ctx) => <StatusBadge durum={ctx.row.original.durum} />,
  },
  {
    id: "olusturmaTarihi",
    header: "Oluşturma",
    accessor: "olusturmaTarihi",
    cell: (ctx) => tarihFormat.format(new Date(ctx.row.original.olusturmaTarihi)),
    sortable: true,
  },
];
```

**Dikkat — öncelik sütununda `accessor` bir fonksiyon, `oncelik` alanının kendisi değil.** Eğer `accessor: "oncelik"` yazsaydın, Table "Düşük, Kritik, Orta, Yüksek" gibi alfabetik ve anlamsız bir sıra üretirdi. Fonksiyon vererek sıralamayı ağırlığa devrediyorsun, `cell` ise ekranda hâlâ gerçek rozet component'ini gösteriyor. Bu detayı yakalamak bugünün asıl öğrenimi: veriyi göstermek yetmez, **anlamlı** göstermek gerekir.

Rozet component'lerini gün 02/03'te yazdıklarından kullan, tekrar yazma.

### Adım 3 — Table'ı bağla

```tsx
import { Table } from "@takeoff-ui/react-spar";

<Table
  data={filtrelenmisTalepler}
  columns={sutunlar}
  getRowId={(row) => row.id}
  sorting={{}}
  pagination={{ pageSize: 10 }}
  emptyState={<div>Kayıt bulunamadı.</div>}
  striped
/>
```

- `getRowId` **zorunlu** — Table'ın satır kimliğini bilmesi gerekiyor, `row.id` ver.
- `sorting={{}}` — boş obje vermek sıralamayı "uncontrolled" modda açar. Hangi sütunun aktif sıralı olduğunu Table kendi state'inde tutar, sana bir şey yönetmeni gerektirmez.
- `pagination={{ pageSize: 10 }}` — 10'arlı sayfalama otomatik. `pagination={true}` de yazabilirsin, varsayılan `pageSize` zaten 10.
- `emptyState` — liste boşken gösterilecek içerik, ayrı kod yazmana gerek yok.

**Test et:** Sütun başlıklarına tıkla, sıralansın mı bak. Öncelik sütununu sırala — "Kritik" en üstte/altta tutarlı bir sırada durmalı, alfabetik olmamalı. Sayfa altında sayfalama kontrollerinin çıktığını gör.

### Adım 4 — Boş durumu gerçekten test et

Mock diziyi geçici olarak `.slice(0, 0)` yap, `emptyState` içeriğinin göründüğünü gör, sonra geri al. Kod yazmana gerek yoktu ama **çalıştığını görmeden** bilmiyorsun — bir satırlık geçici değişiklikle doğrula.

### Adım 5 — Commit, push, PR

```powershell
git add .
git commit -m "feat: add BTTH list with TakeoffUI Table sorting and pagination"
git push -u origin feat/btth-liste
```

PR aç, diff'ini oku, merge et, `main`'e dön ve `git pull`.

---

## GÜNÜN SONU — TEAMS ÖZETİ (17:00 – 17:20)

Bugün de ekrandan gösterim yok. Teams'den yazılı bir günlük özet at.

Özette olması gerekenler:

- Bugün ne yaptın — kısa madde madde (sütun tanımları, TakeoffUI Table entegrasyonu, sıralama, sayfalama, boş durum)
- Kaç commit attığın, PR açıp merge ettin mi
- Takıldığın / zorlandığın nokta oldu mu, nasıl çözdün
- Yarın için hazır mısın, açık bir engel var mı

Önce kendine bu soruları sorup cevapla:

- [ ] Tabloyu göster (kendine), en az 3 sütundan sırala
- [ ] Sayfalar arasında gez
- [ ] Öncelik sıralamasının alfabetik **olmadığını** doğrula
- [ ] Boş durum ekranını bir kez gördün mü?
- [ ] "`accessor` ile `cell` arasındaki fark ne?" sorusunu kendi cümlenle cevapla
- [ ] "Table'a `sort()` fonksiyonu yazmadım, peki sıralamayı kim yapıyor?" sorusunu cevapla
- [ ] PR'ını GitHub'da açtın ve merge ettin mi?

Bu maddelerden emin olmadığın varsa özet mesajına da ekle — gizleme, dürüst yaz.

---

## TAMAMLANMA KRİTERİ

Tablo TakeoffUI `Table` component'inden geliyor, sıralama anlamlı (öncelik alfabetik değil), sayfalama çalışıyor, boş durum `emptyState` ile gösteriliyor, iş `main`'e merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- "Bu `TableColumnDef` tipini incele, `accessor` fonksiyon olarak ne dönebilir?" — `.d.ts` dosyasını yapıştırıp sor
- "Bu component çok uzun oldu, sütun tanımlarını ayrı dosyaya nasıl taşırım?"
- TakeoffUI'nin **kesin davranışını** (örn. `sorting={{}}` gerçekten uncontrolled mı çalışıyor) AI'a sorma — kendi ekranında dene, doğrula. AI kütüphaneyi hiç görmemiş olabilir.

## TAKILIRSAN

- `Property 'sortable' does not exist` → `TableColumnDef` importunu kontrol et, tip yanlış yerden geliyor olabilir
- Sıralama hiç çalışmıyor → sütunda `sortable: true` unutulmuş, veya `sorting` prop'u Table'a hiç verilmemiş
- Öncelik hâlâ alfabetik sıralanıyor → `accessor` alan adı (`"oncelik"`) olarak kalmış, fonksiyona çevirmedin
- Sayfalama görünmüyor → `pagination` prop'u hiç verilmemiş, varsayılan kapalı
- `getRowId` hatası → her satırın `id` alanı gerçekten benzersiz mi kontrol et
- Rozet sütununda beyaz/boş hücre → `cell` fonksiyonu `ctx.row.original` yerine yanlış bir alana erişiyor olabilir, `console.log(ctx)` ile yapısına bak
