**[Kaldrix.pl](https://kaldrix.pl/)** · [English](https://kaldrix.pl/en.html) — construction cost estimating and 3D house modelling software for small building companies.

# Kaldrix 3D Construction & Cost Estimation: plugin for Claude

[Polski](#plugin-kaldrix-dla-claude-pl) · [Other AI tools](https://github.com/soft-yoo/kaldrix-mcp-plugins#readme)

Kaldrix helps small construction companies model buildings, prepare estimates and plan work. Connect Claude to review an estimate or check the schedule for a project you can access.

## Connectors for Claude

- **Claude Code** — this repository contains the plugin settings and instructions for working with Kaldrix. Use `soft-yoo/kaldrix-claude-plugin` as the GitHub marketplace source in the [Claude Code guide](https://code.claude.com/docs/en/discover-plugins). If automatic updates are off, refresh the marketplace and update the plugin when a new version is available.
- **Claude on the web, Claude Desktop and Cowork** — add a custom connector with the server address `https://api.kaldrix.pl/mcp`. You can skip the ZIP files. Your organization may need to enable the connector first.

We are working on an official directory listing. It will be available after approval. You can already use the options above. [See the setup and update guide](https://github.com/soft-yoo/kaldrix-mcp-plugins#readme).

## What you can do

- **Quote a house in a few steps.** Describe the building (size, storeys, walls, roof,
  foundations). Kaldrix creates the model and a draft cost estimate from your price list.
- **Model in 2D and 3D.** Walls, rooms, doors and windows, roofs and roof framing,
  structures and installations. Kaldrix checks the model after every change.
- **Review estimates before you share them.** Totals, VAT, markups and warnings;
  service recipes and price lists.
- **Run the project.** Offers and client remarks, contracts and annexes, the schedule,
  the site log, acceptance and handover.
- **Keep the office in order.** Customers, tasks, documents and received invoices.

Kaldrix validates and saves every change. Deleting data, sending documents to a client
and replacing prices need your explicit confirmation. Claude works within your company permissions
and the access you grant when you connect.

## When is a connection enough?

**To check an amount**, connect Claude to the Kaldrix MCP server at `https://api.kaldrix.pl/mcp`. Sign in to Kaldrix with OAuth, choose your company and grant read access. You can now ask “What’s the gross total on the current estimate for Oak House?” You can skip the ZIP file.

**To review the estimate before sending an offer**, the Kaldrix plugin guides Claude Code step by step. Ask “Check the totals on the Oak House estimate and explain any warnings. Don’t change or send anything.” Claude finds the project, asks which estimate to use if several match, then checks the amounts and warnings. Without access to prices, the assistant should flag any checks it couldn’t run. The plugin uses the same MCP server and grants no extra access.

### What the terms mean

- **MCP** (Model Context Protocol) is the standard your AI app uses to talk to Kaldrix. The **Kaldrix MCP server** provides **MCP tools**. Each tool handles one action, such as listing the estimates for a project.
- A **connector** links your AI app to that server. ChatGPT calls a connection by address a plugin, too.
- A **skill** guides the assistant through a task step by step. The **Kaldrix plugin** bundles the connection settings with five skills for reviewing projects, checking estimates, pricing services, managing construction work and modelling buildings.
- An **extension** adds features to an app. You can already install Kaldrix as a Gemini CLI extension.
- An **agent** can choose tools and use them in sequence to complete a task. Give the task to your connected assistant. In Kaldrix, **Tools → Agents** shows a preview marked **In testing**. You can’t assign tasks there yet, even with MCP enabled.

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

Privacy policy: [kaldrix.pl/app-privacy.html](https://kaldrix.pl/app-privacy.html).

This repository is generated from the Kaldrix sources; changes made here are overwritten.

Help: [kaldrix.pl/integracje.html](https://kaldrix.pl/integracje.html) ·
Privacy: [kaldrix.pl/app-privacy.html](https://kaldrix.pl/app-privacy.html) ·
Terms: [kaldrix.pl/app-terms.html](https://kaldrix.pl/app-terms.html)

---

# Plugin Kaldrix dla Claude (PL)

[Kaldrix](https://kaldrix.pl/) pomaga małym firmom budowlanym tworzyć modele budynków, przygotowywać kosztorysy i planować pracę. Po połączeniu możesz poprosić Claude o sprawdzenie kosztorysu lub harmonogramu projektu, do którego masz dostęp.

## Konektory dla Claude

- **Claude Code** — znajdziesz tu ustawienia wtyczki i instrukcje pracy z Kaldrix. W [instrukcji Claude Code](https://code.claude.com/docs/en/discover-plugins) jako źródło katalogu z GitHuba podaj `soft-yoo/kaldrix-claude-plugin`. Jeśli automatyczne aktualizacje są wyłączone, po ukazaniu się nowej wersji odśwież katalog i zaktualizuj wtyczkę.
- **Claude w przeglądarce, Claude Desktop i Cowork** — dodaj własny konektor z adresem `https://api.kaldrix.pl/mcp`. Nie potrzebujesz pliku ZIP. W firmie może być potrzebna zgoda administratora.

Pracujemy nad publikacją w oficjalnym katalogu. Konektor pojawi się tam po akceptacji. Już teraz możesz skorzystać z opisanych wyżej sposobów. [Instrukcje i aktualizacje dla wszystkich narzędzi AI](https://github.com/soft-yoo/kaldrix-mcp-plugins#pluginy-kaldrix-dla-asystent%C3%B3w-ai).

**Co możesz zrobić:**

- wycenić dom w kilku krokach: podajesz wymiary, kondygnacje, ściany, dach i fundamenty,
  a Kaldrix tworzy model i projekt kosztorysu z Twojego cennika;
- rysować i poprawiać model 2D i 3D: ściany, pomieszczenia, okna i drzwi, dach z więźbą,
  konstrukcje i instalacje; Kaldrix sprawdza model po każdej zmianie;
- sprawdzić kosztorys przed wysłaniem: sumy, VAT, narzuty i ostrzeżenia, a także usługi i cenniki;
- prowadzić budowę: oferty i uwagi klienta, umowy i aneksy, harmonogram, dziennik budowy i odbiór;
- uporządkować biuro: klienci, zadania, dokumenty i faktury kosztowe.

Kaldrix sprawdza i zapisuje każdą zmianę. Usunięcie danych, wysłanie dokumentu do klienta
i zastąpienie cen wymagają Twojego wyraźnego potwierdzenia. Claude może działać w zakresie
Twoich uprawnień w firmie i zgody udzielonej przy połączeniu.

## Kiedy wystarczy samo połączenie?

Wybierz [**Narzędzia → Serwer MCP**](https://app.kaldrix.pl/settings/mcp) lub **Ustawienia firmy → Serwer MCP**. W zakładce **Połączenie** sprawdź, czy firma zezwala na połączenia AI. Wybierz **Ręczne połączenie MCP**, aby połączyć się przez adres, lub **Claude Code**, aby zobaczyć instrukcję instalacji wtyczki.

W zakładce **Klienci MCP** możesz sprawdzić i odłączyć swoje narzędzia. Zakładka **Na żywo** pokazuje bieżące działania, a **Historia** wcześniejsze operacje. Jeśli masz dostęp do rozliczeń i użycia, **Użycie** pokaże Ci dzienny limit.

**W starszych wersjach Kaldrix** wybierz **Agenci → Dodaj agenta → Konektory**.

**Chcesz sprawdzić kwotę?** Połącz Claude z serwerem MCP Kaldrix pod adresem `https://api.kaldrix.pl/mcp`. Zaloguj się do Kaldrix przez OAuth, wybierz firmę i zezwól na odczyt danych. Poproś „Podaj kwotę brutto z aktualnego kosztorysu projektu Dom przy Dębowej”. Nie musisz pobierać pliku ZIP.

**Chcesz sprawdzić kosztorys przed wysłaniem oferty?** Wtyczka Kaldrix dla Claude Code podpowiada asystentowi, co zrobić krok po kroku. Poproś „Sprawdź kwoty w kosztorysie projektu Dom przy Dębowej i wyjaśnij ostrzeżenia. Niczego nie zmieniaj ani nie wysyłaj”. Claude znajdzie projekt, a jeśli pasuje kilka kosztorysów, zapyta, który wybrać. Potem sprawdzi kwoty i ostrzeżenia. Jeśli nie ma dostępu do cen, powinien wskazać, czego nie udało się sprawdzić. Wtyczka korzysta z tego samego serwera MCP i nie zwiększa uprawnień.

### Co oznaczają te nazwy?

- **MCP** (Model Context Protocol) to standard, dzięki któremu aplikacja AI może porozumieć się z Kaldrix. **Serwer MCP Kaldrix** udostępnia **narzędzia MCP**. Każde służy do jednej czynności, np. wyświetlenia listy kosztorysów projektu.
- **Konektor** łączy Twoją aplikację AI z serwerem. W ChatGPT nazwę „plugin” zobaczysz też przy połączeniu przez adres.
- **Skill** to instrukcja, która prowadzi asystenta przez zadanie krok po kroku. **Wtyczka Kaldrix** (plugin) zawiera ustawienia połączenia i pięć takich instrukcji. Pomagają sprawdzić stan projektu, przejrzeć kosztorys, wycenić usługi, prowadzić budowę i tworzyć model budynku.
- **Rozszerzenie** dodaje funkcje do programu. Już dziś możesz zainstalować Kaldrix jako rozszerzenie Gemini CLI.
- **Agent** potrafi dobrać narzędzia i wykonać kolejne kroki zadania. Zleć zadanie asystentowi w podłączonym narzędziu AI. W Kaldrix wybierz **Narzędzia → Agenci**. Zobaczysz zapowiedź **W trakcie testów**. Nie możesz tam jeszcze zlecać zadań, nawet po włączeniu MCP.

## Przykładowe polecenia

- „Znajdź projekt Dom Kowalskich i powiedz, co trzeba teraz zrobić.”
- „Przygotuj wycenę parterowego domu murowanego 10 na 8 m z ławami i dachem dwuspadowym.”
- „Sprawdź kosztorys Domu Kowalskich i wyjaśnij ostrzeżenia, zanim go wyślę.”
- „Przygotuj projekt umowy z zaakceptowanej oferty. Nie wysyłaj jej.”
- „Zapisz tę fakturę od dostawcy i zachowaj załączony PDF.”

Zaloguj się do Kaldrix w przeglądarce i wybierz właściwą firmę. Paczka nie zawiera danych firmy ani haseł. Dostępne czynności zależą od planu firmy, Twoich uprawnień i udzielonej zgody.

**Dokąd trafiają dane:** wszystkie odczyty i zmiany danych idą do serwera MCP Kaldrix
(`https://api.kaldrix.pl/mcp`). Duże pliki (dokumenty, tekstury, modele 3D) Claude wysyła
metodą PUT na jednorazowy adres magazynu plików Kaldrix w OVH (`https://s3.waw.io.cloud.ovh.net`),
który zwraca serwer Kaldrix. Zapisane dane zostają na koncie firmy, dopóki ich nie usuniesz.

## Publisher

Soft-Yoo Piotr Kosmala publishes Kaldrix in Poland. The “Kaldrix Connect” MCP server and the AION 2 character are unrelated.

## License

[MIT](LICENSE). The license covers the files in this repository.
The Kaldrix service and its MCP server are not part of it.
