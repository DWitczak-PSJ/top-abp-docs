# TOP ERP v2: dokumentacja

Dokumentacja projektów TOP-Ubezpieczenia ERP v2, budowana w [Docusaurus](https://docusaurus.io/).

## Struktura

```
docs/
  intro.md                  strona startowa
  backend/                  backend (top-abp-backend-2.0)
    policies/               moduł Polisy
      index.md              przegląd, słownik, cykl życia, zasady API
      form.md … timeline.md przewodnik dla frontendu, strona na temat
      reference.md          uprawnienia i kody błędów
      decisions.md          decyzje biznesowe i ich realizacja
  insurer-gateway/          Insurer Gateway (usługa integracji z TU)
```

Nowy moduł backendu: folder `docs/backend/<moduł>/` z `_category_.json`, `index.md` (przegląd) i stronami tematycznymi, oraz link w `docs/intro.md`. Kolejność w sidebarze ustala `sidebar_position` we frontmatterze.

Pliki `.md` są parsowane jako CommonMark (`markdown.format: 'detect'`), więc `{...}` i `<...>` w tekście nie wymagają escapowania. Komponenty React są dostępne tylko w plikach `.mdx`. Diagramy: bloki ` ```mermaid `.

## Wyszukiwarka

Lokalna wyszukiwarka pełnotekstowa ([@easyops-cn/docusaurus-search-local](https://github.com/easyops-cn/docusaurus-search-local)), bez zewnętrznych usług. Indeks budowany jest przy `npm run build` z polskim trimmerem, stemmerem i stop-words (`language: ['pl']`). Polskie etykiety UI wyszukiwarki są w `i18n/pl/code.json`.

- Skrót: `Ctrl+K`. Pełne wyniki: `/search?q=...`.
- Wyszukiwarka **nie działa w `npm start`**, tylko po `npm run build` + `npm run serve`.
- Kody błędów z kropką (np. `Policies.AnnexInvalid`) są jednym słowem w indeksie: szukaj od początku kodu (`Policies.Annex`), nie od jego środka.

## Uruchomienie

```bash
npm install
npm start
```

## Build

```bash
npm run build
npm run serve
```

Wynik trafia do `build/`.
