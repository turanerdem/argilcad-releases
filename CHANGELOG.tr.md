<div align="right">

🇬🇧 [English](CHANGELOG.md)

</div>

# Değişiklik Günlüğü

ArgilCAD'deki tüm önemli değişiklikler bu dosyada belgelenir.

Biçim [Keep a Changelog](https://keepachangelog.com/tr/1.1.0/) temel alınarak
hazırlanmıştır ve bu proje [Anlamsal Sürümleme](https://semver.org/lang/tr/)
kurallarına uyar.

## [1.0.15] - 2026-12-11

İlk seferde doğru çıkan baskılar; bunları fiyatlamanın, satmanın ve
paylaşmanın yolu. Bu güncelleme zorunludur.

### Eklendi

- **Basılabilirlik puanı.** Her baskı 100 üzerinden bir puan alır, her
  tabla kendi puanını; Zaman Çizelgesi her sürümün puanı nasıl
  değiştirdiğini gösterir.
- **Tek tıkla baskı düzeltmeleri.** Bir duvar, delik ya da boşluk fazla
  inceyse ve onu modelinizin bir ölçüsü belirliyorsa, bulgu düzeltmeyi
  önerir ("Duvar kalınlığı 0.6 → 0.8 mm") ve ardından işe yarayıp
  yaramadığını söyler.
- **Fiyat teklifi.** Dosya › Fiyat teklifi… müşteriniz için bir PDF teklif,
  sizin için ayrı bir maliyet dökümü hazırlar.
- **Yayın paketi.** Printables, MakerWorld ve Creality Cloud için her
  sitenin biçimlerinde görseller, dosyalar, yazılmış bir açıklama ve adım
  adım yükleme notları.
- **Gerçek şekle göre dizme.** Parçalar birbirinin köşesine ve deliğine
  yerleşir, bir tabla kazandıracaksa açılı da yatabilir; tabladan uzun bir
  parça kesilmek yerine çaprazına yatırılır.
- **Dayanıma göre yön.** Parçanın nereden tutulduğunu ve kuvvetin nereye
  bindiğini işaretleyin; katmanları yükü taşıyacak şekilde yatırılır. Dik
  duran ince pimler ve kollar belirtilir.
- **Duraklatma ve renk değişimi.** Mıknatıs ya da somun yuvaları baskıyı
  doğru katmanda duraklatır; tek filamentli yazıcıda üst üste gelen renkler
  için filament değişimi eklenir.
- **Geçme ayarı ölçümü.** Küçük bir test parçasını bir kez basın; pimler,
  kamalar, geçmeli bağlantılar ve yapay zekâ yazıcınızın gerçek boşluğunu
  kullanır.
- **Daha iyi baskı dosyaları.** Boyanmış destekler, dilimleyiciniz için
  tabla resmi, daha sağlam vida delikleri ve yatay basılırken destek
  istemeyen yuvarlak delikler.
- **Doğrudan yazıcıya baskıda daha fazlası.** Creality K1, K2, Hi ve
  Ender-3 V3 aileleri için profiller (şimdiye dek yalnızca K1'de basıldı),
  her nozül çapı, kısa bir İnce ayar, türe ya da hıza göre renklenen
  katman katman önizleme, arka planda dilimleme, G-code'u USB bellek için
  kaydetme ve baskı bitince bildirim.
- **Daha küçük alet kutuları.** Alet yuvaları gerçek dış hatlarına göre
  dizilir.
- **Yapay zekâ asistanları** fiyat teklifi ve yayın paketi hazırlayabilir.

### Değişti

- Daha hızlı: büyük bir içe aktarılmış modeli yeniden çalıştırmak yaklaşık
  üçte bir sürede biter, ilk baskı yerleşimi dakikalar yerine saniyeler
  sürer ve uygulama boştayken daha az güç harcar.
- Parçalar en az destek gerektiren yüzlerine çevrilir.
- USB bellek için kaydedilen bir G-code, siz basıldığını söyleyene dek
  makaranızdan düşülmez.
- Güvenlik ve kararlılık iyileştirmeleri.
- Yapay zekâ asistanları: bu sürüm, yeni araçları listeleyen argilcad-mcp
  0.1.8 ile çalışır. `npx` onu kendiliğinden alır; Claude Desktop
  kullananlar eklentiyi yeniden indirir.

## [1.0.14] - 2026-11-25

Kendi modellerinizi getirin, filamentinizi takip edin, doğrudan yazıcınıza
basın. Bu güncelleme zorunludur.

### Eklendi

- **Kendi modelinizi içe aktarın.** Bir STEP, STL, 3MF veya GLB dosyası
  açın (Dosya › İçe aktar… ya da görüntüleyiciye bırakın) ve modelleme
  araçlarıyla üzerine kurun; kendi başına ya da modelinizin yanında bir
  parça olarak. Dosya cihazınızda kalır.
- **İçe aktarılan modeli parametrik yapın** (Starter ve Pro, deneysel).
  Delikleri, yuvarlatmaları ve pahları değiştirebileceğiniz ölçülere
  dönüşür; basit bir parça parametrik kod olarak yazılabilir ya da yapay
  zekâ tarafından yeniden kurulup dosyanızla karşılaştırılır.
- **Atölyem.** Yazıcılarınız ve filament makaralarınız tek yerde, 3D baskı
  bölümünün en üstünde.
- **Filament envanteri ve baskı maliyeti.** Makaralarınızı tutun, her
  baskının ne kadar harcadığını ve neye mal olduğunu görün.
- **Gerçek filamentler adıyla.** Bir üreticinin serisini ve rengini filament
  kataloğundan seçin; makara penceresinde ve Stüdyo'da.
- **Baskı tablasında destekler.** Dilimlemeden önce desteklerin nereye
  geleceğini görün; istediğiniz yerden kaldırın ya da ekleyin.
- **Doğrudan yazıcınıza basın** (masaüstü, deneysel; şimdilik Creality K
  serisi). Bir tablayı dilimleyip yerel ağınız üzerinden gönderin, baskıyı
  üst çubuktan izleyin.
- **Model üzerinde döndürün ve taşıyın.** Döndür parçanın üzerinde halkalar,
  Taşı oklar gösterir; taşınacak parçayı doğrudan modelde seçin, noktadan
  noktaya taşıyın ya da bir kopya çıkarın.

### Değişti

- Güvenlik ve kararlılık iyileştirmeleri.
- Yapay zekâ asistanları: bu sürüm, içe aktarılan modeller için araçlar
  ekleyen argilcad-mcp 0.1.7 ile çalışır. `npx` onu kendiliğinden alır;
  Claude Desktop kullananlar eklentiyi yeniden indirir. 0.1.6'dan eski
  bağlayıcılar artık masaüstü uygulamasına bağlanmaz.
- Kod paneli tek bir Uygula düğmesiyle biter; baskı için parça kesmek kendi
  tablasında çizilir.

### Düzeltildi

- İt/çek artık yuvarlatılmış ve eğri yüzlerde çalışır.
- Malzemeler bölümünde filament renkleri.

## [1.0.13] - 2026-11-15

İlk andan hazır bir proje, cetvelde çevrilen ölçüler ve elle dizilen baskı
tablası. Bu güncelleme zorunludur.

### Eklendi

- **Hemen başlayın.** Yeni bir proje, değiştirmeye hazır bir Gridfinity
  kutusuyla açılır; komut kutusu örnekleri bir dokunuş uzakta sunar.
- **Ölçüyü çevirin, modeli görün.** Her örnek ve üretilen her model,
  ölçüleri parametre olarak açılır. Onları bir cetvelde çevirin (açı için
  bir kadran, seçenek için bir anahtar); bıraktığınızda model yeniden
  oluşur. Yavaşladığınızda cetvel daha ince adımlara geçer.
- **Baskı tablasını elle dizin.** Bir parçayı sürükleyin, çevirin, başka
  bir tablaya taşıyın, kopyasını ekleyin, tablayı kilitleyin, geri alın.
  Parçanın hangi yüzü üstüne yatacağını, gerçekten oturabileceği yüzler
  arasından seçin.
- **Baskı için parçayı elle kesin**: her yerden ve her açıyla; parçaları
  pim, kırlangıç kuyruğu, M3 vida, geçmeli pim ya da yapıştırıcıyla
  birleştirin.
- **Parça parça dışa aktarın.** Dışa Aktar menüsü, her biçimin çok parçalı
  bir modelle ne yaptığını söyler; her parçayı ayrı bir dosya olarak (tek
  bir zip) ya da yalnızca seçtiğiniz parçayı kaydedebilir.
- Yapay zekâ asistanları: bağlı oturumları Ayarlar'da görün, birini
  duraklatın ya da yerini başka bir yapay zekâ istemcisine bırakın.

### Değişti

- Güvenlik ve kararlılık iyileştirmeleri.
- Yapay zekâ asistanları: bu sürüm argilcad-mcp 0.1.6 ile çalışır. `npx`
  onu kendisi alır; Claude Desktop kullananlar uzantıyı yeniden indirsin.
- Kullanım verisi sorusu artık uygulamanın altında bir şerit; siz yanıt
  verene kadar hiçbir şey gönderilmez.
- Hesap hizmetlerine ulaşılamadığında da uygulama açılır ve bunu söyler.

### Düzeltildi

- Parametre panelinde sayılar ve birimler alanlarına sığıyor.

## [1.0.12] - 2026-11-03

Yeni bir yan panel, modelin yapım adımları ve elle yerleştirdiğiniz bir
alet kutusu düzenleyicisi.

### Eklendi

- **Yapım adımları.** Yan panel modelin nasıl kurulduğunu adım adım
  gösterir — kodun kendi aşamaları ve aralarındaki modelleme araçları. Bir
  adıma dokunup kodunu açın ya da modelin üzerinde çizdirip neyi ekleyip
  neyi çıkardığını görün. Zaman çizelgesi her sürümün hangi adımları
  değiştirdiğini söyler.
- **Alet kutusunu elle yerleştirin.** Cepleri sürükleyin, döndürün, parmak
  oyuklarını kaydırın; kontrol siz ilerledikçe çalışır. Birden çok
  fotoğraftan alet alın, bir aleti birden fazla kez ekleyin, ters yüzüyle
  yerleştirin, tepsileri katlar hâlinde üst üste koyun. Yerleşim kodda
  saklanır; yeniden açtığınızda bıraktığınız gibi görünür.
- **Yazıcınızdan büyük kutu ve tepsiler** parçalar hâlinde basılır —
  Gridfinity kutusu ızgara çizgileri boyunca. Yazıcınızı bir kez seçin;
  düzenleyici nereden kesileceğini gösterir.
- **İstiflenebilir tepsiler**, kenar ve parmak oyuklarıyla.
- Bir tasarımın fotoğrafları, üretildikten sonra da istem kutusunda kalır;
  ölçümlerine bir dokunuş uzaklıkta.
- AI asistanları: *show build step* bir adımı modelinizin üzerinde çizer.

### Değişti

- **Yeni yan panel**: bir seferde bir bölmenin açık olduğu bir ray, altına
  isteğe bağlı sabitlenen ikinci bir bölme ve bakılması gerekenler için
  rozetler. Kod bölmesinin iki yüzü var, Parametreler ve Kod; çalıştırma
  konsolu ikisinin altında bir çekmece. Telefonlarda bölmeler modelin
  üzerinde bir sayfa olarak açılır.
- Daha hızlı üretim.
- Fotoğraflar için daha anlaşılır ölçüm ekranı ve fotoğraftan baskıya hazır
  modele daha akıcı bir yol.

### Düzeltildi

- Kod düzenleyicinin yatay kaydırma çubuğu.
- Web uygulamasında fotoğraf yükleme.
- Web uygulaması daha seyrek yeniden indirilir.

## [1.0.11] - 2026-11-01

Teknik resimler, fotoğraftan modeller ve nereye bakacağını bilen bir
Stüdyo kamerası.

### Eklendi

- **Teknik resim.** Araç çubuğundaki Teknik Resim düğmesi beş stilde tam bir
  çizim düzenleyicisi açar — Klasik (ISO), Blueprint, Whiteprint, CAD gece ve
  Aydınger üzerine kurşun kalem. Paftalar, görünüşler (kesit ve patlatılmış
  görünüşler dahil), model değiştikçe onu izleyen otomatik ölçüler; havşa,
  yuva ve derinliğiyle belirtilen delikler, antet ve parça listesi.
  Varsayılan ISO, ABD'de ASME. PDF, SVG ve DXF olarak dışa aktarım. Çizim
  ücretsizdir; ölçülerin **AI kontrolü** Starter ve Pro ile gelir.
- **Fotoğraftan modeller** (Starter ve Pro). Aletlerinizi bir A4 ya da Letter
  kâğıdın üzerinde veya bir banka kartının yanında fotoğraflayın; her biri
  için cebi olan bir Gridfinity kutusu ya da çekmece içliği alın. Ya da kırık
  bir parçayı fotoğraflayıp birkaç kumpas ölçüsü ekleyin, parametrik bir
  kopyasını alın. Fotoğraf cihazınızda ölçülür; verilmemiş kritik ölçüler bir
  tahminle birlikte sorulur, standart parçalar kaynağı belli bir katalogdan
  gelir.
- Profil'de **Hesabımı sil**: neyin silinip neyin kaldığı açıkça yazılı.
- **Stüdyo filminin kamerası** koddan planlanabilir: her anın neyi
  göstereceğini söyleyin, kamera 16:9, 1:1 ve 9:16 için aynı doğrulukla
  kadrajlar.
- Hareket bölümünde **Oynatırken kamera**: tüm hareketi kadrajla, bir parçayı
  izle, sabit dur ya da filmin kamerasını oynat — oynarken döndürüp
  yakınlaştırabilirsiniz.
- Yan panel her mod için kapatılabilir (⌘B ya da ayırıcıyı sürükleyin).
- Modelleme kartı istenen yere sürüklenip sabitlenebilir.
- AI asistanları: fotoğraf araçları (*list*, *get*, *add*, *measure photo*,
  *make shadow board*), *lookup standard*, *preview film*, modeli
  dilimleyiciye vermek için *open print section* / *get print status*.

### Değişti

- Araç çubuğunda, modelleme araçlarında ve mod geçişinde yeni simgeler.
- Araç ipuçları, araç projede yeniyken kısa süre görünür; ⓘ geri getirir.
- Henüz model yokken teknik resim ve dışa aktarım açık bir uyarı verir.
- Web: tabletlerde tam modelleme açılabilir (deneysel, Ayarlar › Tam mod);
  görüntüleyicide kalem ve parmak çalışır — avuç içi reddi var, kalem ucu
  kamerayı istemeden döndürmez.
- Pencere darken araç çubuğu yana kaydırılabilir.

### Düzeltildi

- Animasyon oynatma ve durdurma.
- Taslak değişikliklerinin kaybolması.
- AI ile 3D baskı düzeltmeleri.
- Örnek önizleyici.

## [1.0.10] - 2026-10-22

Gerçek malzemeler, ölçüm aracı ve baskınızı bölen, kontrol eden ve
anlatan bir 3D baskı aktarımı.

### Eklendi

- **Malzeme kütüphanesi.** Stüdyo'da 48 malzeme — metaller, plastikler ve
  filamentler, ahşap, cam, kauçuk ve daha fazlası — her biri kendi renk
  paletiyle (filament renkleri, RAL, eloksal, ağaç türleri) ve gerçek yüzey
  desenleriyle. Arama, son kullanılanlar, mevcut ışıkta çizilen önizlemeler
  ve ince ayarlar.
- **Ölçüm.** Çalışma alanında ve Stüdyo'da tek bir akıllı araç: okumak için
  bir kenara, daireye, yüze ya da köşeye gelin; ikisini seçince aralarındaki
  mesafeyi, boşluğu, merkezden merkeze uzaklığı ya da açıyı alın ve ölçüyü
  istediğiniz yere sabitleyin. Sabitlenen ölçüler parçalarıyla birlikte
  hareket eder; fotoğraf ve videolarda gösterilebilir.
- **Koddan renk, malzeme, eklem ve animasyon.** Bir model kendi görünüşünü ve
  hareketini taşıyabilir — AI artık uygun olduğunda bunları kendiliğinden
  ekler (Ayarlar'dan kapatılabilir) — ve zamanla hareket eden her şey, bir
  motordan güneş sistemine, Stüdyo'da oynar.
- **3D baskıda çok daha fazlası:**
  - birlikte sığmayan parçalar birden çok tablaya, her biri ayrı dosya
    olarak dağıtılır (tarayıcıda .zip);
  - hiçbir tablaya sığmayan parça hizalama pimli parçalara kesilir;
  - baskı kontrolü ince duvarları, küçük delikleri, dar boşlukları ve
    havaya basılan yüzeyleri adlandırır ve modelde gösterir;
  - destek ve brim dosyada yalnızca gereken parçalar için açılır;
  - bir **montaj kitapçığı** hangi parçanın nereye gittiğini gösterir;
  - birlikte mi yan yana mı, modelin kendisine bakılarak önerilir;
  - basmak yerine satın aldığınız parçaları dışarıda bırakın; tek
    filamentli yazıcılar için her tablaya tek renk; filament ve süre
    tahminleri.
- Baskı kontrolünün bulgularında **AI ile düzelt**.
- AI asistanları: yeni *görünüş ayarla*, *fotoğraf çek* ve *video kaydet*
  araçları; *baskıya hazırla* artık baskı ayarlarınızı alır.

### Değişti

- Uygulama içi AI artık Stüdyo'nun malzemelerini, hareketini ve 3D baskıyı;
  istek baskıyla ilgiliyse yazıcınızı ve nozulunuzu biliyor.
- **Kendi AI'ını kullan** artık iki basit adım: isteği kopyalayın, cevabı
  geri yapıştırıp oluşturun. İstem kutusuna yapıştırılan kod çalışır; mevcut
  bir model de aynı yolla değiştirilebilir.
- Büyük modeller baskı tablasına çok daha hızlı yerleşir ve 3D baskı bölümü
  hâlâ neyin üzerinde çalıştığını gösterir.
- Destek adresi: support@argildesign.com.

### Düzeltildi

- Mac'te yüksek kaliteli render'larda vernikli malzemeler ve cam siyah
  çıkıyordu.
- 3D baskı bölümü büyük bir modelde uzun süre "Yerleştiriliyor…" ekranında
  kalabiliyordu.

## [1.0.9] - 2026-10-15

Modelinizi slicer'ınıza gönderin, AI ile sohbetinizi görün ve hesabınız
olmasa da işiniz yedeklensin.

### Eklendi

- **3D baskı → slicer'ınız.** Stüdyo'nun 3D baskı bölümü modeli
  yazıcınızın tablasına yerleştirir (otomatik yönlendirme ya da seçtiğiniz
  yüz; birden çok parça birlikte ya da yan yana) ve hazır bir 3MF'i Bambu
  Studio, OrcaSlicer, Creality Print veya PrusaSlicer'da, her parça kendi
  filamentinde olacak şekilde açar. Slicer'ınız kendi yazıcı, filament ve
  kalite profillerini korur. Tarayıcıda dosya indirilir.
- İstem kutusunda **sohbet geçmişi**: projedeki her istem ve sonucu; o
  sürüme dönme, kodunu görme ya da istemi yeniden kullanma düğmeleriyle.
- **Bak ve düzelt** (isteğe bağlı, istem kutusunda): AI modeli kurduktan
  sonra üç yönden bakar ve bulduklarını en fazla iki turda düzeltir. Daha iyi
  modeller, yaklaşık 3–5 kat kredi karşılığında.
- **Misafir yedekleri.** Hesabınız yokken de projeleriniz artık bu cihazdaki
  misafir oturumunda yedeklenir (en fazla 2). Kayıt olduğunuzda korunur; var
  olan bir hesaba giriş yaptığınızda o hesaba taşınır. 90 gün kullanılmayan
  misafir oturumu silinir.
- AI asistanları: yeni *ArgilCAD'de göster* aracı uygulamayı öne getirir,
  *baskıya hazırla* baskı yerleşimini asistanınıza verir.

### Değişti

- Yeni AI modelleri: Claude Haiku 5.5 (varsayılan), Sonnet 5.5 ve Opus 5.5
  (Pro), GPT-6.1 Sol ve GPT-6 Luna. GPT-5.5 artık sunulmuyor; onu
  seçtiyseniz başka bir model seçin.
- İstemden model, gerçek ürünün biçimine ve işlevine daha yakın sonuç
  veriyor; cıvata, rulman ve dişliler geçerli ölçülerle kuruluyor.
- AI asistanları bitirmeden önce kendi modellerine bakıp düzeltiyor; ekran
  görüntüleri ArgilCAD başka pencerelerin arkasındayken ya da simge
  durumundayken de çalışıyor.

### Düzeltildi

- Windows: WebView2 Runtime olmayan bir bilgisayar artık boş bir 3D görünüm
  yerine bunu söylüyor ve indirme düğmesi sunuyor; kurulum programı
  runtime'ı kuramazsa uyarıyor.
- Windows: bozuk bir sistem fontu artık modelleme motorunun başlamasını
  engellemiyor.
- Intel Mac'te genel bir kurulum hatası yerine masaüstü uygulamasının Apple
  Silicon gerektirdiği söyleniyor ve tarayıcı sürümü öneriliyor.
- 2000 karakterden uzun bir açıklama (değişiklik için 600) kredi
  harcanmadan, açık bir mesajla reddediliyor.
- Bir modelleme aracı çalışırken iptal edildiğinde oluşan hata artık
  gösteriliyor.
- 3D görünümde daha temiz kenarlar.

## [1.0.8] - 2026-10-06

Kendi AI asistanınızı ArgilCAD'e bağlayın.

### Eklendi

- **AI asistanları (Starter ve Pro).** Claude Desktop, Claude Code, Codex,
  Gemini CLI, Cursor, VS Code ve diğer MCP istemcileri artık kendi AI
  aboneliğinizle ArgilCAD'de parça tasarlayabiliyor. Asistanınız modeli
  projenizde hazırlar, nasıl göründüğüne bakar, eksikleri düzeltir ve STEP,
  STL ya da 3MF olarak dışa aktarır. Her adım zaman çizelgenize düşer ve geri
  alınabilir; bu yolla yapılan işler ArgilCAD kredisi harcamaz.
- Üst çubukta **AI asistanı düğmesi**: tek tıkla açılır, AI istemciniz
  bağlanınca yeşile döner. Ayarlar → AI asistanları her istemcinin nasıl
  kurulacağını gösterir; görselli rehber
  [argildesign.com/tr/products/argilcad/connect.html](https://argildesign.com/tr/products/argilcad/connect.html) adresinde.
- Açık proje yoksa asistanınız projeyi kendisi açar ya da oluşturur.

### Notlar

- Tarayıcıda AI asistanı, Safari dışındaki tüm yaygın tarayıcılardan
  bağlanır. Safari'de masaüstü uygulamasını kullanın.

## [1.0.7] - 2026-09-29

Yeni Stüdyo modu modelinizi giydiriyor, render alıyor ve hareket ettiriyor;
birden çok parçadan oluşan modeller artık parça parça düzenlenebiliyor.

### Eklendi

- **Stüdyo modu.** Çalışma Alanı ve Keşfet'in yanında yer alıyor ve
  görüntüleyicinin araç çubuğunda kendi düğmeleri var: Malzeme, 3D baskı,
  Hareket, Fotoğraf ve Video.
- **Malzeme ve ışık.** Her parçaya kendi malzemesini ve rengini verin.
  Görünüm projeyle birlikte kaydediliyor ve yedeğiyle birlikte taşınıyor.
- **3D baskı önizlemesi.** Modelinizdeki katman çizgilerini, gerçek ölçüdeki
  bir baskı tablasının üstünde görün.
- **Renkli 3MF.** Giydirilmiş bir projenin 3MF dışa aktarımı, her parçanın
  rengini slicer'ınıza taşıyor.
- **Fotoğraf ve render.** Görünümün PNG anlık görüntüsünü kaydedin. Starter
  ve Pro'da stüdyo ışığı (HDRI) ve path-traced render da var: Starter'da 2K'ya,
  Pro'da 4K'ya kadar.
- **Hareket.** Bir montajı patlatın ve yeniden birleştirin. Menteşe, kızak ve
  dişli dizileri modelin geometrisinden öneriliyor; hareketli parçaları
  doğrudan model üzerinde sürüklüyorsunuz. Hareket ederken birbirine çarpan
  parçalar kırmızıyla gösteriliyor.
- **Video.** Hareketi MP4 olarak kaydedin: ücretsiz planda küçük bir ArgilCAD
  işaretiyle 720p, Starter'da 1080p, Pro'da 4K.
- **Çok parçalı modeller.** Yeni Parçalar gezgini her parçayı, altında
  özellikleriyle birlikte listeliyor. Bir parçayı gizleyin, yalnız bırakın ya
  da vurgulayın; yeniden adlandırın, birleştirin ya da kaldırın; tek bir
  parçayı dışa aktarın ya da teknik resmini çıkarın; bir çizimi yeni parça
  olarak başlatın. Modelleme araçları seçtiğiniz parçada çalışıyor ve bir
  parça, siz yeniden adlandırana kadar numarasını koruyor.
- **Parçaları ve hareketi bilen yapay zekâ.** Menteşeli bir kapak, bir dişli
  çifti ya da bir çekmece isteyin; üretilen model, Stüdyo'nun hareket
  ettirebileceği ayrı parçalar olarak geliyor.

### Değiştirildi

- **Bir yüzeyde çizim.** Düzlem, tıklamadan önce ızgarasını gösteriyor;
  imleci mesafeleriyle birlikte bir nokta takip ediyor; ızgara yüzeyin
  kenarları boyunca uzanıyor ve bir sonraki noktanın bir kenara uzaklığını
  yazarak girebiliyorsunuz.
- Kod editörünün satır numaraları ve zaman çizelgesinin satırları dar
  panellere taşmadan sığıyor.
- Panel ayırıcıları, sürüklenebilir oldukları anlaşılsın diye bir tutamak
  gösteriyor.

### Düzeltildi

- Modeli Temizle artık görüntüleyiciyi boşaltıyor ve sonraki model yeni bir
  model gibi çerçeveleniyor.
- Projeler arasında geçiş, önceki projenin seçimini, ölçümlerini, araçlarını
  ya da adım planını artık bir sonrakine taşımıyor.

## [1.0.6] - 2026-09-21

ArgilCAD artık telefon ve tablette de açılıyor ve hesabınızda tuttuğunuz
modelleri gösteriyor. Üretmek, düzenlemek ve modellemek bilgisayarda kalıyor;
CAD motoru orada çalışıyor.

### Eklendi

- **Telefon ve tablette ArgilCAD.**
  [argildesign.com/argilcad](https://argildesign.com/argilcad/) adresini bir
  telefon ya da tablette açtığınızda modellerinizi gösteriyor; alt çubuk kod
  ile model arasında geçiş sağlıyor. Düzenleme ve yeni model bilgisayarda
  kalıyor.
- **Cihazlarındaki modeller** (Starter ve Pro). Bir projeyi
  işaretlediğinizde bitmiş modeli hesabınızda tutuluyor, böylece telefonunuz
  ve tabletiniz onu gösterebiliyor — Starter'da 2, Pro'da 10 model, hangileri
  olduğunu her ay siz seçiyorsunuz.
- **Yaptığınız iş geri geliyor.** Proje eşitleme artık hesabınıza yalnızca
  yazmıyor, oradan okuyor da: bir projeyi açtığınızda başka bir cihazda en son
  çalıştığınız sürümü gösteriyor. İki yerde düzenlendiyse hangisinin geçerli
  olacağını size soruyor — arkanızdan hiçbir şeyin üzerine yazılmıyor.
- **Görüntüleyici editörü takip ediyor.** Başka bir cihazdan gelen kod,
  çalıştıracak motorun bulunduğu yerde çalıştırılıyor; böylece ekrandaki model
  yanındaki kodla uyuşuyor.
- **Telefon ve tablette örnekler.** Keşfet örnekleri hazır kurulmuş geliyor,
  bu yüzden bir telefon kendi CAD motoru olmadan onları açabiliyor.

### Değiştirildi

- Üst çubuk, model kontenjanlarınızın kaçının kullanıldığını gösteriyor; ayın
  kalan hakkı ipucunda yazıyor.
- Model eşitleme ile proje yedeklemesi artık ayrı adlandırılıyor: yedekleme
  projelerinizin kodunu, eşitleme ise modellerini tutuyor.
- Yerel CAD arka ucu kendini artık bulut simgesiyle göstermiyor — o, kendi
  makinenizde çalışan bir süreç.

### Düzeltildi

- Eşitlenmiş bir projeyi telefonda açmak uygulamayı artık dondurmuyor.
- Kod yazıp Çalıştır'a basarak kurduğunuz bir proje artık eşitleme tarafından
  bulunuyor. Eskiden, projeyi kaç kez çalıştırmış olursanız olun "bu projeyi
  bir kez çalıştırın" yanıtını veriyordu.
- Başarısız bir yeniden kurma, az önce indirilmiş modeli artık silmiyor.
- Bir proje açıldıktan sonra erişilebilir hâle gelen eşitlenmiş model artık
  indiriliyor; görüntüleyici boş kalmıyor.
- Eşitlenmiş modeller tarayıcıda artık inebiliyor — depolama kovasında CORS
  yapılandırması yoktu, bu yüzden her indirme reddediliyordu.
- Telefon ve tabletler web uygulamasına tanıtım sitesinden ulaşabiliyor; bağlantı
  artık paylaşım menüsüne yönlendirilmiyor.

## [1.0.5] - 2026-09-14

ArgilCAD artık tarayıcıda da çalışıyor ve yapay zekâ ile üretim Starter ve Pro
planlarına geçiyor. Kendi bilgisayarınızda çalışan her şey — kod editörü,
modelleme araçları, örnekler, dışa aktarma ve teknik resim — hesap açmadan
ücretsiz kalıyor.

### Eklendi

- **Tarayıcıda ArgilCAD**:
  [argildesign.com/argilcad](https://argildesign.com/argilcad/) adresinde aynı
  uygulama; modeller kendi cihazınızda kurulur.
- **Proje yedekleri.** Giriş yaptığınızda projelerinizin kodu hesabınızda da
  saklanır ve tarayıcı dahil diğer cihazlarınızda açılır. Profil'den
  kapatabilirsiniz; bir projeyi silmek yedeğini de siler.
- **Prompt kutusunda örnekler.** Planınız yokken üç hazır örnek (düz dişli,
  vazo, elektronik kutusu) bilgisayarınızda ücretsiz kurulur; yanında kendi
  yapay zekânıza prompt yazıp kodu geri yapıştırma yolu var.
- **Üret, ihtiyacınız olana götürür.** Planınız yokken Üret'e basınca önce
  kayıt, sonra planlar açılır; prompt'unuz yerinde kalır. Plan etkinleşince
  üretim tek dokunuş uzaktadır.
- **Starter kredisi bitmeden haber**: ayın kredisinin %80'i ve tamamı
  harcandığında, Pro'ya yerinde yükseltme önerisiyle.
- **Katlanabilir prompt kutusu.** Boş kutuda Esc ya da Görünüm › Prompt kutusu
  ile küçük bir düğmeye iner; **P** ile geri gelir.

### Değiştirildi

- **Yapay zekâ ile üretim Starter ya da Pro planı gerektiriyor.** Ücretsiz aylık
  ve deneme kredileri sona erdi; elinizdeki krediler bitene kadar
  kullanılabilir.
- **Başlamak için hesap gerekmiyor.** Uygulama hesap açmadan başlar; plan almak
  ya da projelerinizi hesabınızda tutmak istediğinizde kaydolursunuz.
- **Kullanım analizi yalnızca izninizle.** İlk açılıştaki soruya cevap
  vermeden hiçbir şey gönderilmez; cevabınızı Ayarlar'dan değiştirebilirsiniz.
- CAD motorunun sürümleri sabitlendi; masaüstü uygulaması ve tarayıcı aynı
  modelleri üretir.
- Gizlilik Politikası ve Kullanım Koşulları güncellendi (yürürlük: 14 Eylül
  2026).

### Düzeltildi

- Değiştirilmemiş bir örneğe uygulanan ilk modelleme aracı artık `NameError`
  ile başarısız olmuyor.
- Geçmişten yeniden açılan bir modelin dışa aktarımı ve teknik resmi, gömülü
  motor yeniden başladıktan sonra da çalışıyor.
- Küçük ya da kısa pencerelerde üst çubuk, paneller ve pencereler artık
  kesilmiyor.

## [1.0.4] - 2026-08-29

Yalnızca düzeltme içeren, zorunlu bir sürüm: kurulu uygulamada model indirme,
modeli dosya ya da teknik resim olarak dışa aktarma ve model silme, geri kalan
her şey sapasağlam görünürken başarısız oluyordu.

### Düzeltildi

- **Kurulu uygulamada model indirme, teknik resim ve dosya dışa aktarma ile
  model silme başarısız oluyordu.** Bu istekler sabit bir bağlantı noktasına
  gidiyordu; oysa gömülü motor her açılışta başka bir bağlantı noktasında
  başlıyor, bu yüzden bağlantı reddediliyordu. Uygulama motoru yine de sağlıklı
  gösterip modelleri sorunsuz ürettiğinden, hata nedenini işaret etmek yerine
  rastgeleymiş gibi görünüyordu. Bağlantı noktasının hiç değişmediği geliştirme
  kurulumu bundan etkilenmiyordu.
- Motora giden bir istek başarısız olduğunda mesaj artık denenen adresi de
  yazıyor; salt bir bağlantı hatası bırakmıyor.

## [1.0.3] - 2026-08-29

Eskiz sürümü: konturunuzu çizgi, yay ve spline ile çizin, sonra dolu ya da içi
boş duvar olarak çıkarın. Yanında daha ucuz model üretimi ve gözle görülür
şekilde hızlanmış bir editör ve görüntüleyici.

### Eklendi

- **Yeni eskiz çizim araçları** — **Çizgi**, **Yay**, **Spline** ve **Ofset**;
  kontur artık yalnızca dikdörtgen ve dairelerden kurulmak zorunda değil.
- **Extrude için Duvar modu.** Eskiz artık yalnızca kontur ile ofseti arasındaki
  bandı bırakabiliyor, böylece çıkardığınız hacim içi boş oluyor. Duvar
  kalınlığını ve duvarın konturun içinde mi dışında mı kalacağını siz
  belirliyorsunuz.
- **Biten konturu yeniden çizmeden büyütüp küçültme.**
- Kod editörü, kodda hata varken ücretli yapay zekâ düzenlemesini artık
  başlatmıyor — aynı hatayla dönecek bir düzenlemeye kredi harcanmıyor.

### Değiştirildi

- **Model üretimi daha az kredi harcıyor.** Aynı proje üzerinde çalışırken
  istem mümkün olduğunca önbellekten kullanılıyor ve bu tasarruf doğrudan
  faturalanan krediye yansıyor.
- **Uygulama en yavaş olduğu yerlerde hızlandı.** Proje ve üretim geçmişi büyük
  projelerde beklemeden açılıyor, uzun dosyalarda kod editöründe yazarken
  takılma kalmadı, 3B görüntüleyici çalışırken çok daha az yeniden çiziliyor.

### Düzeltildi

- Keşfet bölümünden ve üretim panelinden model indirmenin başarısız olması
  giderildi.
- Modele uygulanan her özellikte bellek kullanımı artıyordu; her düzenleme artık
  yerini aldığı geometriyi serbest bırakıyor.
- Görünüm değiştirdikten sonra 3B görünümün bir bölümünün temizlenmeden kalmasına
  yol açan çizim hatası giderildi.
- Uzun süren bir işlem — örneğin paket kurulumu — sürerken motor artık yanıt
  vermeyi kesmiyor: model indirmeleri ve durum kontrolleri anında geçiyor.

## [1.0.2] - 2026-08-13

Kararlılık sürümü: ArgilCAD artık daha önce çöktüğü veya hiç açılmadığı
kurulumlarda çalışıyor ve 3B kamera yeniden öngörülebilir davranıyor.

### Eklendi

- Modelin üzerinde herhangi bir yere çift tıklayarak görünümü o noktaya
  merkezleyin — döndürme merkezini çalıştığınız yere taşımanın en hızlı yolu.
- 3B görüntüleyici bir bilgisayarda çalışamıyorsa ArgilCAD artık boş bir panel
  bırakmak yerine nedenini açıklıyor, ne yapmanız gerektiğini söylüyor ve destek
  için **Tanılamayı kopyala** düğmesi sunuyor. Uygulamanın geri kalanı çalışmaya
  devam ediyor.

### Düzeltildi

- **Eski ekran kartı sürücüsü olan bilgisayarlarda, sanal makinelerde ve Uzak
  Masaüstü üzerinden uygulama artık çökmüyor.**
- Tüm kullanıcılar için ya da korumalı bir klasöre kurulduğunda uygulamanın
  açılmaması giderildi. Ayarlar ve projeler artık standart kullanıcı klasöründe
  tutuluyor; önceki sürümden kalanlar oraya otomatik taşınıyor, veri kaybı yok.
- Aynı bilgisayarda birden fazla kullanıcı oturumu açıkken her hesap artık kendi
  modelleriyle çalışıyor.
- Windows'ta ilk açılış daha hızlı ve güvenilir: yeni kurulumda "motora
  ulaşılamadı" uyarısının çıkıp **Yeniden dene** ile düzelmesi sorunu giderildi.
- macOS'ta Belgeler klasörü izin sorması nedeniyle uygulamanın başlayamaması
  giderildi.
- **Görünümü sıfırla** artık parçanın tamamını, boyutu ne olursa olsun çerçeveye
  oturtuyor.
- Üst veya alt görünüme geçtikten sonra modelin eğik kalıp düzeltilememesi
  giderildi.
- Yakınlaştırma artık parçanızın boyutunu izliyor: büyük bir levhadaki küçük bir
  detaya yaklaşabiliyor, büyük bir parçada uzaklaşınca kırpılma yaşamıyorsunuz.
- Tekerlek imlecin altındaki noktaya doğru yakınlaştırıyor; kaydırma sonucu
  parçadan uzaklaşan görünüm kendini toparlıyor.
- Görüntüleyici kontrol ipuçları artık satır satır; dar pencerede eksen
  göstergesiyle üst üste binmiyor.
- macOS'ta derlenmiş bileşen içeren bir paket kurulamadığında artık sessizce
  başarısız olmak yerine net bir mesaj gösteriliyor.

## [1.0.1] - 2026-08-07

Doğrudan modelleme ArgilCAD'e geliyor: modeli fareyle şekillendirin, arkasındaki
Python kodunun tamamı sizde kalsın.

> ⚠️ Bu zorunlu bir güncellemeydi — eski sürümler artık model üretemiyor.

### Eklendi

- **Doğrudan modelleme araçları** — fareyle çalışan işlemler için yeni bir
  **Model** menüsü: kavis (fillet), pah (chamfer), it/çek (push/pull), delik,
  kabuk (shell), eğim (draft), taşı, döndür, aynala ve doğrusal / dairesel
  çoğaltma. Bunlar ayrı bir mod değil: her araç betiğinize gerçek
  [Build123d](https://build123d.readthedocs.io) kodu yazar; kodu yeniden
  düzenlenebilir tutan işaretlerin arasına. `.py` dosyasını dışa aktarın,
  çalışmaya devam eder.
- **Eskiz → katılaştırma / döndürme** — modelin herhangi bir yüzeyine çizin
  (yakalama destekli dikdörtgen, çember, çokgen ve yollar), sonra profili katıya
  dönüştürün veya bir eksen etrafında döndürün.
- **Bir değeri girmenin üç yolu** — seçtiğiniz geometrinin üzerinde duran ok
  tutamacını sürükleyin, panel kaydırıcısını kullanın veya değeri yazın. Üçü de
  onaylamadan önce sonucun canlı önizlemesini gösterir.
- **Dışa aktarma** — modelinizi doğrudan görüntüleyiciden STL, STEP veya GLB
  olarak kaydedin.
- Uygulama genelinde **klavye kısayolları**; tam liste
  **Yardım → Klavye Kısayolları** altında.
- Kod editörü için araç çubuğu.

### Değişti

- Model üretimi daha hızlı — CAD motoru artık her derlemede sıfırdan başlamak
  yerine arka planda hazır bekletiliyor.
- Derleme başarısız olduğunda daha anlaşılır, Türkçe hata mesajları.
- İnternet bağlantısı koptuğunda uygulama sizi uyarıyor.
- Model tuvali arayüz iyileştirmeleri.

### Düzeltildi

- 3B görüntüleyici ilk açılışta boş kalmıyor.
- Metin alanlarına yazma yeniden çalışıyor.
- Eskiz yakalama noktaları çokgen ve yollarda kaymıyor.
- Üst yüzeydeki bir eskizle kesme çalışıyor.
- Kod editörü terminal hatası giderildi.
- STL dosyaları modelin parametrelerine göre adlandırılıyor.

## [1.0.0] - 2026-07-25

ArgilCAD'in ilk genel sürümü.

### Eklendi

- **Metinden CAD üretimi** — ihtiyacınız olan parçayı gündelik dille tarif edin,
  karşılığında bir mesh değil, gerçek bir parametrik 3B model alın.
- **Birden fazla yapay zekâ sağlayıcısı** — Anthropic, OpenAI, Google Gemini ve
  xAI modelleriyle üretim yapın. Model listesi yapılandırma tabanlıdır; yeni
  modeller uygulama güncellemesi beklemeden kullanıma açılabilir.
- **Dahili kod editörü** — her model gerçek [Build123d](https://build123d.readthedocs.io)
  Python kodudur. Üretilen kodu açın, dilediğiniz gibi düzenleyin ve yeniden
  çalıştırarak modeli güncelleyin — CAD çekirdeğinin tüm gücü sizde kalır.
- **Çoklu görüntüleme modları** — modelinizi köşeleri görünür gölgeli, köşesiz
  gölgeli, tel kafes (wireframe) veya X-ray görünümünde inceleyin.
- **Tek tuşla teknik çizim** — modelinizi tek bir düğmeyle teknik çizime
  dönüştürün, kredi harcamadan. *(Deneysel — çıktının gözden geçirilmesi
  gerekebilir.)*

### Platformlar

- Apple Silicon (M1 ve üzeri) işlemcili, macOS 11 veya üstü. Intel Mac'ler henüz
  desteklenmiyor; destek ilerleyen bir sürüm için planlanıyor.
- Windows 10 / 11 (64-bit).

<!--
Gelecek sürümler için şablon:

## [X.Y.Z] - YYYY-AA-GG

### Eklendi
- Yeni özellikler

### Değiştirildi
- Mevcut işlevlerdeki değişiklikler

### Düzeltildi
- Hata düzeltmeleri
-->
