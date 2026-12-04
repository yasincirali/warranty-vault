# YAPMAN GEREKENLER — Rafım

Yalnız yasin'in yapabileceği adımlar. Sıra önemlidir.

## TestFlight'a ilk build için (hepsi gerekli)

1. **GitHub deposu**: `yasincirali/warranty-vault` (private, **boş** — README/
   .gitignore/lisans ekleme) oluştur. Claude GitHub App'e erişim ver:
   https://github.com/apps/claude/installations/select_target → `yasincirali` →
   *Only select repositories* → `warranty-vault`. Sonra Claude Projects ›
   Project settings › Resources'a ekle. Yerel depo hazır; depo açılınca push edilir.
2. **Apple Developer › Identifiers**: `com.sandik.warrantyvault` App ID
   (capability yok).
3. **App Store Connect › Apps › +**: ad **"Rafım: Garanti Belgelerim"** (telefonda "Rafım").
   "Garanti Kasası" bırakıldı (yasin 2026-10-15): Garanti BBVA'yı çağrıştırıyordu. Global ad
   **Coverline** (yasin 2026-10-23): App Information'da **English (U.S.)** (ve diğer İngilizce
   dilleri) ekle, adı **"Coverline: Warranty & Rights"** yaz; Türkçe ad aynen kalır. ✅ 23 Ekim yapıldı.
   Telefondaki ad dile göre değişir (Türkçe Rafım, diğerleri Coverline). Bundle id değişmez. Bundle id yukarıdaki,
   SKU `warrantyvault`, birincil dil Türkçe, kategori **Utilities** (ikincil
   Productivity). TestFlight › Test Information'ı doldur.
4. **GitHub secrets**: piggy-crew'e bu akşam girdiğin 9 değerin **aynısı**
   (yeni MATCH_PASSWORD, App Manager Team Key ile `ASC_*`, fine-grained PAT'li
   `MATCH_GIT_BASIC_AUTH`): `APPLE_ID`, `APPLE_TEAM_ID`, `ITC_TEAM_ID`, `ASC_KEY_ID`,
   `ASC_ISSUER_ID`, `ASC_KEY_CONTENT`, `MATCH_GIT_URL`, `MATCH_GIT_BASIC_AUTH`,
   `MATCH_PASSWORD`. Matchfile Harçlıklarım'ın `harcliklarim` bölmesini kullanır;
   sandık'ın parolası gerekmez, yeni sertifika üretilmez. PAT yalnız sertifika
   reposuna erişiyorsa yeterli. MATCH_PASSWORD'ü kaydetmediysen söyle: o zaman
   bu depo için ayrı bölme + yeni parola kurarım (bir sertifika daha harcar).
5. **Actions › "iOS — Setup Match (one-time)"** çalıştır: yeni bundle id'nin profilini
   sandık'ın match deposuna yazar (sertifika ortak, yalnız profil eklenir).
6. `main`'e ilk push/birleşme → "iOS — TestFlight" build'i yükler. TestFlight'ta
   dahili gruba kendini ekle.

Supabase ilk TF build'i için **gerekmez**: uygulama yerel-öncelikli, sunucusuz çalışır.

## HeyGen MCP girişi (2026-12-04)
- Bu repoda Claude Code açıkken `/mcp` → heygen → giriş yap (OAuth, token yerelde kalır). Yalnız avatar/ses işi için gerekir; HeyGen'e gerçek kullanıcı verisi gönderilmez.
