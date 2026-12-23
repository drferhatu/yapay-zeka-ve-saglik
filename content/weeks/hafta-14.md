---
week: 14
title: "Bot Mantığı: Siz Yokken Çalışan Yapay Zeka"
topic: "Mini proje atölyesi ve genel değerlendirme: uçtan uca bir sağlık-veri analizi"
description: "Ağustostan bu yana beş büyük şirket aynı şeyi çıkardı: Grok Bot, Muse, ChatGPT dot, Claude Duet ve Gemini agent. Hepsinin mantığı aynı. Bu hafta o mantığı, nasıl kullanıldığını ve bir tıp öğrencisinin işine nerede yarayacağını kısa ve sade konuşuyoruz."
module: m4
semester: 1
exam: false
status: hazir
changeNote: "Güncel bir gelişme üzerinden kısa bir tanıtım. Python yok, kurulum yok; kimseden bir şey satın alması beklenmiyor."
tags:
  - "bot"
  - "ajan"
  - "Claude Duet"
  - "ChatGPT dot"
  - "Grok Bot"
  - "Muse"
  - "Gemini agent"
  - "onay"
objectives:
  - "Sürekli çalışan bir botu sıradan sohbet aracından ayıran üç özelliği söyler: Kendi bilgisayarı vardır, hesaplarınıza bağlanır, siz sormadan işe başlar."
  - "Botun hangi işleri sormadan yaptığını, hangilerinde onay istediğini ve hangilerinin her zaman kullanıcıda kaldığını ayırt eder."
  - "Bir bota sınırı belli, küçük bir görev verir ve sonucu doğrulamadan kullanmaz."
links:
  - title: "Claude Duet: Başlangıç rehberi"
    url: "https://support.claude.com/en/articles/17631495-get-started-with-claude-duet"
    note: "İngilizce. Desteklenen ülkeler listesinde Türkiye var; ücretli plan gerekiyor."
  - title: "ChatGPT: Getting started with your dot"
    url: "https://help.openai.com/en/articles/20001530-getting-started-with-your-dot"
    note: "İngilizce. Kurulum, onaylar ve sınırlar."
resources:
  - title: "Grok — Introducing Grok Bot (11 Ağustos 2026)"
    url: "https://grok.com/news/introducing-grok-bot"
    note: "Duyuru yazısı."
  - title: "Grok Bot belgeleri — Get started ve How Grok Bot works"
    url: "https://docs.grok.com/grok-bot/get-started"
    note: "Kurulum adımları, onay kartı, şifrelerin nasıl saklandığı, örnek görevler."
  - title: "Meta — Introducing Muse (8 Eylül 2026)"
    url: "https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/"
    note: "Ne olduğu, onaylar, yapılanların kaydı, ücret."
  - title: "Meta — Muse, Now in the EU (7 Aralık 2026)"
    url: "https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/"
    note: "AB'de 18 yaş üstü kullanıcılara açılış."
  - title: "OpenAI — Introducing dots (29 Eylül 2026; 14 Aralık güncellemesi)"
    url: "https://openai.com/index/introducing-dots/"
    note: "Ne olduğu, hangi planlarda olduğu, 'hata yapabilir' uyarısı."
  - title: "OpenAI Yardım — Getting started with your dot"
    url: "https://help.openai.com/en/articles/20001530-getting-started-with-your-dot"
    note: "Kurulum, yaş sınırı, onay kuralları, kullanıcıda kalan işler."
  - title: "Anthropic — Get started with Claude Duet"
    url: "https://support.claude.com/en/articles/17631495-get-started-with-claude-duet"
    note: "Kurulum adımları, ülke listesi, sabah özeti, 'hata yapabilir' uyarısı."
  - title: "Anthropic — Claude Duet Safety, Privacy, and Security"
    url: "https://claude.com/resources/articles/claude-duet-safety-privacy-and-security"
    note: "Neyi sorar, neyi hiç yapmaz, şifreleri görüp görmediği."
  - title: "Google — Meet the new Gemini agent (14 Aralık 2026)"
    url: "https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/"
    note: "Agent sekmesi, açıldığı dört ülke, ücretsiz oluşu."
  - title: "Google — The Gemini app becomes more agentic (19 Mayıs 2026)"
    url: "https://blog.google/innovation-and-ai/products/gemini-app/next-evolution-gemini-app/"
    note: "Gemini Spark ve Antigravity altyapısı; okul e-postası örneği."
---

## Bu hafta kurulda ne var?

Bu hafta kök hücre, hücre ölümü (nekroz, apoptoz, otofaji), kanser biyolojisi, amino asitlerin biyosentezi, kayan filamentler modeli, hemoglobin ve miyoglobin var. Örnek görevleri bu konulardan yazdım.

## Bu hafta ne konuşuyoruz?

Ağustostan bu yana beş büyük şirket art arda aynı şeyi çıkardı: Grok Bot, Muse, ChatGPT dot, Claude Duet ve en son 14 Aralık'ta Gemini agent. Adları farklı, mantıkları aynı. Bu hafta tek tek ürünleri ezberletmek istemiyorum; o ortak mantığı öğrenmenizi istiyorum, çünkü adlar değişecek ama mantık kalacak.

Dördüncü haftada "sohbet botu" ile "ajan"ı ayırmıştık: Biri cevap yazıyordu, öteki iş yapıyordu. Bu haftaki botlar o ajanın bir adım ötesi. Siz uygulamayı kapatıp derse girdiğinizde de çalışmaya devam ediyorlar.

### Sohbet ile bot arasındaki fark

<div style="display:flex;flex-wrap:wrap;gap:.9rem;margin:1.25rem 0">
  <div style="flex:1 1 260px;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-radius:16px;background:var(--color-surface)">
    <div style="font-size:.75rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--color-ink-3)">Sohbet aracı</div>
    <div style="margin-top:.5rem;font-weight:700;color:var(--color-ink)">Siz sorarsınız → cevap verir → biter</div>
    <div style="margin-top:.5rem;font-size:.92rem;color:var(--color-ink-2)">Siz yazmadıkça hiçbir şey yapmaz. Uygulamayı kapatınca iş de durur.</div>
  </div>
  <div style="flex:1 1 260px;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-left:5px solid var(--color-accent);border-radius:16px;background:var(--color-surface)">
    <div style="font-size:.75rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--color-ink-3)">Bot</div>
    <div style="margin-top:.5rem;font-weight:700;color:var(--color-ink)">Görev verirsiniz → siz yokken çalışır → gerekince sorar → bitince haber verir</div>
    <div style="margin-top:.5rem;font-size:.92rem;color:var(--color-ink-2)">Bazen siz sormadan başlar: Sabah özetini kendisi gönderir, yaklaşan bir tarihi kendisi hatırlatır.</div>
  </div>
</div>

Beş ürünün de kendi sayfalarında anlattığı ortak düzen şu üç parçadan oluşuyor:

1. **Kendi bilgisayarı var.** Bot sizin telefonunuzda değil, şirketin bulutundaki kendine ayrılmış bir bilgisayarda çalışır. İçinde bir tarayıcı vardır; sizin gibi sayfa açar, form doldurur. Telefonunuz kapalıyken işin sürmesi bu yüzden mümkün.
2. **Hesaplarınıza bağlanır.** E-postanızı, takviminizi ve seçtiğiniz başka uygulamaları siz bağlarsınız. Neyi bağlayacağınıza siz karar verirsiniz ve bağlantıyı istediğiniz zaman kesebilirsiniz.
3. **Siz sormadan işe başlar.** Bağlı hesaplara belli aralıklarla bakar; önemli bir şey görürse yazar, görmezse sessiz kalır.

> [!tanim] Bot
> Bu haftaki anlamıyla bot: Bulutta kendi bilgisayarı olan, hesaplarınıza bağlanan, verdiğiniz işi siz yokken sürdüren ve önemli adımlarda onayınızı isteyen kişisel yapay zeka ajanı. Şirketler buna "her zaman açık ajan" ya da "proaktif ajan" diyor.

### Botun bir günü

Aşağıdaki akış temsilî; hangi ürünü kullanırsanız kullanın gün aşağı yukarı böyle geçer.

<div style="margin:1.25rem 0;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-radius:16px;background:var(--color-surface)">
  <div style="display:flex;gap:.9rem;padding:.55rem 0;border-bottom:1px solid var(--color-line)"><span style="flex:0 0 5.2rem;font-weight:700;color:var(--color-brand)">Sabah</span><span style="color:var(--color-ink-2)"><strong style="color:var(--color-ink)">Özet gönderir.</strong> "Bugün üç dersin var. Perşembe günü sınav görünüyor. Dün gelen iki duyuruyu özetledim."</span></div>
  <div style="display:flex;gap:.9rem;padding:.55rem 0;border-bottom:1px solid var(--color-line)"><span style="flex:0 0 5.2rem;font-weight:700;color:var(--color-brand)">Gün içinde</span><span style="color:var(--color-ink-2)"><strong style="color:var(--color-ink)">Verdiğiniz işi sürdürür.</strong> Siz derste iken bağlı hesaplara bakar, araştırır, taslak hazırlar.</span></div>
  <div style="display:flex;gap:.9rem;padding:.55rem 0;border-bottom:1px solid var(--color-line)"><span style="flex:0 0 5.2rem;font-weight:700;color:var(--color-accent)">Kritik an</span><span style="color:var(--color-ink-2)"><strong style="color:var(--color-ink)">Durur ve sorar.</strong> Bir mesaj gönderecekse, bir şey ödeyecekse ya da silecekse önünüze bir onay kartı koyar.</span></div>
  <div style="display:flex;gap:.9rem;padding:.55rem 0"><span style="flex:0 0 5.2rem;font-weight:700;color:var(--color-brand)">İş bitince</span><span style="color:var(--color-ink-2)"><strong style="color:var(--color-ink)">Haber verir.</strong> Ne yaptığını gösterir; yaptıklarının kaydı uygulamada durur.</span></div>
</div>

### Neyi sorar, neyi sormaz?

Botların hepsi aynı ayrımı yapıyor. Ayrıntı üründen ürüne değişir, ama trafik ışığı gibi düşünebilirsiniz:

<div style="display:flex;flex-wrap:wrap;gap:.9rem;margin:1.25rem 0">
  <div style="flex:1 1 200px;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-top:6px solid #2e9e6b;border-radius:16px;background:var(--color-surface)">
    <div style="font-weight:700;color:var(--color-ink)">Yeşil: Sormadan yapar</div>
    <div style="margin-top:.4rem;font-size:.92rem;color:var(--color-ink-2)">Okur, arar, karşılaştırır, taslak yazar.</div>
  </div>
  <div style="flex:1 1 200px;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-top:6px solid #d9a21b;border-radius:16px;background:var(--color-surface)">
    <div style="font-weight:700;color:var(--color-ink)">Sarı: Önce sorar</div>
    <div style="margin-top:.4rem;font-size:.92rem;color:var(--color-ink-2)">Mesaj göndermek, ödeme yapmak, bir şeyi silmek ya da yayımlamak.</div>
  </div>
  <div style="flex:1 1 200px;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-top:6px solid var(--color-accent);border-radius:16px;background:var(--color-surface)">
    <div style="font-weight:700;color:var(--color-ink)">Kırmızı: Size kalır</div>
    <div style="margin-top:.4rem;font-size:.92rem;color:var(--color-ink-2)">Şifre değiştirmek, girişin son adımı, hesaplar arasında para aktarmak.</div>
  </div>
</div>

Sarı ışıkta karşınıza çıkan şeye onay kartı deniyor. Aşağıdaki çizim temsilî, ama gerçeği de buna benzer: Ne yapılacağı, kime gideceği ve içeriği önünüzdedir.

<div style="max-width:420px;margin:1.25rem auto;padding:1rem 1.1rem;border:1px solid var(--color-line-2);border-radius:16px;background:var(--color-surface);box-shadow:var(--shadow-soft)">
  <div style="font-size:.75rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--color-accent)">Onayınız gerekiyor</div>
  <div style="margin-top:.5rem;font-weight:700;color:var(--color-ink)">E-posta gönderilecek</div>
  <div style="margin-top:.4rem;font-size:.92rem;color:var(--color-ink-2)"><strong style="color:var(--color-ink)">Kime:</strong> Danışman hocam<br><strong style="color:var(--color-ink)">Konu:</strong> Görüşme saati<br><strong style="color:var(--color-ink)">Metin:</strong> "Hocam merhaba, perşembe 11.15 görüşmesi için…"</div>
  <div style="display:flex;flex-wrap:wrap;gap:.5rem;margin-top:.8rem">
    <span style="padding:.35rem .8rem;border-radius:999px;background:var(--color-brand-soft);color:var(--color-ink);font-weight:700;font-size:.85rem">Onayla</span>
    <span style="padding:.35rem .8rem;border-radius:999px;border:1px solid var(--color-line-2);color:var(--color-ink);font-weight:700;font-size:.85rem">Düzelt</span>
    <span style="padding:.35rem .8rem;border-radius:999px;border:1px solid var(--color-line-2);color:var(--color-ink);font-weight:700;font-size:.85rem">Vazgeç</span>
  </div>
</div>

Şifreler için de ortak bir çözüm var: Şifrenizi sohbete yazmazsınız. Güvenli bir kutuya girersiniz; bot o kutuyu kullanarak giriş yapar ama şifrenin kendisini görmez. Beş şirketin dördü bunu kendi sayfasında açıkça yazıyor; Google ise girişin kendi şifre yöneticisi üzerinden yapıldığını söylüyor.

### Beş bot, tek tablo

Durum 23 Aralık 2026 itibarıyla ve şirketlerin kendi sayfalarına göre:

| Bot | Nerede açılır? | Ücret | Türkiye'de? |
|---|---|---|---|
| **Grok Bot** | Ayrı bir masaüstü ve telefon uygulaması | Ücretli planlara dahil | Sayfalarında ülke bilgisi yok |
| **Muse** (Meta) | Ayrı uygulama, muse.ai ve WhatsApp | Çoğu kullanım ücretsiz | ABD, AB ve birkaç ülkede açıldı; sayfalarında Türkiye'yi göremedim |
| **ChatGPT dot** | ChatGPT'nin içinde, Dot sekmesi | Plus, Pro ve Business planlarında | Şirket "dünya genelinde" diyor; ülke listesi vermiyor |
| **Claude Duet** | Ayrı uygulama ve claude.ai/duet | Ücretli planlara dahil; ücretsiz planda yok | Var: Desteklenen 153 ülke arasında |
| **Gemini agent** | Gemini uygulamasında Agent sekmesi | Ücretsiz | Henüz yok: ABD, Kanada, Avustralya, Güney Kore |

Tablodan da görüyorsunuz: Çoğu ücretli bir aboneliğin içinde. Ücretsiz olan ikisinden Gemini agent Türkiye'de henüz açık değil; Muse için de Türkiye'yi kapsayan bir duyuru göremedim. ChatGPT dot ve Gemini agent ayrıca 18 yaş sınırı koyuyor, Muse da AB'de aynı sınırı uyguluyor. Bu yüzden sizden bir şey satın almanızı ya da kurmanızı beklemiyorum. Mantığını bilin; elinize geçtiği gün nasıl kullanacağınızı bilerek başlarsınız.

> [!not] Gemini ve Antigravity
> Google tarafında iki ad duyacaksınız. Mayısta duyurulan **Gemini Spark**, Google'ın yazdığına göre Antigravity altyapısını kullanıyor; Antigravity, Google'ın yazılım geliştiriciler için hazırladığı ajan ortamının adı. Aralıkta ise Gemini uygulamasına, şimdilik dört ülkede ücretsiz denenebilen bir **Agent** sekmesi geldi. Okuduğum sayfalarda Google bu ikisinin aynı ürün olup olmadığını açıkça yazmıyor.

### Nasıl kullanılır? Dört adım

Hangi botu açarsanız açın adımlar aynı:

1. **Açın ve hesabınızla girin.** Tabloda "Nerede açılır?" sütununa bakın.
2. **Bir hesap bağlayın.** Önce yalnızca takviminizi ya da e-postanızı bağlayın; hepsini birden değil.
3. **Küçük ve sınırı belli bir görev verin.** İlk görevin sonuna "hiçbir şey gönderme, hiçbir şey satın alma" yazın.
4. **Sonuç doğruysa düzenli hale getirin.** "Bunu her sabah yap" dediğinizde görev zamanlanır; istediğiniz zaman durdurursunuz.

### Bir tıp öğrencisi ne için kullanır?

Aşağıdaki görevleri olduğu gibi yazabilirsiniz. Hepsinde sınırı siz çiziyorsunuz.

**Sabah özeti.** Takviminiz bağlıyken:

```text
Her sabah 07.30'da bugünkü derslerimi ve bu hafta yaklaşan sınav ve teslim tarihlerini üç satırda özetle.
```

**Okul e-postası.** Duyuruları kaçırmamak için:

```text
Okul e-postamı her akşam kontrol et. Sınav, ders değişikliği ve teslim tarihi içerenleri tek mesajda özetle. Hiçbir e-postayı yanıtlama ve silme.
```

**Sınav takvimi.** Kurul sınavına doğru:

```text
Kurul sınavım 15 Ocak'ta. Konu listem aşağıda. Bugünden sınava kadar her güne bir konu düşecek şekilde çalışma planı çıkar ve takvimime taslak olarak ekle; son üç günü tekrara ayır.
```

**Haftalık tekrar.** Bu haftanın konularından:

```text
Her cuma 18.00'de bana apoptoz, nekroz ve otofaji farklarından 10 soruluk bir tekrar testi hazırla. Cevapları ayrı bir bölümde ver; emin olmadığın yerleri işaretle.
```

**Kaynak takibi.** Merak ettiğiniz bir konu için:

```text
Ayda bir, kök hücre tedavileri üzerine yayımlanan yeni derleme makalelerini tara. Başlığını, dergisini ve bağlantısını listele; özet uydurma, yalnızca makalenin kendi özetinden aktar.
```

**Gündelik işler.** Dersle ilgisi olmayan ama vakit yiyen işler:

```text
Elazığ–Ankara otobüs biletlerinde 30 Ocak için fiyatları haftada iki kez kontrol et, değişiklik olursa haber ver. Satın alma.
```

### İyi kullanmanın altı kuralı

1. **Küçük başlayın.** Önce tek bir görev; işe yaradığını görünce ikincisi.
2. **Sınırı görevin içine yazın.** "Gönderme", "satın alma", "silme" kelimeleri sizin emniyet kemerinizdir.
3. **Yalnızca gereken hesabı bağlayın.** Takvim yetiyorsa e-postayı bağlamayın.
4. **Onay kartını okumadan onaylamayın.** Kime gidiyor, ne yazıyor, ne kadar ödüyor? Kartın varlık sebebi sizin okumanız.
5. **Sonucu doğrulayın.** Anthropic, Duet'in bir yazışmayı yanlış okuyabileceğini ya da neyin acil olduğunu yanlış değerlendirebileceğini yazıyor; OpenAI de dot'un hata yapabileceğini söylüyor ve önemli işlerin gözden geçirilmesini istiyor. Tekrar testinin cevaplarını yine kitabınızdan kontrol edersiniz.
6. **Hasta verisi yok.** Bu kural bu derste hiç değişmedi.

> [!uyari] Botun yeni riski: Okuduğu şeye kanabilir
> Bot internette gezerken okuduğu bir sayfanın içine, ona yönelik gizli bir talimat saklanmış olabilir. Şirketler buna karşı önlem alıyor. Grok Bot'un belgeleri, botun yalnızca sizin yazdıklarınızı talimat saydığını, ama bu denetimlerin riski tümüyle ortadan kaldırmadığını açıkça yazıyor. Onay kartını okumak bu yüzden de önemli.

> [!uyari] Hastane hesabı, hasta bilgisi, kurum sistemi bağlanmaz
> Bot hesaplarınıza sizin adınıza girer. Staj yaptığınız hastanenin sistemini, hasta bilgisi içeren bir yazışmayı ya da kurumun size verdiği bir hesabı, kurumun açık izni olmadan hiçbir bota bağlamayın.

## Haftanın iki sorusu

Soru havuzuna giden iki soru; havuz sitede açık, sınavdaki sorular buradan seçilecek.

1. Bu hafta anlatılan "bot"u sıradan bir sohbet aracından ayıran temel özellik hangisidir?
   A) Daha uzun cevaplar yazması · B) Siz uygulamayı kapattıktan sonra da bulutta kendi bilgisayarında işi sürdürmesi ve gerektiğinde size dönmesi · C) Hiç hata yapmaması · D) İnternet olmadan çalışması · E) Yalnızca tek bir uygulamayla çalışması
2. Bot, hazırladığı bir e-postayı göndermek için önünüze bir onay kartı koydu. Doğru davranış hangisidir?
   A) Vakit kaybetmemek için okumadan onaylamak · B) Bir daha sormaması için bütün onayları kapatmak · C) Kime gideceğini ve ne yazdığını okuyup ona göre onaylamak, düzeltmek ya da vazgeçmek · D) Şifrenizi sohbete yazıp işi bota bırakmak · E) Kartı görmezden gelmek

<details>
<summary>Cevaplar</summary>

Birinci sorunun cevabı B: Bot, bulutta kendine ayrılmış bir bilgisayarda çalıştığı için siz yokken de işi sürdürür; hata yapabilir ve internete ihtiyaç duyar. İkincinin cevabı C: Onay kartı, botun yanlış anlayabileceği yerde son kararı size bırakmak için vardır; okumadan onaylamak ya da onayları kapatmak bu güvenceyi ortadan kaldırır.
</details>

> [!not] Sınav çalışma soruları
> Sınava hazırlanırken kullanacağınız çalışma sorularını haftaya bu sitede paylaşacağım.

## Haftanın Özeti

Ağustostan bu yana beş şirket aynı türden bir ürün çıkardı: Grok Bot, Muse, ChatGPT dot, Claude Duet ve Gemini agent. Hepsinin mantığı ortak: Bulutta kendi bilgisayarı olan, hesaplarınıza bağlanan, siz yokken çalışan ve gerektiğinde size dönen kişisel bir ajan. Okumayı, aramayı, taslak yazmayı sormadan yapar; göndermeden, ödemeden, silmeden önce onay ister; şifre değiştirmek gibi işler her zaman sizde kalır. Çoğu ücretli bir aboneliğin içinde ve bir kısmı Türkiye'de henüz açık değil; o yüzden bu hafta kurmanız gereken bir şey yok. Kullandığınız gün dört adımı hatırlayın: Açın, tek bir hesap bağlayın, sınırı belli küçük bir görev verin, sonucu doğrulayınca düzenli hale getirin. Botlar da yanılır ve okudukları şeye kanabilir; onay kartını okumak ve sonucu kaynağından doğrulamak sizin işiniz.
