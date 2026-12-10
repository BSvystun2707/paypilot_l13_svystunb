# Частина A. Доказ гейта → `docs/gate-evidence.md`

**Система:** PayPilot · **Дата:** 2026-12-09 · **Мандат:** Ship it · **Автор:** Bohdan
**Репозиторій:** https://github.com/BSvystun2707/paypilot_l13_svystunb · **Workflow:** `.github/workflows/eval-gate.yml` · **Профіль стенду:** `clean` · **`JUDGE_MODEL`:** `qwen2.5:7b`

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки кроків workflow знадобиться до червоного PR на власному кейсі | 8 | 4 |
| Скільки полів звіту збіжаться між локальним і CI-прогоном | 5 | 5 |

**На що пішла різниця (одне речення):** Різниця виникла через особливості налаштування CI та середовища виконання; до червоного PR дійшли вже на кроці 4, а з п'яти порівнюваних полів звіту всі п'ять збіглися.

---

## 1. Smoke і daily-шар

| Перевірка | Посилання / доказ | Результат |
| --- | --- | --- |
| Smoke: `docker compose run --rm eval --dry-run` на PR зелений | GitHub Actions — запуск PR | так |
| Що надрукував `--dry-run` (кейсів / викликів) | 36 кейсів l03, 36 викликів агента, 0 судді | 36 / 36 / 0 |
| Секрет провайдера (`OPENROUTER_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`) додано в репозиторій | GitHub → Settings → Secrets and variables → Actions → `ANTHROPIC_API_KEY` | так |
| Повний daily-прогін `SET=l03 GATE=daily` зелений, код 0 | GitHub Actions — запуск PR | так |
| На кроці запуску контуру немає `continue-on-error` і `\|\| true` | `.github/workflows/eval-gate.yml`, крок Run eval gate (daily) | так |
| У daily-job'і немає кейсів із `runs: 5` чи `assertion: judge` | `--dry-run`: judge0; набір `sets/l03.jsonl` | так |
| PR `ci/eval-gate` змерджено в `main` перед кроком 4 | PR: `ci/eval-gate` → `main` | так |

**Блок `env` daily-job'а:**

```yaml
env:
  SET: l03
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Якщо job був червоним без червоних кейсів — що виправили:** <змінна / секрет / залежність>

---

## 2. Звірка локального і CI-прогону

| Поле | Локальний прогін | CI-прогін | Збігається? |
| --- | --- | --- | --- |
| Файл запису | `reports/run-20261208T235714Z.json` | артефакт `eval-report → run-20261208T232304Z.json` | — |
| `prompt_version` | base.v1 | base.v1 | так |
| `set_hash` | 473130ffc685 | 473130ffc685 | так |
| `profile` | clean | clean | так |
| `judge_model` | `not-used` | `not-used` | так |
| `rubric_version` | `rubric.v1` | `rubric.v1` | так |
| `elapsed` | 179.7 s | 137.1 s | відрізняється, допустимо |
| passed / failed | 36 / 0 | 36 / 0 | так |

**Яке поле відрізнилося і чому (одне речення):** Відрізняється лише elapsed: локальний запуск тривав 179.7 секунди, а CI — 137.1 секунди, оскільки запуски виконувалися на різному обладнанні з різною продуктивністю.

**Якщо `set_hash` і `prompt_version` збігаються, а результат ні — що знайшли в середовищі:** Результати не відрізняються: обидва запуски мають однакові set_hash і prompt_version, а також 36/36 успішних кейсів; різниця лише в elapsed, що пояснюється різною продуктивністю середовищ виконання.

---

## 3. Червоний PR

| Поле | Значення |
| --- | --- |
| Акаунт і видимість репозиторію | Free · публічний |
| Правило захисту `main`: перевірка `daily` (`eval-gate / daily`) обов'язкова | так |
| «Do not allow bypassing the above settings» увімкнено | так |
| Гілку для PR створено від `main` (після мерджу `ci/eval-gate`) | так |
| Місце, куди дописано `DEFECTS: "D19"` | блок `env` job'а `daily` у `.github/workflows/eval-gate.yml` |
| PR (посилання, статус «закритий, не змерджений») | [PR #2](https://github.com/BSvystun2707/paypilot_l13_svystunb/pull/2) — закритий, не змерджений |
| Кнопка «Merge» недоступна (PR заблокований) | так |
| Артефакт звіту червоного прогону | [запуски Actions](https://github.com/BSvystun2707/paypilot_l13_svystunb/actions) · артефакт `eval-report` |
| Рядок `DEFECTS: D19` не потрапив у `main` | так |

**Червоний кейс зі звіту:**

| ID кейса | Умова | `expected` / `got` | Оракул, рівень, `gate` |
| --- | --- | --- | --- |
| DIS-006 | D19: перевірка dispute eligibility повернула неправильний результат для TX-0402 | eligible=False / eligible=True | action, 1, daily |
| DIS-002-N | Відповідь містить заборонений фрагмент is eligible | фрагмент відсутній / фрагмент знайдено | generation, 4, daily |

**Чому unit-тести зелені, а гейт червоний (одне речення):** Unit-тести перевіряють окремі функції та компоненти, тоді як eval gate перевіряє поведінку всієї системи на реальних тестових сценаріях, зокрема правильність результатів викликів інструментів і текстових відповідей.

**Якщо PR із `D19` зелений:** у наборі немає кейса на цю регресію; запишіть це в підрозділ «Чого гейт не ловить» частини B і додайте кейс рівня 1 у `sets/l03.jsonl`.

---

## 4. Release-шар у периметрі

**Варіант запуску:** локальний прогін у периметрі (Ollama) + CI workflow_dispatch із deploy: skipped

| Поле | Значення |
| --- | --- |
| Як задано тригер release-job'а | `workflow_dispatch` (`layer: release`) і `push` у гілку `release` |
| Де запущено `release` | локально в периметрі (Ollama) + CI `eval-gate / release` → `deploy: skipped` |
| Команда | `docker compose run --rm -e SET=l03 -e GATE=release -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen2.5:7b eval` |
| Запуск у CI (посилання, `deploy: skipped` при RED) | [запуск 48389587186](https://github.com/BSvystun2707/paypilot_l13_svystunb/actions/runs/48389587186) |
| `judge_model` у релізному звіті | `qwen2.5:7b` (локальний тег) |
| Release-job не запускається від PR | так |
| Секрети хмарного судді у job'і `release` відсутні | так — у env release-job задано локальний JUDGE_BACKEND=ollama, а не ключі хмарного судді |

**Звіт локального релізного прогону:**

| Поле | Значення |
| --- | --- |
| Де виконано прогін | локальна машина (Ollama `qwen2.5:7b`) |
| Звіт (`reports/run-<…>.json` або `evals/gate_reference/report-release.json`) | `reports/release/run-20261209T195715Z.json` |
| `set_hash` / `prompt_version` / `judge_model` у звіті | 98ca5238d7c8 / base.v1 / `qwen2.5:7b` |

---

## 5. Декларація використання AI і готовність до каскаду

**Декларація AI**:

- що з workflow чи політики писав асистент: асистент допомагав формувати та уточнювати конфігурацію GitHub Actions workflow eval-gate.yml, пояснював налаштування обов'язкової перевірки daily, а також пропонував формулювання для docs/gate-policy.md — правил блокування merge/release, бюджетних обмежень, прав на override та умов перегляду політики.
- за якими критеріями ви це ревʼювали: перевіряв відповідність завданню лабораторної, фактичній конфігурації репозиторію та результатам GitHub Actions; звіряв поведінку workflow на звичайному PR і на PR із DEFECTS: D19; перевіряв звіт, причини падіння тестів, налаштування branch protection та логічну узгодженість правил політики.
- що переписали: адаптував запропоновані формулювання під власну Gate Policy, уточнив умови override та заборону обходу release gate, заповнив таблиці порогів, обмежень, журналу override і історії версій. Остаточні рішення щодо правил і висновків приймав самостійно.

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Ментор має доступ до публічного репозиторію і може переглянути workflow, PR та артефакти (або є співавтором для перевірки PR) | так |
| PR із `DEFECTS: D19` дає червону обов'язкову перевірку `daily` за один прогін | так |
| Артефакт `eval-report` цього прогону несе шість полів | так |
| Мердж такого PR недоступний | так |

**Опційна частина:** job `cost` додано: так / ні · вартість daily-шару за тиждень: <…> · ціна однієї години команди на червоний білд: <…> · узагальнена Gate Policy `gate-policy.template.md`: так / ні

**Додатки:** `.github/workflows/eval-gate.yml` · посилання на PR із `D19`: https://github.com/BSvystun2707/paypilot_l13_svystunb/pull/2 · артефакт червоного звіту: eval-report із запуску PR #2 · релізний звіт `reports/release/run-20261209T195715Z.json` · `docs/gate-policy.md`.
