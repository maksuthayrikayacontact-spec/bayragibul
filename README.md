# Bayrağı Bul

**Gerçek görüntüleri izle, yöresel müziği dinle, bayrağı bul.**

Bir ülkeden gerçek bir video oynar, o ülkenin yöresel müziği çalar. Altta isimsiz dört bayrak çıkar ve süre bitmeden doğru bayrağı seçmen gerekir.

### ▶ Hemen oyna: https://maksuthayrikayacontact-spec.github.io/bayragibul/

Kurulum ve hesap gerekmez; telefonda ya da bilgisayarda tarayıcıda açılır.

---

## Nasıl oynanır

1. Her soruda bir ülkenin **15 saniyelik gerçek videosu** oynar ve **yöresel müziği** çalar.
2. Altta isimsiz **4 bayrak** vardır: biri doğru, üçü yanlış.
3. Süre bitmeden doğru bayrağa dokun. Hızlı cevap ek puan getirir.
4. **3 canın** var. Canların biterse seviye baştan başlar ve puanın sıfırlanır.

## Oyun modları

| Mod | Açıklama |
|---|---|
| **Dünya Turu** | 5 seviye × 10 ülke = 50 ülke. Seviyeler Başlangıç, Gezgin, Kâşif, Uzman ve Usta. Kalan her can bir yıldızdır. |
| **Hayatta Kalma** | Sonsuz mod. Süre giderek kısalır, 3 yanlışta biter. En yüksek puanın rekor olarak saklanır. |
| **Günün Meydan Okuması** | Her gün herkese aynı 10 ülke sorulur. Kaç gün üst üste oynadığın sayılır. |

## Zorlaştıran ayrıntılar

- **Seri çarpanı:** üst üste doğru cevap puan çarpanını artırır: 3'te ×1.5, 5'te ×2, 8'de ×3.
- **Benzer bayraklar:** seviye ilerledikçe yanlış şıklar doğru bayrağa benzer renkli bayraklardan seçilir.
- **Kısalan süre:** seviyeye göre 15 / 13 / 11 / 10 / 8 saniye.
- **Bulanık video:** 4. ve 5. seviyede video bulanık başlar ve zamanla netleşir.
- **Joker 50:50:** oyun başına bir kez iki yanlış bayrağı kaldırır.
- Her cevaptan sonra ülkenin **adı ve başkenti** gösterilir.

## Telefona uygulama gibi kurmak

**iPhone:** Bağlantıyı **Safari**'de aç → alttaki **Paylaş** düğmesine dokun → **Ana Ekrana Ekle**. Oyun kendi simgesiyle, adres çubuğu olmadan tam ekran açılır.

**Android:** Bağlantıyı Chrome'da aç → sağ üstteki menü → **Ana ekrana ekle**.

## Ülkeler

Türkiye, ABD, Japonya, Brezilya, İtalya, Fransa, Almanya, Birleşik Krallık, Çin, İspanya, Meksika, Hindistan, Rusya, Kanada, Avustralya, Yunanistan, Mısır, Güney Kore, Arjantin, Hollanda, İrlanda, Portekiz, İsveç, Norveç, İsviçre, Fas, Suudi Arabistan, Avusturya, Kenya, Tayland, Peru, Küba, Gana, İran, Endonezya, Vietnam, Polonya, Ukrayna, Nijerya, Yeni Zelanda, Azerbaycan, Çekya, Macaristan, Nepal, İzlanda, Finlandiya, Şili, Kolombiya, Filipinler ve Danimarka.

Bunlara ek olarak 95 ülkenin bayrağı yanlış şık olarak çıkar; toplamda 145 bayrak vardır.

## Proje yapısı

```
index.html      Oyunun tamamı (HTML, CSS, JavaScript ve 145 bayrak)
v/XX.mp4        Ülke videoları (15 sn, 360p, H.264, sessiz)
m/XX.mp3        Yöresel müzikler (45 sn, 96 kbps)
manifest.json   Ana ekrana eklenince uygulama gibi açılması için
icons/          Uygulama simgeleri
KAYNAKLAR.md    Her video ve müziğin sahibi ve lisansı
```

`XX` ülkenin iki harfli kodudur (TR, JP, BR…). Herhangi bir derleme adımı yok: bu klasörü bir web sunucusunda yayınlamak yeterli.

## Kaynaklar ve lisanslar

- **Videolar ve müzikler:** hepsi [Wikimedia Commons](https://commons.wikimedia.org)'tan alındı ve serbest lisanslıdır (CC BY, CC BY-SA, kamu malı). Her birinin sahibi, lisansı ve bağlantısı [KAYNAKLAR.md](KAYNAKLAR.md) dosyasında ve oyundaki **Video ve müzik kaynakları** ekranında yazıyor.
- **Bayraklar:** [country-flag-icons](https://github.com/catamphetamine/country-flag-icons) (MIT lisansı).
- **Yazı tipi:** Plus Jakarta Sans (Google Fonts, SIL Open Font License).
