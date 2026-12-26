# V-Navlungo

**Shopify'daki iadelere kargo kodu alan, numarayı siparişe yazan ve iadeyi teslim edilene kadar izleyen program.**

![.NET](https://img.shields.io/badge/.NET_Framework_4.7.2-WinForms-512BD4?logo=dotnet&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify-GraphQL-95BF47?logo=shopify&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)

https://github.com/user-attachments/assets/5c18850c-0c6e-440d-9404-cebadde00f73

Tanıtım filmi: 1 dk 26 sn, sesli · [filmi indir](assets/tanitim.mp4?raw=true) · [altyazı](assets/tanitim-altyazi.srt)

**Durum:** Firmanın iade işlemlerinde kullanıldı. Kaynak kodu kapalı, bu sayfa projeyi anlatıyor.

## Sorun

Her iade iki ayrı ekranda elle işleniyordu: kargo panelinde kod oluşturuluyor, sonra Shopify'da iade onaylanıp numara yazılıyordu. Aynı iadeye yanlışlıkla iki kod alınırsa iki kargo ücreti çıkıyordu.

## Çözüm

Program bekleyen iadeleri Shopify'dan topluyor, kargo panelini bir çalışan gibi kullanıp kodu alıyor, Shopify'da iadeyi onaylayıp numarayı yazıyor. Yoldaki iadeleri de izliyor ve teslim edilenleri Telegram'dan bildiriyor.

Asıl zor kısım kodu almak değildi. İşlem yarıda kalırsa ikinci bir kod alınmaması gerekiyordu. Bu yüzden program "Oluştur" düğmesine basmadan önce iadeyi kalıcı bir deftere yazıyor.

## Firmaya ne kattı

- Firma, iadeleri iki ekranda elle işleme yükünden kurtuldu.
- Siparişe yanlış numara yazılma ve aynı iadeye iki kez ücret ödenme riski azaldı.
- Teslim edilen iadeler için kargo panelini tek tek kontrol etmeye gerek kalmadı.

## Nasıl çalışıyor

```mermaid
flowchart TD
    A["Bekleyen iade"] --> B{"Defterde kodu var mı?"}
    B -->|Evet| G["Shopify adımına aynı kodla devam et"]
    B -->|Hayır| C["Deftere yaz"]
    C --> D["Kargo panelinde kodu oluştur"]
    D --> E{"Kod okunabildi mi?"}
    E -->|Evet| G
    E -->|Hayır| F["İadeyi kilitle, çalışana bırak"]
    G --> H["Shopify'da onayla, numarayı yaz"]
    H --> I["Teslim edilene kadar izle"]
```

## Öne çıkan teknik kararlar

- **Önce defter, sonra düğme.** Program kapansa bile defterdeki iade için yeniden kod almıyor.
- **Emin değilse duruyor.** Kod okunamazsa ikinci kez denemiyor, iadeyi `ManuelKontrol` durumunda kilitleyip çalışana bırakıyor.
- **Tarayıcıyı aynı anda tek iş kullanıyor.** Kod alma ve kargo izleme sıraya giriyor (`SemaphoreSlim`).
- **Teslim için iki kontrol şart.** Bir kargo, listede art arda iki taramada görünmezse teslim edilmiş sayılıyor. Tek seferlik bir yükleme sorunu yanlış bildirim üretmiyor.

## Teknolojiler

| Alan | Kullanılanlar |
|---|---|
| Uygulama | C#, .NET Framework 4.7.2, WinForms, DevExpress |
| Shopify | GraphQL Admin API, ShopifySharp |
| Kargo paneli | Playwright, AngleSharp |
| Veri | SQLite |
| Bildirim | SignalR, Telegram |

Yaklaşık 5.600 satır kod.

## Ekranlar

![İade kodu defteri: ShopifyTamam, Olusturuluyor, KodAlindi ve ManuelKontrol durumundaki iadeler](assets/iade-defteri.png)

İade defteri. #D2010'un kodu okunamamış, program iadeyi kilitleyip çalışana bırakmış.

| | |
|---|---|
| ![Shopify'da bekleyen iadelerin listesi](assets/iade-listesi.png) Bekleyen iadeler | ![Yoldaki iadelerin kargo durumları](assets/kargo-takip.png) Yoldaki iadeler |

Görsellerdeki ve filmdeki bütün sipariş, müşteri ve kargo bilgileri kurgusal.

## Rolüm

Programı tek başıma geliştirdim: iade sürecinin incelenmesi, iki sistemin bağlanması, hata durumlarının planlanması, geliştirme, kurulum ve destek.

Kod bir firmaya ait olduğu için açık değil. Teknik görüşmede programı ve kararlarımı ekran paylaşarak anlatabilirim.

[LinkedIn](https://linkedin.com/in/furkan-karapinar) · [furkankarapinar.2003@gmail.com](mailto:furkankarapinar.2003@gmail.com) · [Diğer projelerim](https://github.com/furkan-karapinar)

<details>
<summary>English summary</summary>

V-Navlungo automates e-commerce returns. It collects pending returns from Shopify, creates the shipping code in the carrier panel through browser automation, approves the return and writes the tracking number back to Shopify, then follows the parcel until delivery. Its main concern is never buying two codes for one return: every return is written to a persistent ledger before the code is created, and if the code cannot be read the return is locked for an employee. C#, Shopify GraphQL, Playwright, SQLite. I was the sole developer. The source code is private.
</details>

<sub>Filmin seslendirmesi yapay sesle (XTTS-v2) üretildi. [Ses modelinin lisansı](https://huggingface.co/coqui/XTTS-v2/blob/main/LICENSE.txt)</sub>
