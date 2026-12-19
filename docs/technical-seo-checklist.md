# Checklista technical SEO

Spisana ze zmian, które Sławek (dim77) wdrożył 16.11.2026 na bluestarfishtravel.com: 15 commitów `c2cb84d`…`dc1a468` w `kravtschick/bluestarfish-decap`. Ich autorem jest „Claude”, a committerem dim77. Każdy punkt jest sformułowany ogólnie, tak żeby dało się go przyłożyć do każdego serwisu (Astro, Hugo, cokolwiek). W nawiasie podany jest commit, w którym zrobiono to na Blue Starfish.

Przy każdym audycie: **[ ]** = do sprawdzenia, **Sprawdź** = jak to zweryfikować.

---

## 1. Ścieżki crawla i przekierowania

- [ ] **Jeden format URL-i (trailing slash) i linki wewnętrzne kierujące prosto na docelowy URL.** Żaden link wewnętrzny nie może kończyć się przekierowaniem 301. (`e8d6bb0`: `trailingSlash: "always"`, żeby dev odrzucał link bez slasha)
  Sprawdź: crawl (Screaming Frog / własny scraper) → 0 wewnętrznych 3xx.
- [ ] **Strona główna przekierowuje na wersję językową w jednym skoku**, a cel ma już slash. Nie może być łańcucha `/` → `/en` → `/en/`. (`e8d6bb0`, `public/_redirects`)
  Sprawdź: `curl -sIL https://domena/ | grep -i -E '^(HTTP|location)'`, ma być dokładnie jeden 301.
- [ ] **Usunięte martwe linki w nawigacji, stopce i menu mobilnym** (np. do bloga, którego nie ma). (`e8d6bb0`)
- [ ] **Każdy cel w menu istnieje.** Edycje w CMS potrafią podmienić stronę albo skierować nawigację na nieistniejący slug. Porównaj repo z wersją live, zanim cokolwiek wdrożysz. (`c2cb84d`: EN „Types of Trips” wskazywał na `/en/meeting-room` bez strony)
- [ ] **404 w języku strony i z prawdziwym statusem 404**, z `noindex`. (`e8d6bb0`: `/pl/*` → `/pl/404/`, reszta → `/en/404/`)
  Sprawdź: `curl -sI https://domena/pl/nie-ma/` → `404`, a nie `200` czy `301`.
- [ ] **`robots.txt` z linią `Sitemap:`, a sitemapa bez stron 404**, z `lastmod`. (`e8d6bb0`, `astro.config.mjs`)

## 2. Sygnały indeksacji i języka

- [ ] **Canonical na każdej stronie: absolutny i wskazujący na samą siebie.** Brak canonicala na stronach `noindex`. (`e8d6bb0`, `Layout.astro`)
- [ ] **hreflang dla każdej pary stron w różnych językach plus `x-default`.** Parowane są prawdziwe odpowiedniki (np. kraj ↔ kraj), a nie „wszystko na home”. Strona bez odpowiednika nie dostaje hreflang. (`e8d6bb0`, `src/i18n/alternates.ts`)
  Sprawdź: hreflang zwrotny, czyli PL wskazuje EN i EN wskazuje PL. Każdy URL z hreflang zwraca 200 i ma canonical na siebie.
- [ ] **Przełącznik języka prowadzi do tej samej strony** w drugim języku, nie na stronę główną. (`e8d6bb0`)
- [ ] **`<html lang>` zgodny z językiem strony**, `og:locale` też. (`e8d6bb0`)
- [ ] **Menu i przełącznik języka są w HTML-u z serwera**, a nie renderowane dopiero przez JS (React itp.). (`e8d6bb0`, `5d9ca2f`)
  Sprawdź: `curl -s URL | grep '<nav'`, linki muszą być w surowym HTML-u.
- [ ] **Staging nieindeksowalny:** `noindex, nofollow`, `robots.txt` z `Disallow: /`, bez `/admin`, bez GA/GTM i najlepiej za hasłem. Produkcja bez zmian. (`d89821e`)

## 3. Metadane i nagłówki

- [ ] **Unikalny `<title>` ≤ 60 znaków.** Pełna nazwa marki tylko wtedy, gdy się mieści, inaczej skrót. (`e8d6bb0`, `Layout.astro`)
- [ ] **Unikalny meta description na każdej stronie.** (`e8d6bb0`)
- [ ] **Jeden prawdziwy H1 na stronę, zmapowany na frazę z researchu** (Ahrefs). Poprawna kolejność nagłówków. (`e8d6bb0`, `dbe2721`)
  Sprawdź: crawl → brakujące lub zduplikowane H1, duplikaty title/description.
- [ ] **Open Graph i Twitter card:** `og:title`, `og:description`, `og:url` = canonical, absolutny `og:image`, `twitter:card=summary_large_image`. (`e8d6bb0`)

## 4. Dane strukturalne (JSON-LD)

- [ ] **Organizacja / LocalBusiness** (tu `TravelAgency`) z rejestrową nazwą firmy, adresem, `taxID`, `foundingDate`, `founder`, `description`, `knowsAbout`, `sameAs` (social, profil Google) i `hasMap` (link do Google Business Profile). (`7dea902`, `5d9ca2f`, `dbe2721`)
- [ ] **`BreadcrumbList` na każdej podstronie poza główną.** (`e8d6bb0`)
- [ ] **`AggregateRating` / `Review` tylko na stronie z opiniami**, liczone z prawdziwego źródła (eksport Google), a nie wpisane na sztywno. Na pozostałych stronach ich nie ma. (`f0984b6`)
  Sprawdź: Rich Results Test, 0 błędów; liczba opinii zgadza się ze źródłem.

## 5. Wydajność / Core Web Vitals

- [ ] **GTM/GA ładowane dopiero po pierwszej interakcji albo po ~3,5 s**, zdarzenia sprzed tego momentu są kolejkowane. (`5d9ca2f`, `80452f0`)
- [ ] **Widget logowania do CMS (Netlify Identity / Decap) ładowany tylko przy linku z zaproszeniem lub resetem hasła**, a nie na każdej stronie. (`5d9ca2f`)
- [ ] **Bez zbędnego frameworka JS:** header, menu i formularz jako zwykły HTML z małymi skryptami. Tu usunięto Reacta, strony ważą 4–16 KB JS. (`5d9ca2f`)
- [ ] **Mały CSS wstawiony inline.** (`5d9ca2f`)
- [ ] **Preload 1–2 głównych plików fontów, nieużywane grubości usunięte.** (`5d9ca2f`)
- [ ] **Hero (element LCP): `loading="eager"`, `fetchpriority="high"`, responsywne `widths`/`sizes` i osobny kadr na telefon.** WebP; AVIF tylko wtedy, gdy realnie wychodzi mniejszy (tu nie wychodził). (`e8d6bb0`, `5d9ca2f`, `85e9e0d`)
- [ ] **Brak poziomego przewijania na telefonie.** Tu pola formularza poszerzały stronę o 8 px, co psuło view transitions. (`5d9ca2f`)
- [ ] **`<meta charset>` jako pierwszy element w `<head>`.** (`5d9ca2f`)
- [ ] **Cache przetworzonych obrazów poza `node_modules`**, żeby przebudowy (CI/staging) trwały sekundy, a nie minuty. (`5d9ca2f`)
- [ ] **Cel w Lighthouse mobile: Performance ≥ 95, a SEO, A11y i Best Practices = 100.** Na Blue Starfish wyszło 97/100/100/100, LCP 2,6 s. (`85e9e0d`)

## 6. Analityka konwersji

- [ ] **`generate_lead` na kliknięcia WhatsApp, e-mail i telefon oraz na wysłany formularz**, z parametrem `method`. (`e8d6bb0`, `24cff33`)
- [ ] **`form_start` przy pierwszym polu formularza.** (`24cff33`)
- [ ] **`page_view` wysyłany przy nawigacji bez przeładowania** (view transitions / SPA), bo wbudowany page view w GTM łapie tylko pierwsze wejście. (`80452f0`)

## 7. Zaufanie (E-E-A-T) i lokalność

- [ ] **Strona „O nas” z założycielami, ich bio i profilami, z danymi rejestrowymi firmy** (nazwa, NIP/Tax ID, rok założenia), **mapą biura i linkiem do profilu Google.** (`7dea902`, `85e9e0d`)
- [ ] **Strona opinii z prawdziwymi recenzjami Google** i linkami „przeczytaj” / „napisz opinię”. (`f0984b6`)
- [ ] **Polityka prywatności w każdym języku, podlinkowana z formularza i stopki.** (`24cff33`)
- [ ] **W tekstach sprzedażowych tylko twierdzenia, które da się udowodnić.** Np. „licencjonowany” wyleciało, dopóki numer licencji nie jest potwierdzony. (`85e9e0d`)

## 8. Proces wdrożenia

- [ ] **Staging za hasłem, budowany z osobnej gałęzi, z tymi samymi regułami przekierowań i 404 co produkcja.** (`d89821e`)
- [ ] **Smoke test po każdym deployu**: status 301 dla `/` i `/en`, 200 dla kluczowych stron, 404 dla nieistniejącej, 200 dla `robots.txt`. (`d89821e`, `deploy.sh`)
- [ ] **Przed wdrożeniem porównać repo z wersją live**, żeby nie nadpisać czegoś, co było zmienione tylko w CMS. (`c2cb84d`)
