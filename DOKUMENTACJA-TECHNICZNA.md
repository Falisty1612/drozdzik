# Dokumentacja techniczna

| | |
|---|---|
| Wersja | 1.0.1 |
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

`3b4e4a8b4eb2f6f8711a16b2794e88c1f1ffba419dddbac88dc1e80fab47527f`

Sprawdzenie w PowerShell: `Get-FileHash .\DrozDzik-instalator.exe`
