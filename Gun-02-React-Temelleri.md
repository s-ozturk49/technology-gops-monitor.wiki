# Gün 02 — Pazartesi, 10.08.2026
## React temelleri: component, props, state

**Günün hedefi:** Ekranda 5 tane sahte BTTH kaydı kart olarak görünecek, ve bu kartların hepsi senin yazdığın tek bir component'ten üretilmiş olacak.

**Ön koşul:** Gün 01 bitmiş, proje GitHub'da: https://github.com/s-ozturk49/technology-gops-monitor

---

## ÖĞREN (09:15 – 12:00)

### 1. React'e giriş: component ve JSX — ~40 dakika

Genel bakış videosu (10-15 dk): **React nedir, component ve JSX**
https://www.youtube.com/results?search_query=react+nedir+component+jsx+kısa+anlatım

- Component = bir fonksiyon, geriye JSX döndürür.
- JSX HTML değildir, JavaScript'tir. Bu yüzden `class` yerine `className`, `for` yerine `htmlFor`.
- Bir component tek bir kök element döndürmeli. Birden fazlası varsa `<>...</>` (fragment) ile sar.
- Süslü parantez `{}` içinde JavaScript çalışır: `<p>{2 + 2}</p>` → `4`

### 2. Props — ~30 dakika

Genel bakış videosu (5-10 dk): **React props**
https://www.youtube.com/results?search_query=react+props+nedir+kısa+anlatım

- Props = component'e dışarıdan verilen veri. Fonksiyon parametresi gibi.
- **Props salt okunurdur.** Component kendi prop'unu değiştiremez.
- Veri akışı tek yönlüdür: yukarıdan aşağı (parent → child).

```tsx
type Props = { baslik: string; oncelik: string };

function Ornek({ baslik, oncelik }: Props) {
  return <div>{baslik} — {oncelik}</div>;
}

<Ornek baslik="Yazıcı çalışmıyor" oncelik="Yüksek" />
```

### 3. useState ve liste render etme — ~45 dakika

Genel bakış videosu (10-15 dk): **useState**
https://www.youtube.com/results?search_query=react+usestate+kısa+anlatım+örnek

```tsx
const [sayac, setSayac] = useState(0);
```

- State = component'in hafızası. Değişince React ekranı yeniden çizer.
- State'i **doğrudan değiştirme**: `sayac++` yanlış, `setSayac(sayac + 1)` doğru.
- Dizi/nesne state'te de aynı: eskisini değiştirme, yenisini üret.

Liste render:

```tsx
{talepler.map((talep) => (
  <RecordCard key={talep.id} talep={talep} />
))}
```

- `key` **zorunlu** ve **benzersiz** olmalı. React hangi elemanın değiştiğini bununla anlar.
- `key` olarak dizi index'ini kullanma. `id` kullan.

Koşullu render:

```tsx
{durum === "Kapandı" ? <span>Kapalı</span> : <span>Açık</span>}
{hataVar && <p>Hata oluştu</p>}
```

Kendine sor: Neden `let x = 5` yerine `useState` kullanıyoruz? (Cevap: normal değişken değişince React haberdar olmaz, ekran güncellenmez.)

---

## ÖĞLE ARASI (12:00 – 13:00)

---

## UYGULA (13:00 – 17:00)

### Adım 0 — Projeyi aç

Yeni terminal, dünkü proje klasörüne git:

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
npm run dev
```

Tarayıcıda `http://localhost:5173` açık kalsın, kod değiştikçe otomatik yenilenecek.

### Adım 1 — Tip tanımını yaz

`src/types/btth.ts`:

```ts
export type Oncelik = "Düşük" | "Orta" | "Yüksek" | "Kritik";

export type BtthDurum =
  | "Yeni"
  | "İncelemede"
  | "Onay Bekliyor"
  | "Tamamlandı"
  | "Reddedildi";

export type Btth = {
  id: string;
  baslik: string;
  talepEden: string;
  birim: string;
  oncelik: Oncelik;
  durum: BtthDurum;
  olusturmaTarihi: string; // "2026-08-10"
};
```

TypeScript'in güzelliği burada: `oncelik: "Çok Yüksek"` yazarsan editör anında kızar.

### Adım 2 — StatusBadge component'i

`src/components/StatusBadge.tsx`:

```tsx
import type { BtthDurum } from "../types/btth";

const renkler: Record<BtthDurum, string> = {
  "Yeni": "#2563eb",
  "İncelemede": "#d97706",
  "Onay Bekliyor": "#7c3aed",
  "Tamamlandı": "#16a34a",
  "Reddedildi": "#dc2626",
};

export function StatusBadge({ durum }: { durum: BtthDurum }) {
  return (
    <span style={{
      backgroundColor: renkler[durum],
      color: "white",
      padding: "2px 8px",
      borderRadius: 12,
      fontSize: 12,
    }}>
      {durum}
    </span>
  );
}
```

> Not: Burada satır içi stil yazıyoruz çünkü TakeoffUI'yi yarın kuracağız. Yarın bunları kütüphanenin badge component'i ile değiştireceğiz. Geçici olması normal.

### Adım 3 — PriorityChip component'i

Aynı mantık, `oncelik` prop'u ile. Kendin yaz, kopyalama.

### Adım 4 — RecordCard component'i

Bir `Btth` nesnesi alsın; başlık, id, talep eden, birim, tarih göstersin; içinde `StatusBadge` ve `PriorityChip` kullansın.

### Adım 5 — 5 sahte kayıt ve listeleme

`src/App.tsx` içinde 5 elemanlı bir `Btth[]` dizisi tanımla ve `map` ile ekrana bas.

```tsx
const talepler: Btth[] = [
  {
    id: "BTTH-2026-0001",
    baslik: "Yeni kullanıcı hesabı açılması",
    talepEden: "Ayşe Yıldız",
    birim: "İnsan Kaynakları",
    oncelik: "Orta",
    durum: "Yeni",
    olusturmaTarihi: "2026-08-03",
  },
  // 4 tane daha, hepsi farklı durum ve öncelikte olsun
];
```

Kişi isimleri uydurma olsun — gerçek personel adı kullanma.

### Adım 6 — Küçük bir state denemesi

Sayfaya "Sadece açık talepler" adında bir checkbox ekle. `useState` ile durumunu tut; işaretliyken sadece `durum !== "Tamamlandı"` olanları göster.

Bu, ilerideki filtreleme mantığının küçük hali.

### Adım 7 — Commit ve push

Bugün en az iki commit at. Örneğin:

```powershell
git add src/components src/types
git commit -m "feat: add StatusBadge and PriorityChip components"

git add .
git commit -m "feat: render BTTH record cards from mock array"
git push
```

> İyi commit alışkanlığı: her commit **tek bir işi** bitirsin. Günün sonunda hepsini tek commit'e tıkmak kolay ama geçmişi işe yaramaz hale getirir.

---

## GÜNÜN SONU — TEAMS ÖZETİ (17:00 – 17:20)

Bugün de ekrandan gösterim yok. Teams'den yazılı bir günlük özet at.

Özette olması gerekenler:

- Bugün ne yaptın — kısa madde madde (component'ler, tip tanımı, 5 kayıtlık liste, checkbox filtresi)
- Kaç commit attığın
- Takıldığın / zorlandığın nokta oldu mu, nasıl çözdün
- Yarın için hazır mısın, açık bir engel var mı

Önce kendine bu soruları sorup cevapla:

- [ ] 5 kartın göründüğü sayfa çalışıyor mu?
- [ ] Checkbox işaretlenince liste doğru filtreleniyor mu?
- [ ] `key` neden gerekli, kendi cümlenle yaz. `key`'i bir an için silip konsoldaki uyarıyı gördün mü?
- [ ] Props ile state farkını anlat
- [ ] `RecordCard`'a yeni bir prop eklemek isteseydin nereleri değiştirirdin?
- [ ] Bugünkü commit'lerin GitHub'da görünüyor mu?

Bu maddelerden emin olmadığın varsa özet mesajına da ekle — gizleme, dürüst yaz.

---

## TAMAMLANMA KRİTERİ

Kartlar tek bir `RecordCard` component'inden geliyor (5 kez kopyalanmış HTML **değil**), checkbox çalışıyor, kod GitHub'a push edilmiş.

## YAPAY ZEKA İPUÇLARI

- "React'te props ve state farkını bir yeni başlayana anlat"
- "Bu component'i incele, iyileştirme öner: `<kodun>`"
- "5 tane gerçekçi Türkçe BT talebi başlığı üret" — veri üretimi için ideal

## TAKILIRSAN

- `Objects are not valid as a React child` → JSX içinde nesne basmaya çalışıyorsun, alanını bas
- `Each child in a list should have a unique key` → `map` içinde `key` yok
- TypeScript kırmızı çiziyor → hata metnini oku, genelde tam olarak neyin eksik olduğunu söyler
