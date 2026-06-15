# descx.art

Çok dilli (TR / EN / HI), çok oyunculu matematik fonksiyonu çizme ve tahmin oyunu.
Bir oyuncu ("ressam") gizli bir kelimeyi matematiksel grafiklerle (fonksiyonlar,
eşitsizlikler) çizer, diğerleri kelimeyi tahmin etmeye çalışır.

## Modlar

- **Çok oyunculu (`/index.html` → `/game.html`)** — Socket.IO ile gerçek zamanlı
  odalar. 2 oyuncu olunca tur otomatik başlar; sırayla herkes ressam olur.
- **Yapboz (`/puzzle.html`)** — Tek kişilik. Hedef şekli, formül parçalarını
  birleştirerek yeniden üretmeye çalışırsın; benzerlik yüzdesiyle puanlanırsın.

## Çalıştırma

```bash
npm install
npm start
```

Sunucu varsayılan olarak `http://localhost:3000` adresinde çalışır
(`PORT` ortam değişkeniyle değiştirilebilir).

## Mimari

- **`server.js`** — Express + Socket.IO. Bellek içi oda yönetimi, durum makinesi
  (LOBBY → ROUND → INTERMISSION → GAME_OVER), grace-reconnect penceresi.
  Kalıcılık yoktur; sunucu yeniden başlarsa odalar sıfırlanır.
- **`public/engine.js`** — `GraphEngine`: canvas üzerinde explicit/implicit
  grafik çizimi (mathjs ile derleme).
- **`public/i18n.js`** — Paylaşılan TR/EN/HI çeviri katmanı.
- **`public/index.html` / `game.html` / `puzzle.html`** — İstemci arayüzleri.

## Lisans

Tüm hakları saklıdır. Bkz. [LICENSE](LICENSE).
