# GitHub Actions ile RDP (Tailscale üzerinden)

Bu repo, bir GitHub Actions `windows-latest` runner'ını geçici bir Windows
uzak masaüstü (RDP) makinesine çevirir. Makineye yalnızca kendi Tailscale
ağından erişilir; RDP portu (3389) internete açık değildir.

## Kurulum

### 1. Tailscale auth key oluştur

1. [login.tailscale.com/admin/settings/keys](https://login.tailscale.com/admin/settings/keys)
   adresine gidin.
2. **Generate auth key** → şu seçenekleri işaretleyin:
   - **Reusable** (tek kullanımlık olursa ikinci çalıştırmada işlemez)
   - **Ephemeral** (iş bitince cihaz listesinde artık kalmaz)
   - **Pre-approved** (cihaz onayı açıksa otomatik onaylansın)
3. **Key'i kopyalayın.**

> İpuçları: Tag'li (etiketli) bir auth key kullanmıyorsanız workflow'da
> `tags:` alanına gerek yoktur. Anahtarınızı kimseyle paylaşmayın.

### 2. GitHub secret'larını tanımla

Repo → **Settings → Secrets and variables → Actions → New repository secret**

| Secret | Zorunlu mu | Açıklama |
| --- | --- | --- |
| `TAILSCALE_AUTH_KEY` | **Evet** | 1. adımda oluşturduğunuz auth key. |
| `RDP_PASSWORD` | Hayır | Verirseniz bu şifre RDP kullanıcısı için kullanılır ve loglarda **görünmez** (maskelenir). Vermezseniz 20 karakterlik rastgele bir şifre üretilir ve çalıştırma özetinde bir kez gösterilir. |

### 3. Çalıştır

1. Repo → **Actions** sekmesi → **RDP** workflow'u → **Run workflow**
2. Birkaç dakika içinde çalıştırma sayfasının üstündeki **özette**
   (ve logun son adımında) bağlantı bilgilerini görürsünüz:

   - **Address**: Tailscale IP adresi (örn. `100.x.x.x`)
   - **Hostname**: `gh-runner-<run-id>`
   - **Username**: `RDP`
   - **Password**: `RDP_PASSWORD` secret'ı verdiyseniz kendi şifreniz;
     vermediyseniz üretilen rastgele şifre

### 4. Bağlan

1. Kendi bilgisayarınızda Tailscale'i **aynı hesapla** açın ve bağlı olduğundan emin olun.
2. **Uzak Masaüstü Bağlantısı** (`mstsc`) uygulamasını açın.
3. Bilgisayar alanına yukarıdaki **Address** (veya Hostname) değerini yazıp bağlanın:
   kullanıcı adı `RDP`, şifre yukarıdaki şifre.

## Bilmeniz gerekenler

- **Süre sınırı:** GitHub Actions işleri en fazla **360 dakika (6 saat)**
  çalışabilir. Workflow, zaman aşımına yakalanıp hata olarak işaretlenmek
  yerine ~340 dakika sonra kendiliğinden temizce kapanır. Daha uzun süre
  gerekirse işi iptal edip yeniden başlatın.
- **Tek oturum:** Yeni bir çalıştırma başlatmak, devam eden önceki RDP
  çalıştırmasını otomatik iptal eder.
- **Erken bitirme:** Actions sayfasından **Cancel workflow** diyerek
  oturumu istediğiniz an sonlandırabilirsiniz. Bitince şifreyi (özellikle
  üretilen rastgele şifreyi) kimseyle paylaşmayın; makine zaten kapanır.
- **Güvenlik:** Firewall kuralı 3389 portunu yalnızca Tailscale aralığına
  (`100.64.0.0/10`) açar, NLA (Network Level Authentication) açıktır.
  Bağlantı için güncel bir RDP istemcisi kullanın.

## Sorun giderme

- **`TAILSCALE_AUTH_KEY missing` hatası:** 2. adımdaki secret tanımlı
  değil veya adı tam olarak `TAILSCALE_AUTH_KEY` değil. Kontrol edip
  yeniden çalıştırın.
- **`Tailscale IP not assigned` hatası:** Auth key geçersiz, süresi dolmuş
  veya tek kullanımlık olabilir. Reusable + ephemeral yeni bir key üretip
  secret'ı güncelleyin.
- **"TCP connectivity successful" uyarısı çıkıyor ama iş devam ediyor:**
  Bu kontrol makinenin kendi Tailscale IP'sine kendisinin bağlanmasını
  dener; arada sırada başarısız olabilir. Kendi bilgisayarınızdan
  Tailscale üzerinden bağlanmayı yine de deneyin.
- **Bağlanırken "uzak bilgisayar bulunamıyor" hatası:** Kendi
  bilgisayarınızda Tailscale'in aynı tailnet'e bağlı olduğunu, workflow'un
  hâlâ çalıştığını (yeşil/sarı) ve adresi doğru kopyaladığınızı kontrol edin.
  Makine adı yerine IP adresini kullanmayı deneyin.
- **Şifre kabul edilmiyor:** `RDP_PASSWORD` secret'ı tanımladıysanız
  şifre odur (logda görünmez). Tanımlamadıysanız güncel çalıştırmanın
  özetindeki şifreyi kullanın; eski çalıştırmaların şifreleri geçersizdir.
