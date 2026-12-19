# Checklista technical SEO: uniwersalna, do każdego serwisu

Do audytu i poprawek dowolnej strony, w dowolnej branży i na dowolnym silniku (Astro, Hugo, WordPress, Next, Shopify…). Spisana z wdrożenia, które dało Lighthouse mobile 97 / 100 / 100 / 100 i 0 wewnętrznych przekierowań.

Jak używać: przejdź punkty po kolei. **Sprawdź** mówi, jak to zweryfikować, a **Branża** mówi, co zmienić pod konkretny typ biznesu.

---

## 0. Zanim cokolwiek zmienisz

- [ ] **Porównaj repo / CMS z wersją live.** Edycje w CMS albo ręczne poprawki na serwerze potrafią się rozjechać z kodem i jeden deploy je nadpisze.
- [ ] **Zrób crawl bazowy** (Screaming Frog / własny crawler) i zapisz wynik: statusy, przekierowania, title, H1, canonicale, hreflang. Po zmianach crawl jeszcze raz i porównaj.
- [ ] **Lighthouse mobile na 3–5 typowych szablonach** (home, kategoria / usługa, szczegół, kontakt) jako punkt odniesienia.

## 1. Ścieżki crawla i przekierowania

- [ ] **Jeden format URL-i (ze slashem na końcu albo bez) i wszystkie linki wewnętrzne kierujące prosto na docelowy URL.**
  Sprawdź: crawl, 0 wewnętrznych 3xx.
- [ ] **Każde przekierowanie w jednym skoku**, bez łańcuchów typu `/` → `/en` → `/en/` czy `http` → `https` → `www` → slash.
  Sprawdź: `curl -sIL https://domena/ | grep -iE '^(HTTP|location)'`.
- [ ] **Bez martwych linków w nawigacji, stopce i menu mobilnym** (sekcje, które nie istnieją, np. pusty blog).
- [ ] **Każdy cel w menu zwraca 200.**
- [ ] **Strona 404 z prawdziwym statusem 404** (nie 200, nie 301 na home), z `noindex`. Przy wielu językach osobna 404 dla każdego.
  Sprawdź: `curl -sI https://domena/nie-ma-takiej/` → `404`.
- [ ] **`robots.txt` niczego ważnego nie blokuje i ma linię `Sitemap:`.**
- [ ] **Sitemapa zawiera tylko indeksowalne URL-e ze statusem 200** (bez 404, przekierowań i `noindex`) i ma `lastmod`.

## 2. Sygnały indeksacji

- [ ] **Canonical na każdej stronie: absolutny i wskazujący na samą siebie** (chyba że celowo na inną). Brak canonicala na stronach `noindex`.
- [ ] **Kluczowa treść i nawigacja w HTML-u z serwera**, nie doklejane dopiero przez JS.
  Sprawdź: `curl -s URL | grep -c '<a '` oraz czy menu i H1 są w surowym HTML-u.
- [ ] **Staging i środowiska testowe nieindeksowalne:** `noindex, nofollow`, `robots.txt` z `Disallow: /`, za hasłem, bez analityki i bez panelu admina. Produkcja bez tych flag.
  Sprawdź po deployu na produkcję: brak `noindex` w `<head>`.

### Wielojęzyczność (jeśli dotyczy)

- [ ] **`<html lang>` i `og:locale` zgodne z językiem strony.**
- [ ] **hreflang dla każdej pary prawdziwych odpowiedników plus `x-default`.** Strona bez odpowiednika nie dostaje hreflang. Nigdy nie wskazuj wszystkiego na stronę główną.
  Sprawdź: hreflang zwrotny (A → B i B → A), każdy URL z hreflang zwraca 200 i ma canonical na siebie.
- [ ] **Przełącznik języka prowadzi do tej samej strony w drugim języku**, nie na stronę główną.
- [ ] **Strona główna przekierowuje na domyślny język jednym 301.**

## 3. Metadane i nagłówki

- [ ] **Unikalny `<title>` ≤ 60 znaków.** Pełna nazwa marki tylko wtedy, gdy się mieści, inaczej skrót albo bez niej.
- [ ] **Unikalny meta description na każdej stronie** (szablony list i szczegółów też).
- [ ] **Dokładnie jeden H1, zmapowany na frazę z researchu** (Ahrefs / Senuto / GSC). Logiczna kolejność H2–H3.
  Sprawdź: crawl → brakujące lub zduplikowane H1, duplikaty title/description.
- [ ] **Open Graph i Twitter card:** `og:title`, `og:description`, `og:url` = canonical, absolutny `og:image` (1200×630), `twitter:card=summary_large_image`.

## 4. Dane strukturalne (JSON-LD)

- [ ] **Encja firmy na każdej stronie:** rejestrowa nazwa, adres, telefon, NIP / Tax ID, `foundingDate`, `founder`, `description`, `knowsAbout`, `sameAs` (social, profil Google), `hasMap` (link do Google Business Profile).
- [ ] **`BreadcrumbList` na każdej podstronie poza główną.**
- [ ] **Oceny (`AggregateRating` / `Review`) tylko tam, gdzie opinie są widoczne na stronie**, liczone z prawdziwego źródła, nie wpisane na sztywno.
  Sprawdź: Rich Results Test i Schema Validator, 0 błędów.

**Branża: dobierz typ i dodatki.**

| Branża | Typ encji | Dodatkowo |
|---|---|---|
| Biuro podróży | `TravelAgency` | `TouristTrip` przy ofertach |
| Usługi lokalne (hydraulik, warsztat, salon) | `LocalBusiness` → podtyp (`Plumber`, `AutoRepair`, `BeautySalon`…) | `openingHoursSpecification`, `areaServed` |
| Kilka oddziałów | encja główna `Organization` + osobna `LocalBusiness` na stronie każdego oddziału | osobny GBP i NAP na oddział |
| Inżynieria / B2B / consulting | `ProfessionalService` lub `Organization` | `Service` na stronach usług, `areaServed` |
| E-commerce | `Organization` + `OnlineStore` | `Product` + `Offer` (cena, dostępność), `MerchantReturnPolicy`, `ShippingDetails` |
| Gastronomia / hotel | `Restaurant` / `Hotel` | `menu`, `servesCuisine` / `amenityFeature`, `priceRange` |
| Zdrowie / prawo / finanse (YMYL) | `MedicalClinic` / `LegalService` / `FinancialService` | `Person` dla specjalistów z kwalifikacjami |
| Blog / poradniki | | `Article` / `BlogPosting` z `author` (Person), `datePublished`, `dateModified` |
| FAQ | | `FAQPage` tylko gdy pytania są widoczne na stronie |

## 5. Wydajność / Core Web Vitals

- [ ] **GTM / GA / piksele ładowane po pierwszej interakcji albo po ~3,5 s**, zdarzenia sprzed tego momentu są kolejkowane.
- [ ] **Skrypty paneli i CMS (widget logowania, edytor) tylko tam, gdzie są potrzebne**, nie na każdej stronie publicznej.
- [ ] **Bez zbędnego frameworka JS dla statycznych elementów:** menu, header i formularz jako HTML z małymi skryptami.
- [ ] **Mały CSS (< ~15 KB) wstawiony inline**, reszta bez blokowania renderu.
- [ ] **Preload 1–2 głównych plików fontów, nieużywane grubości i podzbiory usunięte.**
- [ ] **Element LCP (zwykle hero): `loading="eager"`, `fetchpriority="high"`, responsywne `srcset`/`sizes`**, osobny kadr na telefon. Lazy-load tylko poniżej pierwszego ekranu.
- [ ] **Format obrazów: WebP, AVIF tylko jeśli realnie wychodzi mniejszy** (sprawdź na własnych zdjęciach).
- [ ] **Brak poziomego przewijania na telefonie.** Wąskie pola formularzy i tabele potrafią poszerzyć stronę o kilka px.
- [ ] **`<meta charset>` jako pierwszy element `<head>`.**
- [ ] **Cache przetwarzania obrazów poza katalogiem zależności**, żeby buildy w CI / na stagingu nie trwały minutami.
- [ ] **Cel w Lighthouse mobile: Performance ≥ 95; SEO, Accessibility i Best Practices = 100.** Potwierdź w CrUX / GSC po 28 dniach.

## 6. Analityka konwersji

- [ ] **Zdarzenie leada (`generate_lead`) na każdym kanale kontaktu:** telefon, e-mail, WhatsApp / komunikator, wysłany formularz. Parametr `method` mówi, który kanał.
- [ ] **`form_start` przy pierwszym polu formularza**, żeby było widać porzucenia.
- [ ] **`page_view` wysyłany ręcznie przy nawigacji bez przeładowania** (SPA / view transitions), bo wbudowany page view w GTM łapie tylko pierwsze wejście.
- [ ] **E-commerce:** `view_item`, `add_to_cart`, `begin_checkout`, `purchase` z wartością.

## 7. Zaufanie (E-E-A-T) i lokalność

- [ ] **„O nas” z ludźmi (imię, rola, zdjęcie, profile) i danymi rejestrowymi firmy** (nazwa, NIP, rok założenia, adres).
- [ ] **Mapa biura i link do Google Business Profile.** NAP (nazwa, adres, telefon) identyczny na stronie, w GBP i w schema.
- [ ] **Prawdziwe opinie** (Google / branżowe portale) z linkami „zobacz” i „napisz opinię”.
- [ ] **Polityka prywatności w każdym języku, podlinkowana z formularzy i stopki.** Zgody cookies, jeśli jest analityka.
- [ ] **W tekstach sprzedażowych tylko twierdzenia, które da się udowodnić** (licencje, certyfikaty, liczby). Bez dowodu wylatują.

## 8. Formularze

- [ ] **Antyspam bez CAPTCHY dla ludzi:** pole-pułapka (honeypot), które kod faktycznie sprawdza, minimalny czas wypełnienia (~4 s), limit na sesję i filtr losowych ciągów. Bot dostaje ekran sukcesu, ale nic nie wysyłamy.
- [ ] **Jeśli formularz wysyła przez zewnętrzne API z publicznym kluczem** (EmailJS itp.): CAPTCHA po stronie usługi i lista dozwolonych domen.
- [ ] **Fallback bez JS:** formularz wysyła się przez POST, a nie przez parametry w URL.

## 9. Proces wdrożenia

- [ ] **Staging za hasłem, z osobnej gałęzi, z tymi samymi regułami przekierowań i 404 co produkcja.**
- [ ] **Smoke test po każdym deployu:** 301 dla `/`, 200 dla kluczowych stron, 404 dla nieistniejącej, 200 dla `robots.txt` i sitemapy, brak `noindex` na produkcji.
- [ ] **Po wdrożeniu:** ponowny crawl (porównaj z bazowym), sitemapa wysłana w GSC, inspekcja 3–5 kluczowych URL-i w GSC.
