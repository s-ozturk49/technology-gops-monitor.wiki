# Gün 04 — Çarşamba, 12.08.2026
## Sayfa yönlendirme (routing) + mock veri

**Günün hedefi:** Tarayıcının adres çubuğu gerçek çalışacak (`/talepler`, `/zafiyetler`, `/problemler`), ve elinde 3 modülün de ~25'er kayıtlık gerçekçi sahte verisi olacak.

---

## ÖĞREN (09:15 – 12:00)

### 1. react-router — ~1 saat

Video: **React Router Dom Kullanımı | Routes | Route | Link | useNavigate | useParams**
https://www.youtube.com/watch?v=j09id1bSVOw

**Neden gerekli?** Dünkü `useState` çözümünde adres çubuğu değişmiyordu: sayfayı yenileyince başa dönüyordun, link paylaşamıyordun, geri tuşu çalışmıyordu. Router bunları çözer.

Öğrenmen gerekenler:
- `BrowserRouter`, `Routes`, `Route`, `Link` / `NavLink`
- **İç içe route (nested routes)** ve `<Outlet />` — layout'u tek yerde tutmak için
- URL parametresi: `/talepler/:id` ve `useParams()`
- Programatik yönlendirme: `useNavigate()`
- 404 route'u: `<Route path="*" element={<NotFound />} />`

### 2. Git branch kullanımı — ~30 dakika

Video: **Git Branch ve Merge Nedir? | Git İle Projeyi Dallara Ayırma ve Birleştirme!**
https://www.youtube.com/watch?v=ZJRDNBC72O0

Şu ana kadar hep `main` üzerinde çalıştın. Bugünden itibaren her özelliği kendi branch'inde yapmayı deneyeceksin:

```powershell
git checkout -b feat/routing        # yeni branch aç ve geç
# ... çalış, commit at ...
git push -u origin feat/routing     # branch'i GitHub'a yolla
```

Sonra GitHub'da **Pull Request** aç, kendi kendine incele, merge et.

**Neden?** Gerçek ekiplerde kimse doğrudan `main`'e push etmez. Alışkanlık kazan. Ayrıca bir şey bozulursa `main` temiz kalır.

### 3. Veri modelleri — ~30 dakika

Aşağıdaki 3 modelin alanlarını oku ve anla. **Ekibe sor:** gerçek sistemde bu alanlar böyle mi, eksik/fazla var mı? Cevaba göre düzelt.

---

## ÖĞLE ARASI (12:00 – 13:00)

---

## UYGULA (13:00 – 17:00)

### Adım 0 — Projeyi aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
git checkout -b feat/routing-ve-mock-veri
npm run dev
```

### Adım 1 — Router kur

```powershell
npm install react-router-dom
```

`src/main.tsx` içinde `<BrowserRouter>` ile uygulamayı sar (`TakeoffSparProvider`'ın içinde veya dışında olması fark etmez, ikisi de her sayfada gerekli).

`src/App.tsx`:

```tsx
import { Routes, Route, Navigate } from "react-router-dom";
import { AppLayout } from "./layouts/AppLayout";
import { TaleplerPage } from "./pages/TaleplerPage";
import { ZafiyetlerPage } from "./pages/ZafiyetlerPage";
import { ProblemlerPage } from "./pages/ProblemlerPage";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<AppLayout />}>
        <Route index element={<Navigate to="/talepler" replace />} />
        <Route path="talepler" element={<TaleplerPage userName="Selim" />} />
        <Route path="zafiyetler" element={<ZafiyetlerPage />} />
        <Route path="problemler" element={<ProblemlerPage />} />
        <Route path="*" element={<NotFoundPage />} />
      </Route>
    </Routes>
  );
}
```

### Adım 1a — AppLayout'u routing'e uyarlarken TakeoffUI kullan

Dünkü `AppLayout`'ta `aktifSayfa`/`onSelectPage` prop'ları vardı — bunlar artık gerek yok, react-router hangi sayfanın aktif olduğunu kendisi biliyor. Bugün iki şeyi aynı anda yapacaksın: routing'e geçirmek **ve** menü butonlarını gerçek TakeoffUI component'ine taşımak.

**Önemli düzeltme:** Dün "TakeoffUI'de sidebar/layout component'i var mı, dokümanda baktın mı?" diye sorulmuştu. Cevap: **kütüphanede sidebar/nav component'i yok** — `Card`, `Badge`, `Button`, `Input` gibi atomik parçalar var ama sayfa iskeleti component'i yok. Yani dünkü `<aside>`/`<header>` div'lerini elle yazman doğruydu, kalabilir. Bugün değişecek olan sadece **içindeki menü butonları** — onlar gerçek `Button` component'i olacak.

`{children}` yerine `<Outlet />` koy:

```tsx
import { Outlet, NavLink } from "react-router-dom";
import { Button, Divider } from "@takeoff-ui/react-spar";

export function AppLayout() {
  return (
    <div style={{ display: 'flex', minHeight: '100vh', backgroundColor: '#f8fafc' }}>
      <aside style={{ width: '240px', backgroundColor: '#ffffff', borderRight: '1px solid #e2e8f0', padding: '24px 16px' }}>
        <div style={{ fontWeight: 700, fontSize: '18px', marginBottom: '24px' }}>BTTH Portal</div>
        <Divider />
        <nav style={{ display: 'flex', flexDirection: 'column', gap: '8px', marginTop: '16px' }}>
          <Button as={NavLink} to="/talepler" variant="neutral" appearance="text" style={{ justifyContent: 'flex-start' }}>
            Talepler (BTTH)
          </Button>
          <Button as={NavLink} to="/zafiyetler" variant="neutral" appearance="text" style={{ justifyContent: 'flex-start' }}>
            Zafiyetler (BGVL)
          </Button>
          <Button as={NavLink} to="/problemler" variant="neutral" appearance="text" style={{ justifyContent: 'flex-start' }}>
            Problemler (PR)
          </Button>
        </nav>
      </aside>
      <div style={{ flex: 1, display: 'flex', flexDirection: 'column' }}>
        <header style={{ height: '64px', backgroundColor: '#ffffff', borderBottom: '1px solid #e2e8f0', display: 'flex', alignItems: 'center', padding: '0 24px' }}>
          BTTH Portal
        </header>
        <main style={{ flex: 1, padding: '24px' }}>
          <Outlet />
        </main>
      </div>
    </div>
  );
}
```

**`as={NavLink}` nasıl çalışıyor?** `Button`, "polymorphic component" deseniyle yazılmış — `as` prop'u ile hangi elementin/component'in render edileceğini değiştirebilirsin. `as={NavLink}` verince `Button` kendi görünümünü (renk, padding, hover) korur ama arkada gerçek bir `<a href>` üretir; `to` prop'unu da doğrudan kabul eder çünkü TypeScript `as` ile verdiğin component'in prop'larını otomatik ekliyor. Bu deseni `node_modules/@takeoff-ui/react-spar/dist/index.d.ts` içinde `ButtonProps<T extends ElementType = 'button'>` tanımında görebilirsin.

**Aktif sayfa rengi için:** `NavLink`'in kendi render-prop'unu kullan, `isActive` bilgisini `Button`'a değişken olarak geçir:

```tsx
<NavLink to="/talepler">
  {({ isActive }) => (
    <Button variant={isActive ? "primary" : "neutral"} appearance={isActive ? "filled" : "text"} style={{ width: "100%", justifyContent: "flex-start" }}>
      Talepler (BTTH)
    </Button>
  )}
</NavLink>
```

Bu biçimde `as` yerine `NavLink`'i dışarıda tutup içine `Button` koyuyorsun — `isActive` bilgisine ulaşman gerektiği için render-prop şart. İkisi de geçerli, ikinciyi tercih et çünkü aktif sayfa rengi görsel olarak önemli.

**Test et:** Adres çubuğuna elle `/zafiyetler` yaz → o sayfa açılmalı. Sayfayı yenile → aynı sayfada kalmalı. Geri tuşu → önceki sayfaya dönmeli. Sidebar'da aktif sayfanın rengi farklı olmalı.

### Adım 2 — Üç modülün tiplerini yaz

`src/types/index.ts`:

```ts
export type Oncelik = "Düşük" | "Orta" | "Yüksek" | "Kritik";

// ---- BTTH — Yeni Talep ----
export type BtthDurum =
  | "Yeni" | "İncelemede" | "Onay Bekliyor" | "Tamamlandı" | "Reddedildi";

export type Btth = {
  id: string;              // "BTTH-2026-0001"
  baslik: string;
  aciklama: string;
  talepEden: string;
  birim: string;
  oncelik: Oncelik;
  durum: BtthDurum;
  atanan: string | null;
  olusturmaTarihi: string; // "2026-08-03"
  hedefTarih: string | null;
};

// ---- BGVL — Zafiyet ----
export type Kritiklik = "Kritik" | "Yüksek" | "Orta" | "Düşük";
export type BgvlDurum = "Açık" | "Doğrulandı" | "Yanlış Pozitif" | "Kapandı";
export type BgvlKaynak = "Tarama" | "Pentest" | "Bildirim";

export type Bgvl = {
  id: string;              // "BGVL-2026-0001"
  baslik: string;
  aciklama: string;
  cve: string | null;      // "CVE-2026-1234"
  cvssSkoru: number;       // 0.0 - 10.0
  kritiklik: Kritiklik;
  etkilenenVarlik: string; // "web-sunucu-03"
  kaynak: BgvlKaynak;
  durum: BgvlDurum;
  tespitTarihi: string;
  slaTarihi: string;
  sorumlu: string | null;
};

// ---- PR — Problem ----
export type PrDurum = "Yeni" | "Kök Neden Analizi" | "Kalıcı Çözüm" | "Kapandı";

export type Problem = {
  id: string;              // "PR-2026-0001"
  baslik: string;
  aciklama: string;
  kokNeden: string | null;
  geciciCozum: string | null;
  etki: string;
  oncelik: Oncelik;
  durum: PrDurum;
  iliskiliKayitlar: string[]; // ["BTTH-2026-0004", "BGVL-2026-0002"]
  sorumlu: string | null;
  olusturmaTarihi: string;
  kapanisTarihi: string | null;
};
```

### Adım 3 — Mock veriyi üret

`src/mock/btth.json`, `src/mock/bgvl.json`, `src/mock/pr.json` — her birinde **25–30 kayıt.**

Yapay zekanın tam işi. Örnek prompt:

> Aşağıdaki TypeScript tipine uygun 30 elemanlı bir JSON dizisi üret. Türkçe, gerçekçi bir kurumsal BT ortamına ait olsun ama tamamen hayali olsun. id'ler BTTH-2026-0001'den başlayarak artsın. Durumlar ve öncelikler dengeli dağılsın. Tarihler 2026-06-01 ile 2026-08-07 arasında olsun. Sadece JSON döndür.
> `<tipi yapıştır>`

**Önemli:** Veri tamamen uydurma olacak. Gerçek personel adı, gerçek sunucu adı, gerçek IP, gerçek zafiyet kaydı kullanma. Repo private olsa bile.

**Sonra mutlaka elle kontrol et:**
- [ ] `durum: "Tamamlandı"` olan kaydın `atanan` alanı boş kalmamış
- [ ] `hedefTarih` her zaman `olusturmaTarihi`nden sonra
- [ ] BGVL'de `cvssSkoru` ile `kritiklik` uyumlu (9.1 → Kritik olmalı, Düşük değil)
- [ ] PR'daki `iliskiliKayitlar` gerçekten var olan id'lere işaret ediyor
- [ ] Aynı başlık 5 kez tekrar etmiyor

Bu kontrol önemli: tutarsız veriyle demo yaparken göze batar.

### Adım 4 — Veriyi tipli şekilde import et

`src/mock/index.ts`:

```ts
import btthJson from "./btth.json";
import bgvlJson from "./bgvl.json";
import prJson from "./pr.json";
import type { Btth, Bgvl, Problem } from "../types";

export const btthKayitlari = btthJson as Btth[];
export const bgvlKayitlari = bgvlJson as Bgvl[];
export const prKayitlari = prJson as Problem[];
```

`tsconfig.json` içinde `"resolveJsonModule": true` gerekebilir.

### Adım 5 — Ham gösterim + checkbox'ı TakeoffUI'ye taşı

`ZafiyetlerPage` ve `ProblemlerPage`'de şimdilik kayıt sayısını bas. Yarın gerçek tabloyu yapacağız.

```tsx
<p>Toplam {bgvlKayitlari.length} zafiyet</p>
```

`TaleplerPage`'deki "Sadece açık talepler" checkbox'ı hâlâ native `<input type="checkbox">`. Bugün TakeoffUI'nin `Checkbox` component'ine taşı:

```tsx
import { Checkbox } from "@takeoff-ui/react-spar";

<Checkbox checked={sadeceAciklar} onChange={(checked) => setSadeceAciklar(checked === true)} />
```

**Dikkat:** Bu component'in `onChange`'i native input'tan farklı çalışır — event objesi değil, doğrudan yeni `checked` değerini (`boolean | "indeterminate"`) verir. `e.target.checked` yazmaya çalışırsan TypeScript hata verir; bu farkı fark etmek bugünün küçük ama gerçek bir öğrenimi — her component kütüphanesi native HTML API'sini birebir taklit etmez, önce tipe bak.

### Adım 6 — Commit, push, Pull Request

```powershell
git add .
git commit -m "feat: add routing and mock data for all three modules"
git push -u origin feat/routing-ve-mock-veri
```

GitHub'a git → "Compare & pull request" butonu çıkacak → PR aç → başlık ve kısa açıklama yaz → **"Files changed" sekmesinde kendi diff'ini oku** → merge et.

Sonra yerelde:

```powershell
git checkout main
git pull
```

Kendi PR'ını okumak faydalı bir alışkanlık: yazarken gözden kaçan şeyleri diff'te görürsün.

---

## GÜNÜN SONU — TEAMS ÖZETİ (17:00 – 17:20)

Bugün de ekrandan gösterim yok. Teams'den yazılı bir günlük özet at.

Özette olması gerekenler:

- Bugün ne yaptın — kısa madde madde (routing, 3 modülün tipleri, mock veri, sidebar butonları ve checkbox'ın TakeoffUI'ye taşınması)
- Kaç commit attığın, PR açıp merge ettin mi
- Takıldığın / zorlandığın nokta oldu mu, nasıl çözdün
- Yarın için hazır mısın, açık bir engel var mı

Önce kendine bu soruları sorup cevapla:

- [ ] Adres çubuğuna elle URL yazınca doğru sayfa açılıyor mu?
- [ ] Sayfayı yenileyince aynı yerde kalıyor mu? Geri/ileri tuşları çalışıyor mu?
- [ ] Olmayan bir adrese gidince 404 sayfası çıkıyor mu?
- [ ] Sidebar'daki aktif sayfa butonu renk olarak farklı görünüyor mu?
- [ ] Mock verinden 2 kaydı aç, tutarlı olduklarını kendine anlat
- [ ] "Router olmasaydı hangi 3 şey çalışmazdı?" sorusunu cevapla
- [ ] "`as={NavLink}` ne işe yarıyor?" sorusunu kendi cümlenle anlat
- [ ] PR'ını GitHub'da açtın ve merge ettin mi?

Bu maddelerden emin olmadığın varsa özet mesajına da ekle — gizleme, dürüst yaz.

---

## TAMAMLANMA KRİTERİ

3 route + 404 çalışıyor, 3 JSON dosyası tipli olarak import ediliyor, TypeScript hata vermiyor, sidebar butonları ve checkbox TakeoffUI component'lerinden geliyor, iş bir PR ile `main`'e merge edilmiş.

## YAPAY ZEKA İPUÇLARI

- Mock veri üretimi — tam yerinde kullanım
- "react-router'da nested route ve Outlet'i örnekle anlat"
- "Bu JSON dosyasını şu tipe göre kontrol et, tutarsız kayıtları listele" — kontrol için de kullan
- "Polymorphic component `as` prop deseni ne işe yarar, örnekle anlat" — genel React kavramı, AI burada güvenilir
- TakeoffUI'nin **kesin prop isimlerini** AI'a sorma, uydurabilir. `node_modules/@takeoff-ui/react-spar/dist/index.d.ts` dosyasını aç, gerçek component ve prop isimlerini orada gör

## TAKILIRSAN

- `useParams` boş dönüyor → route tanımında `:id` yazmayı unutmuşsun
- JSON import TS hatası → `resolveJsonModule` ayarı
- Yenileyince 404 → dev sunucuda olmaz, canlıya çıkarken sunucu ayarı gerekir (not al, şimdi çözme)
- `Property 'to' does not exist on type...` (Button'a `as={NavLink}` verince) → `as` prop'unu `Button`'dan **önce** yazmayı dene, TypeScript bazen prop sırasına duyarlı davranır; olmazsa render-prop biçimini kullan (Adım 1a'daki ikinci örnek)
- Checkbox işaretlenince TypeScript hata veriyor → `onChange`'in native input'tan farklı olduğunu unutmuşsun, `e.target.checked` değil doğrudan `checked` parametresi gelir
- `Button`'a tıklayınca sayfa değişmiyor → `as={NavLink}` yazmayı unutmuşsun, düz `Button` sadece görsel, yönlendirme yapmaz
- `git push` "no upstream branch" diyor → `git push -u origin <branch-adı>`
