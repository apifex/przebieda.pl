# przebieda.pl

Statyczna strona (GitHub Pages): wizytówka i polityka prywatności aplikacji Google „homeserver-poczta”
(projekt opisany w prywatnym repo apifex/home-server, docs/asystent-poczty.md). Czysty HTML i CSS, bez budowania.

- `index.html`: wizytówka PL, `en/index.html`: wersja angielska (przy zmianach treści aktualizować obie), `prywatnosc/index.html`: polityka prywatności (adres wpisany w Google Cloud, nie zmieniać).
- `style.css`: wspólny styl, jasny i ciemny motyw według systemu.
- `fonty/`: Noto Serif i Noto Serif Display (OFL, podzbiór łacina + polskie znaki), hostowane lokalnie, bez CDN.
- `CNAME`: domena przebieda.pl, nie usuwać.
- SEO: `robots.txt`, `sitemap.xml`, canonical + hreflang, Open Graph (`og.png`, 1200×630), JSON-LD `Person`. `404.html`: strona błędu.
