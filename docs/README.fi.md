[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Suomi** | [Svenska](README.sv.md)

# Virallinen oikeudellinen haku tekoälyavustajallesi — Suomi (`fi-legal-mcp`)

Tämä ilmainen, vain luku -tilassa toimiva Model Context Protocol (MCP) -palvelin yhdistää tekoälysovelluksesi (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) suoraan Finlex-tietokantaan (`finlex.fi`) ja Suomen tuomioistuinten ratkaisuihin (käräjäoikeudet, hallinto-oikeudet, hovioikeudet, KKO ja KHO).

**Ilmainen & Avoin lähdekoodi (MIT) · Vain luku virallisista portaaleista · Ei API-avaimia · Ei pääsyä omiin tiedostoihin · Poisto yhdellä napsautuksella**

---

## Helppo asennus (Ei koodausta, ei ZIP-purkua)

> [!TIP]
> **Yhden tiedoston asennus (Ei ZIP-purkamista):** Lataa vain alla oleva tiedosto ja kaksoisnapsauta sitä — se hakee automaattisesti kaikki tarvittavat tiedostot GitHubista taustalla ja avaa asennusikkunan. Koko ZIP-paketti (`<> Code` → `Download ZIP`) on saatavilla valinnaisesti.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/fi-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/fi-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Tarvitsetko useita maita? Käytä **[Monimaan asennusohjelmaa (jurisatlas/cli)](https://github.com/jurisatlas/cli)** tai **[yhdistettyä palvelinta (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Lataa 1 tiedosto:** Napsauta yllä olevaa Windows- (`.bat`) tai macOS-linkkiä (`.command`) (tai valinnaista ZIP-pakettia).
2. **Käynnistä kaksoisnapsautuksella:** Käynnistin lataa tarvittavat tiedostot automaattisesti GitHubista taustalla ja avaa ohjatun asennuksen.
3. **Yhdistä tekoälysovellukset:** Tarkista automaattisesti tunnistetut ohjelmat (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), napsauta **Install to Selected AI Clients** ja käynnistä tekoälysovellus uudelleen.

**Huomio ChatGPT Desktop / Web & Claude Web -käyttäjille:** Nämä sovellukset käyttävät etä-HTTPS MCP -osoitetta (`--transport streamable-http`, katso alla).

### Yhdistäminen MCP-linkillä tai JSON-asetuksella

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `fi-legal-mcp` via `https://github.com/jurisatlas/fi-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `fi-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Näkyykö Windows SmartScreen- tai macOS Gatekeeper -varoitus? (Normaalia & Turvallista)</b></summary>

- **Windows (SmartScreen):** Napsauta **Lisätietoja** → **Suorita joka tapauksessa**.
- **macOS (Gatekeeper / Sequoia):** Avaa **Järjestelmäasetukset → Tietosuoja ja suojaus** ja napsauta **Avaa silti**.

</details>

**Tietoturva & Poisto yhdellä napsautuksella:** Toimii vain luku -tilassa julkisissa viranomaislähteissä eikä koske henkilökohtaisiin tiedostoihisi. Voit poistaa kaiken avaamalla asennusohjelman ja napsauttamalla **Uninstall / Remove**.

---

## Kokeile heti: 3 esimerkkikehotetta

1. > Tarkista viite `KKO:2024:15 or 731/1999` Suomen virallisista rekistereistä, kerro onko se virallisesti varmennettu ja tiivistä pääsääntö.
2. > Hae sovellettava lainsäädäntö ja oikeuskäytäntö maassa Suomi tiettyyn oikeuskysymykseen virallisine linkkeineen.
3. > Esitä tuomioistuinasteet maassa Suomi riita- tai hallintoasiassa ja etsi tuoreita hovioikeusratkaisuja.

---

## Oikeusasteet ja viralliset tietolähteet

| Oikeusaste | Kattavat tuomioistuimet |
|:---|:---|
| **Ensimmäinen oikeusaste (Käräjä- ja hallinto-oikeudet)** | 20 Käräjäoikeudet (District Courts), 6 Hallinto-oikeudet (Regional Administrative Courts) & Markkinaoikeus (Market Court) |
| **Muutoksenhakuaste (Hovioikeudet)** | 5 Hovioikeudet (Courts of Appeal: Helsinki, Turku, Vaasa, Itä-Suomi, Rovaniemi) & Vakuutusoikeus |
| **Ylimmät tuomioistuimet (KKO ja KHO)** | Korkein oikeus (KKO — Supreme Court) & Korkein hallinto-oikeus (KHO — Supreme Administrative Court) |

- **Finlex Open Data API (finlex.fi / data.finlex.fi):** [https://www.finlex.fi](https://www.finlex.fi) (`finlex.fi`, `eduskunta.fi`)
- **Finlex Oikeuskäytäntö (finlex.fi/fi/oikeus — KKO, KHO, Hovioikeudet & Hallinto-oikeudet):** [https://www.finlex.fi/fi/oikeus/](https://www.finlex.fi/fi/oikeus/) (`finlex.fi`, `korkeinoikeus.fi`, `kho.fi`, `oikeus.fi`)

---

<details>
<summary><b>Kehittäjän tekninen ohje (6 MCP-työkalua, 3 kehotetta, uvx, manuaalinen JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Finland. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Finland, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Hovioikeudet), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Finland. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Finland citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/fi-legal-mcp/archive/refs/heads/main.zip fi-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/fi-legal-mcp/archive/refs/heads/main.zip fi-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "fi-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/fi-legal-mcp/archive/refs/heads/main.zip",
        "fi-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "fi-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/fi-legal-mcp/archive/refs/heads/main.zip",
        "fi-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ei oikeudellista neuvontaa:** JurisAtlas on tiedonhaun apuväline. Tarkista säädökset ja ratkaisut aina virallisista lähteistä. Vain `VERIFIED_OFFICIAL_RECORD` tulee virallisesta rajapinnasta. ([MIT License](../LICENSE))
