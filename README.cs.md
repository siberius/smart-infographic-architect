# Smart Prompt: Architekt didaktické infografiky

> Online článek a kontext na Vibemaker: [AI Architekt infografiky](https://vibemaker.cz/clanek/architekt-didakticke-infografiky/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/architekt-didakticke-infografiky/">
    <img src="docs/nahled.gif" alt="AI Architekt infografiky">
  </a>
</p>

[English](README.md)

Vizuálně-didaktický prompt inspirovaný metodikou Erica Curtse (Control Alt Achieve), který převádí odborný text či data na přehledný blueprint infografiky, barevnou paletu s HEX kódy a anglický prompt pro obrazový generátor.

## Spuštění

1. Otevřete soubor [cs/smart-prompt-generovani-infografiky.md](cs/smart-prompt-generovani-infografiky.md) (nebo anglickou verzi [en/smart-infographic-architect.md](en/smart-infographic-architect.md)).
2. Zkopírujte celý obsah souboru a vložte jej jako systémový prompt nebo první zprávu do svého AI asistenta (ChatGPT, Claude, Gemini či jiného kompatibilního nástroje).
3. Odpovězte na vstupní diagnostické otázky z Fáze 1. Stop-pojistka ve Fázi 6 nejprve shromáždí 6 parametrů (téma, publikum, formát, počet sekcí, vizuální styl, Režim A blueprint vs. Režim B expresní prompt).

## Funkce

- Vynucuje 3sekundový One-Glance Test a přísné porcování textu (titulek bloku max 4 slova, hlavní sdělení max 15 slov).
- Podporuje dva režimy: Režim A (kompletní textový blueprint + design systém + prompt) a Režim B (expresní prompt pro generátor obrázků).
- Definuje vizuální design systém s přesnými HEX kódy (dominantní, doplňková, akcentní a podkladová barva) a doporučeným písmem.
- Počítá s dvoukrokovým postupem: AI vytvoří kompozici a ikony, finální texty lze případně doplnit v Canvě, Figmě nebo PowerPointu.

## Co projekt není

Tento repozitář je specifikace promptu, nikoli grafický editor ani automatický exportér do Canvy či Figmy. Výstupem je textový blueprint a prompt.

## Jazyky

Anglická verze `en/smart-infographic-architect.md` i česká verze `cs/smart-prompt-generovani-infografiky.md` uplatňují shodný 6fázový postup i strukturu výstupu.

## Data a soukromí

Pouze statické Markdown soubory bez telemetrie, účtů a externích volání.

## Soubory

| Soubor | Účel |
|---|---|
| [cs/smart-prompt-generovani-infografiky.md](cs/smart-prompt-generovani-infografiky.md) | Česká varianta promptu |
| [en/smart-infographic-architect.md](en/smart-infographic-architect.md) | Anglická varianta promptu |
| [README.md](README.md) | Anglická dokumentace |
| [README.cs.md](README.cs.md) | Česká dokumentace |
| [CHANGELOG.md](CHANGELOG.md) | Historie verzí |
| [LICENSE](LICENSE) | Veřejné uvolnění CC0 1.0 Universal |

## Licence a autor

Texty promptů i dokumentace jsou uvolněny jako volné dílo pod licencí [CC0 1.0 Universal](LICENSE). Uvedení autora má informační charakter.

### Autor

**Luděk Sušický** — biolog, středoškolský a vysokoškolský učitel informatických předmětů

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — další vzdělávací projekty a otevřené aplikace

[Repozitář na GitHubu](https://github.com/siberius/smart-infographic-architect)
