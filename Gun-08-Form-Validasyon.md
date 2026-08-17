# Gün 08 — Salı, 18.08.2026
## Yeni kayıt formu + doğrulama (validasyon)

**Günün hedefi:** "Yeni Talep" formu, TakeoffUI `Dialog` içinde açılacak; eksik alanla gönderilince düzgün hata mesajları çıkacak; kaydedilen talep listenin başında görünecek.

---

## ÖĞREN (09:15 – 11:30)

### 1. Kontrollü input (controlled input) — ~30 dakika

Video: **React Input Event: The Foundation of Form Management**
https://www.youtube.com/watch?v=6STIyuePlzs

```tsx
const [baslik, setBaslik] = useState("");
<input value={baslik} onChange={(e) => setBaslik(e.target.value)} />
```

Input'un değeri React state'inden gelir; kullanıcı yazınca state güncellenir, state güncellenince input yeniden çizilir. Tek doğruluk kaynağı React'tir.

`value` verip `onChange` vermezsen input **yazılamaz hale gelir** — klasik yeni başlayan hatası.

### 2. react-hook-form — ~50 dakika

Video: **React ile Modern Web Geliştirme | Bölüm 9 - React Forms & React Hook Form Kullanımı**
https://www.youtube.com/watch?v=Wm3J5flOWCI

10 alanlı bir formda 10 tane `useState` yazmak ve her birine validasyon eklemek dayanılmaz olur. `react-hook-form` bunu çözer.

```tsx
const { register, handleSubmit, formState: { errors }, reset } = useForm<FormDegerleri>();

<form onSubmit={handleSubmit(kaydet)}>
  <input {...register("baslik", {
    required: "Başlık zorunludur",
    minLength: { value: 5, message: "Başlık en az 5 karakter olmalı" },
  })} />
  {errors.baslik && <span>{errors.baslik.message}</span>}
</form>
```

Öğren: `register`, `handleSubmit`, `formState.errors`, `reset`, ve **`Controller`**.

**Önemli ayrım — bugün ikisini de kullanacaksın:**
- `register` native `<input>` elementleriyle direkt çalışır. TakeoffUI'nin `Input.Field`'ı da native `<input>` render ettiği için `register` onunla da çalışır.
- `Select` ve `Checkbox` native değil — `onChange`'leri event değil doğrudan değer veriyor (gün 04/06'da öğrendiğin). `register` bunlarla **çalışmaz**, `Controller` gerekiyor.

### 3. TakeoffUI Dialog — ~20 dakika

`node_modules/@takeoff-ui/react-spar/dist/index.d.ts` içinde `DialogProps` tanımına bak. Compound yapı, `Select`/`Tabs` gibi:

```tsx
import { Dialog, Button } from "@takeoff-ui/react-spar";

<Dialog open={acik} onOpenChange={setAcik}>
  <Dialog.Trigger as={Button} variant="primary">Yeni Talep</Dialog.Trigger>
  <Dialog.Overlay />
  <Dialog.Panel>
    <Dialog.Header>
      <Dialog.Title>Yeni Talep</Dialog.Title>
    </Dialog.Header>
    <Dialog.Body>
      {/* form buraya */}
    </Dialog.Body>
    <Dialog.Footer>
      <Dialog.Close><Button appearance="text">İptal</Button></Dialog.Close>
      <Button type="submit" variant="primary">Kaydet</Button>
    </Dialog.Footer>
  </Dialog.Panel>
</Dialog>
```

`open`/`onOpenChange` — controlled, `Select`teki `value`/`onChange` deseniyle aynı aile. `DialogProps`'ta not düşülmüş: "State-only — renders no DOM" — yani `Dialog`'un kendisi görünmez, `Panel`/`Overlay` gerçek DOM'u oluşturur.

### 4. Validasyon tasarımı — ~15 dakika

İyi hata mesajı kuralları:
- Alanın **yanında** çıkar, sayfanın tepesinde değil — `Field.ErrorMessage` bunun için var
- Ne yapılacağını söyler: "Başlık en az 5 karakter olmalı" iyi, "Geçersiz değer" kötü
- Kullanıcı alandan çıkınca veya gönderince çıkar, her tuşta değil
- Hatalı alan görsel olarak da işaretlenir — `Field`'ın `invalid` prop'u bunu yapıyor: `<Field invalid={!!errors.baslik}>`

### 5. Neden modal? — ~5 dakika

Modal: kısa formlar, kullanıcı bağlamı kaybetmez. Ayrı sayfa: uzun formlar, URL'i paylaşılabilir. Bizim form orta boy — **Dialog seç.** Kararını not dosyana yaz.

---

## UYGULA (11:30 – 17:00)

### Adım 0 — Projeyi aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout -b feat/talep-formu
npm install react-hook-form
npm run dev
```

### Adım 1 — Geçici veri deposu

Şu ana kadar veri `import` edilen sabit JSON'du — değiştirilemez. Yeni kayıt ekleyebilmek için hafızada tutulan bir depo lazım.

`src/store/kayitlar.ts`:

```ts
import { useState } from "react";
import { btthKayitlari } from "../mock";
import type { Btth } from "../types";

// Geçici: state App seviyesinde tutulur. Yarın Context'e taşıyacağız.
export function useBtthDeposu() {
  const [kayitlar, setKayitlar] = useState<Btth[]>(btthKayitlari);

  function ekle(yeni: Btth) {
    setKayitlar((oncekiler) => [yeni, ...oncekiler]);
  }

  return { kayitlar, ekle };
}
```

> `setKayitlar((oncekiler) => ...)` biçimini kullan. Fonksiyon biçimi her zaman en güncel değeri görür.

**Uyarı:** Sayfa yenilenince eklediğin kayıt gider. Bu normal — kalıcılık 3. haftada backend ile gelecek. Demoda bunu söyle.

### Adım 2 — Form alanları

| Alan | Tip | Kural |
|---|---|---|
| Başlık | `Input.Field` | Zorunlu, 5–120 karakter, `register` |
| Açıklama | `Input.Field` (çok satırlı, veya native `<textarea>`) | Zorunlu, en az 10 karakter, `register` |
| Talep Eden | `Input.Field` | Zorunlu, `register` |
| Birim | `Select` | Zorunlu, sabit liste, **`Controller`** |
| Öncelik | `Select` | Zorunlu, varsayılan "Orta", **`Controller`** |
| Hedef Tarih | native `<input type="date">` | Opsiyonel, **bugünden önce olamaz**, `register` |

`durum` alanı formda **yok** — yeni kayıt her zaman `"Yeni"` olarak açılır. Kullanıcıya sorulmaz. Bu tür iş kuralları formda değil kodda durur.

### Adım 3 — Dialog ve form iskeleti

Gün 05'te koyduğun (çalışmayan) "Yeni Talep" butonunu `Dialog.Trigger`'ın içine taşı (bkz. ÖĞREN 3).

```tsx
const { register, control, handleSubmit, formState: { errors }, reset } = useForm<FormDegerleri>({
  defaultValues: { oncelik: "Orta" },
});
```

Metin alanı örneği (`register`, doğrudan):

```tsx
<Field invalid={!!errors.baslik}>
  <Field.Label>Başlık</Field.Label>
  <Input>
    <Input.Field {...register("baslik", {
      required: "Başlık zorunludur",
      minLength: { value: 5, message: "Başlık en az 5 karakter olmalı" },
      maxLength: { value: 120, message: "Başlık en fazla 120 karakter olabilir" },
    })} />
  </Input>
  {errors.baslik && <Field.ErrorMessage>{errors.baslik.message}</Field.ErrorMessage>}
</Field>
```

Select alanı örneği (`Controller`, zorunlu):

```tsx
<Field invalid={!!errors.oncelik}>
  <Field.Label>Öncelik</Field.Label>
  <Controller
    name="oncelik"
    control={control}
    rules={{ required: "Öncelik seçmelisin" }}
    render={({ field }) => (
      <Select value={field.value} onChange={field.onChange}>
        <Select.Trigger placeholder="Öncelik seç" />
        <Select.Content>
          <Select.Item value="Düşük">Düşük</Select.Item>
          <Select.Item value="Orta">Orta</Select.Item>
          <Select.Item value="Yüksek">Yüksek</Select.Item>
          <Select.Item value="Kritik">Kritik</Select.Item>
        </Select.Content>
      </Select>
    )}
  />
  {errors.oncelik && <Field.ErrorMessage>{errors.oncelik.message}</Field.ErrorMessage>}
</Field>
```

Birim için aynı desen, sabit birim listesiyle.

Hedef tarih için `register` + native `<input type="date">`, `validate` ile "bugünden önce olamaz" kuralı:

```tsx
<input type="date" {...register("hedefTarih", {
  validate: (v) => !v || v >= new Date().toISOString().slice(0, 10) || "Hedef tarih geçmişte olamaz",
})} />
```

### Adım 4 — Kaydetme

```ts
function kaydet(degerler: FormDegerleri) {
  const yeni: Btth = {
    ...degerler,
    id: yeniIdUret(kayitlar),          // "BTTH-2026-0031"
    durum: "Yeni",
    atanan: null,
    olusturmaTarihi: new Date().toISOString().slice(0, 10),
    gecmis: [{
      tarih: new Date().toISOString(),
      kullanici: "Selim Öztürk",
      islem: "Talep oluşturuldu",
    }],
    ekler: [],
  };
  ekle(yeni);
  reset();
  setAcik(false);
}
```

`yeniIdUret` fonksiyonunu yaz: mevcut en büyük numarayı bul, bir artır, `BTTH-2026-0031` formatında döndür. `padStart(4, "0")` işine yarar.

> Dikkat: `Btth` tipini gün 07'de iki farklı dosyada (`types/btth.ts`, `types/index.ts`) tanımlamıştın. Bu formu hangi `Btth`'ye göre yazacağını netleştir — ideal olanı bu fırsatı kullanıp `types/btth.ts`'i silip her yerin `types/index.ts`'i kullanmasını sağlamak. Bugün buna vaktin yoksa en azından hangi tipi kullandığını bilerek seç, karıştırma.

### Adım 5 — Başarı bildirimi (basit tut)

TakeoffUI'nin `Toaster`/`createToaster` sistemi `ToasterController` kurulumu gerektiren, birden fazla parçalı bir API — bugün buna vakit harcama. Basit bir alternatif: kaydettikten sonra kısa süreli bir `Alert` component'i göster (2-3 saniye sonra `setTimeout` ile kapat), ya da sadece Dialog kapanıp yeni kaydın listenin başında belirmesini "başarı sinyali" olarak yeterli say. Vaktin kalırsa dokümanda `Toaster` kurulumuna bak.

### Adım 6 — Düzenleme (vakit kalırsa)

Detay sayfasındaki "Düzenle" butonu aynı formu dolu olarak açsın. `useForm`'un `defaultValues` özelliğini kullan.

Aynı component'i hem yeni hem düzenleme için kullanabilirsin — bir tasarım kararı, denemeye değer.

### Adım 7 — Commit, push, PR

```powershell
git add .
git commit -m "feat: add create request form with validation"
git push -u origin feat/talep-formu
```

PR aç, diff'ini oku, merge et, `main`'e dön.

---

## GÖSTER (17:00 – 17:20)

- [ ] Boş formu gönder → tüm hata mesajları alanların yanında çıksın
- [ ] Başlığa 3 karakter yaz → uzunluk hatası
- [ ] Hedef tarihe dünü seç → tarih hatası
- [ ] Formu doğru doldur → Dialog kapansın, kayıt **listenin başında** görünsün
- [ ] Yeni kayda tıkla → detay sayfası açılsın, geçmişte "Talep oluşturuldu" satırı olsun
- [ ] Sayfayı yenile → kaydın gittiğini göster ve **neden** gittiğini açıkla
- [ ] "durum alanını neden forma koymadım?" sorusunu cevapla
- [ ] "Select alanında neden `register` değil `Controller` kullandım?" sorusunu kendi cümlenle anlat

---

## TAMAMLANMA KRİTERİ

Geçersiz form gönderilemiyor, geçerli form kayıt oluşturuyor, oluşan kayıt liste ve detayda tutarlı görünüyor, iş merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- "react-hook-form'da `register` ile `Controller` ne zaman hangisi kullanılır, örnekle anlat"
- "Bu validasyon kurallarını incele, atladığım durum var mı?"
- "Bu form component'i 200 satır oldu, nasıl bölerim?"
- `Dialog`/`Field`'ın **kesin** compound yapısını AI'a sorma — `.d.ts`'e bak, küçük bir dosyada deneyip `tsc --noEmit` ile doğrula

## TAKILIRSAN

- Input'a yazamıyorum → `Input.Field`'a `register` uygulamayı unutmuşsun, ya da `Input` (dış kapsayıcı) içine değil `Input.Field`'a yazman gerekiyor
- Select `register` ile çalışmıyor, tip hatası veriyor → `Controller` kullanman gerekiyor, `register` native input dışında çalışmaz
- Modal kapanınca eski değerler duruyor → `reset()` çağırmayı unutmuşsun
- Kayıt ekleniyor ama liste güncellenmiyor → diziyi mutasyona uğratmışsın (`push`), yeni dizi üret
- `Dialog.Trigger` içine `<Button>` koyarsan iki iç içe `<button>` oluşur (geçersiz HTML) → `<Dialog.Trigger><Button>...</Button></Dialog.Trigger>` yazma, `<Dialog.Trigger as={Button} variant="primary">Yeni Talep</Dialog.Trigger>` yaz — `Trigger` kendi `<button>`'ı yerine `Button`'ı render etsin (Adım 3'teki gibi)
