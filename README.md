# ZepMetinMarket

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-17%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Oyuncuların dünyada fiziksel tezgâh kurarak çevrimdışıyken bile eşya satabildiği Metin2 tarzı oyuncu pazarı eklentisi. Satış onay menüsü, çevrimdışı eşya toplama deposu, hologramlar ve bölge kısıtlamalarıyla güvenli ticaret sunar.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Çevrimdışı Oyuncu Pazarları:** Oyuncular oyundan çıksa bile pazarları açık kalır; satış gelirleri ve kalan eşyalar güvenle saklanır.
- **Geri Dönüş ve Toplama Menüsü:** Süresi dolan veya kapatılan pazarlardaki eşyalar `/pazartopla` menüsünden kayıpsız geri alınır.
- **Vault ve Kredi Desteği:** Vault ekonomisinin yanında PlaceholderAPI/LeaderOS üzerinden kredi bakiyesiyle satış desteği.
- **WorldGuard Bölge Kontrolü:** Pazarların yalnızca izin verilen alanlarda kurulmasını sağlayan bölge denetimi.
- **Hologram ve NPC Görünümü:** FancyHolograms ve FancyNpcs ile uyumlu tezgâh görünümü ve fiyat bilgilendirmesi.
- **HikariCP Veritabanı:** Pazar verileri ve bekleyen eşyalar için bağlantı havuzlu veritabanı altyapısı.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.20+ | Zorunlu |
| Java 17+ | Zorunlu |
| Vault | Zorunlu |
| WorldGuard | Opsiyonel (pazar kurulum bölgesi kısıtlaması) |
| PlaceholderAPI / LeaderOS | Opsiyonel (kredi para birimi desteği) |
| FancyHolograms / FancyNpcs | Opsiyonel (pazar hologram ve NPC görünümü) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/zepmarket [reload\|giveitem <oyuncu>]` | `/zep`, `/zmarket`, `/pazar` | Ana pazar menüsünü açar veya yönetir | Herkes / `zepmetinmarket.admin` |
| `/pazartopla` | `/pazaral`, `/markettopla` | Çevrimdışıyken pazardan dönen ürünleri toplama menüsünü açar | Herkes |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `zepmetinmarket.admin` | Başkasının pazarını yönetme, eşya verme ve yenileme | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
