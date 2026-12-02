---
week: 11
title: "Hasta Olan Mühendis: Regina Barzilay ve Beş Yıl Sonrasını Gören Mamografi"
topic: "Çıkarımsal istatistiğe giriş: hipotez testi, p-değeri ve güven aralığı; yaygın yanlış yorumlar"
description: "Geçen hafta aracı kendisi yapan bir hekimi anlattım; bu hafta hasta olan bir mühendisi anlatıyorum. Meme kanseri tanısı alan bir yapay zeka profesörünün, hastanede gördüklerinden sonra araştırma alanını değiştirmesinin ve henüz bitmemiş bir hikâyenin dersi. Bilgisayar yok, telefon yok, ödev yok."
module: m3
semester: 1
exam: false
status: hazir
changeNote: "Bu hafta da yalnızca bir hikâye ve sohbet. Geçen haftanın devamı sayılır."
tags:
  - "Barzilay"
  - "Mirai"
  - "mamografi"
  - "meme kanseri"
  - "risk tahmini"
  - "halicin"
  - "eşitlik"
objectives:
  - "Bir hastalığı saptamak ile gelecekteki riski tahmin etmek arasındaki farkı örnekle anlatır."
  - "Bir modelin farklı hasta gruplarında aynı doğrulukla çalışmasının neden ayrıca sınanması gerektiğini açıklar."
  - "Çalıştığı gösterilmiş bir aracın kliniğe girmesinin neden ayrı ve zor bir iş olduğunu tartışır."
tools: []
resources:
  - title: "Yala A, Lehman C, Schuster T, Portnoi T, Barzilay R. A Deep Learning Mammography-based Model for Improved Breast Cancer Risk Prediction. Radiology 2019;292:60-66"
    url: "https://doi.org/10.1148/radiol.2019182716"
    note: "İlk model: mamografiden beş yıla kadar risk tahmini."
  - title: "Yala A ve ark. Toward robust mammography-based models for breast cancer risk. Science Translational Medicine 2021;13:eaba4373"
    url: "https://doi.org/10.1126/scitranslmed.aba4373"
    note: "Mirai: ABD, İsveç ve Tayvan'daki hasta gruplarında sınanan model."
  - title: "Yala A ve ark. Multi-Institutional Validation of a Mammography-Based Breast Cancer Risk Model. J Clin Oncol 2022;40:1732-1740"
    url: "https://doi.org/10.1200/JCO.21.01337"
    note: "Modelin birden çok kurumda doğrulandığı çalışma."
  - title: "MIT News, 7 Mayıs 2019: Using AI to predict breast cancer and personalize care"
    url: "https://news.mit.edu/2019/using-ai-predict-breast-cancer-and-personalize-care-0507"
    note: "İlk modelin rakamları (yüzde 31'e karşı yüzde 18) ve farklı ırklarda doğruluk bulgusu."
  - title: "MIT, 27 Ocak 2021: Robust artificial intelligence tools to predict future cancer"
    url: "https://computing.mit.edu/news/robust-artificial-intelligence-tools-to-predict-future-cancer"
    note: "Mirai'nin eğitim verisi, sınandığı hastaneler ve Tyrer-Cuzick karşılaştırması."
  - title: "MIT Technology Review, 23 Eylül 2020: Barzilay ile söyleşi"
    url: "https://www.technologyreview.com/2020/09/23/1008757/interview-winner-million-dollar-ai-prize-cancer-healthcare-regulation/"
    note: "Hastanede gördükleri ve kendi mamografileri hakkındaki sözleri."
  - title: "National Academy of Medicine: How Machine Learning Is Transforming Breast Cancer Risk Prediction"
    url: "https://nam.edu/news-and-insights/can-ai-predict-breast-cancer/"
    note: "Tanı yılı, araştırma alanını değiştirmesi ve kılavuzların yavaşlığı üzerine sözleri."
  - title: "WHDH (Boston), 2024: MIT professor, cancer survivor, awarded for AI mammogram analysis program"
    url: "https://whdh.com/news/mit-professor-cancer-survivor-awarded-for-ai-mammogram-analysis-program-that-better-detects-risks/"
    note: "Kendi mamografileri ve 'riskimizi bilmeye hakkımız var' sözü."
  - title: "WBUR, 6 Mayıs 2026: AI can detect breast cancer risk before humans. Why it may take hospitals a while to adopt the tech"
    url: "https://www.wbur.org/news/2026/05/06/artificial-intelligence-doctors-radiology-cancer-detection"
    note: "Modelin bugünkü durumu ve kliniğe girişinin neden yavaş olduğu."
  - title: "Video: Mirai | Predicting breast cancer risk years in advance with AI (MIT Jameel Clinic, 2026)"
    url: "https://www.youtube.com/watch?v=-qKNs2mrqAk"
    note: "Ekibin üç dakikalık tanıtım videosu; Mirai adının anlamı açıklamasında yazıyor."
  - title: "MIT News, 17 Eylül 2018: Abdul Latif Jameel Clinic for Machine Learning in Health at MIT"
    url: "https://news.mit.edu/2018/abdul-latif-jameel-clinic-machine-learning-health-0917"
    note: "Jameel Clinic'in kuruluş duyurusu; adın ve kurucuların kaynağı."
  - title: "MIT Jameel Clinic: Hakkında"
    url: "https://jclinic.mit.edu/about/"
    note: "Merkezin kendi tanıtımı ve amacı."
  - title: "MIT News, 20 Şubat 2020: Artificial intelligence yields new antibiotic"
    url: "https://news.mit.edu/2020/artificial-intelligence-identifies-new-antibiotic-0220"
    note: "Halicin çalışması; Barzilay ve Collins'in kıdemli yazar olduğu haber."
---

## Bugün ne yapıyoruz?

Geçen hafta size aracı kendisi yapan bir göz hekimini anlattım. Bugün hikâyeyi öbür ucundan tutuyorum: Kahramanımız hekim değil, hastanın kendisi; üstelik mesleği yapay zeka olan bir hasta. Yine telefon yok, oy yok; ben anlatacağım, sonra konuşacağız. İki hikâyeyi yan yana koyduğunuzda bu dersin anlatmak istediği şey iki taraftan da görünecek.

## Dil üzerine çalışan bir profesör

Regina Barzilay bilgisayar bilimi doktorasını Columbia Üniversitesi'nde yapıyor ve 2003'te MIT'de öğretim üyesi oluyor. Uzmanlık alanı doğal dil işleme, yani bilgisayarların insan dilini anlaması ve üretmesi. Bugün her gün kullandığınız sohbet araçlarının arkasındaki alanın öncü isimlerinden biri; tıpla, hastaneyle, kanserle hiçbir ilgisi yok.

2014'te, kırk üç yaşındayken ve küçük bir çocuğu varken meme kanseri tanısı alıyor.

## Hastanede gördüğü şey

Tedavi sürecini sonradan anlatırken iki duygudan söz ediyor. Birincisi çok insani: Yıllardır üzerinde çalıştığı şeyler ona birdenbire önemsiz görünmeye başlıyor. İkincisi ise bir mühendisin şaşkınlığı. Dünyanın en iyi hastanelerinden birinde tedavi görüyor ve kendi alanında gündelik sayılan yöntemlerin orada neredeyse hiç kullanılmadığını fark ediyor. Kendi sözleriyle: "Eldeki veriyi insanların kendi isteğiyle çöpe attığı başka bir alan hayal edemiyordum." Veri aslında var, diyor, ama serbest metin olarak dosyaların içinde duruyor; kimse ondan öğrenmiyor. Bir başka söyleşide de şunu söylüyor: Bunca iyi teknolojinin hasta bakımına çevrilmediğini görmek onu üzmüş.

Burada geçen haftaki cümleyi hatırlayın. Abràmoff poliklinikte bir sorun gördü ve "bunu bir bilgisayar daha iyi yapabilir" dedi. Barzilay aynı cümleyi hasta yatağından kuruyor. Fark şu: O, bu işi yapmayı zaten biliyor.

## Yön değiştirmek

İyileştikten sonra araştırma alanını değiştiriyor. İlk işi kendi uzmanlığına en yakın olanı: Hastane kayıtlarındaki o serbest metni dil işleme yöntemleriyle okunur hâle getirmek. Ardından asıl soruya geçiyor: Bir mamografiye bakarak, o kadında önümüzdeki yıllarda kanser gelişip gelişmeyeceği tahmin edilebilir mi? Mamografi, memenin düşük dozlu röntgen ışınıyla, yani X-ray ile çekilen görüntüsüdür ve meme kanseri taramasının temel aracıdır.

Bu sorunun geçen haftakinden farkını açmam gerek, çünkü önemli. Retinopati sistemi "bu gözde şu an hastalık var mı" sorusuna cevap veriyordu; yani bir saptama yapıyordu. Barzilay'ın sorduğu ise bir tahmin: Radyoloğun bugün "temiz" dediği bir mamografide, gelecekteki riskin izi var mı? O güne kadar risk, yaş ve aile öyküsü gibi bilgilerden hesaplanıyordu ve mamografinin kendisi bu hesaba neredeyse hiç girmiyordu.

Bunun için veriye ihtiyacı vardı ve veriye ulaşmak başlı başına bir iş çıktı. Massachusetts General Hospital'dan radyolog Connie Lehman ile birlikte çalışmaya başladılar; anlattığına göre hastane verisini alabilmek neredeyse iki yıl sürdü. Modeli geliştiren kişi de onun doktora öğrencisi Adam Yala oldu.

## Beş yıl sonrasını gören model

2019'da ilk sonuçlar Radiology dergisinde yayımlandı. Model, altmış binden fazla hastanın mamografileri ve o hastalara sonradan ne olduğu bilgisiyle eğitilmişti ve bir mamografiden beş yıla kadar olan riski tahmin ediyordu. Sonucu şöyle anlatayım: Sonradan kanser gelişen kadınların hepsini bir kenara koyun. Geleneksel risk hesabı bu kadınların yalnızca yüzde 18'ini önceden "en yüksek riskli" gruba yerleştirebilmişti. Yeni model yüzde 31'ini yerleştirdi. Yani yakından izlenmesi gereken kadınların çok daha fazlasını önceden işaret edebiliyordu.

Bence bu çalışmanın en kıymetli bulgusu ise başka bir satırda. Eski risk hesaplarının çoğu beyaz kadınların verisiyle geliştirilmişti ve başka ırklarda belirgin biçimde daha kötü çalışıyordu. Yeni model beyaz ve siyah kadınlarda aynı doğrulukla çalıştı. Kart oyununda konuştuğumuz bir şeyi hatırlayın: Bir model bir grupta iyi çalışıyor diye herkeste iyi çalıştığını varsayamayız; bunun ayrıca sınanması gerekir. Bu ekip sınadı.

2021'de modelin geliştirilmiş hâlini yayımladılar ve adını Mirai koydular. Bu kez iki yüz binden fazla tetkikle eğitildi ve yalnızca kendi hastanelerinde değil, İsveç'te Karolinska'da ve Tayvan'da Chang Gung Memorial hastanesinde de sınandı. Kendi hastanelerinin verisinde, yüksek riskli gruplarda, klinikte kullanılan standart risk hesabına göre gelecekteki kanser tanılarının neredeyse iki katını önceden belirledi; farklı ırklarda, yaş gruplarında ve meme yoğunluklarında da benzer doğrulukla çalıştı.

Adını da bilerek seçmişler: Mirai, Japoncada "gelecek" demek (未来). Bir mamografiye bakıp bugünü değil, beş yıl sonrasını söylemeye çalışan bir model için yerinde bir isim. Ekibin kendi hazırladığı üç dakikalık tanıtım videosunu derste birlikte izliyoruz; İngilizce, ama altyazıyı açabilirsiniz.

<figure style="margin:1.5rem 0">
  <a href="https://www.youtube.com/watch?v=-qKNs2mrqAk" target="_blank" rel="noopener" aria-label="Mirai tanıtım videosunu YouTube'da aç" style="position:relative;display:block;aspect-ratio:16/9;border-radius:16px;overflow:hidden;border:1px solid #e3ddd2;background:#10262e url('https://i.ytimg.com/vi/-qKNs2mrqAk/hqdefault.jpg') center/cover no-repeat;text-decoration:none">
    <span style="position:absolute;inset:0;background:linear-gradient(to top, rgba(16,38,46,.85), rgba(16,38,46,.15))"></span>
    <span style="position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:76px;height:76px;border-radius:999px;background:#e4572e;display:grid;place-items:center;box-shadow:0 10px 30px rgba(0,0,0,.35)">
      <svg width="30" height="30" viewBox="0 0 24 24" fill="#fff" aria-hidden="true"><path d="M8 5v14l11-7z"/></svg>
    </span>
    <span style="position:absolute;left:20px;right:20px;bottom:16px;color:#fff;font-weight:700;font-size:1.05rem;line-height:1.35">Mirai: Meme kanseri riskini yıllar öncesinden tahmin etmek<br><span style="font-weight:500;font-size:.85rem;opacity:.85">MIT Jameel Clinic · 3 dakika · YouTube'da açılır</span></span>
  </a>
  <figcaption style="margin-top:.5rem;font-size:.85rem;color:#6a838b">Mirai | Predicting breast cancer risk years in advance with AI. MIT Jameel Clinic, 29 Haziran 2026. Video sahibi başka sitelerde oynatmaya izin vermediği için görsele tıklayınca YouTube'da açılır.</figcaption>
</figure>

> [!not] Adların hikâyesi
> **Mirai.** Japonca "gelecek" (未来). Modelin yaptığı iş adında yazıyor.
>
> **Jameel Clinic.** Modelin geliştirildiği yerin tam adı "MIT Abdul Latif Jameel Clinic for Machine Learning in Health", kısaca Jameel Clinic. 17 Eylül 2018'de MIT ile Community Jameel adlı sosyal girişim tarafından birlikte kuruldu. Community Jameel'in kurucusu ve başkanı Mohammed Abdul Latif Jameel, MIT'nin 1978 mezunu. Abdul Latif Jameel ise onun babasının adı: 1945'te Suudi Arabistan'da aynı adı taşıyan şirketi kuran ve 1993'teki ölümüne kadar yöneten iş insanı. Klinik, MIT'de bu adı taşıyan dördüncü merkez; ötekiler yoksullukla mücadele, su ve gıda sistemleri ve dünya eğitimi üzerine çalışıyor. Adındaki "klinik" sizi yanıltmasın: Hasta bakılan bir yer değil, sağlık için yapay zeka araçları geliştiren bir araştırma merkezi. Barzilay bu merkezin yapay zeka tarafının başında.
>
> **CSAIL.** Barzilay'ın bağlı olduğu laboratuvarın adı bir kişiden gelmiyor; "Computer Science and Artificial Intelligence Laboratory" sözcüklerinin baş harfleri. 2003'te MIT'nin bilgisayar bilimi laboratuvarı ile yapay zeka laboratuvarının birleşmesiyle kuruldu; kökleri 1963'e uzanıyor.

> [!tanim] Saptamak ile tahmin etmek
> Saptama, "şu an hastalık var mı" sorusuna cevap verir; geçen haftaki retinopati sistemi bunu yapıyordu. Risk tahmini ise "ileride hastalık gelişme olasılığı ne" sorusuna cevap verir ve sonucu bir tanı değil, bir olasılıktır. Yüksek risk çıkan kişi hasta değildir; daha sık izlenmesi gereken kişidir.

## Kendi mamografi görüntüleri

Hikâyenin en çarpıcı anı sistemi bitirdikten sonra geliyor. Barzilay, tanı almadan önceki yıllarda çekilmiş kendi mamografilerini modele veriyor. Kendi sözleriyle: "Sistemi geliştirmeyi bitirdiğimizde dönüp kendi mamografilerime baktık ve kanserimin, tanımdan en az iki yıl önce makineler tarafından görüldüğü gayet açıktı."

Bu cümleyi dersimizin alışkanlığıyla tartalım, çünkü çok etkileyici olması onu sorgulamamıza engel değil. Bu, yayımlanmış bir çalışmanın bulgusu değil; Barzilay'ın kendi görüntüleri hakkında söylediği bir söz. Tek bir hastadan genelleme yapılmaz ve geriye dönüp bakmak her zaman ileriye bakmaktan kolaydır. Ama onu bu işe neyin bağladığını anlamak için bilmeniz gereken bir söz: Yaptığı aracın, iki yıl önce kendisine bir şey söyleyebileceğini görmüş biri o.

## Aynı ekip, başka bir kart

Kart oyunundaki halicin kartını hatırlıyor musunuz? Yüz milyondan fazla molekülü tarayıp yeni bir antibiyotik bulan ve adını 2001: Uzay Yolu Macerası'ndaki bilgisayardan alan çalışma. 2020'de Cell dergisinde yayımlanan o çalışmanın iki kıdemli yazarından biri Barzilay. Hastalığından sonra iki soruya birden yöneldi: Hastalığı daha erken nasıl görürüz ve yeni ilaçları daha hızlı nasıl buluruz? Bu çalışmaları ona 2017'de MacArthur bursunu, ardından insanlığa yararlı yapay zeka çalışmaları için verilen bir milyon dolarlık ödülü getirdi.

## Henüz bitmemiş bir hikâye

Geçen haftaki hikâye bir onay günüyle bitmişti. Bu haftaki öyle bitmiyor ve bence dersi de burada.

Bu yılın mayıs ayında yayımlanan bir habere göre Mirai hâlâ esas olarak araştırma aşamasında. Kuzey Amerika'dan Asya'ya yüzden fazla hastanede doğruluğu sınanıyor, ama Amerika'da rutin sağlık hizmetinin bir parçası değil. Nedenleri teknik değil: Yeni sistemleri kurmak pahalı ve zahmetli, sigortalar bir yöntem ulusal kılavuzlara girmeden ödeme yapmıyor, kılavuzlar ise yavaş değişiyor. Barzilay bunu şöyle özetliyor: "Yapay zeka çok hızlı değişiyor, kılavuzların güncellenmesi ise çok daha yavaş." Bir başka cümlesi daha da yalın: Asıl zor işin, bu teknolojiyi alıp kliniğe getirmek olduğunu sonradan anladığını söylüyor.

Yani bir modelin çalıştığını göstermek yolun yarısı. Geri kalan yarıda algoritma yok; hastaneler, ödeme sistemleri, kılavuzlar ve ona güvenmesi gereken hekimler var. O hekimler de sizsiniz.

Barzilay'ın hastalar için söylediği bir cümleyle bitireyim: "Riskimizi bilmeye hakkımız var; sonra da onu hekimlerimizle birlikte yönetmemiz gerekir."

> [!neden] İki hikâyeyi neden art arda anlattım?
> Çünkü ikisi aynı şeyi iki ayrı yerden söylüyor. Abràmoff tıbbı biliyordu ve aracı yapmayı öğrendi. Barzilay aracı yapmayı biliyordu ve tıbbın neye ihtiyacı olduğunu hasta olarak öğrendi. İkisinde de sorunu bizzat gören kişi çözümü üstlendi. Siz ilk yoldan gelenlersiniz; ikinci yoldan gelenlerle aynı dili konuşabilmeniz, bu dersin sizden istediği tek şey.

## Birlikte konuşalım

1. Bir test size "önümüzdeki beş yılda riskiniz yüksek" deseydi bunu bilmek ister miydiniz? Bilmek sizin için neyi değiştirirdi?
2. Bugün tarama, yaşa göre herkese aynı aralıkla yapılıyor. Riske göre kişiye özel aralık size daha adil mi geliyor, yoksa "düşük riskli" denen birinin gözden kaçmasından mı korkarsınız?
3. Model çalışıyor ama kliniğe giremiyor. Sizce bu kimin işi: Geliştirenin mi, hastanenin mi, devletin mi, hekimin mi?

## Haftanın iki sorusu

Vize havuzuna giden iki soru; havuz sitede açık, sınavdaki sorular buradan seçilecek.

1. Bir mamografiden "önümüzdeki beş yılda meme kanseri gelişme olasılığını" hesaplayan bir model ne yapmaktadır?
   A) Tanı koymaktadır · B) Tedavi önermektedir · C) Risk tahmini yapmaktadır; sonucu bir tanı değil, bir olasılıktır · D) Biyopsi yapmaktadır · E) Görüntü kalitesini ölçmektedir
2. Bir yapay zeka modelinin farklı hasta gruplarında (örneğin farklı ırklarda) ayrı ayrı sınanması neden gereklidir?
   A) Modeli hızlandırmak için · B) Bir grubun verisiyle geliştirilen model başka gruplarda daha kötü çalışabileceği için · C) Maliyeti düşürmek için · D) Yasal zorunluluk olmadığı için · E) Görüntüleri küçültmek için

<details>
<summary>Cevaplar</summary>

Birinci sorunun cevabı C: Model bugün hastalık olup olmadığını söylemez, ileriye dönük bir olasılık verir; yüksek risk çıkan kişi hasta değil, daha yakından izlenmesi gereken kişidir. İkincinin cevabı B: Eski risk hesaplarının çoğu beyaz kadınların verisiyle geliştirildiği için başka ırklarda daha kötü çalışıyordu; bir modelin herkeste aynı doğrulukla çalıştığı varsayılmaz, sınanır.
</details>

## Haftanın Özeti

Bugün geçen haftanın aynadaki yansımasını anlattım. Dil işleme üzerine çalışan bir MIT profesörü 2014'te meme kanseri tanısı aldı, tedavi sırasında hastanedeki verinin kimseye bir şey öğretmeden durduğunu gördü ve iyileşince araştırma alanını değiştirdi. Radyolog bir meslektaşı ve doktora öğrencisiyle birlikte, mamografiden beş yıla kadar olan kanser riskini tahmin eden bir model geliştirdi; model geleneksel hesaplardan daha isabetli çıktı ve farklı ırklarda aynı doğrulukla çalıştı. Sistemi bitirince kendi eski mamografi görüntülerine baktı ve makinenin kanserini tanıdan en az iki yıl önce görebildiğini söyledi. Ama hikâye bitmedi: Model bugün yüzden fazla hastanede sınanıyor, rutin bakıma ise henüz girmedi. Bir aracın çalıştığını göstermek yolun yarısı; öbür yarısı insanlardan, kurumlardan ve güvenden geçiyor.
