# Noctalia-cs

Úplný český překlad noctalie (`cs.json`) + pacman hook, který ho po
aktualizaci balíčku vrací. Oficiální cs.json je neúplný (~2000/3400).

## Klíčové soubory a cesty
- `cs.json` – překlad, stejná struktura klíčů jako `en.json`
- `kontrola.py [en.json]` – diff vůči
  `/usr/share/noctalia/assets/translations/en.json` (chybí/navíc/zástupné
  symboly; exit 1 při chybě)
- `instaluj.sh` – validace JSON, sudo kopie do
  `/usr/local/share/noctalia-cs/cs.json`, hook do `/etc/pacman.d/hooks/`,
  kopie do `/usr/share/noctalia/assets/translations/cs.json`
- `noctalia-cs.hook` – PostTransaction na `noctalia`, přepíše balíčkový cs.json
- README.md (CZ) + README.en.md (EN); kopie CZ v
  `~/Projects/HowTo/noctalia-cs.md`

## Postup po aktualizaci noctalie
`./kontrola.py` → doplnit chybějící klíče do `cs.json` → `./instaluj.sh` →
restart noctalie → commit.

## Záludnosti
- Noctalia 5.x čte překlady jen z `/usr/share/noctalia/...` → uživatelský
  adresář ani env proměnná nefunguje, proto hook.
- Po aktualizaci kontrola nic nenašla → hook přepsal cs.json naším překladem,
  takže `kontrola.py` měří náš soubor; nové klíče v en.json by ale ukázala
  jako „chybí“ (ověřeno 2026-12-01: 5.6.0-2, 3401/3401, soubory shodné).
- `pacman -Qk noctalia` hlásí změněný cs.json → očekávané.

## Stav
3401/3401 pro noctalia 5.6.0-2, hook funguje. Neuložené: jen přezalomení
README (80 sloupců) – commit čeká.
