# Vakit ve Kıble: özel günler listesi

Vakit ve Kıble uygulaması kandilleri ve dinî bayramları `ozel-gunler.json` dosyasından okur. Dosya değişince uygulamalar yeni listeyi en geç bir hafta içinde kendiliğinden alır.

Tarihlerin kaynağı: Diyanet İşleri Başkanlığı, [vakithesaplama.diyanet.gov.tr](https://vakithesaplama.diyanet.gov.tr).

Yeni yıl eklerken:

- Tarihler `ay-gün` biçiminde yazılır. Örneğin `02-14`, 14 Şubat demektir.
- Her yılda en az `Ramazan Bayramı 1. Gün` ve `Kurban Bayramı 1. Gün` bulunmalıdır; yoksa uygulama listeyi almaz.
- Resmî tatiller uygulamanın içinde olduğundan buraya yazılmaz.
