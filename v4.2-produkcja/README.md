# zus-na-raty.pl: wersja z produkcji (Landing 4.2, 10.12.2026)

Ten folder to dokładna kopia tego, co działa dziś na https://zus-na-raty.pl (Vercel). Zdjęcie, miniatura i film są bez zmian względem `v4.1/` (hero.webp, poster.jpg, video.mp4), więc nie są tu powielone. Żeby wgrać folder jako całość, skopiuj je z `v4.1/`.

## Co różni się od v4.1

- `rar.html` przemianowany na `index.html` (strona pod samą domeną). Uwaga: noindex nadal jest włączony (linia 10).
- Formularz NIP prowadzi do generatora kancelarii: `https://szalanskikancelaria.pl/raty-zus/?nip=...` (parametry utm, ref, gclid i fbclid jadą dalej).
- Cena JDG 599 zł netto (736,77 zł brutto), także w regulaminie § 6. Popup Black Friday usunięty.
- `tracking.js`: GTM-5RW5FQSD z Consent Mode v2 i banerem zgody, Umami (bez cookies), Clarity po zgodzie analitycznej, zdarzenia `nip_submit`, `nip_invalid`, `nip_focus`, `nip_form_visible`, `scroll_50`, `scroll_90`, `cta_click`.
- `vercel.json`: czyste adresy i krótkie linki z UTM (`/a1`... `/b3`).

## Zmiany z 10.12.2026 (powód: 0 wpisanych NIP-ów z ok. 420 wejść z reklam Meta)

- Formularz NIP w pierwszym ekranie (na telefonie widoczny bez przewijania). Wcześniej był ok. 6 ekranów niżej.
- Przyciski „Zacznij” i „Rozłóż ZUS na raty” przewijają do formularza i ustawiają kursor w polu NIP.
- Mniejszy baner cookies na telefonie (przyciski obok siebie).
- Nowe zdarzenia w analityce, żeby widzieć, gdzie ludzie odpadają.

Diagnoza i plan: dostępne u Mateusza (raport z 09.12.2026).
