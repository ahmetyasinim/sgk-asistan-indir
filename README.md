# SGK Asistan

Mali müşavirler için masaüstü yardımcı program. Mükelleflerinizin SGK işlemlerini tek ekrandan, mükellef mükellef yapar:

- **İşe giriş / işten çıkış listesi:** seçtiğiniz tarih aralığında, tüm mükellefler için, Excel raporu olarak
- **Bildirge PDF'leri:** işe giriş ve işten ayrılış bildirgelerini SGK'dan PDF olarak indirir
- **Raporlu personel:** istirahat raporu alan çalışanları listeler (SGK'da hiçbir raporu onaylamaz, yalnızca okur)
- **Maaş maliyet hesabı:** netten brüte / brütten nete, işverene toplam maliyet

## İndir ve kur

1. Sağdaki **Releases** bölümünden en son sürümü açın ve `SGK_Asistan_Kurulum_x.x.x.exe` dosyasını indirin.
2. Dosyaya çift tıklayın. Windows "bilgisayarınızı korudu" derse **Ek bilgi → Yine de çalıştır**'a basın
   (program imzasız olduğu için bu uyarı çıkar).
3. Sihirbazda **İleri → Kur** deyin. Yönetici izni gerekmez.
4. İlk açılışta bir **ana parola** belirleyin ve mükellef listenizi Excel'den içe aktarın.

**Gereken:** Windows 10 veya 11 (64 bit) ve Microsoft Edge (Windows'ta hazır gelir).

## Güvenlik

- Mükelleflerin SGK şifreleri yalnızca **sizin bilgisayarınızda**, ana parolanızla şifrelenmiş olarak saklanır.
  Hiçbir sunucuya gönderilmez.
- Güvenlik kodunu (captcha) her zaman siz görür ve yazarsınız.
- SGK'nın sorgu ekranının kapalı olduğu mesai saatlerinde program sorgu başlatmaz.

## Verileriniz nerede?

| Ne | Nerede |
|---|---|
| Mükellef listesi, ayarlar, kayıtlar | `%LOCALAPPDATA%\SGK Asistan` |
| Excel raporları ve PDF'ler | `Belgeler\SGK Asistan Raporları` |

Programı kaldırdığınızda (Ayarlar → Uygulamalar → SGK Asistan → Kaldır) bu klasörler **silinmez**.

## Güncelleme

Yeni sürümü indirip kurmanız yeterli. Eski sürümün üzerine kurulur, mükellef listeniz ve raporlarınız yerinde kalır.

## Sorun ve öneri

- GitHub: [github.com/ahmetyasinim](https://github.com/ahmetyasinim)
- Instagram: [@ahmet.yasinim](https://www.instagram.com/ahmet.yasinim/)

Hata bildirirken programdaki **Ayarlar → Kayıtlar** klasöründen günün log dosyasını ekleyin (içinde şifre bulunmaz).

---

Made by **Ahmet Yasin Koca**
