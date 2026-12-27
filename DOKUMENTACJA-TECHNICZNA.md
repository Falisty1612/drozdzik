# Dokumentacja techniczna

| | |
|---|---|
| Wersja | 1.5.0 |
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

`99eb65d03b289f7e5276ce7e1c43e630f81a795b880e79be460be8739d6a1faf`

Sprawdzenie w PowerShell: `Get-FileHash .\DrozDzik-instalator.exe`
