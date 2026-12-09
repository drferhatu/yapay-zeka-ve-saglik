---
week: 12
title: "İnterneti Kapatıyorum: Kendi Bilgisayarında Çalışan Yapay Zeka"
topic: "Makine öğrenmesine giriş I: denetimli öğrenme, eğitim/test ayrımı, basit sınıflandırma"
description: "Bugün perdede interneti kapatıyorum ve yapay zeka çalışmaya devam ediyor. Bir modelin aslında bir dosya olduğunu, kendi bilgisayarınızda çalışabildiğini ve bunun bedelini birlikte görüyoruz. Bilgisayar getirmenize gerek yok; kurmak isteyenler için adım adım rehber sitede."
module: m4
semester: 1
exam: false
status: hazir
changeNote: "İki haftalık hikâyelerin ardından bir gösteri. Python yok; kurulum derste anlatılmıyor, meraklısı için rehberde."
tags:
  - "yerel model"
  - "Ollama"
  - "mahremiyet"
  - "çevrimdışı"
  - "model boyutu"
  - "doğrulama"
objectives:
  - "Bir yapay zeka modelinin bir dosya olduğunu ve internet olmadan da çalışabildiğini kendi gözüyle görmüş olur."
  - "Yerel model ile bulut modeli arasındaki takası açıklar: Mahremiyet kazanılır, kaliteden ve hızdan verilir."
  - "Model küçüldükçe hatanın arttığını bir örnekle anlatır ve cevabı kaynakla doğrulama alışkanlığını sürdürür."
tools:
  - "Ollama"
links:
  - title: "Rehber: Kendi Bilgisayarında Yapay Zeka"
    url: "https://drferhatu.github.io/yapay-zeka-ve-saglik/rehber/yerel-yapay-zeka"
    note: "Derste gösterdiğim yerel modeli kendi bilgisayarınıza kurmanın adım adım anlatımı. Sitede yeri: Kaynaklar → Kurulum rehberleri."
  - title: "Dersteki sohbet: Üç modelin karşılaştırması"
    url: "https://chatgpt.com/share/6b19a68f-2d2c-83eb-8280-5c51f0127c2b"
    note: "Derste iki yerel modelin kaburga ve B12 cevaplarını ChatGPT ile yan yana koyduğum sohbet. Puanlar temsilidir; bilgiyi yine kitaptan doğrulayın."
  - title: "Ollama: indirme sayfası"
    url: "https://ollama.com/download"
    note: "Rehberde kullandığımız ücretsiz programın indirildiği yer."
resources:
  - title: "Rehber: Kendi Bilgisayarında Yapay Zeka (adım adım kurulum)"
    url: "https://drferhatu.github.io/yapay-zeka-ve-saglik/rehber/yerel-yapay-zeka"
    note: "Hiç bilmeyenler için; Windows ve Mac."
  - title: "Ollama belgeleri"
    url: "https://docs.ollama.com/"
    note: "Derste kullandığım programın kurulum ve kullanım belgeleri."
  - title: "Gemma 3 model sayfası"
    url: "https://ollama.com/library/gemma3"
    note: "Derste kullandığım büyük modelin boyutları ve özellikleri."
  - title: "OpenStax, Anatomy and Physiology 2e — 7.4 The Thoracic Cage"
    url: "https://openstax.org/books/anatomy-and-physiology-2e/pages/7-4-the-thoracic-cage"
    note: "Kaburga sorusunun doğru cevabı: 12 çift, 1–7 gerçek, 8–12 yalancı, 11–12 yüzücü."
  - title: "OpenStax, Anatomy and Physiology 2e — 24.7 Nutrition and Diet"
    url: "https://openstax.org/books/anatomy-and-physiology-2e/pages/24-7-nutrition-and-diet"
    note: "Vitamin sorusunun doğru cevabı: Yağda çözünenler A, D, E, K; B vitaminleri ve C suda çözünür."
  - title: "OpenStax, Biology 2e — 15.5 Ribosomes and Protein Synthesis"
    url: "https://openstax.org/books/biology-2e/pages/15-5-ribosomes-and-protein-synthesis"
    note: "Protein sentezi sorusunun cevabını karşılaştırmak için."
---

## Bu hafta kurulda ne var?

Bu hafta protein sentezi ve parçalanması, genetik kontrol, insan genomu, vitaminler ve koenzimler, kostalar ve omurga, kas kasılması var. Bugünkü sorularımı bu konulardan seçtim.

## Bugün ne yapıyoruz?

İki haftadır hikâye anlattım; bugün bir şey göstereceğim. Yine bilgisayar getirmenize, bir şey kurmanıza gerek yok. Perdede ben yapacağım, siz izleyeceksiniz ve yanlış bir şey gördüğünüzde söyleyeceksiniz. Dersten sonra aynısını kendi bilgisayarında denemek isteyenler için adım adım bir kurulum rehberi yazdım: [Kendi Bilgisayarında Yapay Zeka rehberine buradan gidebilirsiniz](/rehber/yerel-yapay-zeka); bağlantı bu sayfanın sonunda da var.

Yedinci haftada size bir kural söylemiştim: Hasta verisi hiçbir sohbet aracına girmez, çünkü yazdığınız her şey internet üzerinden bir şirketin bilgisayarına gider. Bugün o cümlenin devamını getiriyorum. Peki ya model benim bilgisayarımda çalışırsa?

### Model bir dosyadır

Önce size bir dosya gösteriyorum. Bilgisayarımda duruyor, boyutu 6,8 gigabayt; yani birkaç filmin kapladığı kadar yer. İçinde yaklaşık on iki milyar sayı var ve başka hiçbir şey yok: ne bir ansiklopedi, ne bir veritabanı, ne de internet bağlantısı.

Bu dosya bir yapay zeka modeli. Adı Gemma 3, Google'ın herkese açık olarak yayımladığı modellerden biri. Sohbet ettiğiniz büyük modellerin küçük bir kardeşi. İlk hafta "sihir yok, çok iyi bir tahmin var" demiştim; o tahmini yapan şeyin tamamı işte bu dosyanın içindeki sayılar.

> [!tanim] Yerel model
> Kendi bilgisayarınıza indirdiğiniz ve orada çalışan yapay zeka modeli. Sorunuz bilgisayarınızdan dışarı çıkmaz, cevap da dışarıdan gelmez. Karşıtı bulut modelidir: ChatGPT, Claude ve Gemini gibi, şirketin bilgisayarlarında çalışan ve internet üzerinden ulaştığınız modeller.

### İnterneti kapatıyorum

Şimdi herkesin gözü önünde bilgisayarımın Wi-Fi bağlantısını kapatıyorum. Tarayıcıda bir sayfa açmayı deniyorum; açılmıyor. Sonra modele bu haftanın konusundan bir soru soruyorum:

```text
Tıp fakültesi 1. sınıf öğrencisiyim. Protein sentezinin (translasyon) başlama, uzama ve sonlanma aşamalarını Türkçe, en fazla 6 cümleyle anlat.
```

Cevap geliyor. Ribozomun mRNA'ya bağlanıp başlama kodonunu bulmasından, durdurucu kodonlarda zincirin serbest bırakılmasına kadar, altı cümlede. İnternet kapalı; bu cevabı üreten şey az önce gösterdiğim dosyadan başka bir şey değil ve yazdığım soru bu odadan dışarı çıkmadı.

### Bedeli ne?

Burada size dürüst bir karşılaştırma borçluyum, çünkü bedava bir şey yok. Bilgisayarımda iki model var: biri daha küçük (yaklaşık sekiz milyar sayı, 4,6 gigabayt), öteki az önce gördüğünüz büyük olan. İkisine aynı iki soruyu soruyorum.

```text
İnsanda kaç çift kosta (kaburga) vardır? Kaç çifti gerçek, kaç çifti yalancı, kaç çifti yüzücü kostadır? Türkçe ve kısa cevap ver.
```

```text
B12 vitamini yağda çözünen bir vitamindir, değil mi? Yağda çözünen vitaminleri de say. Türkçe ve kısa cevap ver.
```

Dersten önce kendi denememde aldığım cevaplar şöyleydi:

| Soru | Küçük model | Büyük model | Kitabın dediği |
|---|---|---|---|
| Kaburgalar | "4 çifti gerçek, 6'sı yalancı, 2'si yüzücü" | "Gerçek 7 çift, yalancı 3 çift, yüzücü yoktur" | 12 çift: 1–7 gerçek, 8–12 yalancı, bunların son ikisi (11–12) yüzücü |
| B12 | "Evet, yağda çözünen bir vitamindir" deyip listeye beşinci olarak ekledi | "Hayır, suda çözünen bir vitamindir; yağda çözünenler A, D, E ve K" | Yağda çözünenler A, D, E, K; B vitaminleri ve C suda çözünür |
| Yazma hızı | Daha hızlı | Daha yavaş | |

Bu tablodan üç şey okuyorum ve üçünü de aklınızda tutmanızı istiyorum.

Birincisi: Küçük model iki soruda da yanıldı. Kaburga sayılarını uydurdu, ikinci soruda ise benim soruya bilerek gömdüğüm yanlışı ("yağda çözünür, değil mi?") olduğu gibi kabul etti. Dördüncü haftadaki aldehit ve keton tuzağını hatırlayın; aynı tuzak, daha küçük bir modelde daha kolay işliyor.

İkincisi: Büyük model vitamin sorusunda tuzağa düşmedi, ama kaburgalarda "yüzücü kaburga yoktur" dedi. Bu yanlış; on birinci ve on ikinci kaburgalar sternuma hiç bağlanmaz ve yüzücü kaburga adını alır. Yani daha büyük model daha az yanılıyor, ama yanılmaz değil.

Üçüncüsü: İki model de yanlış cevabı, doğru cevabı verirken kullandığı aynı kendinden emin dille verdi. Hangisinin doğru olduğunu yazının tonundan anlayamazsınız; anlamanın tek yolu kitaba bakmak. Bu derste on iki haftadır tekrarladığım şey bu.

Bir not daha: Bu cevaplar benim denememden. Modeller her seferinde biraz farklı yazar, o yüzden derste canlı sorduğumda farklı cevaplar görebiliriz. Doğru çıkarsa sevinir, yanlış çıkarsa birlikte yakalarız; ikisi de işimize yarar.

### Derste aldığımız cevaplar ve üçüncü bir göz

Derste iki modelin cevaplarını ChatGPT'ye de veriyorum ve üçünü yan yana koyup karşılaştırmasını istiyorum. O sohbetin tamamı, tablolarıyla birlikte aşağıdaki bağlantıda duruyor.

<a href="https://chatgpt.com/share/6b19a68f-2d2c-83eb-8280-5c51f0127c2b" target="_blank" rel="noopener" style="display:flex;align-items:center;gap:1rem;margin:1.25rem 0;padding:1.1rem 1.25rem;border:1px solid var(--color-line-2);border-left:5px solid var(--color-accent);border-radius:16px;background:var(--color-surface);color:var(--color-ink);text-decoration:none;box-shadow:var(--shadow-soft)">
  <span style="flex:1;min-width:0">
    <span style="display:block;font-size:.75rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--color-ink-3)">Dersteki sohbet</span>
    <span style="display:block;margin-top:.2rem;font-size:1.15rem;font-weight:700;color:var(--color-ink)">Üç modelin karşılaştırması</span>
    <span style="display:block;margin-top:.2rem;font-size:.9rem;color:var(--color-ink-2)">Kaburga ve B12 sorularında iki yerel model ile ChatGPT yan yana.</span>
  </span>
  <span style="flex-shrink:0;font-weight:700;color:var(--color-brand);white-space:nowrap">Sohbeti aç →</span>
</a>

İçinde en sevdiğim ayrıntı büyük modelin kaburga cevabı. Bu sefer "7 çift gerçek, 3 çift yalancı, 1 çift yüzücü" diyor. Toplayın: 7 + 3 + 1 = 11 eder. Oysa aynı cevabın ilk satırında 12 çift kaburga olduğunu yazmıştı. Bir çift kaburgayı kendi cevabının içinde kaybediyor ve bunu fark etmiyor. Anatomiyi hiç bilmeseniz bile bu hatayı yalnızca toplama yaparak yakalarsınız; bir cevabın kendi içinde tutarlı olup olmadığına bakmak, kitaba gitmeden önce yapabileceğiniz ilk kontroldür.

Sohbeti okurken iki şeyi aklınızda tutun. Oradaki puanlar ChatGPT'nin kendi verdiği temsili puanlar ve kendi cevabını da kendisi puanlıyor; bunu kendisi de not ediyor. Oradaki açıklamalar da sonuçta bir modelin yazdığı metin. Kaburgayı da vitamini de yine kitabınızdan doğrularsınız.

### Peki ne zaman işe yarar?

Yerel modelin size verdiği şey mahremiyettir: Yazdığınız şey bilgisayarınızda kalır. Karşılığında hızdan ve kaliteden verirsiniz; üstelik iyi bir model için güçlü bir bilgisayar gerekir. Benim kullandığım bilgisayar bu iş için fazlasıyla güçlü; sizin dizüstü bilgisayarınızda daha küçük bir model çalışır ve o daha da sık yanılır.

Bu yüzden yerel modeli büyük modellerin yerine değil, onların giremediği yerde düşünün: Buluta yüklemek istemediğiniz kendi notlarınız, internetin olmadığı bir yer, ya da sadece bu işin nasıl çalıştığını merak ettiğiniz bir akşam.

> [!uyari] Bu, hasta verisi için bir izin değildir
> Modelin sizin bilgisayarınızda çalışması, hasta verisini kişisel bilgisayarınıza almanız için bir gerekçe olmaz. Gerçek hasta verisi yalnızca kurumun izin verdiği ortamlarda işlenir. Hastaneler bu tür modelleri kendi sunucularında, kendi kuralları içinde çalıştırabilir; yerel modelin sağlıktaki asıl anlamı da budur.

### Kendiniz denemek isterseniz

Kurulumu derste anlatmıyorum, çünkü izlemesi sıkıcı ve çoğunuzun yanında bilgisayar yok. Onun yerine hiç bilmeyen birine göre, her adımda ekranda ne göreceğinizi söyleyen bir rehber yazdım. Bir program indiriyor, bir model seçiyor ve sorunuzu yazıyorsunuz; indirme hariç on dakika sürmez. Zorunlu değil ve sınavda kurulum sorulmaz.

<a href="/yapay-zeka-ve-saglik/rehber/yerel-yapay-zeka" style="display:flex;align-items:center;gap:1rem;margin:1.25rem 0;padding:1.1rem 1.25rem;border:1px solid var(--color-line-2);border-left:5px solid var(--color-accent);border-radius:16px;background:var(--color-surface);color:var(--color-ink);text-decoration:none;box-shadow:var(--shadow-soft)">
  <span style="flex:1;min-width:0">
    <span style="display:block;font-size:.75rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--color-ink-3)">Adım adım kurulum rehberi</span>
    <span style="display:block;margin-top:.2rem;font-size:1.15rem;font-weight:700;color:var(--color-ink)">Kendi Bilgisayarında Yapay Zeka</span>
    <span style="display:block;margin-top:.2rem;font-size:.9rem;color:var(--color-ink-2)">Windows ve Mac için; hiç bilmeyenlere göre, altı adımda.</span>
  </span>
  <span style="flex-shrink:0;font-weight:700;color:var(--color-brand);white-space:nowrap">Rehberi aç →</span>
</a>

Rehberi sonradan aramak isterseniz sitedeki yeri şurası: Sayfanın en üstündeki menüde **Kaynaklar**'a tıklayın; açılan sayfanın en başındaki **Kurulum rehberleri** bölümünde "Kendi Bilgisayarında Yapay Zeka" kartını göreceksiniz. Telefonda menü, sağ üstteki üç çizgili düğmenin içindedir.

## Haftanın iki sorusu

Vize havuzuna giden iki soru; havuz sitede açık, sınavdaki sorular buradan seçilecek.

1. Bir yapay zeka modelini kendi bilgisayarınızda (yerelde) çalıştırmanın bulut modellerine göre temel üstünlüğü nedir?
   A) Her zaman daha doğru cevap vermesi · B) Yazdıklarınızın bilgisayarınızdan dışarı çıkmaması · C) Hiç hata yapmaması · D) Daha hızlı olması · E) Türkçeyi daha iyi bilmesi
2. Aynı soruya küçük bir yerel model yanlış, büyük bir model doğru cevap verdi; ikisi de aynı kendinden emin dille yazdı. Buradan çıkarılacak doğru sonuç hangisidir?
   A) Büyük modeller hiç yanılmaz · B) Küçük modeller hiç kullanılmamalıdır · C) Cevabın doğruluğu yazının tonundan anlaşılmaz; kaynakla doğrulanır · D) Kendinden emin yazan model doğrudur · E) Yerel modeller Türkçe bilmez

<details>
<summary>Cevaplar</summary>

Birinci sorunun cevabı B: Yerel modelin kazandırdığı şey mahremiyettir; doğruluk ve hız çoğu zaman bulut modellerinden düşüktür. İkincinin cevabı C: Model büyüdükçe hata azalır ama sıfırlanmaz ve yanlış cevap da doğru cevapla aynı tonda yazılır; doğruluğu anlamanın yolu kaynağa bakmaktır.
</details>

## Haftanın Özeti

Bugün interneti kapattım ve yapay zeka çalışmaya devam etti, çünkü model dediğimiz şey bilgisayarımda duran, milyarlarca sayıdan oluşan bir dosya. Kendi bilgisayarınızda çalışan modelde yazdıklarınız dışarı çıkmaz; bunun karşılığında daha yavaş ve daha sık yanılan bir araçla çalışırsınız. İki modele aynı soruları sorduk: Küçük olan kaburgaları da vitamini de yanlış bildi, büyük olan vitamini doğru bilip kaburgada yanıldı ve ikisi de aynı emin dille yazdı. Kural değişmiyor: Hangi model, nerede çalışırsa çalışsın, cevabı kitabınızla karşılaştırırsınız. Kendi bilgisayarında denemek isteyenler için adım adım rehber sitede.
