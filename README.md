**[Kaldrix.pl](https://kaldrix.pl/)** · [English](https://kaldrix.pl/en.html) — construction cost estimating and 3D house modelling software for small building companies.

# Kaldrix 3D Construction & Cost Estimation: plugin for Claude

[Polski](#plugin-kaldrix-dla-claude-pl) · [Other AI tools](https://github.com/soft-yoo/kaldrix-mcp-plugins#readme)

**Want to check the price of a roof?** Connect Claude to the estimate in Kaldrix. Start with the server address. A plugin is optional.

<a name="get-started"></a>

## Connectors for Claude

1. [Check that your company has enabled the MCP server](#before-you-start).
2. Choose how you use Claude.
   - **[Claude on the web, Desktop or Cowork](https://github.com/soft-yoo/kaldrix-mcp-plugins#claudeai-claude-desktop-and-cowork)** · Add a custom connector with the address below. You can skip the ZIP file. Your organization may need to enable the connector first.
   - **[Claude Code](https://github.com/soft-yoo/kaldrix-mcp-plugins#claude-code-terminal)** · Connect by address or install the plugin for step-by-step guidance. For this repository, use `soft-yoo/kaldrix-claude-plugin` as the GitHub source in the [Claude Code marketplace guide](https://code.claude.com/docs/en/discover-plugins).
3. Sign in to Kaldrix from Claude. Choose your company and allow read access.

```text
https://api.kaldrix.pl/mcp
```

**Try it.** Replace Oak House with your project name.

> How much does the roof cost in the Oak House estimate? Tell me which estimate you used. Don’t change anything.

If you don’t see the estimate, check the project, company and your access to prices. [Check the connection](#before-you-start) · [Update the plugin](https://code.claude.com/docs/en/discover-plugins)

Use the same address for building scripts, estimates and other tasks. Claude initially sees up to 11 tools.
It can look up other tools as needed, within your permissions. For model changes, review the KBS preview before approving the save.
Try “Preview metal sheet roofing and snow guards on the existing roof in one KBS plan. Keep the slopes. Do not save.”

Before approving sharing, check who will get access and whether Claude will also send an email. Creating a client portal link alone sends no email.

We’re working on an official directory listing. If automatic updates are off, refresh the marketplace and update the plugin when a new version is available.

## What you can do

- **Quote a house in a few steps.** Describe the building (size, storeys, walls, roof,
  foundations). Kaldrix creates the model and a draft cost estimate from your price list.
- **Model in 2D and 3D.** Walls, rooms, doors and windows, roofs and roof framing,
  structures and installations. Kaldrix checks the model after every change.
- **Review estimates before you share them.** Check totals, VAT, markups, warnings,
  service recipes and price lists.
- **Run the project.** Offers and client remarks, contracts and annexes, the schedule,
  the site log, acceptance and handover.
- **Keep the office in order.** Customers, tasks, documents and received invoices.

Kaldrix validates and saves every change. Deleting data, sending documents to a client
and replacing prices need your explicit confirmation. Claude works within your company permissions
and the access you grant when you connect.

## When is a connection enough?

- **MCP server · Start here.** Ask Claude about an amount or a date in your project.
- **Claude Code plugin · Optional.** Install it later to help with tasks that take several steps. Try “Break down the roof cost into materials and labour. Flag missing prices.” The plugin gives Claude instructions for checking the estimate. It grants no extra access.
- **Kaldrix agents · In testing.** In the future you’ll be able to ask for a roofing quote directly in Kaldrix. For now, ask in Claude.

<a name="what-the-terms-mean"></a>

<details>
<summary>What the terms mean</summary>

**MCP** is how Claude communicates with Kaldrix. A **connector** saves the connection in Claude. Each **tool** handles one action, such as listing the estimates for a project.

A **skill** is a set of instructions for a task. The plugin includes the connection settings and five skills for reviewing projects, checking estimates, pricing services, managing construction work and modelling buildings.

</details>

## Try asking

- "Find my project Kowalski house and tell me what should happen next."
- "Prepare a quote for a 10 by 8 metre single-storey masonry house with strip footings and a gable roof."
- "Check the cost estimate for Kowalski house and explain the warnings before I send it."
- "Prepare a draft contract from the accepted offer. Do not send it."
- "Record this supplier invoice and keep the attached PDF."

## Before you start

Open [**Tools → MCP server**](https://app.kaldrix.pl/settings/mcp) or **Company settings → MCP server**. Under **Connection**, check that your company has enabled AI connections. Choose **Manual MCP connection** to connect by address or **Claude Code** for plugin instructions.

Open **MCP clients** to manage or disconnect your tools. Use **Live** to follow current activity and **History** to review past operations. If you have access to billing and usage, check your daily limit under **Usage**.

**Older versions of Kaldrix** used **Agents → Add an agent → Connectors**.

Sign in to Kaldrix in your browser and choose the right company. The package contains no company data or passwords. What Claude can do depends on your company's plan, your access and the permissions you grant.

## Where your data goes

- **Kaldrix MCP server** (`https://api.kaldrix.pl/mcp`): every read and change of your
  Kaldrix data, for example projects, cost estimates, customers (names, emails, addresses),
  invoices and contracts. Data you save stays in your company account until you delete it
  or delete the account.
- **Kaldrix file storage** (`https://s3.waw.io.cloud.ovh.net`, OVH, Warsaw): large files you
  ask Claude to upload (documents, textures, 3D models) are sent with HTTP PUT to a one-time
  upload address that the Kaldrix server returns. Small files go through the MCP server.
- Sign-in uses OAuth in Claude. The plugin sends no other data and stores no passwords or tokens.

Privacy policy: [kaldrix.pl/app-privacy-en.html](https://kaldrix.pl/app-privacy-en.html).

This repository is generated from the Kaldrix sources; changes made here are overwritten.

Help: [kaldrix.pl/integrations.html](https://kaldrix.pl/integrations.html) ·
[Privacy](https://kaldrix.pl/app-privacy-en.html) · [Terms](https://kaldrix.pl/app-terms-en.html)

---

# Plugin Kaldrix dla Claude (PL)

**Ile kosztuje dach?** Jeśli masz kosztorys w [Kaldrix](https://kaldrix.pl/), możesz o to zapytać Claude. Na początek wystarczy adres serwera. Wtyczkę możesz dodać później.

## Konektory dla Claude

1. [Sprawdź, czy firma włączyła serwer MCP](#zanim-zaczniesz).
2. Wybierz swój program.
   - **[Claude w przeglądarce, Desktop lub Cowork](https://github.com/soft-yoo/kaldrix-mcp-plugins#claudeai-claude-desktop-i-cowork)** · Dodaj własny konektor i wklej poniższy adres. Nie potrzebujesz pliku ZIP. W firmie może być potrzebna zgoda administratora.
   - **[Claude Code](https://github.com/soft-yoo/kaldrix-mcp-plugins#instalacja-w-claude-code)** · Połącz się przez adres lub dodaj wtyczkę z gotowymi instrukcjami. Jeśli instalujesz ją z tej strony, w [katalogu Claude Code](https://code.claude.com/docs/en/discover-plugins) podaj jako źródło `soft-yoo/kaldrix-claude-plugin`.
3. Rozpocznij logowanie do Kaldrix w Claude. Wybierz firmę i zezwól na odczyt danych.

```text
https://api.kaldrix.pl/mcp
```

**Sprawdź połączenie.** Zamiast „Dom przy Dębowej” wpisz nazwę swojego projektu.

> Ile kosztuje dach w projekcie Dom przy Dębowej? Podaj też nazwę kosztorysu, z którego bierzesz kwotę. Niczego nie zmieniaj.

Jeśli Claude nie widzi kosztorysu, sprawdź nazwę projektu, wybraną firmę i dostęp do cen. [Jak sprawdzić połączenie](#zanim-zaczniesz) · [Jak zaktualizować wtyczkę](https://code.claude.com/docs/en/discover-plugins)

Ten sam adres służy do pracy ze skryptami budowlanymi, kosztorysami i innymi zadaniami. Na początku Claude widzi
do 11 narzędzi. W razie potrzeby wyszukuje kolejne w ramach Twoich uprawnień. Przed zapisem zmian w modelu sprawdź podgląd planu KBS.
Wypróbuj „Pokaż w KBS pokrycie z blachy i płotki śniegowe na istniejącym dachu. Zachowaj połacie. Nic nie zapisuj.”

Przed zatwierdzeniem udostępnienia sprawdź, kto uzyska dostęp i czy Claude wyśle też e-mail. Samo utworzenie linku do portalu inwestora nie wysyła wiadomości.

Pracujemy nad dodaniem Kaldrix do oficjalnego katalogu. Jeśli automatyczne aktualizacje są wyłączone, po ukazaniu się nowej wersji odśwież katalog i zaktualizuj wtyczkę.

## Co możesz zrobić

- Wyceń dom na podstawie wymiarów, liczby kondygnacji, rodzaju ścian, dachu i fundamentów.
- Przejrzyj model budynku w 2D i 3D. Sprawdź np. okna, drzwi i więźbę dachową.
- Sprawdź sumy, VAT, narzuty i ostrzeżenia w kosztorysie przed wysłaniem oferty.
- Sprawdź terminy robót, uwagi klienta, umowy i odbiory.
- Odszukaj dane klienta, dokumenty lub faktury kosztowe.

Kaldrix sprawdza i zapisuje każdą zmianę. Usunięcie danych, wysłanie dokumentu do klienta
i zastąpienie cen wymagają Twojego wyraźnego potwierdzenia. Claude może działać w zakresie
Twoich uprawnień w firmie i zgody udzielonej przy połączeniu.

## Zanim zaczniesz

Wybierz [**Narzędzia → Serwer MCP**](https://app.kaldrix.pl/settings/mcp) lub **Ustawienia firmy → Serwer MCP**. W zakładce **Połączenie** sprawdź, czy firma zezwala na połączenia AI. Wybierz **Ręczne połączenie MCP**, aby połączyć się przez adres, lub **Claude Code**, aby zobaczyć instrukcję instalacji wtyczki.

W zakładce **Klienci MCP** możesz sprawdzić i odłączyć swoje narzędzia. Zakładka **Na żywo** pokazuje bieżące działania, a **Historia** wcześniejsze operacje. Jeśli masz dostęp do rozliczeń i użycia, **Użycie** pokaże Ci dzienny limit.

**W starszych wersjach Kaldrix** wybierz **Agenci → Dodaj agenta → Konektory**.

## Kiedy wystarczy samo połączenie?

- **Serwer MCP · Na początek.** Zapytaj Claude o kwotę lub termin w swoim projekcie.
- **Wtyczka do Claude Code · Opcjonalnie.** Możesz ją doinstalować później. Poproś „Rozpisz koszt dachu na materiały i robociznę. Wskaż pozycje bez ceny”. Wtyczka podpowiada Claude, jak sprawdzić kosztorys krok po kroku. Nie zwiększa jego uprawnień.
- **Agenci w Kaldrix · W testach.** W przyszłości zlecisz przygotowanie oferty na dach bezpośrednio w Kaldrix. Na razie wpisuj polecenia w Claude.

<a name="co-oznaczają-te-nazwy"></a>

<details>
<summary>Co oznaczają te nazwy?</summary>

**MCP** to sposób, w jaki Claude porozumiewa się z Kaldrix. **Konektor** to połączenie zapisane w Claude. Każde **narzędzie** służy do jednej czynności, np. wyświetlenia kosztorysów projektu.

**Skill** to instrukcja wykonania zadania. **Wtyczka** (plugin) zawiera ustawienia połączenia i pięć takich instrukcji. Pomagają sprawdzić stan projektu, przejrzeć kosztorys, wycenić usługi, prowadzić budowę i tworzyć model budynku.

</details>

## Przykładowe polecenia

- „Znajdź projekt Dom Kowalskich i powiedz, co trzeba teraz zrobić.”
- „Przygotuj wycenę parterowego domu murowanego 10 na 8 m z ławami i dachem dwuspadowym.”
- „Sprawdź kosztorys Domu Kowalskich i wyjaśnij ostrzeżenia, zanim go wyślę.”
- „Przygotuj projekt umowy z zaakceptowanej oferty. Nie wysyłaj jej.”
- „Zapisz tę fakturę od dostawcy i zachowaj załączony PDF.”

Zaloguj się do Kaldrix w przeglądarce i wybierz właściwą firmę. Paczka nie zawiera danych firmy ani haseł. Dostępne czynności zależą od planu firmy, Twoich uprawnień i udzielonej zgody.

## Dokąd trafiają dane

Claude odczytuje i zmienia dane za pośrednictwem serwera MCP Kaldrix
(`https://api.kaldrix.pl/mcp`). Duże pliki (dokumenty, tekstury, modele 3D) Claude wysyła
metodą PUT na jednorazowy adres magazynu plików Kaldrix w OVH (`https://s3.waw.io.cloud.ovh.net`),
który zwraca serwer Kaldrix. Zapisane dane zostają na koncie firmy, dopóki ich nie usuniesz.

## Publisher

Soft-Yoo Piotr Kosmala publishes Kaldrix in Poland. The “Kaldrix Connect” MCP server and the AION 2 character are unrelated.

## License

[MIT](LICENSE). The license covers the files in this repository.
The Kaldrix service and its MCP server are not part of it.
