# Mağaza önizleme ve tanıtım videoları

Uygulama kodunun dışında ayrı video projesi (yasin 2026-12-04, sandık'taki
`store_listing/preview_video/` düzeni). Remotion ve ffmpeg-static yalnız burada;
uygulamanın bağımlılıklarına eklenmez. `store_listing/**` TestFlight derlemesi tetiklemez.

```bash
cd store_listing/preview_video
npm ci                                   # remotion, @remotion/cli, ffmpeg-static
export PATH="$(npm run -s ffmpeg-path):$PATH"   # Hyperframes tam ffmpeg ister; Remotion'unki yetmez
npx remotion studio                      # Remotion kompozisyonu (src/ eklenince)
npx hyperframes check && npx hyperframes render   # brag/Hyperframes kompozisyonu
```

- Hangi iş hangi skill'e gider: kök `CLAUDE.md` → "Video ve görsel üretimi".
- Görsel kimlik uygulamanın kendisinden gelir; skill paletleri alınmaz.
- HeyGen'e gerçek kullanıcı verisi, hesap ekranı ya da ham kayıt gönderilmez.
- Türkçe seslendirme: sandikapp `store_listing/preview_video/scripts/seslendir_ema.py`
  (EMA Lightning, yerel GPU) gerekirse buraya `scripts/` altına uyarlanır; henüz kurulmadı.
- Üretilenler (`out/`, `public/shots/`) repoya girmez.
