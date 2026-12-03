# MRC UstaNet — Instagram medya deposu

Bu depo @mrcdanisma Instagram hesabında paylaşılan videoların ve hikâye görsellerinin
herkese açık kopyalarını tutar. Buffer paylaşım için dosyaları buradan çeker.

- `videolar/` — Reels videoları (1080×1920)
- `hikaye/` — hikâye görselleri (1080×1920 JPEG) ve 9 saniyelik tanıtım hikâyeleri (`tz_*.mp4`)
- `takvim.json` — yayın takvimi: her gün 12:30 hikâye, 20:00 Reel (İstanbul saati)

## Takvim nasıl işler?

Buffer'ın ücretsiz planı aynı anda en fazla 10 planlı gönderi tutar (5 gün). Her akşam çalışan
zamanlanmış görev `takvim.json`'u okur, Buffer'da henüz planlanmamış ve zamanı gelmemiş
gönderileri tarih sırasıyla kuyruğa ekler ve kuyruğu 10'a tamamlar.

Bir gönderiyi değiştirmek için `takvim.json`'daki kaydı düzenlemek yeterli; henüz Buffer'a
eklenmemişse yeni hâli kullanılır. Buffer'a eklenmiş bir gönderi Buffer'dan düzenlenir.

mrcustanet.com · 0545 868 94 61
