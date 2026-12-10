# BİSSE Agora Vardiya Sistemi

Mağazanın haftalık vardiya çizelgesi. Linki açan ve ortak giriş bilgisini bilen herkes aynı çizelgeyi görür ve düzenler.

**Bu depoya Excel dosyası veya yedek yüklemeyin, depo herkese açıktır.** Çalışan bilgileri ayrı ve gizli bir depoda, şifreli olarak durur.

## Kurulum (bir kez)

1. Bu klasördeki dosyaları `vardiya` deposuna yükleyin: **Add file > Upload files > Commit changes**.
2. **Settings > Pages** altında **Deploy from a branch**, **main**, **/(root)** seçip kaydedin.
3. Siteyi açın, ortak kullanıcı adını ve şifreyi belirleyin.
4. **Kurulumu bitir** düğmesine basın ve ekrandaki üç adımı izleyin:
   - `vardiya-veri` adında gizli (Private) depo açılır.
   - GitHub'da bir anahtar oluşturulur: **No expiration**, yalnızca `vardiya` ve `vardiya-veri` depoları, **Contents: Read and write**.
   - Anahtar uygulamaya yapıştırılır.
5. Linki ve giriş bilgisini ekiple paylaşın.

## Bilmeniz gerekenler

- Giriş bilgisi unutulursa kayıtlar açılamaz. Bir yere yazın.
- `baglanti.json` dosyasını uygulama kendisi oluşturur. Silmeyin, silinirse yeni cihazlardan giriş yapılamaz.
- Bu dosya herkese açık depoda şifreli durur. Koruması şifrenin gücüne bağlıdır, kolay tahmin edilen bir şifre seçmeyin.
- Ekipten ayrılan biri olursa **Ayarlar > Giriş bilgisini değiştir** ile şifreyi, ardından **GitHub anahtarını yenile** ile anahtarı yenileyin ve eski anahtarı GitHub'dan silin.
- Her kayıt gizli depoda ayrı bir sürüm olarak saklanır.

## Hesaplar

| Yazan | Anlamı |
| --- | --- |
| Çalışma saati | Vardiya süreleri eksi molalar |
| Saat fazla / eksik | Çalışma saatinin 45 saatle farkı |
| Biriken fazla mesai | Haftaların fazlası + eklenen mesai − kullanılan veya ödenen mesai |
| İzin alacağı | Eklenen günler − çizelgedeki "Alacak izni" günleri |

Yazı tipi: Figtree, SIL Open Font License 1.1 (`FONT-LICENSE.txt`).
