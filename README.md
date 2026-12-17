# Bilişim Kulübü Duyuru Sunucusu

- **Hazırlayan:** Kutay Korum
- **Port:** 8037

## Yapılan Adımlar

- **Adım 1 (Makineyi tanıma):** Bellek, kök disk doluluğu, işlemci çekirdek sayısı ve ağ arayüzü/IP bilgilerini kontrol edip `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp klasörü):** `kulup` grubunu oluşturup kullanıcımı ekledim; `/srv/kulup` klasörünü açıp izinlerini `775` (`drwxrwxr-x`) olarak ayarladım.
- **Adım 3 (Web sunucusu):** Nginx'i kurup `8037` portundan ve `/srv/kulup` klasöründen yayın yapacak şekilde düzenledim, ayarı test edip servisi yeniden başlattım ve açılışa ekledim.
- **Adım 4 (Duyuru betiği ve cron):** `duyurular.txt` dosyasından HTML sayfa üreten `duyuru.sh` betiğini tamamlayıp çalıştırma izni verdim ve 5 dakikada bir otomatik çalışması için cron'a ekledim.
- **Adım 5 (Ağdan kontrol):** `ss`, `curl` ve Windows tarayıcısı ile `8037` portunun dinlendiğini ve `200 OK` yanıtı döndüğünü doğruladım.
- **Adım 6 (Günlükler):** Nginx'in systemd günlüğü ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını inceleyip `kanitlar/6-gunluk.txt` dosyasına kaydettim.
- **Adım 7 (Yedek alma):** `/srv/kulup` klasörünü tarihli `.tar.gz` arşivi olarak `~/yedek` dizinine yedekleyip içeriğini açmadan listeledim.

## Yapay Zekâ Kullanımı

WSL2/Ubuntu ortam hazırlığında, Linux ve Git komutlarının ne yaptığını öğrenmekte ve ödev adımlarının çıktılarını kontrol edip hataları düzeltmekte yapay zekâdan yararlandım.
