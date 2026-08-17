# Gün 07 — Pazartesi, 17.08.2026
## Detay sayfası

**Günün hedefi:** Listede bir satıra tıklayınca o talebin detay sayfası açılacak; TakeoffUI `Tabs` ile sekmeleri olacak; geri dönünce filtreler kaybolmayacak.

---

## ÖĞREN (09:15 – 11:30)

### 1. URL parametresi ve useParams — ~40 dakika

Video: **React Router Dom V6 - useParams Hook kullanımı**
https://www.youtube.com/watch?v=UONfFT-4aC4

```tsx
// Route: <Route path="talepler/:id" element={<TalepDetayPage />} />

function TalepDetayPage() {
  const { id } = useParams<{ id: string }>();
  const talep = btthKayitlari.find((k) => k.id === id);

  if (!talep) return <KayitBulunamadi id={id} />;
  return <div>{talep.baslik}</div>;
}
```

**Kritik nokta:** `id` her zaman `string | undefined`. Kullanıcı adres çubuğuna ne yazarsa yazar. `find` sonucu `undefined` olabilir — bunu kontrol etmeden `talep.baslik` yazarsan uygulama çöker. TypeScript zaten uyarır, uyarıyı ciddiye al.

### 2. TypeScript'te undefined ile başa çıkma — ~30 dakika

Video: **Javascript Optional Chaining (?.) ve Nullish Coalescing (??) operatörleri**
https://www.youtube.com/watch?v=gWBG3ZL3-1g

- `?.` optional chaining
- `??` nullish coalescing
- Type narrowing: `if (!talep) return ...` sonrası TypeScript `talep`in dolu olduğunu bilir

### 3. TakeoffUI Tabs component'i — ~30 dakika

`node_modules/@takeoff-ui/react-spar/dist/index.d.ts` içinde `TabsProps`, `TabsTriggerProps` tanımlarına bak. `Tabs`, dünkü `Select` gibi compound bir component: `Tabs`/`Tabs.List`/`Tabs.Trigger`/`Tabs.Content`.

```tsx
import { Tabs } from "@takeoff-ui/react-spar";

<Tabs value={sekme} onValueChange={setSekme}>
  <Tabs.List>
    <Tabs.Trigger value="detay">Detay</Tabs.Trigger>
    <Tabs.Trigger value="gecmis">Geçmiş</Tabs.Trigger>
    <Tabs.Trigger value="ekler">Ekler</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Content value="detay">...</Tabs.Content>
  <Tabs.Content value="gecmis">...</Tabs.Content>
  <Tabs.Content value="ekler">...</Tabs.Content>
</Tabs>
```

`value`/`onValueChange` — `Select`teki gibi controlled, doğrudan `string` veriyor (native event değil). Sekme durumunu nerede tutmalı: `useState` mi, URL mi? URL'de tutarsan link ile belirli sekmeye gidilebilir — daha iyi, bugün onu yapacaksın.

### 4. Geri dönüş ve state korunması — ~20 dakika

Kullanıcı listede filtre uygulayıp 3. sayfaya gitti, bir kayda tıkladı, geri döndü. Filtreler durmalı.

Gün 06'da filtreleri URL'e koyduğun için bu **kendiliğinden çalışıyor** — tarayıcının geri tuşu önceki URL'e döner, o URL filtreleri içerir. Geçen haftaki kararın bugün karşılığını veriyor. Bunu fark et.

`useNavigate()` ile `navigate(-1)` ve `<Link to="/talepler">` farkını öğren.

---

## UYGULA (11:30 – 17:00)

### Adım 0 — Branch aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout -b feat/detay-sayfasi
npm run dev
```

### Adım 1 — Route ekle

```tsx
<Route path="talepler" element={<TaleplerPage userName="Selim" />} />
<Route path="talepler/:id" element={<TalepDetayPage />} />
```

### Adım 2 — Satıra tıklama

**Kontrol edildi:** `TableProps`'ta `onRowClick` yok — satıra tıklama Table'ın native özelliği değil. Tek yol: bir sütunun `cell`'ini `<Link>` yapmak. Dünkü "Talep No" sütununu güncelle:

```tsx
import { Link } from "react-router-dom";

{
  id: "id",
  header: "Talep No",
  accessor: "id",
  cell: (ctx) => <Link to={`/talepler/${ctx.row.original.id}`}>{ctx.row.original.id}</Link>,
  sortable: true,
}
```

> Erişilebilirlik notu: satırın tamamını tıklanabilir yapmaya çalışma (Table böyle bir prop sunmuyor zaten). Id sütununu link yapmak hem basit hem klavyeyle erişilebilir — `Tab` ile odaklanılabilir, `Enter` ile gidilebilir, native `<a>` davranışı.

### Adım 3 — Detay sayfası üst kısmı

```
← Taleplere dön

BTTH-2026-0001                          [Düzenle]
Yeni kullanıcı hesabı açılması
[Yeni] [Orta öncelik]
```

`[Düzenle]` butonu `Button` component'i (`variant="secondary"`), rozetler dünkü `StatusBadge`/`PriorityChip`.

Altında bir özet kartı — `Card` component'i ile, iki sütunlu alan/değer listesi:

| | |
|---|---|
| Talep Eden | Ayşe Yıldız |
| Birim | İnsan Kaynakları |
| Atanan | — (boşsa tire) |
| Oluşturma | 03.08.2026 |
| Hedef Tarih | 15.08.2026 |

`null` alanlar için "—" bas, boş bırakma. Boş alan hata gibi görünür.

### Adım 4 — Sekmeler

Üç sekme, `Tabs` ile (bkz. ÖĞREN 3):

- **Detay** — `aciklama` metni tam olarak
- **Geçmiş** — durum değişikliği zaman çizelgesi (mock)
- **Ekler** — dosya listesi (mock)

Tiplere ekle:

```ts
export type GecmisKaydi = {
  tarih: string;      // "2026-08-05T14:30:00"
  kullanici: string;
  islem: string;      // "Durum 'Yeni' → 'İncelemede' olarak değiştirildi"
};

export type Ek = {
  ad: string;         // "ekran-goruntusu.png"
  boyutKb: number;
  yuklemeTarihi: string;
};
```

`Btth` tipine `gecmis: GecmisKaydi[]` ve `ekler: Ek[]` ekle, mock JSON'lara birkaç kayıt için doldur. **Hepsine doldurma** — bazıları boş kalsın ki boş durum ekranını da test edebilesin.

Sekme bilgisini URL'e koy: `/talepler/BTTH-2026-0001?sekme=gecmis`. `Tabs`'ın `value`/`onValueChange`'ini `useSearchParams`'a bağla — dünkü `Select` filtrelerinde yaptığın URL senkronizasyonuyla aynı desen.

### Adım 5 — Bulunamadı durumu

`/talepler/OLMAYAN-ID` adresine gidince:

```
Kayıt bulunamadı
"OLMAYAN-ID" numaralı talep sistemde yok.
[Taleplere dön]
```

Uygulama **çökmemeli**, beyaz ekran gelmemeli.

### Adım 6 — Sonraki/önceki kayıt (vakit kalırsa)

Detayda "← Önceki / Sonraki →" butonları (`Button`, `appearance="text"`). Küçük ama demoda etkileyici bir detay.

### Adım 7 — Commit, push, PR

```powershell
git add .
git commit -m "feat: add BTTH detail page with tabs and not-found handling"
git push -u origin feat/detay-sayfasi
```

PR aç, diff'ini oku, merge et, `main`'e dön.

---

## GÖSTER (17:00 – 17:20)

- [ ] Filtre uygula → 2. sayfaya git → bir kayda tıkla → geri dön → **filtreler ve sayfa duruyor**
- [ ] Sekmeler arasında gez
- [ ] `?sekme=ekler` içeren URL'i doğrudan aç, o sekme açık gelsin
- [ ] Geçmişi/eki olmayan bir kaydı aç, boş durumu göster
- [ ] Adres çubuğuna saçma bir id yaz → bulunamadı ekranı
- [ ] "Geri dönünce filtrelerin durması için ne yapmam gerekti?" sorusunu cevapla (cevap: geçen hafta URL'e taşımak — bugün ekstra iş yapmadın)
- [ ] "Table'da neden satıra tıklama özelliği yok, id sütununu link yapmak zorunda kaldım" sorusunu kendi cümlenle anlat

---

## TAMAMLANMA KRİTERİ

Liste → detay → geri akışı sorunsuz, sekmeler `Tabs` component'inden geliyor, geçersiz id'de uygulama çökmüyor, iş merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- "`find` sonucu undefined olabilir, TypeScript'te bunu nasıl doğru ele alırım?"
- "Bu detay sayfasını daha küçük component'lere nasıl bölerim?"
- Mock geçmiş kaydı üretmek için kullan
- `Tabs`'ın compound API'sinin **kesin** iç yapısını AI'a sorma — `.d.ts` dosyasına bak, gerekirse küçük bir dosyada deneyip `tsc --noEmit` ile doğrula

## TAKILIRSAN

- `Cannot read property 'baslik' of undefined` → kayıt bulunamadı kontrolünü atlamışsın
- Sekme değişince sayfa en üste zıplıyor → normal, öncelikli değil
- Geri tuşu detaydan listeye değil, uygulamadan çıkıyor → `navigate(-1)` ile `<Link>` farkını gözden geçir
- `Tabs.List`/`Tabs.Trigger` bulunamıyor → `Tabs`'ı tek başına kullanmışsın, alt-component'ler olmadan çalışmaz
- Satıra tıklama çalışmıyor, `onRowClick` prop'u tanınmıyor → o prop hiç yok, id sütununu `Link` yapman gerekiyor (Adım 2)
