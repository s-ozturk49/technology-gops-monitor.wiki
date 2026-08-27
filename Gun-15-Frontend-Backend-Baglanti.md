# Gün 15 — Perşembe, 27.08.2026
## Frontend'i backend'e bağlama

**Günün hedefi:** Arayüz artık sahte veriden değil, kendi yazdığın Java servisinden veri okuyacak ve ona kayıt yazacak.

> Üç haftanın en kritik günü. İki parça bugün birleşiyor.

---

## ÖĞREN (09:15 – 11:30)

### 1. CORS — ~30 dakika

Video (10 dk): **CORS (Cross-origin Resource Sharing) Nedir? Same Origin Policy, Origin Kavramları**
https://www.youtube.com/watch?v=SYZXu-cDpR0

Frontend `http://localhost:5173`, backend `http://localhost:8080`. Farklı port = farklı **origin**. Tarayıcı güvenlik gereği bu isteği varsayılan olarak engeller.

**Neden var?** Ziyaret ettiğin kötü niyetli bir site, senin adına başka bir siteye istek atmasın diye. Kısıtlama tarayıcıda, sunucuda değil — `curl.exe` ile aynı istek sorunsuz çalışır. Bu ayrımı anla, yoksa "curl çalışıyor, tarayıcı çalışmıyor" durumunda saatler kaybedersin.

**Çözüm:** Sunucu "bu origin'e izin veriyorum" başlığını dönmeli.

### 2. fetch ve async veri çekme — ~45 dakika

Video (14 dk): **React.js Temelleri - 2 useEffect Kullanımı ve API dan veri çekme**
https://www.youtube.com/watch?v=yDNRO1xEUMw

Her veri çağrısının **üç durumu** vardır ve üçünü de ekranda karşılamalısın:

| Durum | Ekranda |
|---|---|
| Yükleniyor | Spinner / iskelet |
| Hata | Anlaşılır mesaj + "Tekrar dene" |
| Başarılı ama boş | "Kayıt yok" |

`useEffect` ile veri çekmenin tuzakları:
- Bağımlılık dizisi yanlışsa sonsuz döngü olur
- Component ekrandan kalkınca cevap gelirse "state güncelleme" uyarısı çıkar → `AbortController` ile isteği iptal et
- İki isteğin cevabı ters sırada gelirse eski veri yeniyi ezer (race condition)

### 3. Ortam değişkenleri — ~15 dakika

API adresi kodda sabit yazılmaz. Vite'ta `.env` dosyası, değişkenler `VITE_` ön ekiyle başlar:

```
VITE_API_URL=http://localhost:8080/api
```

Kodda: `import.meta.env.VITE_API_URL`

---

## UYGULA (11:30 – 17:00)

### Adım 0 — Branch aç

Monorepo olduğu için tek branch, iki klasörde de değişiklik yapacaksın:

```powershell
git checkout -b feat/api-baglantisi
```

### Adım 1 — Backend'de CORS aç

`backend/src/main/java/com/sirket/btth_api/common/CorsConfig.java`:

```java
package com.sirket.btth_api.common;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                .allowedHeaders("*");
    }
}
```

> `allowedOrigins("*")` yazma. Geliştirmede çalışır ama kötü alışkanlıktır ve kimlik doğrulama eklendiğinde zaten çalışmaz. İzin verilen adresi açıkça yaz.

### Adım 2 — Frontend'de .env

`frontend/` klasörüne geç, `.env.development` dosyasını oluştur:

```powershell
cd frontend
"VITE_API_URL=http://localhost:8080/api" | Out-File -Encoding utf8 .env.development
```

Ya da editörden elle oluştur, içine tek satır:
```
VITE_API_URL=http://localhost:8080/api
```

> Windows'ta Not Defteri ile oluşturursan dosyayı `.env.development.txt` olarak kaydedebilir. VS Code kullan, ya da Dosya Gezgini'nde "dosya uzantılarını göster" seçeneğini aç.

`.env.example` dosyasını da oluştur ve git'e ekle. `.env` git'e girmez, `.env.example` girer — böylece projeyi klonlayan hangi değişkenler gerektiğini bilir.

`.gitignore` içinde `.env` var mı kontrol et.

### Adım 3 — API istemcisi

`src/api/client.ts`:

```ts
const BASE = import.meta.env.VITE_API_URL;

export class ApiHatasi extends Error {
  constructor(
    public durum: number,
    public hataKodu: string,
    mesaj: string,
    public alanHatalari: Record<string, string> = {}
  ) {
    super(mesaj);
  }
}

export async function apiIstek<T>(yol: string, ayar?: RequestInit): Promise<T> {
  const cevap = await fetch(`${BASE}${yol}`, {
    headers: { "Content-Type": "application/json" },
    ...ayar,
  });

  if (!cevap.ok) {
    const govde = await cevap.json().catch(() => null);
    throw new ApiHatasi(
      cevap.status,
      govde?.hataKodu ?? "BILINMEYEN",
      govde?.mesaj ?? "Sunucu hatası",
      govde?.alanHatalari ?? {}
    );
  }

  if (cevap.status === 204) return undefined as T;
  return cevap.json();
}
```

Dünkü `HataCevabi` formatın burada karşılığını buluyor. İki tarafı birlikte tasarlamanın faydası bu.

### Adım 4 — BTTH API fonksiyonları

`src/api/btth.ts`:

```ts
export type SayfaliCevap<T> = {
  content: T[];
  totalElements: number;
  totalPages: number;
  number: number;
  size: number;
};

export function btthAra(params: {
  q?: string; durum?: string; oncelik?: string;
  sayfa?: number; boyut?: number; sirala?: string;
}): Promise<SayfaliCevap<Btth>> {
  const sp = new URLSearchParams();
  Object.entries(params).forEach(([k, v]) => {
    if (v !== undefined && v !== "") sp.set(k, String(v));
  });
  return apiIstek(`/btth?${sp}`);
}

export const btthGetir   = (id: string) => apiIstek<Btth>(`/btth/${id}`);
export const btthOlustur = (govde: BtthOlusturIstegi) =>
  apiIstek<Btth>("/btth", { method: "POST", body: JSON.stringify(govde) });
```

### Adım 5 — Enum eşlemesi

Backend `"YENI"` gönderiyor, ekranda `"Yeni"` yazmalı. Tek bir yerde çevir:

```ts
export const DURUM_ETIKET: Record<string, string> = {
  YENI: "Yeni",
  INCELEMEDE: "İncelemede",
  ONAY_BEKLIYOR: "Onay Bekliyor",
  TAMAMLANDI: "Tamamlandı",
  REDDEDILDI: "Reddedildi",
};
```

`StatusBadge` bu haritayı kullansın. Tek yer = tutarlı ekran.

### Adım 6 — useKayitlar hook'unu değiştir (günün özü)

Gün 09'da yazdığın hook'un **içini** değiştir. İmzası aynı kalsın:

```ts
export function useBtthListesi(filtreler: Filtreler) {
  const [veri, setVeri] = useState<SayfaliCevap<Btth> | null>(null);
  const [yukleniyor, setYukleniyor] = useState(true);
  const [hata, setHata] = useState<string | null>(null);

  useEffect(() => {
    const kontrol = new AbortController();
    setYukleniyor(true);
    setHata(null);

    btthAra(filtreler)
      .then(setVeri)
      .catch((e) => { if (!kontrol.signal.aborted) setHata(e.message); })
      .finally(() => { if (!kontrol.signal.aborted) setYukleniyor(false); });

    return () => kontrol.abort();
  }, [filtreler.q, filtreler.durum, filtreler.oncelik, filtreler.sayfa]);

  return { veri, yukleniyor, hata };
}
```

**Sayfa dosyalarına dokunmadan** çalışması hedef. Dokunman gerekiyorsa gün 09'daki soyutlama tam oturmamış demektir — bu da bir bulgu, not al ve demoda söyle.

Filtreleme/sıralama/sayfalama artık **sunucuda** yapılıyor. Frontend'deki istemci tarafı filtre kodunu sil, yoksa iki kez filtreleme olur.

### Adım 7 — Yükleniyor / hata / boş durumları

```tsx
if (yukleniyor) return <YukleniyorIskeleti />;
if (hata) return <HataDurumu mesaj={hata} onTekrarDene={yenile} />;
if (!veri?.content.length) return <BosDurum />;
```

### Adım 8 — Formu backend'e bağla

Form artık `btthOlustur()` çağırsın. Sunucudan `400` gelirse `alanHatalari` içindeki mesajları **ilgili form alanlarının altına** bas:

```ts
catch (e) {
  if (e instanceof ApiHatasi && e.durum === 400) {
    Object.entries(e.alanHatalari).forEach(([alan, mesaj]) =>
      setError(alan as keyof FormDegerleri, { message: mesaj })
    );
  }
}
```

Başarılıysa listeyi yenile ve toast göster.

> **Neden hem frontend hem backend validasyonu var?** Frontend hızlı geri bildirim için, backend güvenlik için. İstemci doğrulamasına asla güvenilmez — istekler tarayıcı dışından da gelebilir.

### Adım 9 — Uçtan uca test

1. İki uygulamayı da başlat
2. UI'dan yeni talep oluştur
3. **H2 konsolunda satırı gör**
4. Sayfayı yenile → kayıt duruyor (artık kalıcı)
5. Backend'i durdur → UI hata mesajı göstersin, beyaz ekran vermesin

### Adım 10 — Commit, push, PR

```powershell
git add .
git commit -m "feat: connect frontend to live backend API (CORS + client + hooks)"
git push -u origin feat/api-baglantisi
```

PR aç, diff'te hem `backend/` hem `frontend/` değişikliklerinin göründüğünü doğrula, merge et.

---

## GÖSTER (17:00 – 17:20)

- [ ] İki uygulamayı yan yana çalıştır
- [ ] Listede filtrele → tarayıcının ağ (Network) sekmesinde giden isteği göster
- [ ] Yeni talep oluştur → H2 konsolunda satırı göster
- [ ] Sayfayı yenile → kayıt duruyor. "Geçen hafta bu kaybolurdu" de
- [ ] Backend'i durdur → UI'ın düzgün hata verdiğini göster
- [ ] Sunucu validasyon hatasının form alanı altında çıktığını göster
- [ ] "Sayfa component'lerinde kaç satır değiştirdim?" sorusunu cevapla
- [ ] CORS'u kendi cümlelerinle anlat: neden var, kim engelliyor

---

## TAMAMLANMA KRİTERİ

En az BTTH modülü uçtan uca canlı: liste, filtre, detay, oluşturma — hepsi gerçek API üzerinden. BGVL ve PR de bağlanırsa çok iyi; yetişmezse BTTH'yi eksiksiz bitir, diğerleri mock kalabilir.

## YAPAY ZEKA İPUÇLARI

- "Bu CORS hatasını açıkla: `<hata>`" — CORS hataları kafa karıştırıcıdır
- "useEffect içinde fetch yaparken race condition nasıl engellenir?"
- "Bu API istemcisini incele, hata yönetiminde eksik var mı?"

## TAKILIRSAN

- `blocked by CORS policy` → backend CORS config'i yok, veya origin adresi birebir eşleşmiyor (`http` vs `https`, port farkı)
- Sonsuz istek döngüsü → `useEffect` bağımlılık dizisinde her render'da yeniden üretilen bir nesne var. İlkel değerleri tek tek yaz.
- `undefined` alan hataları → backend `"YENI"`, frontend `"Yeni"` bekliyor. Eşleme haritasını kontrol et.
- Liste hep boş → ağ sekmesinde cevabın **gerçek yapısına** bak. Muhtemelen `Page` sarmalayıcısını (`.content`) açmayı unuttun.
- Süre daralıyor → önceliğin: BTTH liste → BTTH detay → BTTH oluşturma. Bu üçü bitmeden diğer modüllere geçme.
