# Wizytówka

Otwórz katalog w VS Code i zainstaluj polecane rozszerzenia. Użyj Node.js 24.

- `npm ci` instaluje zależności.
- `npm run dev` uruchamia lokalny podgląd z odświeżaniem.
- Edytuj `src/content/profil.md`. Pola między liniami --- zawierają dane profilu i projekty. Tekst poniżej tworzy sekcję „O mnie”. Kolejny projekt dodasz, kopiując element listy i zachowując wcięcia.
- `npm run build` generuje pliki statyczne w dist/. Uruchom `npm run preview`, aby je sprawdzić.

## GitHub Pages

W Settings → Pages wybierz GitHub Actions jako źródło publikacji. Prywatne repozytorium wymaga planu obsługującego Pages dla prywatnych projektów. Treść strony może być publiczna.

Każdy push i pull request uruchamia kompilację. Push do main lub ręczne uruchomienie workflow Wizytówka na main publikuje stronę pod https://piotrnajberek.github.io/auto/. Lokalnie również używaj ścieżki /auto/.
