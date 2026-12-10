# Vardiya Defteri

Mağaza yetkilisinin haftalık vardiya çizelgesini, fazla mesaiyi ve izin alacaklarını tuttuğu web uygulaması. Tarayıcıda çalışır, sunucu gerektirmez.

**Bu depoya personel bilgisi, Excel dosyası veya yedek yüklemeyin.** Bu depo herkese açıktır, yalnızca uygulamanın kendisini içerir. Kayıtlar ayrı ve gizli bir depoda, şifrelenmiş olarak durur.

## 1. Uygulamayı yayınlayın

1. GitHub'da **New repository** ile `vardiya` adında **Public** bir depo açın.
2. **uploading an existing file** bağlantısına tıklayın, bu klasördeki bütün dosyaları sürükleyin, **Commit changes** deyin.
3. Depoda **Settings > Pages** bölümünde Branch olarak **main** ve **/ (root)** seçip **Save** deyin.
4. Birkaç dakika sonra uygulama `https://KULLANICI-ADINIZ.github.io/vardiya/` adresinde açılır.

## 2. Kayıtlar için gizli depo açın

1. **New repository** ile `vardiya-veri` adında **Private** bir depo açın ve **Add README** seçeneğini işaretleyin.
2. Profil menüsünden **Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token** yolunu izleyin.
3. **Repository access** altında **Only select repositories** ile yalnızca `vardiya-veri` deposunu seçin.
4. **Permissions** altında **Contents** iznini **Read and write** yapın ve anahtarı oluşturun. Anahtarın son kullanma tarihini not edin.

## 3. İlk açılış

1. Uygulama adresini açın, mağaza adını ve yetkili şifresini girin. **Şifre unutulursa kayıtlar açılamaz.**
2. **Excel'den içe aktar** ile haftalık çizelge dosyanızı seçin. Birden çok haftayı birlikte seçebilirsiniz.
3. **Ayarlar > GitHub'a bağla** bölümüne kullanıcı adınızı, `vardiya-veri` depo adını ve anahtarı yazın.

Başka bir bilgisayarda veya telefonda giriş ekranındaki **GitHub'daki kaydı aç** seçeneğini kullanın.

## Hesaplar

| Alan | Hesap |
| --- | --- |
| Net saat | Günlerin süresi toplamı eksi mola toplamı |
| Haftalık fark | Net saat eksi 45 |
| Kalan mesai | Devreden + haftalık fazla mesai − kullanılan denkleştirme |
| Kalan izin alacağı | Eklenen alacak günleri − çizelgedeki "Alacak izni" günleri |

Hazır vardiyalar, molalar, izinlerin kaç saat sayılacağı ve 45 saat sınırı **Ayarlar** bölümünden değişir.

## Anahtarın süresi dolarsa

Kayıtlar cihazda tutulmaya devam eder, üst çubukta uyarı çıkar. GitHub'da yeni anahtar oluşturun, **Ayarlar > Bağlantıyı kaldır**, ardından **GitHub'a bağla** ile yeniden girin.

Yazı tipi: Archivo, SIL Open Font License 1.1 (`FONT-LICENSE.txt`).
