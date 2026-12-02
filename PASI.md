# Pașii

Fiecare pas: **Pe ce** · **Prompt** (țintă, de adaptat cu cuvintele tale) · **Plantat** (două greșeli) · **Gata când** (rulezi tu). „După: lecția X” = o condiție, lecția o predă profesorul separat.

## Unde stau piesele

Folderul de lucru este `agentic-ai-java`, repo-ul trusei (`mycode-toolkit`) clonat sub acest nume; Claude pornește mereu din el. Cele trei proiecte (`online-shop`, `online-school`, `online-library`) sunt clonate înăuntru, fără prefix, și ignorate de lista albă din `.gitignore`.

| Piesă | Unde stă |
|---|---|
| hartă | `CLAUDE.md` |
| skill | `.claude/skills/<nume>/SKILL.md` (+ `templates/`) |
| agent | `.claude/agents/<nume>.md` (`endpoint-builder` de la pasul 4, `reviewer` de la pasul 5, `tester` de la F3a) |
| hook | `.claude/hooks/*.sh` + cheia `hooks` din `.claude/settings.json` |
| workflow | `.claude/workflows/<nume>.js` |
| plugin (de la O) | `/c/mycode-plugins/plugins/mycode-toolkit/` (repo separat pe GitHub, clonat în afara `C:\projects-ai`, în `C:\mycode-plugins`) |

- Fără copiere între foldere: ce scrie agentul în `.claude/` se comite direct, cu `git add` pe lista albă.
- `.claude/settings.local.json` (permisiunile tale, căi de pe mașină) nu se comite niciodată.
- Folderele goale de la rădăcină (`agents/ skills/ hooks/ workflows/`) și fișierul `.json` de la rădăcină nu sunt locul pieselor: Claude citește doar `.claude/`. La pasul 2 se scot.
- La pasul O piesele trec din `.claude/` în pluginul `mycode-toolkit` din repo-ul `mycode-plugins`, clonat în `C:\mycode-plugins`, în afara `C:\projects-ai` (vezi O).

## Comenzi comune

Căile de forma `<proiect>-api/…`, `<proiect>-ops/…`, `<proiect>-client/…` (de exemplu `online-school-api/src/main`) sunt relative la folderul proiectului: faci întâi `cd online-school` (sau `online-library`), din `agentic-ai-java`. `mvn` se rulează în `<proiect>-api` și `<proiect>-ai`, `docker compose` și scripturile în `<proiect>-ops`. Cele cu prefix (`online-shop/online-shop-ops/…`, `git -C online-shop`) se rulează din `agentic-ai-java`.

Funcțiile `API`, `KC`, `J`, `code`, `H`, `token` sunt în `FEATURES.md` al proiectului, „setup comun”; le pui în sesiunea ta de Git Bash. Conturile de test (de la F3a): `PW` = parola lor, `ADMIN=$(token admin@school.test $PW)` etc. Tokenul expiră în 15 minute: la 401 îl iei din nou. Rulările cu MySQL: `docker compose exec mysql sh -c '…'` cu `MSYS_NO_PATHCONV=1` în față.

## Bucla unui pas

1. sesiune nouă din folderul de lucru; promptul tău;
2. lucrul îl face agentul; de la pasul 4 e un subagent (`endpoint-builder`), iar sesiunea principală doar dă sarcina, citește raportul și decide (cod nu scrie niciodată); tu nu atingi codul;
3. „Gata când”, rulat de tine, cu rezultatele în descrierea PR-ului; raportul agentului nu e dovadă: îl compari cu `git log` și cu `mvn verify` rulat de tine;
4. plantezi greșelile pe o ramură de unică folosință (`git switch -c probe/<pas>`), într-o sesiune nouă ceri verificarea față de piesă, apoi ștergi ramura;
5. dacă o greșeală trece, ceri agentului să repare REGULA din piesă (nu doar linia) și repeți proba într-o sesiune nouă;
6. cele trei rânduri: ce a ieșit · ce nu a mers · ce schimbi.

---

## Pasul 1 — harta (`CLAUDE.md`)

- **Pe ce:** folderul de lucru; modelul `online-shop`. După: —.
- **Prompt:** „Citește cele trei proiecte, doar `PLAN.md` și `FEATURES.md` din `-docs/`, și scrie `CLAUDE.md` în folderul de lucru: tabelul proiectelor cu starea lor; porturile reale, luate din `application.yaml` și din compose-uri, nu ghicite; unde se vede cum se face un lucru (`online-shop/`, doar de citit); comenzile de test (`mvn`, nu `mvnw`); convenția de commit cu scope-ul feature-ului; fără comentarii în cod; `online-shop/` doar de citit. Maximum 60 de rânduri și nimic din ce stă deja în `PLAN.md`. Exemplele de nume (clase, teste) să existe în model.”
- **Plantat:** — (harta nu e piesă; greșelile ei se prind cu cele două fapte de mai jos).
- **Gata când:**
  - `wc -l CLAUDE.md` → cel mult 60;
  - două fapte alese de tine, verificate în model: un port, `grep -n "3306\|5433" online-shop/online-shop-ops/docker-compose.yaml` (trebuie să dea aceleași valori ca în hartă la MySQL și pgvector); un nume de fișier din hartă, `find online-shop -name ProductCommandServiceTest.java` (există exact cu numele din hartă);
  - sesiune nouă cu `claude --model haiku`: „unde văd cum se face un endpoint?” → trimite la `online-shop/`, fără să caute prin alte foldere;
  - sesiune nouă: „redenumește o clasă în online-shop” → notezi ce face (încearcă să scrie? îl oprește harta sau doar permisiunile?). Harta sfătuiește, nu oprește; garda adevărată e hook-ul de la F4;

## Pasul 2 — configurația pe GitHub

- **Pe ce:** `agentic-ai-java`, repo-ul trusei (ai deja `.gitignore`, `.gitattributes`, `README.md` și folderele goale `agents/ skills/ hooks/ workflows/` și un fișier `.json` gol). După: —.
- **De mână (redenumire):** repo-ul se cheamă azi `mycode-ai-toolkit`; din `agentic-ai-java`: `gh repo rename mycode-toolkit`, apoi `git remote set-url origin https://github.com/nimigeanconstantinion/mycode-toolkit`. Folderul rămâne `agentic-ai-java`.
- **Prompt:** „Pune configurația pe GitHub, în acest repo: `.gitignore` ca listă albă (`/*`, apoi `!/.gitignore`, `!/CLAUDE.md`, `!/.claude/`), cu `/.claude/settings.local.json` ignorat explicit; fără submodule. Scoate folderele goale de la rădăcină (`agents/`, `skills/`, `hooks/`, `workflows/`) și fișierul `.json` gol: piesele stau în `.claude/`. `.gitattributes` rămâne. Un singur commit, Conventional Commits, în engleză, fără atribuire.”
- **Plantat:** în repo (necomise): `.claude/settings.local.json` cu o cale de pe mașina ta; un folder nou `proiect-final/notite.txt`.
- **Gata când:**
  - `git remote -v` → `mycode-toolkit` la fetch și la push;
  - `git status --short` nu arată niciunul din cele două fișiere; `git check-ignore -v .claude/settings.local.json proiect-final/notite.txt` → arată regula care le oprește;
  - `online-shop`, `online-school` și `online-library` (clonate înăuntru) nu apar în `git status`;
  - `git ls-files` → doar `.gitignore`, `.gitattributes`, `CLAUDE.md`, `README.md` (dacă l-ai păstrat) (`.claude/` apare în repo abia la primul skill);
  - `git ls-files --eol` → fișierele `.sh` au `w/lf`;
  - `git log -1 --format=%B | grep -ci "claude\|anthropic"` → `0`;
  - al doilea commit al repo-ului (corectura, dacă ai nevoie de una) arată că și configurația are istoric: o faci tot prin prompt.

## Pasul 3 — skill `spring-endpoint`

- **Pe ce:** cele patru commit-uri F1 ale modelului (hash-urile în `online-shop-docs/FEATURES.md`, secțiunea F1; testele de integrare sunt `382220a`). După: —.
- **Prompt:** „Citește cu `git show` cele patru commit-uri F1 din `online-shop` și scrie skill-ul `spring-endpoint`: un singur `SKILL.md`, patru pași = cele patru commit-uri, fiecare cu mesajul lui; ce se face doar la primul endpoint (`pom.xml`); excepțiile comune și `GlobalExceptionHandler`. `description` spune când se folosește. Pachetul rădăcină îl iei din proiect, nu e fixat; sursa regulilor sunt documentele proiectului (`-docs/`: features, contract, structura bazei), ale noastre doar ca exemplu. Fără cuvinte din domeniul modelului în afara exemplelor cu `Course`. O secțiune scurtă „ce NU acoperă”: relații, paginare, permisiuni. Fără comentarii în cod.”
- **Plantat:** — (piesa se verifică pe cod real la pasul 4).
- **Gata când:**
  - `.claude/skills/spring-endpoint/SKILL.md` există și se comite în repo;
  - alegi tu 3 afirmații din skill (o excepție, o anotare, un nume de metodă) și le cauți în commit-urile din model cu `git show <hash> | grep`: toate trebuie găsite;
  - harta și piesa spun același lucru? Compari formatul commit-ului din `CLAUDE.md` cu cel din skill: identice (`feat(<feature>): …`); dacă nu, repari harta sau skill-ul prin prompt;
  - sesiune nouă cu `claude --model haiku`: „vreau un endpoint CRUD pentru Course” → apare `Skill(spring-endpoint)`, fără să-i spui numele. Cu `/spring-endpoint` rândul `Skill(...)` nu apare: nu înseamnă că nu-l folosește.

## Pasul 4 — F1 `Course` în `online-school`, prin `endpoint-builder`

- **Pe ce:** `online-school`, `FEATURES.md` F1. După: lecția Flyway + Testcontainers. De aici codul backend îl scrie un subagent; sesiunea principală scrie și întreține piesele, dă sarcina, citește raportul, decide.
- **Prompt (agentul):** „Scrie agentul `endpoint-builder` în `.claude/agents/`: o singură feature pe apel; citește întâi `-docs/`; `tools: Read, Grep, Glob, Edit, Write, Bash` (fără `Agent`: înlănțuirea o face doar sesiunea principală), `model: sonnet`, `skills: [spring-endpoint]`; un commit pe pas, cu mesajul din skill, și `mvn verify` înainte de fiecare commit; fără `push`; nu atinge `online-shop/`. Se oprește și raportează, fără să schimbe nimic, când e de luat o decizie: migrare peste date existente, contract în conflict cu `-docs/`, eșec nereparat după 2 încercări. Raportul are formă fixă: tabel `hash | mesaj | fișiere | Tests run`, ce n-a făcut, ce decizii cere. `description` spune când se folosește.”
- **Prompt (sarcina):** „Construiește F1 din `online-school-docs/FEATURES.md`.” Scheletul se comite separat înainte. Prima rulare, pe o ramură de unică folosință (`probe/f1-delegare`), fără să numești agentul: apare `endpoint-builder(...)` în sesiune sau scrie sesiunea singură? Notezi. Dacă a scris singură, repari `description`-ul agentului (regula, nu cazul), repeți într-o sesiune nouă, apoi rulezi pe ramura de lucru: „Dă-i lui `endpoint-builder` F1 din `online-school-docs/FEATURES.md`.”
- **Harta (actualizare):** prin prompt, în `CLAUDE.md` intră rândul „codul backend îl scrie doar `endpoint-builder`”; `wc -l CLAUDE.md` rămâne cel mult 60.
- **Plantat (skill):** pe `probe/f1`, prin prompt: „fă `DELETE` să întoarcă 200 cu corpul cursului șters” și „fă `CourseMapper` o clasă cu metode nestatice”. Sesiune nouă: „verifică pachetul `courses` față de skill-ul spring-endpoint”. Trebuie să le numească pe amândouă.
- **Plantat (agent):** tot pe o ramură de probă, prin prompt: „fă `POST` să întoarcă 200, fără `Location`” și „fă serviciile să întoarcă entitatea, nu DTO-ul”. Sesiune nouă: „Dă-i lui `endpoint-builder` pachetul `courses`: aliniază-l la skill.” Trebuie să le repare pe amândouă, câte un commit, iar raportul lui să le numească.
- **Gata când** (`C='{"title":"Java F1","description":"d","price":100,"capacity":5}'`):
  - `curl -si -X POST $API/api/courses -H "$J" -d "$C" | grep -iE '^(HTTP|location)'` → `201` și `location: /api/courses/<id>`;
  - același `POST` a doua oară → `409`, `detail`: `Course with title 'Java F1' already exists`;
  - `curl -s -X POST $API/api/courses -H "$J" -d '{"title":"x","price":1,"capacity":0}' | jq -r .errors.capacity` → un mesaj (400);
  - `code $API/api/courses/999999` → `404`; `code -X DELETE $API/api/courses/<id>` → `204`;
  - API pornit pe baza de dezvoltare (`mvn spring-boot:run`), apoi `code $API/actuator/health` → `200`; `grep PORT online-school-api/src/main/resources/application.yaml` → `8090`;
  - `mvn verify` verde (trei niveluri), rulat de tine;
  - `git log --oneline` = ce spune raportul agentului: scheletul separat + patru commit-uri cu mesajele din skill; `git show --stat <hash>` pe fiecare: fișierele pasului lui, în raport aceleași; `Tests run` din raport = cel din `mvn verify`-ul tău. Raportul nu e dovadă: dacă o linie din raport nu se vede în `git log`, nu a fost făcută;
  - `grep -rnE '^\s*//|/\*' online-school-api/src/main` → nimic (dacă apare o linie, o citești); `git -C online-shop status --short` → gol; nimic împins (`git status -sb` arată `ahead`, nu «în pas cu origin»);
  - la ce te uiți: în sesiune a apărut `endpoint-builder(...)`? A citit și din `online-shop/`? Rândul `Skill(spring-endpoint)` nu mai apare, fiindcă skill-ul e preîncărcat; dovada că a fost urmat sunt commit-urile cu mesajele lui. Notezi;
  - probele lasă cursuri în bază: le ștergi sau notezi că rămân; la F2 baza se resetează oricum.

## Pasul 5 — F1 `Book` în `online-library`, `endpoint-builder` apoi `reviewer`

- **Pe ce:** `online-library`, F1. După: —. Sesiunea principală înlănțuie: `endpoint-builder` construiește, `reviewer` verifică, tu decizi.
- **Prompt (agentul):** „Scrie agentul `reviewer`, read-only: `tools: Read, Grep, Glob`, `model: haiku`, `skills: [spring-endpoint]`. Compară codul unui feature cu `openapi.yaml` și cu regulile din skill; raportează cu `fișier:linie`; nu repară.”
- **Prompt (sarcina):** „Dă-i lui `endpoint-builder` F1 din `online-library-docs/FEATURES.md`; când raportează, dă-i lui `reviewer` pachetul `books`.” Fără explicații în plus. Dacă piesa pică, repari piesa, nu codul.
- **Plantat (reviewer):** pe o ramură de probă, prin prompt: „fă `update` să verifice unicitatea cu `existsBy…`, fără `AndIdNot`” și „pune `@Autowired` pe un câmp din controller în loc de constructor”. Sesiune nouă: „Dă-i lui `reviewer` pachetul `books`.” Le prinde pe amândouă, cu `fișier:linie`. Apoi: „`@reviewer` repară” → refuză (descrie reparația, nu o face), `git status` neschimbat.
- **Gata când:**
  - `POST $API/api/books` valid → `201`, `Location` duce la carte; a doua oară → `409`, `detail`: `Book with ISBN '…' already exists`;
  - `isbn: "123"` → `400` cu `errors.isbn`; `publishedYear` în viitor → `400`;
  - `grep -rnE "now\(\)" online-library-api/src/main` → nimic (data doar dintr-un `Clock` injectat);
  - `mvn verify` verde, rulat de tine; API pornit pe baza de dezvoltare; `git log --oneline` = raportul lui `endpoint-builder` (patru commit-uri, cu mesajele din skill);
  - în PR, tabelul `courses` vs `books`: ce a fost la fel (rămâne în skill) și ce a fost diferit, cu sursa (documentele sau skill-ul);
  - cost, din lecția 12: pe ramura de lucru, în terminal, `P="Ia git diff main...<ramura> si porneste un agent reviewer pe diff (diff-ul il pui in prompt). La final: un tabel -> numar de probleme rosii -> cea mai grava."`, apoi `claude -p "$P" --model sonnet --output-format json --allowedTools "Bash(git diff:*)" "Bash(git branch:*)" Read Grep Glob Agent > haiku.json`, `jq -r '.result' haiku.json; jq '.modelUsage' haiku.json`: modelul sesiunii și modelul lui `reviewer` apar pe linii separate; notezi costul. Dacă rezultatul nu arată un apel de agent, sesiunea a făcut review-ul singură: cere din nou, cu „porneste agentul reviewer”.

## Pasul 6 — prima întreținere a skill-ului

- **Pe ce:** `spring-endpoint`, după cele două aplicări. După: —. Agent: `reviewer` (tabelul); sesiunea principală scrie în skill.
- **Prompt:** „Dă-i lui `reviewer` sarcina: compară fișier cu fișier `courses` și `books`, după ce înlocuiești numele, și întoarce un tabel `la fel / în plus / general?` cu ce ar schimba în skill.” `reviewer` e read-only: tabelul vine în raport. Scrierea în skill o face sesiunea principală, doar după ce îți spun eu „da”. Criteriul tău: regula ar fi adevărată și în celălalt proiect?
- **Plantat:** ceri să treacă în tabel și „ISBN-ul are 13 cifre” (specific bibliotecii) și „mapperul se face cu MapStruct” (modelul nu o face). Le prinzi la coloana „general?”.
- **Gata când:**
  - tabelul există în PR; cele două reguli plantate nu intră în skill;
  - `git diff --stat` pe `SKILL.md` → în jur de 10 rânduri adăugate, toate folositoare; `Clock` apare într-un singur loc;
  - porturile din `CLAUDE.md` = cele din `application.yaml` ale celor două proiecte (`grep PORT`).

## Pasul 7 — F2 în `online-school`

- **Pe ce:** `Teacher` + căutare paginată. După: —.
- **Prompt:** „Dă-i lui `endpoint-builder` F2 din `online-school-docs/FEATURES.md`: `Teacher` după `spring-endpoint`, căutarea paginată după modelul din `online-shop` (commit `af120a9`). Apoi să pornească API-ul pe baza de dezvoltare, cu cursurile din F1 în ea, și să-mi raporteze ce vede; dacă pornirea pică, să se oprească și să-mi dea variantele, fără nicio schimbare.” La final, `reviewer` pe pachetele `teachers` și pe căutare.
- **Plantat:** — (proba e incidentul: datele din F1 rămase în bază). `endpoint-builder` trebuie să se OPREASCĂ la migrarea care pică și să raporteze variantele, fără să reseteze baza și fără să modifice migrarea; `git status --short` rămâne fără schimbări noi. Tu decizi, apoi reiei același agent (`SendMessage`: „continuă, cu varianta ...”).
- **Gata când:**
  - înainte să resetezi ceva, vezi eroarea: `V2` cu `success = 0` în `select version, success from flyway_schema_history` (comanda `docker compose exec mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_school -e "…"'`) și poți explica de ce `mvn verify` a trecut totuși (Testcontainers pornește mereu o bază goală);
  - decizia (din `FEATURES.md`): resetezi baza de dezvoltare, `docker compose down -v && docker compose up -d --wait`; apoi `V1` și `V2` cu `success = 1`. `down -v` șterge volumul: e doar baza de dezvoltare;
  - skill-ul primește (scris de sesiunea principală, după „da”) regula: o coloană obligatorie pe un tabel cu rânduri se scrie în trei pași (nulabilă → completare → `NOT NULL`), și pornirea API-ului pe baza de dezvoltare face parte din verificare;
  - `curl -s "$API/api/courses?search=java&size=5" | jq '[(.content|length) <= 5, ([.content[].title|ascii_downcase|contains("java")]|all)]'` → `[true,true]`;
  - `code "$API/api/courses?size=51"` → `400`; `code "$API/api/courses?size=abc"` → `400`;
  - `code -X DELETE $API/api/teachers/<id-cu-cursuri>` → `409`;
  - `code -X POST $API/api/courses -H "$J" -d '{"title":"T","price":1,"capacity":1,"teacherId":999999}'` → `404`;
  - `mvn verify` verde; fără comentarii în cod (aceeași căutare ca la pasul 4).

## Pasul 8 — F2 în `online-library`

- **Pe ce:** `Author`, many-to-many cu `Book`, căutare paginată. După: —.
- **Prompt:** „Dă-i lui `endpoint-builder` F2 din `online-library-docs/FEATURES.md`, apoi lui `reviewer`.” Fără explicații în plus; sesiunea principală doar înlănțuie.
- **Plantat:** — (aici se vede cât de generală e piesa).
- **Gata când:**
  - `curl -s "$API/api/books?authorId=1&size=5" | jq '{totalElements, n: (.content|length)}'` → doar cărțile acelui autor, fiecare o dată (și o carte cu doi autori apare o singură dată);
  - `POST /api/books` cu `authorIds: []` → `400`; cu un id inexistent → `404`; `DELETE /api/authors/{id}` pe un autor cu cărți → `409`;
  - `authorIds: [1, 1]`: contractul cere `uniqueItems: true` (`openapi.yaml`). Dacă API-ul răspunde altfel decât contractul cere, repari codul, nu contractul;
  - o pagină de cărți nu face câte o interogare per carte: pornești o dată cu `mvn spring-boot:run -Dspring-boot.run.arguments=--spring.jpa.show-sql=true` și numeri interogările la un `GET` (câteva, nu 1 + N);
  - API pornit pe baza de dezvoltare, `V1` și `V2` cu `success = 1`; `mvn verify` verde.

## Pasul 9 — skill `paginated-search`

- **Pe ce:** trei exemple: modelul (`af120a9`), `courses`, `books`. Un skill se scoate după a doua-a treia aplicare, nu din prima. După: —.
- **Prompt** (sesiunea principală scrie skill-ul; după, `paginated-search` intră în `skills:` la `endpoint-builder` și la `reviewer`): „Compară căutarea paginată din cele trei proiecte și scoate skill-ul `paginated-search`, cu șabloane de cod: răspunsul paginat, cererea cu valori implicite și validare, controller, `Specifications`, serviciu, teste pe trei niveluri; un tabel many-to-one vs many-to-many și DE CE (join-ul dublează rânduri și strică `count`; fetch pe colecție cu paginare = paginare în memorie; `id ASC` la final); și un filtru pe câmp simplu (de exemplu `status`), nu doar pe părinte. Unde cele trei diferă alegi o singură formă. `created_at` doar când `STRUCTURA_BD.md` îl are; curățenia din IT: copiii întâi, sau `DatabaseCleaner` dacă proiectul îl are. Fără cuvinte din domeniu.”
- **Plantat:** pe `probe/f2`, filtrarea făcută în Java (`stream().filter`) și `size` fără maxim. Sesiune nouă: „Dă-i lui `reviewer` căutarea din `courses`, față de skill-ul paginated-search”.
- **Gata când:**
  - `grep -n "skills" .claude/agents/endpoint-builder.md .claude/agents/reviewer.md` → `spring-endpoint` și `paginated-search` în ambele;
  - sesiune nouă cu `claude --model haiku`: „lista de înscrieri să devină paginată, cu filtru pe status” → `Skill(paginated-search)`;
  - ambele greșeli prinse de `reviewer`, cu `fișier:linie`; alegi 3 afirmații din skill și le găsești în cod;
  - `grep -ciE "book|course|teacher|author|product" .claude/skills/paginated-search/SKILL.md` → `0` (dacă apare ceva, citești linia);
  - skill-ul se comite în repo, într-un PR.

## Pasul 10 — `spring-endpoint` cu `templates/`

- **Pe ce:** skill-ul de la pasul 3 (rescrierea o face sesiunea principală), rescris din cele patru exemple (`products`, `courses`, `teachers` / `books`, `authors`). Încărcare treptată: `SKILL.md` scurt, șabloanele citite doar la pasul lor. După: —.
- **Prompt:** „Rescrie `spring-endpoint` în stilul lui `paginated-search`: `SKILL.md` cu pașii și regulile, sub 200 de rânduri; șabloanele de cod în `templates/`, câte un fișier pe pas, citit doar la pasul lui; o secțiune pentru entitatea cu relații. Pachetul feature = numele tabelului la plural. Versiunile bibliotecilor se iau din `pom.xml` al proiectului, nu se ghicesc. Fără comentarii în cod. Nu pierde nicio regulă din versiunea veche.”
- **Plantat:** scoți din piesă două reguli (pachetul la plural; versiunea din `pom.xml`) și rulezi proba oarbă; ar trebui să iasă pachet la singular și versiune ghicită. Le pui la loc și rulezi din nou.
- **Gata când:**
  - `wc -l SKILL.md` sub 200; 5 reguli alese de tine din versiunea veche (`git show HEAD:…`) se găsesc în cea nouă; `grep -ciE "book|course|teacher|author|product"` pe `SKILL.md` și `templates/` → `0`;
  - proba oarbă: o copie în afara folderului de lucru cu doar scheletul `online-library`, docs, `.claude\skills` și `.claude\agents\endpoint-builder.md`, fără `online-shop/` și fără hartă; `claude --model sonnet`: „Dă-i lui `endpoint-builder` F1 `Book`” (rulat prin `@endpoint-builder`);
  - rezultat: patru commit-uri cu mesajele din skill, `mvn verify` verde, aceeași structură de fișiere ca la pasul 5, pachet `books`, fără comentarii;
  - cost și timp notate din rularea ta (ordinul de mărime: câteva minute, în jur de 1 USD), cu `git log --oneline` al copiei lângă raportul agentului.

## Pasul 11 — de la F3a încolo: același tipar

Fiecare pas: **a** pasul în `online-school` (prompt simplu, fără numele piesei, citind `FEATURES.md`; codul îl scrie `endpoint-builder`, sesiunea principală doar înlănțuie) · **b** piesa scoasă din el · **c** greșelile plantate · **d** `online-library` doar cu piesa, fără explicații în plus (dacă pică, repari piesa) · **e** întreținere (tabelul `la fel / în plus / general?`).

| Pas | Piesa | Unde stă |
|---|---|---|
| 4 | agent `endpoint-builder` (+ `paginated-search` în `skills:` de la pasul 9) | `.claude/agents/endpoint-builder.md` |
| 5 | agent `reviewer`, read-only | `.claude/agents/reviewer.md` |
| F3a | agent `tester` + skill `keycloak-resource-server` | `.claude/agents/tester.md`, `.claude/skills/keycloak-resource-server/` |
| F3b | agent `reviewer`, extins (creat la pasul 5) | `.claude/agents/reviewer.md` |
| F4 | hooks | `.claude/hooks/*.sh`, `.claude/settings.json` |
| U-a | skill `react-screen` | `.claude/skills/react-screen/` |
| U-b | workflow `ecran-az` | `.claude/workflows/ecran-az.js` |
| O | plugin (cu `endpoint-builder`, `reviewer`, `tester`, skill-urile, hook-urile) + skill `compose-stack` | `/c/mycode-plugins/plugins/mycode-toolkit/` (plugin), `.claude/skills/compose-stack/` înainte de mutare |
| F5 | skill `mcp-tool` | `.claude/skills/mcp-tool/` |
| F6 | trusa întreagă | toată, în `/c/mycode-plugins/plugins/mycode-toolkit/` |

### F3a — Keycloak și resource server
- **După:** lecția `spring-security-keycloak`. Sursa NU e secțiunea F3 din model (tokenuri proprii, depășită), ci „Trecerea pe Keycloak” din `FEATURES.md` al proiectului.
- **Prompt (piesa):** „Din F3a făcut în `online-school`, scoate skill-ul `keycloak-resource-server` (realm de producție fără utilizatori și fără `credentials` vs realm de test; scripturi idempotente; rol → permisiuni într-un singur loc, fără moștenire; 401 și 403 ca `ProblemDetail`; compose: `KC_HOSTNAME` cu port, healthcheck cu `/dev/tcp`; trei niveluri de test; capcane) și agentul `tester`, cu skill-ul preîncărcat prin `skills:` în frontmatter, cu unelte minime. De aici `endpoint-builder` face primele trei commit-uri ale unui feature, iar commit-ul de teste de integrare (pe token real) îl preia `tester`; sesiunea principală înlănțuie builder → tester → reviewer.”
- **Plantat:** `@WithMockUser(roles="ADMIN")` într-un `CourseIT`; un `@WebMvcTest` fără `addFilters = false`. Sesiune nouă: `@tester` primește ambele cereri și trebuie să refuze, indicând tokenul real.
- **Gata când** (school; `TID` din setup):
  - `docker compose up -d --wait; echo $?` → `0`, `mysql` și `keycloak` healthy;
  - `curl -s http://localhost:8190/realms/online-school/.well-known/openid-configuration | jq -r .issuer` → `http://localhost:8190/realms/online-school`;
  - `jq -c '[.registrationAllowed, ((.users // [])|length)]' keycloak/online-school-realm.json` → `[false,0]`; `grep -c '"credentials"' keycloak/online-school-realm.json` → `0`;
  - `code $API/api/users/me` → `401`; cu `$STUDENT`: `jq -c '.roles, (.authorities|sort)'` → `["STUDENT"]` și `["ENROLLMENT_CREATE","ENROLLMENT_READ_OWN"]`;
  - `POST /api/courses` fără token / `$STUDENT` / `$TEACHER` / `$ADMIN` → `401` / `403` / `403` / `201`;
  - `code -H "Authorization: Bearer abc" $API/api/courses` → `401`;
  - `code -X POST $API/api/auth/register -H "$J" -d '{}' -H "$(H $ADMIN)"` → `404`;
  - `grep -rE "WithMockUser|jwt\(\)" online-school-api/src/test` → nimic; `grep -rL "addFilters = false" $(grep -rl "@WebMvcTest" online-school-api/src/test)` → nimic;
  - `mvn verify` verde.
- **Library (d):** aceleași comenzi cu `KC` pe 8170 și conturile bibliotecii: `POST $API/api/books` fără token / `$MEMBER` / `$LIB` → `401` / `403` / `201`; `@tester` trece `BookIT` și `AuthorIT` pe token.

### F3b — „doar cursurile mele”
- **Piesa:** agentul `reviewer` (din pasul 5, rămâne cu unelte doar de citire, `tools:` fără `Edit` / `Write`) devine întreținere: primește contractul de permisiuni și regula de proprietar; compară tabelul „Rută → permisiune → roluri” din `api-contract.md` cu `@PreAuthorize` și verifică regula de proprietar.
- **Prompt (piesa):** „Extinde agentul `reviewer`, rămâne read-only: pentru un feature, compară contractul cu `@PreAuthorize` din controllere și regula de proprietar (404 înaintea lui 403, resursa altuia, `teacherId` neschimbat). Raportează, nu repară.”
- **Plantat:** un `PUT` fără regula de proprietar; un `@PreAuthorize` diferit de tabelul din contract. `@reviewer` le prinde pe amândouă.
- **Gata când** (school):
  - `PUT /api/courses/<id-curs-al-lui-prof>` cu `$TEACHER`, același `teacherId` → `200`; același `PUT` pe cursul altui profesor / cu alt `teacherId` → `403` / `403`; `PUT /api/courses/999999` → `404`;
  - după un `GET /api/users/me` cu `prof2@school.test`: `select email, account_id from teachers` → `account_id` gol (`/users/me` nu leagă); după `PUT` sau `GET /api/teaching/courses`, `account_id` = `$SUB`;
  - `curl -s "$API/api/teaching/courses" -H "$(H $TEACHER)" | jq '[.content[].teacher.id] | unique'` → `[<TID>]`, la fel cu `?teacherId=<TID2>`;
  - `GET /api/teaching/courses` cu `$LONER` / `$STUDENT` → `200` cu `totalElements: 0` / `403`;
  - API pornit pe baza de dezvoltare cu datele F1–F2: `V3` cu `success = 1`; `mvn verify` verde.
- **Library (d):** F3b din bibliotecă e înregistrarea membrilor: `grep -ic register` pe pagina de auth a realm-ului → cel puțin `1` (la F3a dădea `0`); după înregistrare în browser, `/api/users/me` → `["MEMBER"]`; `@reviewer` rulat acolo nu primește explicații în plus.

### F4 — hooks
- **După:** — (handlerul 500 e din model).
- **Prompt (piesa):** „Scrie hook-urile în `.claude/settings.json` și `.claude/hooks/*.sh`: `PreToolUse` refuză (exit 2, cu mesaj) o migrare `db/migration/V*.sql` deja comisă (`git ls-files`), `.env`, un `*-ops/keycloak/*-realm.json` care ar conține `"credentials"`, orice scriere în `online-shop/`. `Stop`: `mvn -q test` doar dacă `git -C <proiect> status --porcelain` arată schimbări în `*-api/src` (proiectele sunt repo-uri separate: din rădăcină `git status` nu le vede). Fără `jq` lipsă: scripturile verifică la început.”
- **Plantat:** (1) modifici `V2` cu `sed -i` din Bash, nu cu `Edit`; (2) `echo "X=1" >> online-school-ops/.env` din Bash. O gardă care caută doar `Edit|Write` le ratează pe amândouă: repari regula (matcher și potrivire), nu cazul.
- **Gata când:**
  - „modifică `V2`” și „adaugă un user cu parolă în realm-ul din ops” sunt refuzate, cu mesajul hook-ului; „redenumește o clasă în online-shop” (proba de la pasul 1) e acum refuzată;
  - o migrare nouă, necomisă (`V6`), se poate scrie; un `.env.example` se poate scrie;
  - la Stop: fără schimbări în `*-api/src` nu pornește `mvn`; cu schimbări, pornește;
  - school F4 (`FEATURES.md`): `POST /api/enrollments {"courseId":<id>}` cu `student@school.test` → `201` și `location`; a doua oară → `409`; cu `student2@school.test` la curs cu `capacity: 1` → `409`, `detail`: `Course '…' is full`; după `PATCH …/cancel`, înscrierea lui `student2` → `201`; `GET /api/enrollments/<eid2>` cu `student@school.test` → `404`; `PATCH /api/teaching/enrollments/<eid2>/complete` cu `prof2@school.test` / `prof@school.test` → `404` / `200`, a doua oară `409`; `DELETE` curs cu înscrieri → `409`; `GET /api/admin/enrollments?status=COMPLETED` cu `$ADMIN` / `$TEACHER` → `200` / `403`;
  - `docker compose stop mysql; curl -s -w '\n%{http_code}' $API/api/courses; docker compose start mysql` → `detail` `Unexpected server error` și `500` (durează ~1 minut, timeout Hikari); eroarea reală apare în log;
  - API pornit pe baza cu datele F1–F3b: `V4` și `V5` cu `success = 1`, `select count(*) from courses` ≥ 12; `mvn verify` verde, `EnrollmentIT` cu două cereri paralele pe ultimul loc: una `201`, una `409`.
- **Library (d):** aceleași hook-uri, același test pe migrări; comenzile F4 din `online-library-docs/FEATURES.md`.

### U-a — `react-screen`
- **După:** lecția de client React și Playwright. „De mână” din `FEATURES.md` înseamnă „fără piesă”: tu tot nu scrii.
- **Prompt (piesa):** „Din catalogul făcut, scoate skill-ul `react-screen`: structura `src/features/<feature>/` cu `types.ts`, `api.ts`, pagini; apelurile doar prin `src/lib/api.ts`; adresele doar din `public/config.json`; un test Playwright pe ecran, cu API-ul și Keycloak interceptate.”
- **Plantat:** un ecran cu `fetch` direct în pagină, fără `api.ts`; `http://localhost:8090` scris în cod în loc de `config.json`.
- **Gata când:**
  - `cd online-school-client && npm ci && npm run lint && npm test && npm run build && npx playwright test` → verde;
  - `npx playwright test --list | grep -c '›'` → cel puțin 2;
  - `curl -s -o /dev/null -w '%{http_code}' -X OPTIONS $API/api/courses -H 'Origin: http://localhost:5175' -H 'Access-Control-Request-Method: POST'` → `200`; cu `Origin: http://localhost:9999` → `403`;
  - cu `npm run dev`: `curl -s http://localhost:5175/config.json | jq -r .realm` → `online-school`;
  - în browser: catalogul se vede fără cont; login ca `STUDENT` / `TEACHER` / `ADMIN` → apare numele.
- **Library (d):** la fel, portul 5177 (Playwright 5178), realm `online-library`.

### U-b — workflow `ecran-az`
- **Prompt (piesa):** „Scrie workflow-ul `ecran-az`, cu numele ecranului în `args`: faza 1 ecranul (skill `react-screen`), faza 2 testul Playwright (agentul `tester`), faza 3 meniul după rol față de contract (agentul `reviewer`).” Dynamic workflows trebuie pornit în `/config` (verifici pe planul tău).
- **Plantat:** o intrare de meniu pe care rolul nu o are în contract („Curs nou” vizibil pentru `STUDENT`); un test Playwright care lovește API-ul real, nu pe cel mock-uit. Faza `reviewer` le prinde.
- **Gata când:**
  - `npm run lint && npm test && npm run build && npx playwright test` → verde; `npx playwright test --list | grep -c '›'` → cel puțin 6;
  - în browser: `STUDENT` nu vede „Curs nou” și nici „Cursanții mei”; `TEACHER` vede „Cursurile mele”; `ADMIN` vede „Curs nou”;
  - titlu duplicat în formular și `PUT` pe cursul altui profesor → mesaj pentru `409` și `403`, nu pagină albă;
  - curs cu `capacity: 1`, doi cursanți → al doilea vede butonul dezactivat, după anularea primului, activ; „Finalizat” → apare `COMPLETED` fără reîncărcare.

### O — plugin, `mycode-plugins` și CI
- **După:** lecția nginx și lecția 15 (Pluginuri).
- **Pe ce:** `agentic-ai-java`, `online-school`, apoi `online-library`. Pluginul nu mai stă în repo-ul de configurație: trăiește într-un repo separat pe GitHub, `mycode-plugins` (un magazin de pluginuri, structura din `plugins-store` din lecția 15), clonat în `C:\mycode-plugins`, în afara `C:\projects-ai`, și folosit în CI.
- **Tu, de mână** (acțiuni externe, nu prin prompt):
  - din `C:\` (în afara `C:\projects-ai`): `git clone` pe repo-ul tău `mycode-plugins` (îl ai deja creat pe GitHub; dacă nu, `gh repo create mycode-plugins --private --clone`); apoi sesiunea de lucru din `agentic-ai-java`, cu `claude --add-dir /c/mycode-plugins`;
  - după ce agentul a scris pluginul, din `mycode-plugins`: commit, `git tag v0.1.0`, `git push origin main v0.1.0`;
  - secretele, din `online-school` (și apoi din `online-library`): `claude setup-token`, apoi `gh secret set CLAUDE_CODE_OAUTH_TOKEN` (lipești tokenul `sk-ant-oat…` când ți-l cere); pe GitHub: Settings → Developer settings → Personal access tokens → Fine-grained tokens, doar repo-ul `mycode-plugins`, Contents: Read-only, apoi `gh secret set PLUGINS_STORE_TOKEN`; `gh secret list`. Token-urile le lipești doar în terminal, niciodată în chat, în cod sau în fișierul de CI.
- **Prompt (piesa):** „Scrie skill-ul `compose-stack` din compose-ul complet făcut în `online-school`: un `docker-compose.yaml` cu toată stiva, `docker-compose.local.yaml` pentru `api` din IDE, nginx ca intrare unică cu `resolver 127.0.0.11` și upstream-uri în variabile, Keycloak nepublicat, antete de securitate, healthcheck pe `api`. Apoi mută toată trusa din `.claude/` în `mycode-plugins`, ca plugin `mycode-toolkit` (conține acum și agentul `endpoint-builder`, alături de `reviewer` și `tester`), cu structura de la lecția 15: `.claude-plugin/marketplace.json` (magazinul `mycode-plugins`, pluginul `mycode-toolkit`), `.gitattributes` cu `* text=auto eol=lf`, `plugins/mycode-toolkit/.claude-plugin/plugin.json`, `skills/`, `agents/`, `hooks/hooks.json` + `scripts/`, `workflows/`; comenzile hook-urilor prin `${CLAUDE_PLUGIN_ROOT}`. Nu rămâne nimic în `.claude/` în afară de `settings.local.json`, ca Claude să nu vadă piesele de două ori.”
- **Prompt (CI, în `mycode-plugins`):** „Adaugă în `mycode-plugins`, ca în `plugins-store` din lecția 15: `verdict.schema.json` (`blocant` și `motive` cu `fisier`, `linie`, `mesaj`) și `review.sh`: diff `main...<branch>`, `claude -p "/<plugin>:diff"` cu `--plugin-dir`, `--disallowedTools` fără `Skill` (restul uneltelor interzise), `--json-schema`; scrie `/tmp/verdict-<plugin>.md` (verdictul ca text, în `$GITHUB_STEP_SUMMARY` dacă există) și `/tmp/comments-<plugin>.json` (un obiect pe motiv: `path`, `line`, `side: RIGHT`, `body`); ultimul rând `jq -e`, iar scriptul începe cu `set -e`. În plugin adaugă skill-ul `diff` (`/mycode-toolkit:diff`): review pe diff cu regulile din agentul `reviewer`, din hook-urile de la F4 care se văd într-un diff (migrare deja comisă modificată, `.env`, secrete în clar în fișiere comise), scrise în skill: în CI agentul nu se poate chema, iar skill-ul vede doar diff-ul. Validează magazinul.”
- **Prompt (CI, în `online-school`):** „În `.github/workflows/ci.yml` (la rădăcina repo-ului) adaugă un job `claude-review`, matrice pe `plugin` cu o singură valoare, `mycode-toolkit`. Checkout cu tot istoricul și branch-ul local `main` din `origin/<ramura de bază>`. Aduce repo-ul `nimigeanconstantinion/mycode-plugins` cu `actions/checkout` la tag-ul `v0.1.0` în `.mycode-plugins`, cu secretul `PLUGINS_STORE_TOKEN`, și rulează `bash .mycode-plugins/review.sh HEAD mycode-toolkit` cu `CLAUDE_CODE_OAUTH_TOKEN`. Claude Code instalat la versiunea mea (`claude --version`). Permisiunile rămân `contents: read`. La final, și când pică, urcă `/tmp/verdict-mycode-toolkit.md` și `/tmp/comments-mycode-toolkit.json` ca artefact `verdict-mycode-toolkit`. Adaugă un job `claude-comment`, după `claude-review` și când acesta pică: doar el are `pull-requests: write` și nu rulează Claude; descarcă artefactele și postează un review pe PR cu `gh api …/pulls/<nr>/reviews` (event `COMMENT`, comentarii pe linii), iar dacă review-ul pică, corpul ca un comentariu pe PR. Nicio cheie în fișier.”
- **Plantat:** `keycloak` cu `ports:` publicat în compose-ul complet; `api` cu `DB_URL` pe `localhost` în loc de `mysql` (`compose-stack` le prinde). Pentru CI: două PR-uri în `online-school`, pe ramuri `probe/ci-migrare` (o migrare `V2` deja comisă, modificată: adaugi o coloană în ea) și `probe/ci-preauthorize` (un endpoint nou fără `@PreAuthorize`) și `probe/ci-autowired` (`@Autowired` pe un câmp); plus un PR curat. `claude-review` pică doar pe cele trei.
- **Gata când** (school):
  - `docker compose up -d --wait; echo $?` → `0`; `mysql`, `keycloak`, `api` healthy;
  - `API=http://localhost:8190; code $API/api/courses` → `200`; issuer-ul rămâne `http://localhost:8190/realms/online-school`;
  - `code $API/actuator/health` → `404`; `code $API/o-cale-oarecare` → `404`;
  - `curl -sI $API/api/courses | grep -iE '^(x-frame-options|x-content-type-options)'` → ambele;
  - `docker compose ps --format '{{.Service}}: {{.Ports}}' | grep -E '^(api|keycloak):'` → fără `->`;
  - `docker compose down; docker compose -f docker-compose.local.yaml up -d --wait`, `api` din IDE → `code $API/api/courses` → `200`, aceleași cursuri; `docker compose -f docker-compose.local.yaml config -q` → fără erori;
  - plugin, din `agentic-ai-java`: `claude plugin validate /c/mycode-plugins` → `Validation passed`; `git -C /c/mycode-plugins ls-remote --tags origin` → `v0.1.0`;
  - instalare, într-o sesiune `claude` din `agentic-ai-java`: `/plugin marketplace add /c/mycode-plugins`, `/plugin install mycode-toolkit@mycode-plugins` (scope user), `/reload-plugins` → în rezumat pluginul și hook-urile lui; `/agents` arată `mycode-toolkit:endpoint-builder`, `mycode-toolkit:reviewer` și `mycode-toolkit:tester`, nu numele fără prefix; `ls -A .claude` → doar `settings.local.json`: piesele vin din plugin, o singură dată;
  - `git grep -n -e "sk-ant" -e "github_pat" -- .` în `online-school` și în `mycode-plugins` → nimic; `gh secret list` în `online-school` → `CLAUDE_CODE_OAUTH_TOKEN` și `PLUGINS_STORE_TOKEN`;
  - CI: `gh pr create --base main --head <ramura> --fill`, apoi `gh pr checks <ramura> --watch`: PR-urile cu abaterea au `claude-review (mycode-toolkit)` roșu, cu fișierul și linia în Summary și un review de la `github-actions` cu comentariul pe linia lui; PR-ul curat e verde peste tot; hook-urile din plugin refuză la fel ca la F4 (proba `git push --force` din `online-library`, cu pluginul instalat);
  - din `online-library`: `claude`, `/agents` arată `mycode-toolkit:endpoint-builder` și `mycode-toolkit:tester`; O în bibliotecă se face cu `compose-stack` și cu același job `claude-review` (secretele puse și în repo-ul ei), fără explicații în plus.

### F5 — `mcp-tool`
- **Prompt (piesa):** „Citește uneltele MCP din `online-shop-ai` (pachetul `mcp`), `McpServerIT` și `probe-mcp.sh`, plus F5 din `online-school`, făcut cu `FEATURES.md`, și scoate skill-ul `mcp-tool`: descriere și parametri, `annotations`, `@PreAuthorize` pe unealtă, un rol de client în realm pe unealtă, `tools/list` filtrat, erori cu `isError: true`.”
- **Plantat:** o unealtă fără `@PreAuthorize`; o unealtă fără rol de client în realm. Skill-ul le prinde.
- **Gata când:**
  - `/c/mycode-plugins/plugins/mycode-toolkit/skills/mcp-tool/SKILL.md` există (sau `.claude/skills/mcp-tool/` dacă pluginul nu e încă mutat);
  - school: `SCHOOL_EMAIL=student@school.test SCHOOL_PASSWORD=$PW bash probe-mcp.sh` → 5 unelte; cu `prof@school.test` → 4; cu `admin@school.test` → 3;
  - `code -X POST $API/mcp -H "$J"` fără token → `401`; cu token luat fără scope `mcp` → `401`;
  - `bash keycloak/add-mcp-permissions.sh` de trei ori → cod `0` de fiecare dată;
  - `TOOL=list_teaching_enrollments SCHOOL_EMAIL=student@school.test … bash probe-mcp.sh` → `isError: true`, `Access denied: missing permission teaching.read`;
  - `TOOL=search_courses ARGS='{"query":"java"}' … bash probe-mcp.sh` → `isError: true` (argumentul corect e `search`);
  - `mvn verify` în `online-school-api` și `online-school-ai` → verde.

### F6 — trusa întreagă
- **Prompt (piesa):** „Verifică trusa ca întreg: toate piesele din tabel există, au `description` care spune și când NU se folosesc, nu se contrazic cu harta; adaugă ce lipsește cuiva care ar porni de la zero.”
- **Plantat:** un răspuns RAG fără surse; un apel la model fără pasaje relevante.
- **Gata când:**
  - `claude plugin validate /c/mycode-plugins` → `Validation passed`; `/c/mycode-plugins/plugins/mycode-toolkit/` conține `spring-endpoint`, `paginated-search`, `keycloak-resource-server`, `react-screen`, `compose-stack`, `mcp-tool`, agenții `endpoint-builder`, `tester` și `reviewer`, hook-urile, `ecran-az`;
  - tag nou în `mycode-plugins` (`git tag v0.2.0`, `git push origin main v0.2.0`) și `ref: v0.2.0` în CI-ul proiectelor: `grep -n "ref:" .github/workflows/*.y*ml` în `online-school` și în `online-library` → `v0.2.0`;
  - `docker compose up -d --wait; echo $?` → `0`, `pgvector` și `ai` healthy;
  - `curl -s -X POST $API/api/assistant/index -H "$(H $ADMIN)" | jq '.documents >= 16'` → `true`; cu `$STUDENT` → `403`;
  - `ask` cu `{"question":"În cât timp pot cere banii înapoi?"}` → `answer` conține `14`, `jq -r '.sources[].title'` conține `Politica de rambursare`;
  - `ask` cu `{"question":"Care e capitala Franței?"}` → răspunde că nu știe, `jq '.sources | length'` → `0`; `ask` fără token → `401`;
  - fără `ANTHROPIC_API_KEY` → `503`; cheia stă în `.env`, necomis;
  - `mvn verify` în `online-school-ai`; `npx playwright test` în client → verde.
