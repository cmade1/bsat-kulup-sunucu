# Bilişim Kulübü Sunucusu

- **Ad Soyad:** Yavuz Çatalbaş
- **Port:** 8382

Bu depoda Bilişim Sistemleri Altyapı ve Teknolojileri dersi dönem ödevinin adımları ve komut çıktıları yer alıyor. Sunucuyu WSL üzerindeki Ubuntu 24.04 ortamında kurdum ve her adımı ayrı kayıt (commit) olarak gönderdim.

## Adımlar

### Adım 1: Makineyi tanıma
`free -h`, `df -h /`, `nproc` ve `ip -br addr` komutlarıyla ortamın kaynaklarını kontrol edip `kanitlar/1-makine.txt` dosyasına yazdım. Makinede 7.7Gi bellek (7.1Gi kullanılabilir), kök dizin `/` için 1007G toplam alan (%1 dolu), 12 işlemci çekirdeği ve `eth0` arayüzünde `172.28.105.0/20` IP adresi görünüyor.

### Adım 2: Kulüp klasörü ve izinler
`kulup` grubunu (GID 1001) oluşturup `yavuz` kullanıcısını bu gruba ekledim. `/srv/kulup` klasörünün sahibini `yavuz`, grubunu `kulup` yaptım ve `chmod 775` ile sahibi ve gruba yazma dahil tam yetki (`drwxrwxr-x`), diğerlerine okuma ve girme izni verdim; çıktıları `kanitlar/2-klasor.txt` dosyasına kaydettim.

### Adım 3: Nginx web sunucusu
Nginx 1.24.0 paketini kurdum ve `/etc/nginx/sites-available/default` dosyasında yalnızca üç satırı değiştirdim: IPv4 ve IPv6 `listen` portlarını `8382`, kök dizini (`root`) `/srv/kulup` yaptım. `sudo nginx -t` kontrolü başarılı olunca servisi yeniden başlattım ve açılışta otomatik çalışacak şekilde etkinleştirdim; durum ve ayar kopyası `kanitlar/3-nginx.txt` ile `kanitlar/3-nginx-ayar.txt` dosyalarında duruyor.

### Adım 4: Duyuru betiği ve cron
`duyurular.txt` dosyasına ilk olarak 3 etkinlik satırı yazdım ve `duyuru.sh` betiğinde `SAYI` satırını `cat "$KAYNAK" | wc -l`, `ZAMAN` satırını `date` ile tamamladım. Betiğe `chmod +x` izni verip çalıştırdım, ardından `crontab` içine tam yolla (`*/5 * * * * /home/yavuz/kulup-sunucu/duyuru.sh`) ekledim; 4. duyuruyu ekledikten sonra `16:20` civarında cron betiği çalıştırıp `/srv/kulup/index.html` sayfasını 4 duyuruya güncelledi.

### Adım 5: Ağdan kontrol
`ss -tln | grep 8382` ile Nginx'in hem IPv4 (`0.0.0.0:8382`) hem IPv6 (`[::]:8382`) üzerinde `LISTEN` durumunda olduğunu doğruladım. `curl -sI http://localhost:8382` isteğinden `HTTP/1.1 200 OK` yanıtı aldım ve Windows tarafındaki `http://localhost:8382` isteği de güncel 4 duyuruluk HTML sayfasını döndürdü.

### Adım 6: Günlükler
`journalctl -u nginx --no-pager | tail -n 5` ile servisin durdurma ve başlatma kayıtlarını, `sudo tail -n 5 /var/log/nginx/access.log` ile gelen `HEAD /` ve `GET /` HTTP 200 isteklerini `kanitlar/6-gunluk.txt` dosyasına aldım.

### Adım 7: Yedekleme
Ev dizinimde `~/yedek` klasörünü açıp `/srv/kulup` içeriğini `tar -czf` ile `kulup-2026-12-19.tar.gz` (526 bayt) arşivine yedekledim. `ls -lh ~/yedek` ve `tar -tzf` çıktılarıyla arşivin `srv/kulup/` ve `srv/kulup/index.html` dosyalarını içerdiğini doğrulayıp `kanitlar/7-yedek.txt` dosyasına kaydettim.

## Yapay Zeka Kullanımı
WSL'de Ubuntu 24.04 kurulumu ve `systemd` yapılandırması, Nginx ayar değişikliğinin doğrulanması, komut parametrelerinin kontrolü, cron testinin takibi ve `README.md` metninin düzenlenmesi sırasında yapay zeka desteğinden yararlandım. Tüm komutlar yerel Ubuntu ortamında çalıştırıldı ve çıktıları doğrudan bu makineden üretildi.
