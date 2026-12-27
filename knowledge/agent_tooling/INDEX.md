# agent_tooling

Werkzeuge bauen, auf deren Ausgabe sich ein Agent oder ein Mensch verlaesst.
Nicht modellspezifisch: es geht um Pruefwerkzeuge, Messwerkzeuge und
Vorbedingungspruefungen.

Der rote Faden aller Einträge: **ein Pruefwerkzeug, dessen eigener Fehler wie
ein Befund am Geprueften aussieht, ist die gefaehrlichste Sorte.** Es wird
geglaubt, weil es wie eine Messung aussieht.

Stand 2026-10-07. Ein Eintrag je Datei.

| Eintrag | Typ | Status |
|---|---|---|
| [A GPU library that times its kernels at every start breaks repeatability, although all seeds and deterministic switches are set](findings/gpu-library-autotuning-breaks-repeatability.md) | befund | gemessen |
| [Two new things from another place found a fault that eleven test things had hidden](findings/test-a-finished-tool-on-new-things-from-another-place.md) | befund | gemessen |
| [Agent Skills: cheap to load and shared by all our agents, but only as good as the description, the size and the test](findings/agent-skills-what-they-give-and-what-they-cost-2026-11.md) | befund | vorschlag |
| [MAVE: an agent rebuilds a film shot as an editable 3D scene in Blender, each step checked against measured evidence (preprint, code not released yet)](findings/mave-editable-3d-blockouts-from-film-shots.md) | befund | vorschlag |
| [Three weeks of logs of one agent workstation: request errors fell from 27 % to 0.6 %, the open gaps are a full disk, alarm noise and slow repair](findings/agent-station-reliability-trend-2026-11.md) | befund | vorschlag |
| ["This log holds no text" is a claim to measure; a daily note with counts replaces a new shared log](findings/log-without-text-is-a-claim-to-measure-daily-counts-instead-of-a-new-log.md) | befund | vorschlag |
| [A nightly error report does not repair anything: known faults stayed open for 8 days; a memory rewrite must be measured by what it keeps](findings/agent-system-check-nightly-reports-need-a-build-loop.md) | befund | vorschlag |
| [A hub model can write narrated explainer films under a harness; blind code on private data needs checks a data gate cannot give](findings/model-hub-writes-explainer-films-under-a-harness.md) | befund | vorschlag |
| [Public code knows no dataset; dataset rules live next to the data](rules/public-code-knows-no-dataset.md) | regel | getragen |
| [Python environment on a shared machine: isolate it (user site, login node, venv, stale editable, $?)](rules/python-env-isolation-on-shared-clusters.md) | regel | getragen |
| [Nur wenige Suchdienste antworten aus diesem Netz; SEC-EDGAR-Volltext liefert die Primaerquellen](findings/sec-edgar-fulltext-search-is-the-reachable-primary-source.md) | befund | vorschlag |
| regel | [release-test-means-fresh-machine-with-release-assets](rules/release-test-means-fresh-machine-with-release-assets.md) | Installierbar = frische Umgebung nur mit README + Gewichte vom Release, CI auf fremdem Runner, jede CLI-Option einmal; fand den stummen FSL-Haenger ohne FSLDIR; 17.10.2026 erneut von 0 gruen (6 Bloecke, 3 h 55, F1 0,963 der Bauspielzeug-Beispiele ist kein Ergebnis) | getragen |
| regel | [pip-freeze-is-not-an-install-file](rules/pip-freeze-is-not-an-install-file.md) | pip freeze ist Protokoll, keine Installationsdatei (+cu124, %2B); minimal gepinnt + Test aus frischem Clone bis zum Selbsttest, Log ins Repo | getragen |
| [Datenumzug: umbenennen, Symlink zurueck, Protokoll](rules/data-move-by-rename-symlink-and-protocol.md) | regel | vorschlag |
| [When asked to explain a task: an explanation video like this](rules/explanation-video-is-the-standard.md) | regel | vorschlag |
| [Explain results as a narrated HTML deck, one audio file per slide](rules/narrated-html-deck-one-audio-per-slide.md) | regel | vorschlag |
| [Live lecture deck: one click = one point with its animation and voice; presenter view timed to the second](rules/lecture-deck-presenter-standard.md) | regel | vorschlag |
| [Archivstufe: kopieren, beide Seiten hashen, dann Symlink](rules/archive-tier-copy-hash-both-sides-then-symlink.md) | regel | vorschlag |
| [Ergebnis-Repo braucht eine Nachvollziehbarkeitskarte](rules/traceability-map-for-a-results-repo.md) | regel | vorschlag |
| [Kein Rueckfallwert ohne eine Zeile, die ihn benennt](rules/no-silent-fallback-values.md) | regel | getragen |
| [Leer ist nicht fehlend](rules/empty-is-not-missing.md) | regel | getragen |
| [Unbekannt ist kein Wert in einem Vergleich](rules/unknown-is-not-a-value-in-comparisons.md) | regel | getragen |
| [Erstmessung ist keine Veränderung](rules/first-measurement-is-not-a-change.md) | regel | getragen |
| [Gerechnetes und Gemeintes müssen auseinanderzuhalten sein](rules/computed-and-judged-must-stay-separable.md) | regel | getragen |
| [Agenten-Werkzeuge nach Aufgabenform schneiden](rules/agent-tools-by-task-shape.md) | regel | vorschlag |
| [Werkzeugwahl zeigt nur eine Spur am echten Host](rules/tool-choice-needs-host-trace.md) | regel | vorschlag |
| [Skill routet zuerst und schließt mit seiner Checkliste](rules/skill-routes-first-and-closes-its-checklist.md) | regel | vorschlag |
| [Tests belegen Aussagen, nicht Verkabelung](rules/tests-prove-claims-not-plumbing.md) | regel | vorschlag |
| [README of a research package: copy-paste blocks, one figure, hardware last](rules/readme-for-a-research-package.md) | regel | vorschlag |
| [Diagram lines never cross boxes or text: free lanes, then look at the rendered picture](rules/diagram-lines-never-cross-boxes-or-text.md) | regel | vorschlag |
| [Data set handover: one folder per case, the other tool's layout as siblings, no copies](rules/dataset-handover-one-folder-per-case-no-copies.md) | regel | vorschlag |
| [Eine Neustartschleife ist ein Alarm, keine Reparatur](rules/restart-loop-is-an-alarm-not-a-repair.md) | regel | vorschlag |
| [Jede Sperre und zustandsabhaengige Anweisung braucht ein Verfallsereignis](rules/conditions-need-an-expiry-event.md) | regel | vorschlag |
| [Die ersten N einer sortierten Liste sind ein Block](rules/first-n-of-a-sorted-list-is-a-block.md) | regel | vorschlag |
| [Vor dem Probelauf eines fremden Skripts nach Schreibzielen greppen](rules/grep-for-write-targets-before-a-dry-run.md) | regel | vorschlag |
| [Vor der ersten Aenderung an einer fremden Datei sichern](rules/back-up-before-first-edit-of-a-foreign-file.md) | regel | vorschlag |
| [Nachlauf als trap EXIT, dann im Log nachsehen](rules/exit-hook-via-trap-then-verify-in-log.md) | regel | vorschlag |
| [Eine billige Vorpruefung ordnet, sie entscheidet nicht](rules/cheap-precheck-ranks-but-does-not-decide.md) | regel | vorschlag |
| [Vor der Deutung einer gepoolten Zahl die tragenden Faelle zaehlen](rules/count-cases-behind-a-pooled-number.md) | regel | vorschlag |
| [Bausteine gegen ihren Code benennen](rules/name-a-component-against-its-code.md) | regel | vorschlag |
| [Erst die Definition suchen, dann die Differenz deuten](rules/find-the-definition-before-interpreting-a-difference.md) | regel | vorschlag |

## Herkunft

Die neun Regeln vom 2026-10-07 stammen aus der Aufsicht ueber einen lokalen Agenten in
der WMH- und CMB-Linie (Alita, 2026-09-14 bis 2026-09-23): jede aus einem eigenen,
am Code oder Log belegten Vorfall. Status vorschlag, weil nur je ein Vorfall dahintersteht.

Beide Einträge stammen aus dem Bau und der Pruefung von Werkzeugen im Projekt
[local_models](https://github.com/mendeltem/local_models) -- `tools/detect.py`
(Kapazitaetsrechnung) und `alita/werkzeuge/vorflug` (Vorbedingungspruefung eines
Agentenauftrags). Die Pfade und Messwerte stehen dort, hier steht nur, was
uebertragbar ist.

Die drei neueren Eintraege stammen aus der Lageseite
[AI_Lage](https://github.com/mendeltem/AI_Lage), die zehn Schwesterseiten liest
und daraus Thesen und Widersprueche rechnet.

Die vier Regeln vom 2026-10-06 sind aus dem Projekt [rea](https://github.com/morluto/rea)
(Reverse Engineering mit Agenten, MIT) übernommen: Werkzeugdesign, Skill-Aufbau,
Testprüfung. Bei uns nicht gemessen, daher vorschlag.
| regel | [never-edit-a-running-bash-script](rules/never-edit-a-running-bash-script.md) | bash liest Skripte waehrend der Ausfuehrung weiter; ein Edit mitten im Lauf erzeugt Syntaxfehler und verwaiste Ergebnisse; Aenderungen in neue Datei | getragen |
| regel | [gpu-job-needs-cuda-check-in-its-own-env](rules/gpu-job-needs-cuda-check-in-its-own-env.md) | Vor dem Einreihen: cuda.is_available, voller Inferenz-Import, Mini-Lauf mit GPU in GENAU der Umgebung; pkill-Muster nicht woertlich im Kommando | getragen |
| regel | [blackboard-short-protocol-long-html](rules/blackboard-short-protocol-long-html.md) | Tafel-Markdown nur Funktionskern (kurz, ueber das Werkzeug, Nummern stabil); Verstaendliches als gebaute, verlinkte HTML-Seiten mit Plots und Datenschutzfilter | getragen |
| regel | [kill-by-pid-fetched-in-a-separate-command](rules/kill-by-pid-fetched-in-a-separate-command.md) | pgrep/pkill -f trifft die eigene Shell, wenn der Zielname irgendwo im selben Kommando steht (3 Belege, Exit 144); PID in eigenem Kommando holen, dann nackt killen | getragen |
| regel | [case-ids-are-dataset-local-prefix-when-pooling](rules/case-ids-are-dataset-local-prefix-when-pooling.md) | sub-101 gibt es in HCP und VALDO: ohne Praefix ueberschrieben Testfaelle Trainingsfaelle (Leck, 'Test 6' statt 12); praefixieren, Zaehlung pruefen, Kurztest mit Kollision | getragen |
| risiko | [queue-jobs-inherit-the-supervisors-cgroup-limit](risks/queue-jobs-inherit-the-supervisors-cgroup-limit.md) | Trainings in der cgroup des Aufsehers: MemoryHigh drosselt, oomd toetet Aufseher samt Schlange, Restart=always wiederholt es alle 3 min; 30 Kills in 15 h |
| risiko | [idle-interactive-agent-blocks-the-gpu-queue](risks/idle-interactive-agent-blocks-the-gpu-queue.md) | Idle interactive agent session counted as active, GPU queue stood 15 h; interactive counts only if its session log grew in the last 30 min |
| befund | [disk-guard-verified-move-and-compact-literature-search](findings/disk-guard-verified-move-and-compact-literature-search.md) | Move = copy + SHA-256 both sides + delete; grep -q under pipefail reports a match as failure; hourly disk guard pauses (SIGSTOP) below 20 GB; compact literature search over free APIs (3 KB instead of 50 KB) |
| befund | [prompt-skill-practice-quiz-from-single-flaw-items](findings/prompt-skill-practice-quiz-from-single-flaw-items.md) | Prompt-writing quiz: 42 model prompts x 9 single-flaw operators x 5 question types (>1000 items, every combination tested); explained feedback per option, answer-until-correct; writing mode with browser pattern hints because MC samples judgement, not writing; no validated performance test exists; CSS display overrides [hidden] |
| regel | [check-every-cited-source-and-summarise-it](rules/check-every-cited-source-and-summarise-it.md) | Every source: exists (PMID/DOI), PMID belongs to the title, claim in the abstract, one 'Shows:' sentence; agent report had 20/28 real PMIDs on invented titles; tool quellen-pruefen. Measured 2026-10-21: tool catches invented ids and mismatched titles, but passes a real PMID + matching title whose claim is inverted (exit 0, '0 wrong') — identity is checked, the claim is not |
| regel | [rules-that-repeat-become-checks](rules/rules-that-repeat-become-checks.md) | 88 incidents, 8 crashes; 11 kinds repeated despite a rule: smoke test at enqueue, progress watchdog, fallback counter, plausibility, back-off, pre-command hook |
