# Gün 01 — Cuma, 07.08.2026
## Kurulum, npm, JavaScript temelleri, Git ve GitHub

**Günün hedefi:** Kendi bilgisayarında çalışan boş bir React projesi olacak, GitHub'da private bir repoda duracak, ve `npm install` komutunun ne yaptığını anlatabileceksin.

**Nerede çalışıyorsun:** Kendi bilgisayarında, kendi GitHub hesabında. Repo **private** olacak. Detaylar için README içindeki "Çalışma ortamı" bölümünü oku.

---

## ÖĞREN (11:00 – 12:00)

Saat geç oldu, bugün öğrenme kısmı kısa tutuluyor. Üç videoyu sırayla izle, altındaki maddeler videonun neyi kapsaması gerektiğine dair kısa bir çerçeve — ezberleme, izlerken kafanda otursun yeter. Detaylar zaten UYGULA'da elinle yazarken oturacak.

### 1. Modern JavaScript (ES6+)

Video: **JavaScript ES6 özeti**
https://www.youtube.com/watch?v=lI3I3Gx2CPY

Videodan çıkarman gerekenler:
- `let`/`const` neden `var` yerine kullanılıyor
- Ok fonksiyonu: `const topla = (a, b) => a + b;`
- `map`/`filter` — React'te her gün kullanacaksın
- Destructuring: `const { ad } = kisi;`

### 2. npm nedir

Video: **npm nedir**
https://www.youtube.com/watch?v=KuqxZ0VuO5A

Videodan çıkarman gerekenler:
- `package.json` ne işe yarar
- `node_modules` neden git'e girmiyor
- `npm install` ile `npm run` farkı

### 3. Git ve GitHub

Video: **Git ve GitHub**
https://www.youtube.com/watch?v=7foV53lJhVQ

Videodan çıkarman gerekenler — bugün elinle de yazacaksın, video sadece resmi netleştirsin:

| Komut | Ne yapar |
|---|---|
| `git add` | Değişiklikleri sahneye alır |
| `git commit -m "mesaj"` | Sahnedekileri kalıcı kaydeder |
| `git push` / `git pull` | GitHub ile yerel arasında senkron |
| `git status` | Ne değişti, ne sahnelendi |

Kavram: **working directory → staging area → commit → remote**. Dört aşama, bu sırayla.

---

## ÖĞLE ARASI (12:00 – 13:00)

---

## UYGULA (13:00 – 16:45)

### Adım 0 — Terminali hazırla

**Windows Terminal** kur (Microsoft Store'dan, ya da Windows 11'de zaten var). Varsayılan kabuk **PowerShell** olsun.

Bu dokümanlardaki tüm komutlar PowerShell içindir. Eski `cmd.exe` penceresini kullanma.

Terminali aç, çalıştığını gör:

```powershell
$PSVersionTable.PSVersion
```

### Adım 1 — Node.js kur

En kolay yol `winget` (Windows 10/11'de hazır gelir):

```powershell
winget install OpenJS.NodeJS.LTS
```

`winget` çalışmazsa nodejs.org'dan LTS installer'ı indir ve kur (22 veya üzeri).

**Kurulumdan sonra terminali kapat ve yeniden aç.** Yeni PATH ancak yeni terminalde görünür — bu Windows'ta en sık takılınan nokta.

Kontrol:

```powershell
node --version
npm --version
```

İkisi de sürüm numarası yazdırmalı.

### Adım 2 — Git kur ve yapılandır

```powershell
winget install Git.Git
```

Installer sorularında varsayılanları kabul et. Kurulum bitince **terminali yeniden aç.**

```powershell
git --version
```

Kimliğini tanımla:

```powershell
git config --global user.name "Selim Öztürk"
git config --global user.email "kendi-github-mailin@ornek.com"
git config --global init.defaultBranch main
```

E-posta, GitHub hesabındakiyle aynı olsun — yoksa commit'lerin GitHub profiline bağlanmaz.

**Windows'a özel iki ayar — ikisini de yap:**

```powershell
git config --global core.autocrlf true
```

Windows satır sonunu `CRLF`, Linux/Mac `LF` kullanır. Bu ayar olmadan tek bir boşluk değiştirmediğin dosyalar bile "tamamen değişmiş" görünür ve `git diff` okunamaz hale gelir.

```powershell
git config --system core.longpaths true
```

Bu komut yönetici yetkisi ister (terminali "Yönetici olarak çalıştır" ile aç). Windows'ta yol uzunluğu 260 karakterle sınırlı; `node_modules` içindeki iç içe klasörler bu sınırı aşabilir ve `npm install` yarıda kırılır.

### Adım 3 — GitHub hesabı ve SSH anahtarı

1. GitHub hesabın yoksa aç.
2. SSH anahtarı üret (Windows 10/11'de OpenSSH hazır gelir):

```powershell
ssh-keygen -t ed25519 -C "kendi-github-mailin@ornek.com"
```

Sorulara Enter'la geç (parola isteğe bağlı, koyarsan her push'ta sorar).

3. Açık anahtarı doğrudan panoya kopyala:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```

Sadece ekranda görmek istersen:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

> `id_ed25519` (uzantısız) **özel** anahtar, `id_ed25519.pub` **açık** anahtar. GitHub'a `.pub` olanı yapıştırıyorsun. Özel anahtarı hiçbir yere yapıştırma, kimseye gönderme.

4. GitHub → Settings → SSH and GPG keys → New SSH key → yapıştır → kaydet.

5. Test:

```powershell
ssh -T git@github.com
```

İlk seferde "Are you sure you want to continue connecting?" sorar, `yes` yaz.

"Hi <kullanıcıadın>! You've successfully authenticated" görmelisin.

> SSH yerine HTTPS + Personal Access Token da olur. SSH'ı öner: bir kez kurarsın, bir daha uğraşmazsın.

### Adım 4 — React projesini oluştur

Repo zaten hazır: **technology-gops-monitor** — GitHub'da oluşturulmuş ve şu an boş. Yeni repo açma, bu adım atlanıyor.

Önce çalışma klasörünü oluştur:

```powershell
mkdir $env:USERPROFILE\Developer
cd $env:USERPROFILE\Developer
```

`$env:USERPROFILE` senin kullanıcı klasörün — `C:\Users\selim` gibi. Elle yazmak yerine bunu kullan, yol hatası yapmazsın.

Proje klasörünün adı repo adıyla aynı olsun:

```powershell
npm create vite@latest technology-gops-monitor -- --template react-ts
```

Sonra:

```powershell
cd technology-gops-monitor
npm install
npm run dev
```

> PowerShell'de `&&` ile komut zincirlemek çalışır ama komutları ayrı ayrı yazmak daha güvenli — hangisinin hata verdiğini görürsün.

Terminalde `http://localhost:5173` benzeri bir adres göreceksin. Tarayıcıda aç.

### Adım 5 — Projeyi keşfet

Şu dosyaların ne işe yaradığını yaz (tahmin etme, bak ve anla):

| Dosya | Ne yapar? |
|---|---|
| `index.html` | ? |
| `src/main.tsx` | ? |
| `src/App.tsx` | ? |
| `package.json` | ? |
| `vite.config.ts` | ? |
| `tsconfig.json` | ? |

İpucu: `index.html` içinde `<div id="root">` var. `main.tsx` bu div'i buluyor ve React uygulamasını içine yerleştiriyor. Zinciri takip et.

**Bu adımda yapay zeka kullanabilirsin.** "Bu dosya ne işe yarıyor, satır satır anlat" diye sorabilirsin — ama cevabı okuyup anlamadan tabloyu doldurma. Amaç dosyayı görmeden ezber bir cevap almak değil, kendi gözlemini AI'ın açıklamasıyla doğrulamak.

### Adım 6 — İlk değişikliğin

`src/App.tsx` içindeki hazır içeriği tamamen sil:

```tsx
function App() {
  const isim = "Selim";
  return (
    <div>
      <h1>BTTH Portal</h1>
      <p>Hoş geldin, {isim}!</p>
    </div>
  );
}

export default App;
```

Kaydet. Tarayıcı kendiliğinden yenilenmeli (buna **hot reload** denir).

### Adım 7 — Git'e bağla ve ilk push

```powershell
git init
git status
```

`git status` çıktısına bak. `node_modules` listede görünüyor mu? Vite hazır bir `.gitignore` koymuş olmalı, içinde `node_modules` olmalı. Yoksa ekle.

```powershell
git add .
git status
```

Tekrar bak — şimdi dosyalar yeşil (staged). `node_modules` **listede olmamalı.** Varsa dur, `.gitignore`'u düzelt.

```powershell
git commit -m "chore: initialize React + TypeScript project with Vite"
git remote add origin git@github.com:s-ozturk49/technology-gops-monitor.git
git push -u origin main
```

Repo linki: https://github.com/s-ozturk49/technology-gops-monitor

GitHub'da repoyu tarayıcıda aç. Dosyaların orada olduğunu gör. **Bu andan itibaren kodun güvende.**

`-u origin main` sadece ilk seferde. Sonrasında `git push` yeterli.

### Adım 8 — İkinci commit'i yap

Bilinçli olarak ikinci bir commit at ki akışı bir kez daha yaşayasın.

`README.md` oluştur:

```markdown
# Technology GOps Monitor

BT operasyon portalı — staj projesi.
Modüller: Talepler (BTTH), Zafiyetler (BGVL), Problemler (PR).

## Çalıştırma
npm install
npm run dev
```

```powershell
git add README.md
git commit -m "docs: add project README"
git push
```

GitHub'da yenile — README sayfanın altında render edilmiş görünüyor.

### Adım 9 — Not dosyanı oluştur

```powershell
mkdir docs\notlar
```

`docs/notlar/2026-08-07.md` içine bugün öğrendiklerini kendi cümlelerinle yaz. Commit et ve push et.

> Windows'ta klasör ayracı `\`, ama proje içindeki kod ve doküman yollarında `/` kullanacağız (`src/components/...`). Node ve Git ikisini de anlar; `/` her işletim sisteminde çalıştığı için standart odur.

---

## GÜNÜN SONU — TEAMS ÖZETİ (16:45 – 17:00)

Bugün ekrandan gösterim yok. Bunun yerine Teams'den yazılı bir günlük özet at.

Özette olması gerekenler:

- Bugün ne yaptın — kısa madde madde (proje kuruldu, GitHub'a bağlandı, ilk commit'ler atıldı)
- Repo linki: https://github.com/s-ozturk49/technology-gops-monitor
- Kaç commit attığın
- Takıldığın / zorlandığın nokta oldu mu, nasıl çözdün
- Yarın için hazır mısın, açık bir engel var mı

Önce kendine bu soruları sorup cevapla:

- [ ] `npm run dev` çalışıyor mu, kontrol ettin mi?
- [ ] `package.json` dosyasındaki her satırı anlıyor musun?
- [ ] "`npm install` çalıştırınca tam olarak ne oldu?" sorusunu kendine cevapla
- [ ] `node_modules` neden git'e girmiyor, kendi cümlenle yaz
- [ ] Git'in dört aşamasını anlat: working directory, staging, commit, remote
- [ ] "`git add` yapmadan `git commit` yaparsam ne olur?" sorusunu cevapla

Bu maddelerden emin olmadığın varsa özet mesajına da ekle — gizleme, dürüst yaz.

---

## TAMAMLANMA KRİTERİ

- Proje çalışıyor
- GitHub'da private repoda, en az 3 commit var
- `node_modules` repoda **yok**

## YAPAY ZEKA İPUÇLARI

- "Bu hatayı açıkla: `<hata metnini yapıştır>`"
- "`package.json` içindeki `^` ile `~` farkını örnekle anlat"
- "Şu git komutunu satır satır açıkla: `<komut>`"

Kod yazdırma, **anlatmasını** iste.

## TAKILIRSAN

- `npm` veya `git` **tanınmıyor** (`is not recognized as the name of a cmdlet`) → kurulumdan sonra terminali kapatıp açmadın. En sık yapılan Windows hatası.
- `npm install` çok uzun sürüyor → ilk kurulum uzundur. Ayrıca Windows Defender `node_modules` içindeki binlerce dosyayı tek tek tarar; çok yavaşsa proje klasörünü Defender istisnasına eklemeyi ekiple konuş.
- `npm install` yol uzunluğu hatası veriyor (`ENAMETOOLONG`, `path too long`) → `git config --system core.longpaths true` (Adım 2) yapılmamış. Ayrıca projeyi masaüstü gibi derin bir klasörde değil, `C:\Users\<sen>\Developer` altında tut.
- PowerShell "bu sistemde betik çalıştırma devre dışı" diyor (`running scripts is disabled`) → şunu çalıştır: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, sonra `Y` de. Bu, `npm.ps1` gibi betiklerin çalışmasını sağlar.
- Port dolu hatası → `npm run dev -- --port 5174`. Portu kimin tuttuğunu bulmak için: `netstat -ano | findstr :5173`, sonra `taskkill /PID <numara> /F`
- `Permission denied (publickey)` → SSH anahtarı GitHub'a eklenmemiş veya yanlış anahtar kullanılıyor
- `remote: Repository not found` → repo private ve kimlik doğrulaması başarısız, ya da URL'de yazım hatası var
- Yanlışlıkla `node_modules` push ettim → `git rm -r --cached node_modules`, `.gitignore`'a ekle, commit et, push et
- `git diff` her satırı değişmiş gösteriyor → `core.autocrlf` ayarını atlamışsın (Adım 2)
