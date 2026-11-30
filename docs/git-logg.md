# Git-logg

Klistra in utskrifter och svara på frågorna. Det här är din dokumentation av dagens arbete.

## 1. Utgångsläget

Skriv ut `git log --oneline --graph --all` direkt efter att du klonat. Klistra in här:

```
* 5a5841d (HEAD -> main, origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit


## 2. Merge utan konflikt
Klistra in `git log --oneline --graph --all` efter merge:

```

- 990ec05 (HEAD -> main) Merge branch 'meny-nyheter'
  |\  
  | \* 972f24d (meny-nyheter) Add cinnamon bun to the menu
- | 8618ec6 Add café phone number
  |/
- 5a5841d (origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
- 3804533 Add files via upload
- f7a13a4 Add files via upload
- c9a0075 Initial commit

Fråga: Vad är skillnaden mellan en _fast-forward_-merge och en merge som skapar en egen merge-commit? Svara med egna ord:
Vid en fast-forward flyttar Git bara fram main till den andra grenens senaste commit. I mitt exempel hade båda grenarna egna commits, så Git skapade en merge-commit som knöt ihop dem.

## 3. Konflikten

Klistra in filen med konfliktmarkörerna, precis som den såg ut innan du löste den:

```

<<<<<<< HEAD
Helger: 10–17
=======
Helger: 09–18
>>>>>>> oppettider-sommar
Röda dagar: stängt


Fråga: Vad betyder `<<<<<<< HEAD`, `=======` och `>>>>>>> grennamn`?

Hur löste du den, och varför blev det så?
Vad är skillnaden mellan `git restore`, `git revert` och `git reset`? Vilken är säkrast när ändringen redan är pushad?
git restore återställer ändringar i en fil som jag inte har committat.
git revert skapar en ny commit som upphäver en tidigare commit.
git reset kan flytta grenen bakåt till en tidigare commit.
Om ändringen redan är pushad är git revert säkrast eftersom historiken bevaras.

## 4. Ångra
En .env-fil kan innehålla lösenord och API-nycklar. Därför ska den ligga lokalt och ignoreras av Git.



## 5. Pull request

Länk till din pull request (på ditt eget repo):
https://github.com/ThanosGarg/Thanos-m5-dag09-git-grenar/pull/1

## 6. Reflektion

Vad är det värsta som kan hända om man kör `git push --force` på en gren som andra använder?

```

```

```
