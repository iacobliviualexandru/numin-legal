# Numin - politica de confidențialitate

Paginile publice ale politicii aplicației Numin. Sursa lor e în repo-ul aplicației, `docs/politica/`; aici doar se publică prin GitHub Pages.

## Publicare

GitHub Pages publică automat rădăcina ramurii `main` (mecanism legacy, HTTPS).
Un PR sau un push pe altă ramură nu publică politica. Integrarea în `main` este pasul de publicare
și se face numai după aprobarea explicită a editorului.

T-128 (10 decembrie 2026) pregătește alinierea RO/EN/ES cu codul integrat în Numin `cfbd0e7`.
Textele trebuie să fie identice cu sursa aplicației. Data din HTML este data reviziei; acest branch
nu dovedește o publicare, validarea conturilor furnizorilor sau îndeplinirea condițiilor de lansare.
T-122/T-124 au verificări deschise, iar T-125 este doar propus. Nu presupune că inițializarea RevenueCat
pe Free a fost eliminată. Reconfirmă și modificările aplicației intervenite între audit și publicare.

Păstrează `index.html`, `stil.css` și rutele `ro/`, `en/`, `es/` existente.
După integrarea autorizată, urmărește build-ul Pages și verifică HTTP 200, conținutul din commit,
data reviziei, navigarea limbilor și CSS-ul la URL-ul rădăcină și în fiecare limbă.
