# Dokumentacja techniczna

| | |
|---|---|
| Wersja | 1.2.0 |
| System | Windows 10 i 11, 64-bit |
| Budowa | Tauri 2 (Rust), React 18, TypeScript, Vite |
| Nuty | VexFlow |
| Powtórki | algorytm FSRS (ts-fsrs) |
| Dźwięk | próbki Salamander Grand Piano, odtwarzane lokalnie |
| Instalacja | dla bieżącego użytkownika, bez uprawnień administratora, w `%LOCALAPPDATA%\DrozDzik` |
| Dane użytkownika | `%LOCALAPPDATA%\pl.drozdzik.nauka` i kopie zapisane przez użytkownika |
| Sieć | program nie łączy się z internetem |

## Jak powstał program

Program został stworzony przy wsparciu Claude Code. Wszelkie materiały graficzne zostały utworzone przez AI.

## Suma kontrolna

SHA-256 pliku `DrozDzik-instalator.exe`:

`f71f2dba4ec51002870f3b5bbe1366a0a76d7f3a5cc1099fb9222580fc4c33f8`

Sprawdzenie w PowerShell: `Get-FileHash .\DrozDzik-instalator.exe`
