# WATER QUALITY CHARTER (Prototype)

## Mission
Bu proje, suyun temel kalite parametrelerini (pH, sıcaklık, bulanıklık, iletkenlik/TDS vb.) ölçen, veriyi kayıt eden ve görselleştirmeye hazır hale getiren düşük maliyetli bir ölçüm platformu/robotu geliştirmeyi hedefler.

## Originality & Ownership
Bu depo, projenin fikir/uygulama çizgisinin orijinalliğini ve tarafımdan sahiplenildiğini kayıt altına almak amacıyla oluşturulmuştur.
Tüm tasarım kararları, entegrasyon yaklaşımı ve yazılım mimarisi bu repoda zaman damgalı commit geçmişiyle takip edilecektir.

- Proje Sahibi: İBRAHİM EFE KAVİ
- Başlangıç Tarihi: 2026-01-09
- Durum: Tasarım/PoC

## MVP (ilk hedef)
- pH + sıcaklık + bulanıklık ölç
- veriyi SD karta CSV olarak kaydet
- seri porttan canlı veri akıt
- (opsiyonel) BLE/Wi-Fi ile telefona gönder

## Repo Yapısı
- /docs : teknik notlar, kaynaklar, karar kayıtları
- /hardware : devre, BOM, şema, PCB
- /firmware : mikrodenetleyici kodu
- /mechanical : iskelet/3D, gövde, sızdırmazlık
- /data : örnek CSV’ler, test logları

## Lisans
Şimdilik: All rights reserved (ileride MIT/CERN-OHL düşünebilirim).
