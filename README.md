# Hücre · vegi

**Haritadaki su ve karbondioksit kaynakları tükendiğinde ATP üretimini sürdürebilir misin?**

Hücre, fotosentez ve hücresel solunum arasındaki ilişkiyi bir otomasyon oyununa dönüştürüyor. Kloroplast ile mitokondri arasına bantlar döşe, üretimden çıkan maddeleri yeniden kullan ve teslimat yaparak haritayı genişlet.

[**Tarayıcıda oyna**](https://cilginmucit.github.io/vegi/) · [Çevrimdışı indir (.zip)](https://github.com/cilginmucit/vegi/archive/refs/heads/main.zip) · [Kaynak kodu](./index.html) · [Hata bildir](https://github.com/cilginmucit/vegi/issues)

![Örnek üretim hattı. Soldaki kloroplast ile sağdaki mitokondri, ortadaki Güneş’in çevresinden geçen bantlarla birbirine bağlı.](./vegi-cycle.jpg)

*Üstteki iki hat glikoz ve oksijeni mitokondriye taşır. Alttaki hatlar su ve karbondioksiti kloroplasta geri getirir.*

## İlk teslimat

1. [Oyunu aç](https://cilginmucit.github.io/vegi/). İlk açılışta örnek üretim hattı çalışmaya başlar.
2. Örnek haritada sağdaki turuncu mitokondriyi bul. Sağ alt köşesinden çıkan kısa bant ATP taşır.
3. **Bant** aracını (`1`) seç. Kısa bandın ucundan tutup sağ kenardaki mavi **ATP** bloğuna kadar sürükle.
4. Teslimat sayacı hedefe ulaştığında blok açılır. Kazandığın alana yeni hatlar kurabilirsin.

![Mitokondrinin ATP çıkışından doğu sınırına uzanan bant ve 15 ATP’den 4’ünün teslim edildiğini gösteren sayaç.](./vegi-atp.jpg)

*Bu örnekte istenen 15 ATP’nin 4’ü teslim edildi. Görevler haritaya göre değişebilir.*

Kendi düzenini sıfırdan kurmak için `Esc` menüsünden **Boş harita oluştur** seçeneğini kullan. Yeni harita mevcut kaydın üzerine yazılır. Önce **Kaydı indir** ile bir yedek alabilirsin.

## Üretim döngüsü

Güneş sınırsız ışık sağlar. Haritadaki diğer kaynaklar ise 10 birim verdikten sonra tükenir. Uzun süre çalışan bir hat kurmak için bir organelin çıktısını diğerinin girdisi olarak kullan.

| Organel | Girdiler | Çıktılar |
| --- | --- | --- |
| Kloroplast | Işık, su ve karbondioksit | Glikoz ve oksijen |
| Mitokondri | Glikoz ve oksijen | ATP, su ve karbondioksit |

**Üretim durduğunda** organele tıklayarak stoklarını ve eksik girdilerini kontrol et. Haritada koyu bölmeler girişleri, açık bölmeler çıkışları gösterir. Kloroplastın iki ışık girişinden birini bağlamak yeterlidir.

**Hatlar kesiştiğinde** dik açıyla geçen bantlar otomatik olarak köprü oluşturur. Böylece bir hat tıkansa bile diğeri çalışır. Düz bir bandın ortasından yeni bir hat başlatarak akışı iki kola ayırabilirsin.

**Hız görevlerinde** teslimatın ne kadar sürede yapıldığı önemlidir. Tek bant bir oyun saniyesinde en fazla 2 ürün taşır. 4 ürün/sn isteyen bir blok için iki bandı aynı anda tam kapasiteyle besle. Oyunu 4× hızlandırmak tek bandın kapasitesini artırmaz.

> [!WARNING]
> Koful tek türden 40 birim depolar. ATP’yi doğrudan teslimat noktasına gönder. Oyunda ATP giren koful patlar, çevresindeki bantları yok eder ve etkilenen görevleri kalıcı olarak kilitler. Bu işlem geri alınamaz.

### Sınıfta denenebilecek bir soru

Örnek hatta kloroplasta dönen su bandından bir kare sil. ATP üretimi hemen mi duruyor? Bandın üzerinde kalan suyu ve iki organelin stoklarını takip et. Ardından bağlantıyı yeniden kurup üretimin nasıl değiştiğini gözlemle.

Oyundaki her simge bir üretim birimini temsil eder. Tepkime katsayıları ve ATP verimi oynanış için sadeleştirilmiştir. Bantlar ve koful patlaması gibi mekanikler gerçek hücre davranışlarını temsil etmez.

## Çevrimdışı oynama

[ZIP arşivini indir](https://github.com/cilginmucit/vegi/archive/refs/heads/main.zip), çıkar ve `index.html` dosyasını tarayıcında aç. Oyun için tek başına bu dosya yeterli. Web sürümündeki ilerlemeni çevrimdışı sürüme taşımak için kayıt dosyanı dışa aktar.

## Kontroller ve kayıt

| İşlem | Kontrol |
| --- | --- |
| Bant, köprü, kloroplast, mitokondri, koful | Sırasıyla `1`–`5` |
| Hat çizme veya yapı yerleştirme | Sol tuşla sürükle veya tıkla |
| Yönü döndürme | `R` |
| İnceleme moduna geçme | `V` veya sağ tık |
| Haritada gezinme ve yakınlaştırma | `WASD`, yön tuşları veya sağ tuşla sürükleme · Fare tekerleği |
| Güneş’e veya sıradaki göreve gitme | `O` veya `G` |
| Yalnızca bant yüklerini temizleme | `C` ardından alan seç |
| Yapıları silme | `Del` ardından alan seç |
| Geri alma ve yineleme | `Ctrl+Z` ve `Ctrl+Y` |
| Duraklatma ve sürdürme | `Boşluk` |
| Ses, yardım, menü | `M`, `H`, `Esc` |

Dokunmatik ekranda bir parmakla hat çizebilir, iki parmakla haritayı kaydırıp yakınlaştırabilirsin.

Oyun, tarayıcı izin verdiğinde ilerlemeni `localStorage` içinde otomatik olarak saklar. Başka bir tarayıcıya veya cihaza geçmek için **Kaydı indir** ile aldığın `Hucre-kayit.json` dosyasını **Kayıt yükle** ile aç.

## Kodun yapısı

Oyun mantığı, arayüz, piksel görselleri ve yazı tipi tek bir [HTML dosyasında](./index.html) yer alır. Simülasyon tarayıcıda çalışır. Derleme adımı, paket kurulumu veya sunucu tarafında çalışan bir uygulama gerekmez.

- **Simülasyon** — `World.step()` her 500 ms oyun süresinde bir çalışır. Canvas 2D çizimleri `requestAnimationFrame` ile ayrı bir döngüde yenilenir.
- **Taşıma** — `move()` önce hangi yüklerin ilerleyebileceğini hesaplar, ardından hareketleri birlikte uygular. Bu sayede dolu bir halkadaki ürünler aynı adımda yer değiştirebilir.
- **Üretim** — `RECIPES` organellerin bağlantı düzenini tanımlar. `operate()` stokları kontrol eder ve ürünleri çıkışlara aktarır.
- **Harita** — `parcelAt()` ve `parcelGoal()` yeni bölgeleri ve görevleri dünya tohumu ile koordinatlardan hesaplar.

`F3` panelinden kare süresini, simülasyon hızını, bantlardaki yükleri ve üretilen ATP miktarını izleyebilirsin.

## Geliştirme süreci

Hücre, *vibe coding* yaklaşımıyla geliştirdiğim ilk proje. Kod üretimi ve düzenleme aşamalarında ChatGPT’den (GPT-6.3 Astra) destek aldım. Oyun çalışırken herhangi bir yapay zekâ hizmetine bağlanmaz.

## Lisans

Oyunun kaynak kodu [GNU Genel Kamu Lisansı v3.0](./LICENSE) kapsamında yayımlanmıştır. Gömülü Roboto yazı tipi [SIL Open Font License 1.1](https://openfontlicense.org/) kapsamındadır. Yazı tipinin telif bildirimi ve lisans metni `index.html` dosyasının sonunda bulunur.
