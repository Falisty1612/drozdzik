# Dokumentacja techniczna

| | |
|---|---|
| Wersja | 1.3.1 |
| System | Windows 10 i 11, 64-bit |
| Budowa | Tauri 2 (Rust), React 18, TypeScript, Vite |
| Nuty | VexFlow |
| Powtórki | algorytm FSRS (ts-fsrs) |
| Dźwięk | próbki Salamander Grand Piano, odtwarzane lokalnie |
| Instalacja | dla bieżącego użytkownika, bez uprawnień administratora, w `%LOCALAPPDATA%\DrozDzik` |
| Dane użytkownika | `%LOCALAPPDATA%\pl.drozdzik.nauka` i kopie zapisane przez użytkownika |
| Sieć | program nie łączy się z internetem |
| Kody | podpis ECDSA P-256, sprawdzany lokalnie |

## Jak powstał program

Program został stworzony przy wsparciu Claude Code. Wszelkie materiały graficzne zostały utworzone przez AI.

## Suma kontrolna

SHA-256 pliku `DrozDzik-instalator.exe`:

`68aa4c12b976c627155554d149fb124648a790a1fa137ce65deec20c128e9dba`

Sprawdzenie w PowerShell: `Get-FileHash .\DrozDzik-instalator.exe`
