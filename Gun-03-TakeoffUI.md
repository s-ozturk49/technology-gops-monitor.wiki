# Gün 03 — Salı, 11.08.2026
## TakeoffUI kurulumu ve uygulama iskeleti

**Günün hedefi:** Uygulamanın sol menüsü ve üst çubuğu olacak; menüden 3 boş sayfa arasında gezilebilecek. Hepsi TakeoffUI ile.

**Ön koşul:** TakeoffUI lisans/erişim bilgilerin hazır olmalı. Yoksa sabah ilk iş ekibe sor — bu olmadan gün ilerlemez.

---

## ÖĞREN (09:15 – 12:00)

### 1. Bir UI kütüphanesi nasıl kullanılır — ~30 dakika

Video: **Material UI Giriş | REACT Dersleri**
https://www.youtube.com/watch?v=clc1koKVaSs

Video Material UI üzerinden anlatıyor, TakeoffUI değil — önemli değil. Amaç genel mantığı görmek: kütüphane kurulumu, tema sağlayıcı (provider), CSS import'u, component prop'larını dokümandan okuma alışkanlığı. Bu mantık her kütüphanede aynı, birazdan TakeoffUI'de uygulayacaksın.

### 2. TakeoffUI dokümantasyonu — ~1.5 saat

Asıl kaynak bu: **takeoffui.com** dokümantasyonu. Baştan sona gez.

YouTube'da TakeoffUI içeriği muhtemelen yok veya çok az — bu normal. Kurumsal/ticari kütüphanelerde tek doğru kaynak resmi dokümandır. Bunu da öğrenmiş oluyorsun: her teknoloji için video bulunmaz, doküman okumayı öğrenmen gerekir.

Cevaplaman gereken sorular — notuna bu başlıklarla yaz:

1. **Kurulum:** Paket nasıl kuruluyor? Hangi npm komutu? Lisans/token gerekiyor mu? CSS dosyasını nereye import etmek gerekiyor?
2. **Tema:** Bir Provider ile sarmak gerekiyor mu? Renk teması nasıl değiştiriliyor?
3. **Layout:** Hazır bir sayfa iskeleti (sidebar + navbar + content) var mı? Adı ne?
4. **Component kataloğu:** Aşağıdaki tablonun sağ sütununu doldur — bu tablo önümüzdeki 8 günün yol haritası:

| İhtiyacım olan | TakeoffUI'deki karşılığı | Doküman linki |
|---|---|---|
| Tablo / veri ızgarası | ? | |
| Sayfalama (pagination) | ? | |
| Metin girişi (input) | ? | |
| Açılır liste (select) | ? | |
| Tarih seçici | ? | |
| Buton | ? | |
| Etiket / rozet (badge) | ? | |
| Modal / dialog | ? | |
| Sekme (tabs) | ? | |
| Bildirim (toast/alert) | ? | |
| Kart (card) | ? | |
| Yükleniyor göstergesi (spinner) | ? | |
| Boş durum (empty state) | ? | |

5. **Örnek sayfalar:** Kütüphanenin hazır örnek/şablon sayfaları var mı? Varsa hangileri bizim ekranlara benziyor?

> Bu tabloyu doldurmak bugünün en değerli çıktısı. Doldurmadan koda geçme.

---

## ÖĞLE ARASI (12:00 – 13:00)

---

## UYGULA (13:00 – 17:00)

### Adım 0 — Projeyi aç

```powershell
cd $env:USERPROFILE\Developer\technology-gops-monitor
npm run dev
```

### Adım 1 — Kütüphaneyi kur

Dokümandaki kurulum adımlarını birebir uygula. Genelde şu sırayla olur:

```powershell
npm install <paket-adi>
```

Sonra CSS/tema dosyasının import'u `src/main.tsx` içine.

Kurulum sonrası bir kez `npm run dev` çalıştır, hata var mı bak. Hata varsa devam etme, önce çöz.

### Adım 2 — En basit component'i çalıştır

Bir tane buton bas ekrana. Sadece bir buton. Kütüphanenin gerçekten çalıştığını doğrula. Görünmüyorsa CSS import'u eksiktir.

Burada commit at: `chore: install and configure TakeoffUI`

### Adım 3 — Dünkü component'leri kütüphaneye taşı

`StatusBadge` ve `PriorityChip` içindeki elle yazdığın `<span style={...}>` kodunu kütüphanenin badge component'i ile değiştir. Renk/varyant nasıl veriliyorsa öyle ver.

`RecordCard` içindeki `<div>`'i kütüphanenin card component'i yap.

> Bu adımın amacı: aynı görüntüyü kütüphane ile üretmeyi öğrenmek. Ekran neredeyse aynı kalacak, kod değişecek.

### Adım 4 — Uygulama iskeleti (layout)

`src/layouts/AppLayout.tsx` oluştur:

- **Sol menü (sidebar):** 3 başlık — `Talepler (BTTH)`, `Zafiyetler (BGVL)`, `Problemler (PR)`
- **Üst çubuk (navbar):** uygulama adı "BTTH Portal" + sağda sahte bir kullanıcı adı
- **İçerik alanı:** şimdilik `{children}` basacak

```tsx
type Props = { children: React.ReactNode };

export function AppLayout({ children }: Props) {
  return (
    // TakeoffUI'nin layout/sidebar/navbar component'leri burada
    <div>
      {/* sidebar */}
      {/* navbar */}
      <main>{children}</main>
    </div>
  );
}
```

Kütüphanenin hazır layout component'i varsa **onu kullan**, sıfırdan yazma. Amaç kütüphaneyi öğrenmek.

### Adım 5 — 3 boş sayfa

`src/pages/` altında:

- `TaleplerPage.tsx` → içinde sadece `<h1>Talepler</h1>`
- `ZafiyetlerPage.tsx` → `<h1>Zafiyetler</h1>`
- `ProblemlerPage.tsx` → `<h1>Problemler</h1>`

`App.tsx` içinde `useState` ile hangi sayfanın açık olduğunu tut, menüye tıklayınca değiştir.

```tsx
const [aktifSayfa, setAktifSayfa] = useState<"btth" | "bgvl" | "pr">("btth");
```

> Bunu yarın gerçek routing ile değiştireceğiz. Bugünkü amaç layout'un çalıştığını görmek.

### Adım 6 — Commit ve push

```powershell
git add .
git commit -m "feat: add TakeoffUI app shell with sidebar navigation"
git push
```

Katalog tablonu da repoya koy: `docs/takeoffui-katalog.md`. Sonraki günlerde sürekli açacaksın.

---

## GÜNÜN SONU — TEAMS ÖZETİ (17:00 – 17:20)

Bugün de ekrandan gösterim yok. Teams'den yazılı bir günlük özet at.

Özette olması gerekenler:

- Bugün ne yaptın — kısa madde madde (TakeoffUI kuruldu, badge/card component'leri taşındı, layout ve 3 sayfa hazırlandı)
- Component kataloğu tablosunu link olarak ya da özetle paylaş
- Kaç commit attığın
- Takıldığın / zorlandığın nokta oldu mu, nasıl çözdün
- Yarın için hazır mısın, açık bir engel var mı

Önce kendine bu soruları sorup cevapla:

- [ ] Uygulama çalışıyor mu, sol menüden 3 sayfa arasında gezebiliyor musun?
- [ ] Component kataloğu tablosu dolu mu?
- [ ] Dünkü badge ile bugünkü badge'i karşılaştır — kod olarak ne değişti?
- [ ] "Kütüphaneyi kurarken en çok neresi zorladı?" sorusunu cevapla
- [ ] Bugünkü commit'lerin GitHub'da görünüyor mu?

Bu maddelerden emin olmadığın varsa özet mesajına da ekle — gizleme, dürüst yaz.

---

## TAMAMLANMA KRİTERİ

Menüden 3 sayfa arasında geçiş çalışıyor, ekrandaki her görsel öğe TakeoffUI'den geliyor, katalog tablosu dolu ve repoda.

## YAPAY ZEKA İPUÇLARI

Dikkat: Yapay zeka TakeoffUI'yi büyük ihtimalle **bilmiyor** ve component isimlerini **uydurabilir.** Bugün tek doğru kaynak resmi dokümantasyon.

Yine de faydalı:
- "Şu kurulum hatasını açıkla: `<hata>`"
- "React'te bir layout component'i nasıl yazılır, `children` prop'u nasıl kullanılır?"

Uydurulmuş bir component adına 1 saat harcamamak için: kullanacağın her component'i önce dokümanda **gör**.

## TAKILIRSAN

- Component'ler görünüyor ama stilsiz → CSS/tema dosyası import edilmemiş
- `Module not found` → paket adı yanlış veya kurulum başarısız, `npm ls <paket>` ile kontrol et
- Lisans/401 hatası → ekibe sor, bekleme
- Doküman yetersizse → `node_modules/<paket>/dist` içindeki `.d.ts` dosyalarına bak, component'lerin gerçek prop'ları orada yazar
