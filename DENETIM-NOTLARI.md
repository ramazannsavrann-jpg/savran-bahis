# SAVRAN BAHİS – Teknik ve Matematiksel Denetim Notları

Tarih: 15 Aralık 2026 · İncelenen sürüm: 0.9.2 (`poisson-v5`) · Kaynak: `SavranBahisTahmin-proje.zip`
Durum: **Yalnızca inceleme. Kodda hiçbir değişiklik yapılmadı.** Uygulama, Ramazan onay verdiğinde yapılacak.

## 1. Mimari özeti (kodda doğrulandı)
- **Takım gücü:** Maç bazlı veri değil, puan tablosundaki iç saha/deplasman gol toplamları (`Model.kt` → `Strength.lambdas`). Lig ortalamasına küçültme, geçen sezon önseli (`PRIOR_K=10`, `PRIOR_REGRESS=0.75`), %75 tüm maçlar / %25 iç-dış saha karışımı (`ALL_BLEND`), form etkisi en fazla ±%6.
- **Skor modeli:** Bağımsız Poisson, 11×11 skor matrisi (`ScoreModel`), ilk yarı payı sabit `htShare = 0.45`. Dixon-Coles düzeltmesi yok. Zaman ağırlığı yok.
- **Gol pazarları:** Ayrı temkinli model (`GoalModel`: K=20 küçültme, lig ortalamasına %50 çekme, sabit kutu kalibrasyonu).
- **Piyasa oranları:** The Odds API, yalnız `h2h` ve `totals` (`OddsApi.kt`, `regions=eu`). Marj kuvvet yöntemiyle çıkarılıyor (`OddsMath.marketProbabilities`, k=1.08 / 1.14).
- **Kritik nokta:** Oran varsa olasılık doğrudan piyasa olasılığı: `Analysis.kt` → `val adj = fair ?: pModel`; `Forecast.kt` → `val p = if (fromMarket) e!!.fairProb!! else pm`.
- **Kayıt:** `History.kt` → `RecordBuilder.build`. `modelProb` = saf model, `prob` = kullanılan (oran varsa piyasa) olasılık. `addIfAbsent` ile ilk tahmin saklanıyor.
- **Öğrenme:** `Learning.kt` → `Learner.splitByMatch`: maç bazlı, kronolojik %75/%25 ayrım. Doğrulamada iyileşme yoksa kalibrasyon kaldırılıyor.
- **Kupon:** `Coupons.kt` → `CouponLab.buildTarget`: yalnız gerçek oranlı + piyasa olasılıklı seçimler, maç başına tek seçim, 2–4 seçim, hedef oran aralığında en yüksek olasılık çarpımı.

## 2. Doğrulanmış güçlü yönler
- Başlamış maç kaydedilmiyor (`statusShort == "NS"` ve kickoff kontrolü) → canlı kayıtta sızıntı koruması var.
- Backtest her maçı yalnızca ondan önceki maçlarla tahmin ediyor (`Backtest.kt`).
- Öğrenmede eğitim/doğrulama kronolojik ve maç bazlı.
- Kalibrasyon %50–90 aralığında çok iyi (fark ≤2 puan).
- ROI güven aralığı ve "kâr kanıtlanmadı" uyarısı dürüst.
- LAB raporu başarısız denemeleri saklıyor.

## 3. Doğrulanmış sorunlar
1. **Model–piyasa kıyası döngüsel (en kritik).** `ClosingCompare.compute` kayıttaki `prob` ile `closingFair`'i karşılaştırıyor. Oranlı kayıtlarda `prob` zaten piyasa olasılığı. Yani "Model 0.194 = Piyasa 0.194" aslında erken piyasa ile geç piyasanın kıyası. Saf model `modelProb` alanında ama kıyasta kullanılmıyor.
2. **"Kapanış" gerçek kapanış değil.** `closingFair` uygulamanın maç öncesi son taramasından geliyor (saatler önce olabilir). CLV hiç hesaplanmıyor.
3. **ROI ulaşılamayan oranla ölçülüyor.** Kayda giren oran Avrupa şirketleri arasındaki en yüksek oran (`maxByOrNull { it.odds }`). Kullanıcının gerçekten oynayabileceği oran büyük olasılıkla daha düşük. Aynı maçtan birden çok seçim bağımsız sayılıyor → güven aralığı olduğundan dar.
4. **"Tüm zamanlar" raporu model sürümlerini karıştırıyor.** `Metrics.report()` sürüm filtresi uygulamıyor (v1–v5 birlikte).
5. **Brier tabanı yanlış.** Rapor "hep %50 = 0.250" diyor. Seçimlerin gerçekleşme oranı %60.5 olduğu için bilgisiz taban ≈ 0.239. Model 0.212 → beceri ≈ %11; bunun çoğu kolay gol pazarlarından. Backtest gol pazarlarında modelin lig ortalamasını geçemediğini gösteriyor.
6. **LAB'da küçük sızıntı.** Model parametreleri (`PRIOR_K`, `ALL_BLEND`) 2024-25'te ayarlanmış; LAB'ın "dokunulmamış test" dönemi 2024-25'i içeriyor. Sonucu değiştirmez (piyasa yine daha iyi), ama test tam bağımsız değil.

## 4. Performans raporu yorumu (15.12.2026 raporu)
- **%60 doğruluk:** Seçimlerin ortalama olasılığı ≈ %61 → doğruluk beklenen düzeyde. Bu kalibrasyon başarısı, piyasayı yenme başarısı değil.
- **Gol %70 (beklenti %69), Kombinasyon %31 (beklenti %33):** İkisi de beklentide. Kombinasyon başarısız değil, doğası gereği düşük olasılıklı; genel doğruluk başlığından ayrılmalı.
- **Haftalık Maç Sonucu %41 (n=167):** Genel %52'ye göre ≈3 standart hata aşağıda → şansla açıklamak zor. Kupa maçları (Konferans Ligi %39) şüpheli. İncelenmeli.
- **%30–40 kutusu:** Tahmin %36 → gerçek %30 (n=406, ≈2.6 SE). Düşük olasılıklarda aşırı güven.
- **Son 10 = %90:** Gürültü, çıkarım yapılamaz.
- **ROI %1, aralık −%8…+%10:** Kâr kanıtı yok.

## 5. Kupon algoritması
- Maç başına tek seçim → aynı maç korelasyonu yok. ✔
- Kupon olasılığı = piyasa olasılıklarının çarpımı (maçlar bağımsız varsayılıyor).
- Sabit oran aralığında en yüksek olasılığı seçmek, EV'yi seçmeye çok yakın; ama EV yalnızca en iyi oranı arama farkından geliyor, modelden değil.
- Kuponlar canlıda kaydedilmiyor. **Açık karar (Ramazan):** CLAUDE.md'deki "sanal kupon takibi yasak" kuralı, kupon algoritmasının canlı ölçülmesini engelliyor.

## 6. Profesyonel sistemlerle fark
Profesyoneller maç bazlı veri, zaman ağırlıklı Dixon-Coles veya Bayesci modeller, xG, kadro ve sakatlık bilgisi kullanıyor ve başarıyı **CLV** ile ölçüyor. SAVRAN puan tablosu toplamlarıyla çalışıyor; rakip gücünü ve zamanla değişimi neredeyse hiç görmüyor.

## 7. Öncelikli 10 öneri
Sütunlar: katkı (1–10) · zorluk (1–10) · veri ihtiyacı · maliyet · mevcut altyapıyla uyum (1–10)

| # | Öneri | Katkı | Zorluk | Veri | Maliyet | Uyum |
|---|---|---|---|---|---|---|
| 1 | Üç ayrı rapor: SAVRAN (`modelProb`), Piyasa, Hibrit; model–piyasa kıyası `modelProb` ile | 9 | 2 | düşük | düşük | 10 |
| 2 | Sürüme göre rapor + doğru taban + beceri puanı | 7 | 2 | düşük | düşük | 10 |
| 3 | Gerçek kapanış oranı (maçtan hemen önce otomatik çekim) + CLV | 8 | 5 | orta (API kotası) | düşük–orta | 7 |
| 4 | ROI'yi oynanabilir oranla ölç + maç bazlı hata payı | 7 | 3 | düşük | düşük | 9 |
| 5 | Kupa maçları için Elo tabanlı ayrı güç modeli | 6 | 5 | orta | düşük | 7 |
| 6 | Maç bazlı, zaman ağırlıklı Poisson/Dixon-Coles (openfootball sonuçlarıyla) | 7 | 6 | orta | düşük | 6 |
| 7 | Dixon-Coles ρ düzeltmesi (ucuz, kazanç küçük) | 4 | 3 | düşük | düşük | 9 |
| 8 | Kombinasyon ve İY sonucu için ayrı model; `htShare` lig bazında öğrenilsin | 5 | 5 | orta | düşük | 7 |
| 9 | Uygulama içi kupon backtest'i (tarihsel ortalama oranla) | 4 | 4 | orta | düşük | 6 |
| 10 | xG verisi (ücretsiz kaynakların lisansı doğrulanmalı; Opta/StatsBomb kurumsal fiyatlı, doğrulanamadı) | 6 | 7 | yüksek | orta–yüksek | 5 |

## 8. Net cevap
Süreç tarafında (ölçüm, kalibrasyon, CLV) profesyonel seviyeye yaklaşmak mevcut yapıyla mümkün. Büyük liglerde 1X2 ve Alt/Üst'te piyasayı sürekli yenmek mevcut veriyle olası görünmüyor; LAB sonucu da en iyi model ağırlığını 0 buldu.

**En büyük üç engel:**
1. Maç bazlı, xG, kadro ve sakatlık verisinin olmaması.
2. Modelin bağımsız başarısının ve CLV'nin hiç ölçülmemiş olması.
3. Büyük liglerdeki piyasa verimliliği, bahis marjı ve ulaşılabilir oranların daha düşük olması.

## 9. Sonraki adım (onay bekliyor)
Öneri 1 ve 2 ayrı bir dalda prototip olarak hazırlanabilir. Not: depodaki `zipten-derle.yml` her push'ta APK derler; yalnız doküman değişikliklerinde commit mesajına `[skip ci]` eklenmeli.

Bu notlar finansal tavsiye değildir; bir bahsin kârlı olacağını göstermez.
