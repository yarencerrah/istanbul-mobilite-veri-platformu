# 0001 Mimari: batch, streaming ve tablo formatı

Durum: Önerildi
Tarih: 23 Kasım 2026

## Bağlam

<!-- Kararı gerektiren durum: kaynaklar, tüketiciler, gecikme ihtiyaçları ve kısıtlar. -->

## Karar
Aylık hat raporu için aylık dosyalar batch olarak bronze, silver, gold katmanlarından geçer. Durak yoğunluğu için kart geçişleri anlık olarak (streaming) işlenir. 
<!-- Seçilen yol, tek cümleyle: batch ve streaming bileşenleri, tablo formatı ve katalog. -->

## Gerekçe
Aylık rapor bir gün gecikmeyi kabul eder.
Durak yoğunluğu en geç beş dakikada güncellenir.
DuckDB ve spark aynı tabloları okur ve yazar.
<!-- Ölçülebilir ihtiyaçlar ve elenen seçenekler. -->

## Sonuçlar

<!-- Kararın getirdiği iş, maliyet ve risk. -->
