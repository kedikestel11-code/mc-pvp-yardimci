# AGENTS.md

Bu repo için geliştirme kuralları:

- **Dil & İletişim**: Açıklamalar kısa ve Türkçe.
- **Yapı**: Tek dosyalık `index.html` (dış kütüphane, CDN veya backend yok).
- **Veri**: Mevcut sekmelerin hesap mantığını ve `localStorage` anahtarlarını bozmadan geliştir.
- **Çoklu Dil (i18n)**: Yeni arayüzler ve güncellemeler TR + EN sözlük yapısında olsun (`data-i18n` ve JS içi `t()` yardımcısı). İlk girişte öncelik sırası: `localStorage` kaydı -> `navigator.languages` / `navigator.language` -> desteklenmiyorsa varsayılan `"en"`. `document.documentElement.lang` ve `<title>` ilk çizimden önce güncellensin. Üstte sade bir TR/EN seçici olsun; kullanıcı elle seçtiğinde `localStorage`'a kaydedilsin.
- **Tema & Hareket**: `360px-1280px` uyumlu Koyu/Açık tema. Kayıtlı tema yoksa cihaz temasını (`prefers-color-scheme`) oku. Tema değişiminde GPU dostu animasyon kullan: güneş/ay ikonunda `transform` + `opacity` (`200ms`) ve destekleyen tarayıcılarda `document.startViewTransition` ile sade `opacity` geçişi. Ağır `blur`, `glow`, `bounce`, `parallax` veya açıkça istenmeyen animasyonlar ekleme. `@media (prefers-reduced-motion: reduce)` içinde tüm geçişleri ve `view-transition` animasyonlarını kapat.
