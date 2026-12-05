# Kahve Laboratuvarı: yayın klasörü

Bu klasördeki her şey, sitenin kendisidir. Sunucu ya da kurulum gerekmez; dosyaları bir yere yüklemek yeterli.

    index.html           sitenin kendisi
    favicon.svg          sekme ikonu
    apple-touch-icon.png telefonun ana ekranına eklenince görünen ikon
    og.png               bağlantı paylaşılınca görünen önizleme görseli
    robots.txt           arama motorlarına izin verir
    .nojekyll            GitHub Pages için (boş dosya)

## Yol 1: Netlify (en hızlısı, hesap açmak yeter)

1. https://app.netlify.com/drop adresine git ve ücretsiz hesap aç.
2. Bu klasörü (yayin) sayfaya sürükle bırak.
3. Birkaç saniye içinde `rastgele-isim.netlify.app` gibi bir adres verir. Site yayında.
4. Site ayarlarından adı değiştirebilirsin (Site configuration > Change site name).

## Yol 2: GitHub Pages

1. https://github.com adresinde hesap aç, sağ üstte + > New repository de.
2. Adı `kahve-lab`, görünürlüğü Public seç, Create repository de.
3. "uploading an existing file" bağlantısına tıkla ve bu klasördeki tüm dosyaları sürükle bırak (klasörü değil, içindekileri). Commit changes de.
4. Settings > Pages > Branch: `main`, klasör: `/ (root)` seç, Save de.
5. 1-2 dakika sonra `kullaniciadin.github.io/kahve-lab/` adresinde yayında olur.

## Yayına aldıktan sonra tek yapılacak düzenleme

`index.html` içinde `https://SITE-ADRESI/` yazan 4 yeri, kendi gerçek adresinle değiştir
(sonunda `/` olacak; örnek: `https://kahve-lab.netlify.app/`).
Bu adres, bağlantıyı WhatsApp, X, LinkedIn gibi yerlerde paylaşınca önizleme görselinin çıkması için gerekli.

GitHub'da: index.html > kalem simgesi > Ctrl+F ile bul ve değiştir > Commit.
Netlify'da: dosyayı düzenleyip klasörü yeniden sürükle bırak.

Sonra şunları dene:
- Telefondan aç, menü ve adım adım demleme modunu kullan.
- Bağlantıyı bir arkadaşına WhatsApp'tan gönder; görsel çıkıyor mu bak.
- Koyu temada ve açık temada sayfaya göz at.

## Bilmen gerekenler

- Site yazı tiplerini Google Fonts'tan yükler. Tarayıcı bu sırada Google sunucularına bağlanır. Gizlilik konusunda hassassan yazı tiplerini kendi sunucundan sunacak şekilde değiştirebiliriz.
- Sitede ziyaretçi takibi (analitik) yoktur; hiçbir veri toplanmaz. Tema seçimi ve demleme modu yalnızca ziyaretçinin kendi tarayıcısında saklanır.
- Marka ve ürün adı kullanmıyoruz; ileride eklersen bağımsız olduğunu belirten bir not ve kendi tadım notlarını kullanmak güvenli yoldur.
