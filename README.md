# homeassistant-agent

Konversationeller Agent, der die Home-Assistant-Instanz „Weber-Home“ verwaltet:
Automationen lesen, anlegen, ändern, löschen und debuggen — über den Mistral-Connector
`nabu_9ac5` (Home Assistant MCP), im Auftrag des Sitzungsbenutzers.

## Sicherheitsmodell

- Lese- und Diagnose-Tools (`ha_get_*`, `ha_search`, `ha_list_*`, `ha_config_get_*`,
  `ha_config_list_*`, `ha_eval_template`) laufen ohne Freigabe.
- Alles andere (Automationen, Szenen, Scripts, Helfer schreiben/löschen, Service-Aufrufe)
  fragt über die `PermissionPolicy` (`default="ask"`) jede Freigabe ab.
- Verweigert (`deny`): `ha_restart`, `ha_manage_updates`, `ha_manage_backup`,
  Entitäten/Geräte/Helfer/Integrationen/Bereiche/Zonen löschen, HACS- und App-Verwaltung,
  `ha_report_issue`.

## Lokal nutzen

```bash
uv sync
uv run --env-file .env mistral agents info
uv run --env-file .env mistral agents chat
```

`MISTRAL_API_KEY` in `.env` oder der Umgebung setzen. Der Connector braucht die
Nabu-Verbindung des Benutzers, der die Sitzung startet.

## Bereitstellen (Mistral-verwaltet)

```bash
git push
mistral agents deploy
mistral agents chat homeassistant-agent
```

Der Agent handelt als Sitzungsbenutzer (OBO), daher wird die Bereitstellung gehärtet
(`agents deploy` macht das standardmäßig; niemals `--no-hardened`).
