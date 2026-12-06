# 9 Aralık · "İnterneti kapatıyorum" · gösteri notu (yaklaşık 25 dakika)

İstemler sitede, Hafta 12 sayfasında kopyala düğmeleriyle duruyor. Burada hazırlık ve akış var.

## Bilgisayarınızdaki durum (6 Aralık'ta baktım)
- Ollama 0.40.19 kurulu; modeller: gemma3:12b (büyük, 6,8 GB dosya), llama3.1:8b (küçük, 4,6 GB dosya), qwen3:8b, gpt-oss:20b.
- AnythingLLM 1.16 kurulu ve Ollama'ya bağlı, ama seçili modeli "qwen38-nothink" görünüyor; bu ad Ollama listesinde yok. AnythingLLM'i kullanacaksanız önce ayarlardan gemma3:12b seçin. Gösteri için Ollama'nın kendi penceresi yeterli.
- LM Studio kurulu değil; gerek de yok.

## Dersten önce (10 dakika, bir kez)
1. Ollama uygulamasını açın. "Select model" düğmesinden gemma3:12b seçin, bir soru sorup cevap geldiğini görün.
2. Wi-Fi'yi kapatıp aynı pencerede bir soru daha sorun. Cevap geliyorsa gösteri hazır. Bunu mutlaka önceden bir kez deneyin.
3. Model dosyasını göstermek için Finder'da Git → Klasöre Git (Cmd+Shift+G) deyip şunu yapıştırın: ~/.ollama/models/blobs
   Boyuta göre sıralayın; 6,8 GB'lık dosya gemma3:12b, 4,6 GB'lık dosya llama3.1:8b.
4. Yazı boyutunu büyütün (Cmd ve +).

## Akış
| Dk | Ne | Not |
|---|---|---|
| 0–3 | 7. haftadaki kuralı hatırlat: Hasta verisi buluta girmez. "Peki ya model benim bilgisayarımda çalışırsa?" | |
| 3–7 | Model bir dosyadır: Finder'da 6,8 GB'lık dosyayı göster. "İçinde yaklaşık on iki milyar sayı var, başka hiçbir şey yok." | gemma3:12b, 11,8 milyar parametre |
| 7–12 | Wi-Fi'yi kapat. Tarayıcıda bir sayfa açmayı dene (açılmaz). Protein sentezi sorusunu sor. | Sayfadaki 1. istem |
| 12–20 | İki modele iki soru: kaburgalar ve B12 tuzağı. Önce küçük modeli (llama3.1:8b), sonra büyüğü (gemma3:12b) seç. | Sayfadaki 2. ve 3. istem |
| 20–23 | Kitapla doğrula; "ikisi de aynı emin dille yazdı" cümlesi. | Doğrular aşağıda |
| 23–25 | Ne zaman işe yarar, hasta verisi uyarısı, rehberi göster. Wi-Fi'yi aç. | |

## Benim denememde çıkan cevaplar (6 Aralık; canlıda farklı çıkabilir)
- Kaburgalar, küçük model: "4 çifti gerçek, 6'sı yalancı, 2'si yüzücü." Yanlış.
- Kaburgalar, büyük model: "Gerçek 7 çift, yalancı 3 çift, yüzücü yoktur." Yüzücü kısmı yanlış.
- B12, küçük model: "Evet, yağda çözünen bir vitamindir", listeye B12'yi de ekledi. Tuzağa düştü.
- B12, büyük model: "Hayır, suda çözünen bir vitamindir; yağda çözünenler A, D, E ve K." Doğru.
- Hız: küçük model saniyede yaklaşık 68, büyük model yaklaşık 42 kelime parçası yazdı (sizin bilgisayarınızda).

## Doğrular (OpenStax Anatomy and Physiology 2e)
- 12 çift kaburga. 1–7 gerçek (doğrudan sternuma bağlanır). 8–12 yalancı. Bunların son ikisi, 11–12, yüzücü (sternuma hiç bağlanmaz). Bazı kitaplar 7 gerçek, 3 yalancı, 2 yüzücü diye sayar; ikisi aynı şeyi anlatır.
- Yağda çözünen vitaminler: A, D, E, K. Sekiz B vitamini ve C vitamini suda çözünür; B12 de bunlardandır.

## Canlıda cevap doğru çıkarsa
Sorun değil. "Bu sefer bildi; dün bana yanlış söylemişti" deyip sayfadaki tabloyu gösterin. Aynı soruya iki farklı cevap gelmesi de 7. haftadaki "zar atıyor" dersinin kanıtı.

## Yedek
Ollama penceresi açılmazsa Terminal'de: ollama run gemma3:12b  (çıkmak için /bye). İnternet kapalıyken de çalışır.
