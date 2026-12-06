---
title: "Kendi Bilgisayarında Yapay Zeka"
description: "Hiç bilmeyenler için adım adım: İnternete bağlı olmadan, kendi bilgisayarınızda çalışan bir yapay zeka modelini kurmak ve ilk sorunuzu sormak. Windows ve Mac için."
order: 2
---

## Bu rehber ne işe yarar?

ChatGPT, Claude ya da Gemini'ye bir şey yazdığınızda yazdıklarınız internet üzerinden o şirketin bilgisayarlarına gider ve cevap oradan gelir. Bu rehberde bunun tersini yapıyoruz: Yapay zeka modelini kendi bilgisayarınıza indiriyoruz. İndirdikten sonra interneti kapatsanız bile çalışır ve yazdıklarınız bilgisayarınızdan dışarı çıkmaz.

Bunu yapmak için programlama bilmeniz gerekmiyor. Bir program indirip kuracak, bir düğmeye basıp bir model seçecek ve sorunuzu yazacaksınız. Toplam süre, indirme hariç on dakikayı geçmez.

> [!not] Zorunlu değil
> Bu rehber dersin zorunlu bir parçası değil ve sınavda kurulum sorulmaz. Derste gösterdiğim şeyi kendi bilgisayarında denemek isteyenler için yazdım.

## Başlamadan önce: Bilgisayarınız uygun mu?

Model, bilgisayarınızın belleğinde (RAM) çalışır. Bu yüzden önce ne kadar belleğiniz olduğuna bakın.

- **Windows'ta:** Başlat düğmesine tıklayın, "Ayarlar"ı açın, "Sistem"e, sonra en alttaki "Hakkında"ya girin. "Yüklü RAM" satırına bakın.
- **Mac'te:** Sol üst köşedeki elma simgesine tıklayın, "Bu Mac Hakkında"yı seçin. "Bellek" satırına bakın.

Gördüğünüz sayıya göre hangi modeli seçeceğinizi aşağıdaki tablo söylüyor.

| Belleğiniz | Seçeceğiniz model | İndirme boyutu | Ne beklemeli |
|---|---|---|---|
| 8 GB'tan az | gemma3:1b | Yaklaşık 0,8 GB | Çalışır, ama cevapları zayıftır; denemek için |
| 8 GB | gemma3:4b | Yaklaşık 3,4 GB | Günlük sorular için yeterli, yavaş olabilir |
| 16 GB ve üstü | gemma3:12b | Yaklaşık 8,2 GB | Belirgin biçimde daha iyi cevaplar |

Birkaç koşul daha var. İşletim sisteminiz Windows 10 (22H2 sürümü) ya da daha yenisi, Mac'te ise macOS 14 (Sonoma) ya da daha yenisi olmalı. Diskinizde modelin boyutu kadar boş yer bulunmalı. Telefon ve tablette bu rehber çalışmaz; bilgisayar gerekir.

> [!uyari] Emin değilseniz küçük modelle başlayın
> Belleğinize göre büyük bir model seçerseniz bilgisayarınız çok yavaşlar. İlk denemede tablodaki bir küçük modeli seçmek her zaman güvenlidir; sonra büyüğünü denersiniz.

## Adım 1: Programı indirin

Kullanacağımız programın adı Ollama. Ücretsizdir.

1. Tarayıcınızı açın ve adres çubuğuna şunu yazın: [ollama.com/download](https://ollama.com/download)
2. Sayfa bilgisayarınızı tanır ve size uygun indirme düğmesini gösterir. Düğmeye tıklayın. İndirme birkaç dakika sürebilir.

## Adım 2: Programı kurun

**Windows'ta:** İndirilenler klasörünüzde "OllamaSetup" adında bir dosya göreceksiniz. Üzerine çift tıklayın ve çıkan penceredeki kurulum düğmesine basın. Yönetici izni istemez. Kurulum bitince program açılır; açılmazsa Başlat menüsüne "Ollama" yazıp açın.

**Mac'te:** İndirilenler klasörünüzde "Ollama.dmg" adında bir dosya göreceksiniz. Üzerine çift tıklayın. Açılan pencerede Ollama simgesini yanındaki "Applications" klasörünün üstüne sürükleyip bırakın. Sonra Uygulamalar klasöründen Ollama'yı açın. Mac "internetten indirilen bir uygulama, açılsın mı?" diye sorarsa "Aç" deyin.

## Adım 3: İlk açılış

Program açıldığında bir sohbet penceresi görürsünüz; ChatGPT'ye benzer.

İlk açılışta sizden hesap açmanızı isteyebilir. Hesap açmanıza gerek yok. Ekranda **"No thanks, I'll use Ollama locally"** yazısını bulup ona tıklayın. Bu, "hayır teşekkürler, kendi bilgisayarımda kullanacağım" demek.

## Adım 4: Modeli seçin ve indirin

1. Mesaj yazma kutusunun yanında **"Select model"** (model seç) yazan bir düğme var. Ona tıklayın.
2. Açılan listenin üstünde **"Find model..."** yazan bir arama kutusu görürsünüz. Oraya `gemma3` yazın.
3. Listeden, yukarıdaki tabloda sizin belleğinize karşılık gelen modeli seçin. Örneğin 8 GB belleğiniz varsa `gemma3:4b`.
4. Model ilk seçildiğinde bilgisayarınıza indirilir. Ekranda **"Downloading model"** yazısını ve ilerleme çubuğunu görürsünüz. Bağlantınıza göre birkaç dakika ile yarım saat arasında sürer. Bu indirme yalnızca bir kez yapılır.

> [!uyari] Adında "cloud" geçen modelleri seçmeyin
> Listede adının yanında "cloud" yazan modeller de çıkabilir. Bunlar sizin bilgisayarınızda değil, şirketin bilgisayarlarında çalışır; yani yazdıklarınız yine internete gider. Bizim amacımız yerelde çalışmak, o yüzden yalnızca tablodaki gibi "cloud" yazmayan modelleri seçin.

## Adım 5: İlk sorunuzu sorun

İndirme bitince altta **"Send a message"** yazan kutuya tıklayın, sorunuzu yazın ve Enter'a basın. Örneğin şunu deneyin:

```text
Tıp fakültesi 1. sınıf öğrencisiyim. Protein sentezinin başlama, uzama ve sonlanma aşamalarını Türkçe, en fazla 6 cümleyle anlat.
```

Cevap harf harf yazılmaya başlar. İlk soruda birkaç saniye bekleyebilirsiniz, çünkü model belleğe yükleniyor; sonraki sorular daha hızlı gelir.

## Adım 6: Gerçekten kendi bilgisayarınızda mı çalışıyor?

Bunu kendi gözünüzle görün.

1. Bilgisayarınızın Wi-Fi bağlantısını kapatın.
2. Aynı pencerede yeni bir soru sorun.
3. Cevap geliyorsa model sizin bilgisayarınızda çalışıyor demektir; internet olmadan başka türlü cevap gelemez.
4. Wi-Fi'yi yeniden açmayı unutmayın.

## Pencere açılmazsa: Yazarak çalıştırma

Sohbet penceresini bulamadıysanız aynı işi tek bir satır yazarak da yapabilirsiniz. Gözünüz korkmasın; yazacağınız şey bir cümleden kısa.

1. **Windows'ta:** Başlat düğmesine tıklayın, `PowerShell` yazın ve çıkan uygulamayı açın. **Mac'te:** Klavyede Command ve boşluk tuşuna birlikte basın, `Terminal` yazın ve Enter'a basın. Karşınıza içine yazı yazılan sade bir pencere çıkar.
2. Şu satırı yazın (ya da kopyalayıp yapıştırın) ve Enter'a basın:

```bash
ollama run gemma3:4b
```

3. Model daha önce indirilmediyse önce indirilir. Sonra `>>>` işareti çıkar; sorunuzu oraya yazıp Enter'a basın.
4. Çıkmak için `/bye` yazıp Enter'a basın.

## Ne beklemelisiniz?

Dürüst olmak gerekirse, kendi bilgisayarınızda çalışan model, internetteki büyük modellerden daha zayıftır. Daha yavaş yazar, Türkçesi daha kaba olabilir ve daha sık yanılır. Bunu derste canlı gösterdim; kendi denememden iki örnek:

| Soru | Küçük model (llama3.1:8b) | Büyük model (gemma3:12b) | Doğrusu |
|---|---|---|---|
| Kaç çift kaburga gerçek, yalancı, yüzücü? | "4 gerçek, 6 yalancı, 2 yüzücü" dedi | "7 gerçek, 3 yalancı, yüzücü yoktur" dedi | 12 çift: 1–7 gerçek, 8–12 yalancı, bunların son ikisi (11–12) yüzücü |
| "B12 yağda çözünür, değil mi?" | "Evet" dedi ve listeye B12'yi ekledi | "Hayır, suda çözünür" dedi | Yağda çözünenler A, D, E, K; B12 suda çözünür |

Bu cevapları 6 Aralık 2026'da kendi bilgisayarımda aldım; siz denediğinizde farklı cevaplar görebilirsiniz, çünkü modeller her seferinde biraz farklı yazar. Ama ders değişmez: Model küçüldükçe hata artar ve hangi model olursa olsun cevabı kitabınızla karşılaştırırsınız.

## İki kural

> [!uyari] Hasta verisi yine girmez
> Modelin sizin bilgisayarınızda çalışması, hasta verisini kişisel bilgisayarınıza almanız için bir izin değildir. Gerçek hasta verisi yalnızca kurumun izin verdiği ortamlarda işlenir. Yerel modeli kendi ders notlarınız ve kendi sorularınız için kullanın.

> [!neden] Doğrulama alışkanlığı burada daha da önemli
> Yerel modeller daha sık yanılır ve yanıldığında da aynı kendinden emin dille yazar. Çıkan cevabı ders notunuzla ya da kitabınızla karşılaştırmadan sınav malzemesi saymayın.

## Bir adım ötesi

- **Kendi belgelerinize soru sormak.** [AnythingLLM Desktop](https://anythingllm.com/desktop) adlı ücretsiz program, bilgisayarınızdaki PDF ve notları yükleyip yerel modele onlar hakkında soru sormanızı sağlar. Kurduğunuz Ollama'yı arka planda kullanabilir.
- **Başka bir arayüz denemek.** [LM Studio](https://lmstudio.ai/) aynı işi yapan bir başka ücretsiz programdır; model indirme ve sohbet tek pencerededir.
- **Başka modeller.** [ollama.com/library](https://ollama.com/library) adresinde yüzlerce model listelenir. Her modelin sayfasında boyutu yazar; belleğinizden büyük olanı seçmeyin.

## Sık karşılaşılan sorunlar

| Ne oluyor | Neden | Ne yapmalı |
|---|---|---|
| Cevap çok yavaş geliyor, bilgisayar donuyor | Model belleğinize göre büyük | Tablodaki bir küçük modeli seçin |
| İndirme yarıda kaldı | Bağlantı koptu | Modeli yeniden seçin; çoğunlukla kaldığı yerden devam eder |
| Wi-Fi kapalıyken cevap gelmiyor | "cloud" yazan bir model seçilmiş | "cloud" yazmayan bir model seçin |
| Türkçe cevap bozuk | Küçük modellerin Türkçesi zayıf | Soruya "Türkçe cevap ver" ekleyin ya da bir büyük modeli deneyin |
| Diskte çok yer kaplıyor | Her model birkaç GB | Kullanmadığınız modeli silin (aşağıda) |

## Modeli silmek

Yer açmak isterseniz, yukarıda anlattığım yazı penceresini (PowerShell ya da Terminal) açıp silmek istediğiniz modelin adıyla şu satırı yazın:

```bash
ollama rm gemma3:4b
```

Bilgisayarınızda hangi modellerin olduğunu görmek için de şunu yazabilirsiniz:

```bash
ollama list
```

## Kaynaklar

- Ollama kurulum belgeleri: [docs.ollama.com](https://docs.ollama.com/) (Windows ve macOS gereksinimleri buradan).
- Gemma 3 model sayfası: [ollama.com/library/gemma3](https://ollama.com/library/gemma3) (model boyutları buradan).
- Kaburgalar: OpenStax Anatomy and Physiology 2e, [7.4 The Thoracic Cage](https://openstax.org/books/anatomy-and-physiology-2e/pages/7-4-the-thoracic-cage).
- Vitaminler: OpenStax Anatomy and Physiology 2e, [24.7 Nutrition and Diet](https://openstax.org/books/anatomy-and-physiology-2e/pages/24-7-nutrition-and-diet).
- Bu rehberdeki düğme adları Ollama'nın 0.40 sürümünden alınmıştır; sonraki sürümlerde yerleri ya da adları biraz değişebilir.
