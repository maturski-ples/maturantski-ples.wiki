# Prvi koraki

Če se kje zatakne, napiši na Discord.

## 1. GitHub

Naredi račun na github.com, pošlji uporabniško ime vodji in sprejmi povabilo (pride na email).

## 2. Programi

Rabiš Git, Docker in urejevalnik (npr. VS Code).

- Windows: Git z git-scm.com in Docker Desktop. Docker Desktop mora biti odprt, ko delaš.
- Linux: paketi `git`, `docker` in `docker-compose`, potem `sudo systemctl enable --now docker`

Nastavi ime in isti email kot na GitHubu:

```
git config --global user.name "Ime Priimek"
git config --global user.email "tvoj@email.com"
```

## 3. Zagon projekta

```
git clone https://github.com/maturski-ples/maturantski-ples.git
cd maturantski-ples
cp .env.example .env
docker compose up --build
```

Odpri http://localhost:5000. Ustaviš s `Ctrl+C`.

Če `git push` ne sprejme gesla, se prijavi z `gh auth login` ali preko VS Code.

## 4. Prvi Pull Request

1. Naredi vejo: `git checkout -b docs/ime-priimek`
2. V `docs/ekipa.md` dodaj vrstico s svojim imenom, GitHub imenom in vlogo.
3. Pošlji na GitHub:
   ```
   git add docs/ekipa.md
   git commit -m "docs: dodan clan Ime Priimek"
   git push -u origin docs/ime-priimek
   ```
4. Na GitHubu klikni Compare & pull request in prosi nekoga za pregled.

## 5. Delo na nalogi

1. V Projects izberi nalogo, dodaj se kot Assignee in daj status na In Progress.
2. Naredi vejo, commitaj in odpri PR. V opis napiši `Closes #številka`.
3. Status daj na In Review. Ko se PR združi, gre naloga sama v Done.
