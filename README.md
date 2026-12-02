# Trusa AI: ce ai de făcut

Cursul „AI toolkit — Java”. Lucrezi agentic: nu scrii cod de mână, agentul scrie tot. Scopul e să înveți unelte AI (skill, agent, hook, workflow, plugin) folosindu-le pe proiecte reale. Pașii sunt în `PASI.md`.

## Rolul tău
1. scrii promptul (ținta din `PASI.md`, adaptată cu cuvintele tale, nu copiată orbește);
2. ceri piesa (skill, agent, hook, workflow, plugin) tot prin prompt;
3. plantezi două greșeli, tot prin prompt, și vezi dacă piesa le prinde;
4. rulezi TU „Gata când”, cu comenzile și codurile din `PASI.md`;
5. citești diff-ul și decizi.

Nu editezi cod. De la pasul 4 codul backend îl scrie un subagent, `endpoint-builder`, iar `reviewer` îl verifică; sesiunea principală doar orchestrează: dă sarcina, citește raportul, decide. Ea scrie și întreține piesele (hartă, skill-uri, agenți), cod niciodată. Dacă ceva e greșit, îi spui ce e greșit și de ce. Repari regula din piesă sau din hartă, nu doar linia din cod, și rulezi aceeași probă într-o sesiune nouă.

## Ce a făcut agentul (nu din raportul lui)
- `git log --oneline` și `git show --stat <hash>`, din terminalul tău;
- raportul lui comparat cu `git log` și cu `mvn verify` rulat de tine;
- „Gata când” din `PASI.md`, rulate de tine;
- regula: **raportul nu e dovadă**. Cu skill-ul preîncărcat, rândul `Skill(spring-endpoint)` nu mai apare în sesiune: dovada că skill-ul a fost urmat sunt commit-urile cu mesajele lui.

## Un pas = un PR
- PR în fiecare repo atins (proiectul, trusa, `mycode-plugins` de la pasul O), cu în descriere: promptul, ieșirile din „Gata când”, decizia ta.
- La fiecare pas, trei rânduri: ce a ieșit · ce nu a mers · ce schimbi în hartă sau în piesă.
- Lecțiile de tehnologie (Flyway, Testcontainers, Keycloak, client, nginx) le predă profesorul separat; în `PASI.md` apar ca „După: lecția X”.

## Windows
- Git Bash pentru toate comenzile; verifici `jq --version`.
- `.gitattributes` din trusă forțează LF (`* text=auto eol=lf`); verifici cu `git ls-files --eol`.
- Scripturile care rulează comenzi în containere (`docker compose exec …`): `MSYS_NO_PATHCONV=1` în față, altfel Git Bash strică căile (`/opt/...`).
- `mvn`, nu `mvnw`.

## Pe disc
```
C:\projects-ai\
  agentic-ai-java\        folderul de lucru, Claude pornit mereu de aici
    CLAUDE.md  .gitignore
    .claude\              skills, agents, hooks, workflows, settings.json
    online-shop\          modelul, doar de citit
    online-school\        de construit
    online-library\       de construit
```
- Folderul de lucru e repo-ul trusei: `git clone https://github.com/nimigeanconstantinion/mycode-ai-toolkit agentic-ai-java` (numele de azi al repo-ului; îl redenumești `mycode-toolkit` la pasul 2).
- Proiectele se clonează înăuntru, fără prefix: `git clone <url agentic-online-shop> online-shop` (la fel pentru `agentic-online-school` → `online-school`, `agentic-online-library` → `online-library`). Lista albă din `.gitignore` le ignoră.
- Fiecare proiect are `<proiect>-api`, `-ai`, `-client`, `-ops`, `-docs`.
- Piesele și harta se comit direct din `.claude/` și `CLAUDE.md`, fără copiere (`PASI.md`, „Unde stau piesele”). La pasul O piesele pleacă din `.claude/` în `mycode-plugins`: un repo separat pe GitHub, folosit din CI. Nici el nu stă în `C:\projects-ai`: îl clonezi în `C:\mycode-plugins`, abia la pasul O.
- `mycode-ai-docs` (acest repo: README și `PASI.md`) NU se clonează în `C:\projects-ai` și nici în `agentic-ai-java`. Îl citești pe GitHub sau îl clonezi în alt loc (de ex. `C:\mycode-ai-docs`). Nu se dă agentului (fără `--add-dir`, fără copiere): conține greșelile plantate și răspunsurile așteptate, iar dacă agentul le citește, probele nu mai dovedesc nimic. Promptul îl scrii tu, din `PASI.md`.
