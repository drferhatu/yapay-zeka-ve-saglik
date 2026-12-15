---
week: 13
title: "BİLGE Çıktı: Bir Modelin Künyesini Okumak"
topic: "Makine öğrenmesine giriş II: model değerlendirme (duyarlılık/özgüllük, ROC) ve tıpta önemi"
description: "Geçen cuma Türkiye'nin Türkçe dil modeli ailesi BİLGE erişime açıldı. Bu hafta onu vesile edip her yeni model haberinde soracağınız beş soruyu konuşuyoruz: Uygulama mı dosya mı, hangi türden, nasıl eğitildi, hangi bilgisayarda çalışır, sayıları kim ölçtü?"
module: m4
semester: 1
exam: false
status: hazir
changeNote: "Güncel bir gelişme üzerinden ders notu. Python yok, kurulum yok."
tags:
  - "BİLGE"
  - "Türkçe dil modeli"
  - "açık model"
  - "temel model"
  - "sözcük bölücü"
  - "kıyaslama"
objectives:
  - "Bir yapay zeka modeli haberini okurken modelin bir uygulama mı, indirilen bir dosya mı olduğunu ayırt eder."
  - "Temel model, komut alan model, çeviri modeli ve vektör dönüşüm (embedding) modelinin ne işe yaradığını birer örnekle açıklar."
  - "Bir başarım sayısını okurken kimin, hangi testte, hangi modellere karşı ölçtüğünü sorar."
links:
  - title: "BİLGE: resmî site"
    url: "https://bilge.gov.tr/"
    note: "TÜBİTAK BİLGEM'in model ailesini tanıttığı sayfa. Bu haftaki notun birincil kaynağı."
  - title: "BİLGE: Sıkça Sorulan Sorular"
    url: "https://bilge.gov.tr/sss/"
    note: "Kısa ve açık yazılmış; 'sohbet edilebilir mi', 'hata yapabilir mi' gibi soruların cevabı burada."
resources:
  - title: "bilge.gov.tr — Ana sayfa"
    url: "https://bilge.gov.tr/"
    note: "Model ailesi, nasıl geliştirildiği, uygulama alanları ve çeviri örneği."
  - title: "bilge.gov.tr — Açık Modellerimiz"
    url: "https://bilge.gov.tr/acik-modellerimiz/"
    note: "Beş modelin künyesi, donanım gereksinimleri ve kıyaslama tabloları. Bu sayfadaki bütün sayılar buradan."
  - title: "bilge.gov.tr — Sıkça Sorulan Sorular"
    url: "https://bilge.gov.tr/sss/"
    note: "Sohbet uygulaması olmadığı, hangi modelin nasıl eğitildiği, sözcük bölücü ve sağlık gibi kritik alanlardaki uyarı."
  - title: "TRT Haber — Türkiye'nin Türkçe büyük dil modeli \"Bilge\" kullanıma sunuldu (11 Aralık 2026)"
    url: "https://www.trthaber.com/haber/gundem/turkiyenin-turkce-buyuk-dil-modeli-bilge-kullanima-sunuldu-966236.html"
    note: "Erişime açılış tarihi için."
  - title: "Anadolu Ajansı — Türk yapay zekası \"BİLGE\" 11 Aralık'ta halkın hizmetine sunulacak (2 Aralık 2026)"
    url: "https://www.aa.com.tr/tr/bilim-teknoloji/turk-yapay-zekasi-bilge-11-aralikta-halkin-hizmetine-sunulacak/4144961"
    note: "Duyuru haberi."
  - title: "Hugging Face — TÜBİTAK BİLGEM (BILGEM-AI)"
    url: "https://huggingface.co/BILGEM-AI"
    note: "Model dosyalarının yayımlandığı resmî hesap. Geliştiriciler için."
  - title: "Rehber: Kendi Bilgisayarında Yapay Zeka"
    url: "https://drferhatu.github.io/yapay-zeka-ve-saglik/rehber/yerel-yapay-zeka"
    note: "Geçen haftaki yerel model gösterisinin adım adım kurulumu."
---

## Bu hafta kurulda ne var?

Bu hafta vitaminlerin yapı ve fonksiyonları, enzim problemleri, Hill denklemi, hemoglobin biyosentezi ve porfirinli bileşikler, ökaryotlarda genetik kontrol, rekombinant DNA teknolojisi ve alt ekstremite kemikleri var. Örneklerimi yine bu konulardan seçtim.

## Bu hafta ne konuşuyoruz?

Geçen hafta interneti kapatıp bilgisayarımdaki bir dosyaya soru sormuş, "model dediğimiz şey bir dosyadır" demiştim. O dersten iki gün sonra, 11 Aralık Cuma günü, bu cümlenin Türkiye'deki en büyük örneği yayımlandı: TÜBİTAK BİLGEM'in geliştirdiği Türkçe dil modeli ailesi BİLGE erişime açıldı.

Haberi "Türkiye'nin ChatGPT'si çıktı" diye duyduysanız, öyle değil; neden öyle olmadığını anlamak da bu haftanın konusu. BİLGE'yi vesile edip size beş soru öğretmek istiyorum. Önümüzdeki yıllarda sık sık "yeni model çıktı" haberi okuyacaksınız. Bu beş soruyu sorarsanız haberin gerçekte ne söylediğini kendiniz çözersiniz ve bunun için tek satır kod bilmeniz gerekmez.

### Birinci soru: Bu bir uygulama mı, dosya mı?

BİLGE'nin sitesine girip bir soru yazamazsınız. Sitenin kendi soru-cevap sayfası bunu açıkça söylüyor: BİLGE bir sohbet uygulaması değil; doğrudan kullanılacak bir sohbet sitesi ya da telefon uygulaması yok. Yayımlanan şey model dosyaları. Kurumlar ve geliştiriciler bu dosyaları indirip kendi bilgisayarlarına ya da sunucularına kuruyor, üstüne kendi uygulamalarını geliştiriyor.

Geçen haftaki ayrımı hatırlayın. ChatGPT bir hizmettir: Model şirketin bilgisayarlarında durur, siz internetten ulaşırsınız ve yazdığınız şey oraya gider. BİLGE ise benim size perdede gösterdiğim Gemma dosyası gibi bir dosyadır: Kim indirirse onun bilgisayarında çalışır ve yazılan şey o bilgisayardan dışarı çıkmaz.

> [!uyari] "Bilge" adını taşıyan her şey BİLGE değildir
> Resmî kanallar bilge.gov.tr, TÜBİTAK BİLGEM'in Hugging Face sayfası ve kurumun kendi hesaplarıdır. Site, bu kanallarda duyurulmayan "Bilge" adlı uygulama ve hizmetlerin kendisiyle ilgisi olmadığını yazıyor. Karşınıza "BİLGE ile sohbet et" diyen bir site ya da uygulama çıkarsa bunu aklınızda tutun.

### İkinci soru: Hangi türden bir model?

BİLGE tek bir model değil, bir aile. Beş model duyuruldu; bu notu yazdığım 16 Aralık'ta üçü indirilebiliyor, ikisinin yanında "Takipte kalın" yazıyor.

| Model | Türü | Ne yapar? | Durumu |
|---|---|---|---|
| Bilge-1B-base | Temel model | Verilen metni devam ettirir | Duyuruldu |
| Bilge-9B-base | Temel model | Verilen metni devam ettirir | İndirilebiliyor |
| Bilge-embedding-1B | Vektör dönüşüm modeli | Metni, anlamını taşıyan sayılara çevirir | İndirilebiliyor |
| Bilge-gemma3-27B-translate | Çeviri modeli | İngilizce ile Türkçe arasında çevirir | İndirilebiliyor |
| Bilge-gemma3-27B-it | Komut alan model | Verdiğiniz işi yapar | Duyuruldu |

Dört türü birer örnekle anlatayım, çünkü bu ayrım yalnızca BİLGE'ye özgü değil; her model ailesinde karşınıza çıkacak.

**Temel model**, telefonunuzun klavyesindeki "sıradaki kelime" önerisinin çok gelişmiş halidir: Verdiğiniz metni devam ettirir. "Hemoglobin, akciğerlerden aldığı oksijeni" yazarsanız cümleyi sürdürür. Soru sorarsanız cevap vermek zorunda değildir; sitenin anlattığına göre doğrudan sorulan bir soru karşısında metni devam ettirmesi bu modelin normal davranışıdır. İlk hafta söylediğim "sihir yok, çok iyi bir tahmin var" cümlesinin en yalın hali budur. Peki ne işe yarar? Hammaddedir. Bir kurum onu kendi verisiyle eğitmeye devam eder ve kendi işine göre bir model elde eder.

**Komut alan model**, sizin tanıdığınız türdür: "Porfirinlerin yapısını üç cümleyle anlat" dersiniz, anlatır. Sohbet araçlarının arkasında bu türden modeller çalışır. BİLGE ailesinde bu görev 27 milyarlık modelde ve o model henüz indirilemiyor.

**Çeviri modeli** tek bir iş yapar. Sitedeki örnek tıptan: Yumurta akı tüketiminin alerji riskini soran İngilizce bir cümle. BİLGE "egg whites" için "yumurta akı", "potential" için "olası" diyor; yanına konan başka modellerin çevirilerinde "yumurta beyazı" ve "potansiyel" geçiyor. İkisi de anlaşılır. BİLGE'nin iddiası, Türkçede yerleşik olan karşılığı seçmek.

**Vektör dönüşüm modeli** (İngilizcesiyle embedding) yazmaz ve konuşmaz. Bir metni, anlamını taşıyan bir sayı dizisine çevirir; anlamı yakın olan metinlerin sayıları da birbirine yakın düşer. Bu haftaki anatomi konunuzdan bir örnek vereyim. Bir arşivde "uyluk kemiği kırığı" diye arıyorsunuz, ama notta "femur fraktürü" yazıyor. Harf harf arayan bir sistem bu notu bulamaz, çünkü iki ifadenin tek bir ortak kelimesi yok. Anlama göre arayan bir sistem bulur. Bu tür modeller o aramanın arkasındaki parçadır.

> [!tanim] Adlar ne söylüyor?
> Model adları künye gibidir, okumayı öğrenince çok şey söyler. **1B, 9B, 27B**: Modelin içindeki sayıların (parametrelerin) miktarı; B, İngilizce "billion" yani milyar. Geçen hafta "on iki milyar sayı" dediğim şey buydu. **base**: Temel model. **it**: Komut alan model (İngilizce "instruction-tuned"). **translate**: Çeviri. **embedding**: Vektör dönüşüm. **gemma3**: Modelin hangi modelin üstüne kurulduğu; bunu bir sonraki soruda açıyorum.

### Üçüncü soru: Sıfırdan mı eğitildi, başka bir modelin üstüne mi kuruldu?

Bir model iki yoldan geliştirilebilir. Ya içindeki sayıların hepsi baştan eğitilir ya da başkasının yayımladığı hazır bir model alınır ve yeni veriyle eğitilmeye devam edilir. BİLGE ailesinde ikisi de var ve site hangisinin hangisi olduğunu açıkça yazıyor.

1 ve 9 milyarlık temel modeller sıfırdan eğitilmiş. Sitenin anlatımına göre modelin iskeleti (mimarisi) herkese açık bir tasarımdan alınmış, içindeki sayıların tamamı ise BİLGEM'de Türkçe, İngilizce, matematik ve kod verisiyle baştan eğitilmiş. Site bunu bir defter benzetmesiyle anlatıyor: Defterin çizgileri ortak, satırları onlar yazmış.

27 milyarlık iki model ise Google'ın herkese açık yayımladığı Gemma 3 modelinin üstüne Türkçe veriyle devam eğitimi yapılarak geliştirilmiş. Adlarındaki "gemma3" bu yüzden duruyor. Geçen hafta perdede çalıştırdığım model de aynı Gemma 3 ailesinin daha küçük bir üyesiydi.

İki yol da meşru. Önemli olan, hangisinin seçildiğinin açıkça yazılması; burada yazılmış ve siz artık adına bakarak anlayabiliyorsunuz.

#### Türkçe neden ayrı bir mesele?

Dil modelleri metni harf harf ya da kelime kelime okumaz; kelimeleri parçalara böler ve o parçalarla çalışır. Bu işi yapan parçaya sözcük bölücü (İngilizcesiyle tokenizer) denir. Yaygın bölücüler ağırlıklı olarak İngilizceye göre tasarlandığı için, Türkçe gibi ekleri art arda dizen bir dilde kelimeleri tuhaf yerlerinden keser.

Bunu kendim ölçtüm. OpenAI'ın yaygın bölücülerinden biriyle (adı cl100k_base) "hastanedekilerden" kelimesi altı parçaya ayrılıyor:

```text
h · ast · aned · ek · iler · den
```

Türkçe bilen biri aynı kelimeyi "hastane-de-ki-ler-den" diye ayırır. Bölücünün parçalarından yalnızca sonuncusu bir eke denk geliyor; "hasta" bile tek parça kalmıyor. Bir de aynı cümlenin iki dildeki halini karşılaştırdım:

| Cümle | Kelime | Parça |
|---|---|---|
| Hemoglobin akciğerlerden dokulara oksijen taşır. | 5 | 19 |
| Hemoglobin carries oxygen from the lungs to the tissues. | 9 | 12 |

Aynı bilgi, Türkçe yazıldığında bir buçuk katından fazla parçaya mal oluyor. Model her parça için ayrı çalıştığından bu, daha yavaş ve daha pahalı bir işlem demek.

BİLGE'nin 1 ve 9 milyarlık modelleri Türkçeye göre geliştirilmiş kendi bölücüsünü kullanıyor. Kurumun beyanına göre aynı Türkçe metin yarıya yakın daha az parçayla işleniyor; sitede verilen sayı, kelime başına 3 parçaya karşı 1,4 parça. BİLGE'nin bölücüsünü kendim ölçmedim; bu sayı kurumun kendi sayısıdır.

### Dördüncü soru: Hangi bilgisayarda çalışır?

Site her modelin yanına ne kadar ekran kartı belleği istediğini yazmış:

| Model | En az | Önerilen |
|---|---|---|
| Bilge-embedding-1B | 4 GB | 8 GB |
| Bilge-9B-base | 24 GB | 48 GB |
| Bilge-gemma3-27B-translate | 80 GB | 96 GB ve üstü |

Ayrı ekran kartı olan sıradan bir dizüstü bilgisayarın belleği, en iyi ihtimalle bu tablonun ilk satırı düzeyindedir. İkinci satır pahalı bir iş istasyonu, üçüncü satır sunucu demektir.

Dikkatli olanınız şunu soracaktır: Geçen hafta on iki milyar sayılı model 6,8 gigabaytlık bir dosyaydı ve bir dizüstü bilgisayarda çalıştı; dokuz milyarlık model neden 24 gigabayt istiyor? Çünkü geçen hafta kullandığım dosya sıkıştırılmış bir sürümdü: İçindeki sayılar daha kaba yuvarlanarak saklanmıştı, her sayı için 16 yerine 4–5 bit kullanılıyordu. Sitedeki gereksinimler ise sıkıştırılmamış, 16 bitlik sürüm için. Hesabı kendiniz yapabilirsiniz: Dokuz milyar sayı, her biri iki bayt, 18 gigabayt eder; sitenin en az 24 gigabayt demesi bu yüzden şaşırtıcı değil.

Kurulum tarafı da geçen haftaki gibi değil. Site, modellerin kurulmasının yazılım geliştirme bilgisi gerektirdiğini, bu yüzden ağırlıklı olarak geliştiricilere, araştırmacılara ve kurumların teknik ekiplerine yönelik olduğunu söylüyor. Resmî sitede, geçen haftaki rehberde anlattığım gibi tek tıkla kurulan bir sürüm yok.

Yani bu hafta sizin kuracağınız bir şey yok. Kendi bilgisayarında yerel model denemek isteyenler için geçen haftaki rehber yerinde duruyor: [Kendi Bilgisayarında Yapay Zeka](/rehber/yerel-yapay-zeka).

BİLGE'nin asıl muhatabı kurumlar. Geçen hafta uyarı kutusunda "hastaneler bu tür modelleri kendi sunucularında, kendi kuralları içinde çalıştırabilir; yerel modelin sağlıktaki asıl anlamı da budur" demiştim. BİLGE'nin sitesi de aynı şeyi söylüyor: Hastaneler dahil, hassas veriyle çalışan kurumlar modeli kendi sunucusunda çalıştırabilir ve veri kurumun dışına çıkmaz. Verinin güvenliğinden de çözümü kuran kurum sorumludur.

### Beşinci soru: Sayıları kim ölçtü, sağlıkta kim denetleyecek?

Sitede çok sayıda kıyaslama tablosu var ve hepsi kurumun kendi ölçümü. Bunu bir kusur olarak söylemiyorum; her kurum kendi modelini önce kendisi ölçer. Site hangi testin kullanıldığını ve hangi modellerle karşılaştırıldığını adlarıyla yazıyor, modeller açık olduğu için sonuçların bağımsız olarak sınanabileceğini de ekliyor. Bu notu yazarken bağımsız bir ölçüm bulamadım; çıktıkça okumaya değer.

Bu tabloları okumayı size üç sayıyla göstereyim.

Ana sayfada büyük harflerle bir sayı duruyor: Kültürel çeviri skoru 43,93; ölçek 0 ile 100 arası. Yüz üzerinden 44 iyi mi, kötü mü? Tek başına hiçbir şey söylemez. Tabloya bakınca aynı testte karşılaştırılan öteki üç modelin 31 ile 36 arasında puan aldığını görüyorsunuz; yani bu zor bir test ve 44 o testin en yüksek puanı.

Aynı çeviri modelinin genel çeviri kalitesi testindeki puanı 0,9018; hemen arkasındaki modelin puanı 0,9015. Sıralamada birinci, ama fark virgülden sonraki dördüncü basamakta.

Dokuz milyarlık temel model dört testin genel ortalamasında 59,29 ile sınıfının birincisi; ikincinin puanı 58,91. Aynı tablonun matematik satırında ise 51,48 puanla, 66,34 alan bir modelin epey gerisinde. Site bunu saklamıyor; tablo ikisini de gösteriyor.

Buradan çıkaracağınız alışkanlık şu: "Birinci oldu" cümlesini değil, tabloyu okuyun. Hangi testte, kime karşı, ne kadar farkla? Onuncu haftada duyarlılık ve özgüllüğü konuşurken de aynı şeyi söylemiştim: Tek bir sayı bir testin iyi olup olmadığını anlatmaz.

Sağlığa gelince. Sitenin uygulama alanları arasında sağlık da var: Klinik not özetleme, hasta iletişimi, karar destek. Aynı sitenin soru-cevap sayfası ise şunu yazıyor: Bütün dil modelleri gibi BİLGE de hatalı ya da gerçeğe dayanmayan bilgi üretebilir; hukuk, sağlık ve finans gibi kritik alanlarda çıktılar bir uzman tarafından kontrol edilmeden karar için kullanılmamalıdır.

O cümledeki uzman, birkaç yıl sonra sizsiniz. Bu modellerin üstüne hastaneler için araçlar kurulacak ve o araçların yazdığı özeti, önerdiği kararı denetleyecek kişi hekim olacak. Kodlayan hekim derken kastettiğim şeyin önemli bir parçası bu: Aracı kendisi yazmasa bile künyesini okuyabilen, neyin üstüne kurulduğunu, sayılarını kimin ölçtüğünü ve nerede yanılabileceğini sorabilen hekim.

> [!uyari] Kural değişmedi
> Model yerli de olsa, kendi bilgisayarınızda da çalışsa, gerçek hasta verisi yalnızca kurumun izin verdiği ortamlarda işlenir. Yeni bir model bu kuralı değiştirmez.

## Beş soru, bir arada

Bir sonraki "yeni model çıktı" haberinde şunları sorun:

1. Bu bir uygulama mı, yoksa indirilen bir dosya mı?
2. Hangi türden: Metni devam ettiren mi, komut alan mı, çeviren mi, anlam arayan mı?
3. Sıfırdan mı eğitildi, başka bir modelin üstüne mi kuruldu?
4. Hangi bilgisayarda çalışır?
5. Sayıları kim, hangi testte, kime karşı ölçtü; sağlıkta çıktıyı kim denetleyecek?

## Haftanın iki sorusu

Vize havuzuna giden iki soru; havuz sitede açık, sınavdaki sorular buradan seçilecek.

1. TÜBİTAK BİLGEM'in yayımladığı BİLGE için aşağıdakilerden hangisi doğrudur?
   A) Telefona indirilen bir sohbet uygulamasıdır · B) İnternet sitesinden soru sorulan bir sohbet hizmetidir · C) Kurumların ve geliştiricilerin indirip kendi sistemlerinde çalıştırdığı bir model ailesidir · D) Tek bir modelden oluşur · E) Çalışırken yazılanları TÜBİTAK'a gönderir
2. Bir haberde "Yeni model, çeviri testinde 100 üzerinden 44 puanla birinci oldu" yazıyor. Bu sayıyı yorumlamadan önce sorulması gereken soru hangisidir?
   A) Model kaç gigabayt yer kaplıyor? · B) Testi kim yaptı, hangi test kullanıldı ve öteki modeller kaç puan aldı? · C) Modelin adı ne anlama geliyor? · D) Model hangi ülkede geliştirildi? · E) Model kaç dilde çalışıyor?

<details>
<summary>Cevaplar</summary>

Birinci sorunun cevabı C: BİLGE bir sohbet uygulaması değil, indirilip kurumun ya da geliştiricinin kendi sisteminde çalıştırılan beş modellik bir ailedir; yazılanlar o sistemden dışarı çıkmaz. İkincinin cevabı B: Bir puan tek başına bir şey söylemez; kimin ölçtüğünü, hangi testin kullanıldığını ve aynı testte öteki modellerin ne aldığını bilmeden iyi ya da kötü denemez.
</details>

## Haftanın Özeti

11 Aralık'ta TÜBİTAK BİLGEM, Türkçe dil modeli ailesi BİLGE'yi erişime açtı. BİLGE bir sohbet uygulaması değil; kurumların ve geliştiricilerin indirip kendi sistemlerinde çalıştırdığı beş modellik bir aile: İki temel model, bir komut alan model, bir çeviri modeli ve bir vektör dönüşüm modeli. Küçük iki temel model sıfırdan eğitilmiş, 27 milyarlık modeller Google'ın Gemma 3 modelinin üstüne kurulmuş. Türkçeye göre geliştirilen sözcük bölücü, kurumun beyanına göre aynı metni yarıya yakın daha az parçayla işliyor. Modellerin çoğu sıradan bir dizüstü bilgisayara göre değil; asıl muhatap, veriyi dışarı çıkarmak istemeyen kurumlar. Başarım sayıları kurumun kendi ölçümü ve site, sağlık gibi kritik alanlarda çıktının uzman denetiminden geçmesini istiyor. Her yeni model haberinde beş soru sorun: Uygulama mı dosya mı, hangi türden, nasıl eğitildi, hangi bilgisayarda çalışır, sayıları kim ölçtü?
