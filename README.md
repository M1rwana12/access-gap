<p align="center">
  <img src="assets/banner.png" alt="Access Gap · New York City — де найважче дістатися до метро й парків" width="100%">
</p>

<p align="center">
  <a href="https://colab.research.google.com/github/M1rwana12/access-gap/blob/main/access_gap.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a>
  <a href="https://m1rwana12.github.io/access-gap/output/access_gap_map.html"><img src="https://img.shields.io/badge/%D0%BC%D0%B0%D0%BF%D0%B0-%D0%B2%D1%96%D0%B4%D0%BA%D1%80%D0%B8%D1%82%D0%B8_%D0%BE%D0%BD%D0%BB%D0%B0%D0%B9%D0%BD-238b45?logo=leaflet&logoColor=white" alt="Мапа онлайн"></a>
  <img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Folium-77B829?logo=leaflet&logoColor=white" alt="Folium">
  <img src="https://img.shields.io/badge/%D1%82%D0%B5%D1%81%D1%82%D0%B8-14%20passed-2ea44f?logo=pytest&logoColor=white" alt="14 тестів пройдено">
  <img src="https://img.shields.io/badge/Run%20all-%D0%B1%D0%B5%D0%B7%20%D0%BF%D0%BE%D0%BC%D0%B8%D0%BB%D0%BE%D0%BA-2ea44f" alt="Run all без помилок">
</p>

<table align="center">
  <tr>
    <td><img src="assets/avatar.png" alt="Сенчишен Андрій" width="104"></td>
    <td>
      <b>Сенчишен Андрій</b> · <a href="https://github.com/M1rwana12">@M1rwana12</a><br>
      група 6 · SET University<br>
      <sub>Python Programming for AI tasks · індивідуальне завдання</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="#task">Задача</a> ·
  <a href="#result">Результат</a> ·
  <a href="#recommend">Рекомендації</a> ·
  <a href="#map">Мапа</a> ·
  <a href="#run">Запуск</a> ·
  <a href="#data">Дані</a> ·
  <a href="#issues">Проблеми в даних</a> ·
  <a href="#method">Методологія</a> ·
  <a href="#eda">EDA</a> ·
  <a href="#sensitivity">Чутливість</a>
</p>

---

<a id="task"></a>
## 🎯 Задача

Міська рада Нью-Йорка планує **шатл-автобуси до метро** й **нові зелені зони**. Потрібно знайти
**5 поштових зон, де багато людей живе далеко і від метро, і від великих парків**, та обґрунтувати вибір.
Для цього треба очистити дані міста, порахувати відстані, побудувати індекс недоступності, провести EDA,
показати зони на інтерактивній мапі й перевірити, чи стійкий вибір.

<a id="result"></a>
## 🏆 Результат: 5 зон

| | Зона | Район | Мешканців | 🚇 До метро | 🌳 До парку ≥ 5 акрів | Індекс |
|:-:|---|---|--:|--:|--:|--:|
| 🥇 | **11434** South Jamaica / Springfield Gardens / St. Albans | Queens | 65 989 | **3.98 км** | 1.70 км | **83.9** |
| 🥈 | **11429** Queens Village | Queens | 31 780 | **4.26 км** | 2.68 км | **78.5** |
| 🥉 | **11411** Cambria Heights | Queens | 20 930 | **4.52 км** | 2.84 км | **75.6** |
| 4 | **11234** Bergen Beach / Flatlands / Marine Park / Mill Basin | Brooklyn | 95 666 | **3.91 км** | 0.37 км | **75.2** |
| 5 | **11004** Bellerose / Douglaston-Little Neck | Queens | 19 226 | **7.30 км** | 2.13 км | **75.1** |

> [!NOTE]
> Для порівняння, медіана по місту — **0.48 км** до метро і **0.59 км** до парку. У кожній обраній
> зоні до метро щонайменше у 8 разів далі.

**Чому саме вони**

* **11434, 11429, 11411, 11004 — південний схід Queens.** Метро туди не доходить: найближчі станції — кінцеві
  Jamaica-179 St і Howard Beach-JFK, за 4–7 км. Великих парків теж немає — за 1.7–2.8 км. Тут шатл до метро
  і новий парк потрібні одночасно.
* **11234 (Brooklyn)** — Marine Park поруч, але це найбільша за населенням зона серед кандидатів (96 тис.),
  а до метро 3.9 км. Для шатла це найкорисніше місце: він охопить найбільше людей.
* **11434** — найстійкіший вибір: вона в топ-5 у **27 із 30** сценаріїв аналізу чутливості.

<a id="recommend"></a>
## 🚌 Рекомендації для міста

Ноутбук формує їх автоматично (функція `recommend_actions`): якщо до метро далі за 1 км — шатл до найближчої
станції; якщо до парку ≥ 5 акрів далі за 1 км — новий парк чи сквер. Таблиця —
[`output/recommendations.csv`](output/recommendations.csv).

| Маршрут шатла | Зони | Мешканців | Відстань до станції |
|---|---|--:|--:|
| **→ Jamaica-179 St** (лінія F) | 11429 Queens Village · 11411 Cambria Heights · 11004 Bellerose | 71 936 | 4.3–7.3 км |
| **→ Howard Beach-JFK Airport** (лінія A) | 11434 South Jamaica / Springfield Gardens | 65 989 | 4.0 км |
| **→ Avenue U** (лінія Q) | 11234 Bergen Beach / Marine Park | 95 666 | 3.9 км |

* Один маршрут до **Jamaica-179 St** обслуговує одразу три сусідні зони — з нього варто почати.
* **Нові парки або сквери** потрібні в 11434, 11429, 11411 і 11004: великий парк там за 1.7–2.8 км.
  У 11234 парк не потрібен — Marine Park за 0.4 км.

<a id="map"></a>
## 🗺️ Мапа

<p align="center">
  <a href="https://m1rwana12.github.io/access-gap/output/access_gap_map.html">
    <img src="assets/map_preview.jpg" alt="Інтерактивна мапа: зони за індексом, топ-5 з синьою рамкою" width="100%">
  </a>
  <br><sub>Натисніть на зображення, щоб відкрити інтерактивну мапу. Файл: <a href="output/access_gap_map.html"><code>output/access_gap_map.html</code></a></sub>
</p>

Зони зафарбовані за індексом: що темніше, то гірший доступ. Топ-5 мають синю рамку й номер; клік на номер
показує пояснення. Чорні точки — станції метро, зелені — парки ≥ 5 акрів. Шари вмикаються праворуч угорі.

<a id="run"></a>
## 🚀 Як запустити

1. Натисніть **Open in Colab** вгорі.
2. **Runtime → Restart session and run all**. Перша клітинка `!pip install` встановить `ipytest` і `folium`, далі ноутбук
   сам завантажить усі дані за посиланнями. Нічого вручну завантажувати не треба, `drive.mount` не використовується.
3. Результати з'являться в ноутбуці й у папці `output/`.

<details>
<summary><b>💻 Запуск на своєму комп'ютері (без Colab)</b></summary>

```bash
git clone https://github.com/M1rwana12/access-gap.git
cd access-gap
pip install -r requirements.txt
jupyter notebook access_gap.ipynb
```
Потрібен Python 3.10+ та інтернет: дані завантажуються за посиланнями.
</details>

**Якість коду.** 14 тестів (`%%ipytest`) перевіряють і окремі розрахунки, і головні функції очищення,
чутливості та рекомендацій на маленьких таблицях з відомими проблемами. Після очищення окрема клітинка
перевіряє якість даних (координати, райони, дублікати, площі, індекси, населення) і зупиняє ноутбук,
якщо щось не так. Усі функції мають анотації типів і опис. Розрахунки без `iterrows` і циклів по рядках.

```mermaid
flowchart LR
    A["📥 Дані<br/>DATA_URL + NYC Health"] --> B["🧹 Очищення<br/>clean_parks · clean_subway<br/>clean_population"]
    B --> C["📏 Відстані<br/>гаверсинус, матриці NumPy"]
    C --> D["🧮 Індекс<br/>inaccessibility_index"]
    D --> E["🏆 Топ-5 · 📊 EDA<br/>🗺️ мапа Folium"]
    E --> F["🔁 Чутливість<br/>30 сценаріїв"]
```

<details>
<summary><b>📁 Структура репозиторію</b></summary>

```
access-gap/
├── README.md                 # цей файл
├── AI_LOG.md                 # як використовувався ШІ
├── access_gap.ipynb          # єдиний ноутбук: PARAMS → функції → тести → аналіз
├── requirements.txt          # бібліотеки для запуску поза Colab
├── index.md                  # головна сторінка GitHub Pages
├── LICENSE                   # MIT
├── assets/                   # банер, аватар, прев'ю мапи для README
└── output/
    ├── access_gap_map.html            # інтерактивна мапа (Folium)
    ├── eda_q1_subway_by_borough.png   # EDA, питання 1
    ├── eda_q2_subway_vs_park.png      # EDA, питання 2
    ├── sensitivity_frequency.png      # аналіз чутливості
    ├── sensitivity_top5.csv           # топ-5 у кожному з 30 сценаріїв
    ├── recommendations.csv            # що робити з кожною зоною топ-5
    └── data_issues.csv                # журнал проблем у даних
```
</details>

<a id="data"></a>
## 📦 Дані

| Файл | Джерело | Для чого |
|---|---|---|
| `parks.csv` | пакет даних курсу, [masters24-cloud/set-python-hackathon-data](https://github.com/masters24-cloud/set-python-hackathon-data) (`DATA_URL`) | парки: тип, площа, координати |
| `subway_stations.csv` | там само | станції метро: координати |
| `population_by_zip.csv` | там само | поштові зони: населення, центр зони |
| `restaurants.csv` | там само | **не використовується**: заклади харчування не впливають на доступ до метро й парків |
| `data-by-modzcta.csv` | NYC Department of Health, [nychealth/coronavirus-data](https://github.com/nychealth/coronavirus-data/blob/0746a140137de17874468442b7bbdbb5bae4f692/totals/data-by-modzcta.csv) (зафіксовано коміт `0746a14`) | назви районів (`NEIGHBORHOOD_NAME`) і оцінка населення (`POP_DENOMINATOR`) для заповнення пропусків |
| `MODZCTA_2010_WGS1984.geo.json` | NYC Department of Health, [той самий репозиторій](https://github.com/nychealth/coronavirus-data/blob/0746a140137de17874468442b7bbdbb5bae4f692/Geography-resources/MODZCTA_2010_WGS1984.geo.json) | межі поштових зон для мапи |

<a id="issues"></a>
## 🧹 Проблеми в даних

Усі перевірки виконують функції `clean_parks`, `clean_subway` і `clean_population` у ноутбуці. Кожна знайдена
проблема записується в журнал [`output/data_issues.csv`](output/data_issues.csv).

| Файл | Що знайшли | Скільки |
|---|---|--:|
| `parks.csv` | повні дублікати рядків | **61** |
| `parks.csv` | площа в **м²** замість акрів | **61** |
| `parks.csv` | порожній район | **41** |
| `parks.csv` | «парки», що не є зеленою зоною (шосе, кладовища…) | **222** |
| `parks.csv` | немає площі / немає координат | **20 / 30** |
| `subway_stations.csv` | **lat і lon переплутані місцями** | **19** |
| `subway_stations.csv` | пересадкова станція записана двічі | **3** |
| `population_by_zip.csv` | населення збережене як текст (`"23,072"`, `" 54,682 "`, `"unknown"`) | **86** |
| `population_by_zip.csv` | немає населення | **4** |
| `population_by_zip.csv` | фіктивна зона `99999` | **1** |
| усі три | три різні системи кодів районів | — |

Розгорніть, щоб побачити, як кожну проблему виявили і що з нею зробили:

<details>
<summary><b>🌳 parks.csv — детально (2122 рядки → 2011 придатних для розрахунку)</b></summary>

| Проблема | Як виявили | Рядків | Що зробили і чому |
|---|---|--:|---|
| Повні дублікати рядків (напр. Gwen Ifill Park двічі) | `df.duplicated()` | 61 | Видалили, залишили перший екземпляр: дубль подвоїв би парк у розрахунках |
| Порожній `borough` | `isna()` | 41 | Відновили з першої літери `park_id` (M/B/Q/X/R). Перед цим `crosstab(park_id[0], borough)` показав 100% збіг на заповнених рядках |
| Площа в **м²** замість акрів: Marcus Garvey Park — 81 605 «акрів» (реально ~20), Plimpton Playground — 4046.9 (= рівно 1 акр у м²) | `acres > 3000`: це більше за найбільший парк міста Pelham Bay (2772 акри); між 2772 і 4046 немає жодного значення | 61 | Поділили на 4046.86 (м² в акрі) |
| Об'єкти, які не є зеленою зоною для відпочинку: Parkway, Strip, Mall, Cemetery, Buildings, Lot, Operations, Managed Sites, Undeveloped | `value_counts()` по `type`: напр. Cross Island Parkway (327 акрів) — це шосе з газонами | 222 | Не рахуємо їх як «парк» (список — у `PARAMS["non_green_types"]`) |
| Немає площі | `isna()` | 20 | Виключили: не можна перевірити умову «площа ≥ N» |
| Немає координат | `isna()` | 30 | Виключили: без координат відстань не порахувати |
| Пропуск у `waterfront` | `isna()` | 1 | Залишили: колонка не впливає на розрахунок |
| Порожні `address` / `subcategory` | `isna()` | 998 | Залишили: для відстаней потрібні лише координати й площа |
| Перевірено, проблем немає: однаковий `park_id` з різними даними; координати поза NYC | `duplicated('park_id')`, прямокутник навколо NYC | 0 | — |
</details>

<details>
<summary><b>🚇 subway_stations.csv — детально (496 рядків → 493 точки)</b></summary>

| Проблема | Як виявили | Рядків | Що зробили і чому |
|---|---|--:|---|
| **`lat` і `lon` переплутані місцями** (28 St: lat = −73.99, lon = 40.75) | `describe()`: min(lat) = −74.0, max(lon) = 40.9; перевірка прямокутника NYC | 19 | Поміняли значення місцями: інакше станція «опиняється» в Антарктиді, і всі сусідні зони здаються далекими від метро |
| Пересадкові станції 145 St, W 4 St-Wash Sq, Queensboro Plaza записані двічі (по рядку на лінію: той самий `station_id`, ті самі координати) | `duplicated('station_id')`, `duplicated(['lat','lon'])` | 3 | Для відстаней залишили одну точку. Це не помилка, а дубль точки |
| Коди районів `Bk`/`Bx`/`SI`/`M`/`Q` | `value_counts()` | 496 | Звели до повних назв (див. нижче) |
</details>

<details>
<summary><b>👥 population_by_zip.csv — детально (178 рядків → 177 зон)</b></summary>

| Проблема | Як виявили | Рядків | Що зробили і чому |
|---|---|--:|---|
| Населення збережене як текст: `"23,072"`, `" 54,682 "` (коми й пробіли), `"unknown"` | `read_csv` дав тип `object`; `str.fullmatch(r'\d+')` | 86 | Прибрали коми й пробіли, перетворили на число (`parse_population`) |
| Фіктивна зона **99999**: без `zip_label`, населення 0, такого індексу немає в довіднику MODZCTA | `zip_label.isna()`, `population == 0`, злиття з довідником | 1 | Видалили |
| Немає населення: 11004, 11106, 11418 (NaN) і 11428 (`"unknown"`) | `isna()` після перетворення на число | 4 | Заповнили оцінкою NYC Health (`POP_DENOMINATOR`), помноженою на медіанне співвідношення двох джерел (1.015). Медіана, бо в інших 173 зонах джерела відрізняються лише на 1–2%. Видаляти не можна: 11004 потрапляє в топ-5 |
</details>

<details>
<summary><b>🔗 Неузгодженість між файлами</b></summary>

* **Три різні системи кодів районів:** `B/X/R` (парки), `Bk/Bx/SI` (метро), повні назви (населення). Без
  уніфікації в трьох файлах 13 різних значень району замість 5, і їх неможливо об'єднати. Функція
  `harmonize_borough` зводить усе до Manhattan / Bronx / Brooklyn / Queens / Staten Island.
* Перевірили, але залишили без змін: 4 парки мають індекси поза зонами з `population_by_zip` (11003, 11096,
  11359, 11559 — межа з округом Nassau і Fort Totten). Відстані рахуємо за координатами, тож це не заважає.
  Чотири станції біля меж районів (напр. Marble Hill-225 St — юридично Manhattan, хоча стоїть біля Bronx)
  перевірили: їхні коди правильні.
</details>

<a id="method"></a>
## 📐 Методологія

### Критерії

1. **🚇 Відстань до метро.** Від центру поштової зони до найближчої станції. Формула гаверсинуса; матриця
   «зони × станції» рахується одним NumPy-виразом через broadcasting, мінімум — по рядку.
2. **🌳 Відстань до парку площею ≥ N акрів.** Беремо лише зелені типи (див. вище) і рахуємо **до краю парку**:
   відстань до центру мінус радіус кола тієї ж площі. Без цього великі парки виглядали б далекими:
   у Central Park від центру до краю ~1 км.
3. **👥 Населення зони.**

### Індекс недоступності (функція `inaccessibility_index`)

```
метро    = min(1, відстань_до_метро / 3 км)
парк     = min(1, відстань_до_парку / 2 км)
люди     = населення / найбільше населення серед зон
індекс   = 100 · (0.45·метро + 0.25·парк + 0.30·люди) / (0.45 + 0.25 + 0.30)
```

### Параметри (`PARAMS`) і чому саме такі

| Параметр | Значення | Обґрунтування |
|---|---|---|
| `min_park_acres` (N) | **5 акрів** (≈ 2 га) | Достатньо для галявин, доріжок і майданчиків. Менші об'єкти в даних — переважно сквери-трикутники й сади. Таких парків після очищення — 266 |
| `weights.subway` | **0.45** | Головна інвестиція міста — шатли до метро |
| `weights.park` | **0.25** | Друга ціль — нові зелені зони |
| `weights.population` | **0.30** | Вкладення мають допомогти *багатьом* людям. Без цього критерію в топ потрапляє Breezy Point на 3.5 тис. мешканців |
| `subway_cap_km` | 3 км | ~40 хв пішки: далі люди до метро вже не ходять пішки, тож додаткові кілометри не мають перекривати решту критеріїв |
| `park_cap_km` | 2 км | ~25 хв пішки: далі парку «поруч немає» однаково |
| `park_edge_correction` | True | Відстань до краю парку, а не до центру |
| `far_subway_km`, `far_park_km` | 1 км | Пороги «далеко» для EDA (~12–15 хв пішки) |

<a id="eda"></a>
## 📊 EDA

### Питання 1. Як різняться відстані до метро між районами і скільки людей живе далі ніж за 1 км?

<p align="center"><img src="output/eda_q1_subway_by_borough.png" alt="EDA, питання 1" width="100%"></p>

**Висновок 1.** Медіана відстані до метро: Manhattan 0.30 км, Brooklyn 0.39 км, Bronx 0.66 км, Staten Island
1.02 км, Queens 1.26 км. Далі ніж 1 км від метро живуть **1 959 664 людини (23.2% міста)**. З них 1.07 млн —
у Queens: це 47% мешканців району. На Staten Island частка 61%, але це 288 тис. людей. У Manhattan — лише 2%.

### Питання 2. Чи збігаються «пустелі» метро і парків?

<p align="center"><img src="output/eda_q2_subway_vs_park.png" alt="EDA, питання 2" width="85%"></p>

**Висновок 2.** Майже ні: кореляція відстаней **r = 0.23**. Далеко і від метро (> 1 км), і від парку ≥ 5 акрів
(> 1 км) — лише **17 зон із 177**, де живуть **627 898 людей (7.4%)**. 14 із них — у Queens.

<a id="sensitivity"></a>
## 🔁 Аналіз чутливості

Повторили розрахунок для 5 порогів площі парку (1, 2, 5, 10, 20 акрів) і 6 наборів ваг — це 30 сценаріїв.
Відстані для всіх порогів рахуються одним масивом «зони × парки × пороги». Індекси — одним масивом
«зони × пороги × ваги». Топ-5 — `np.argsort` по осі зон, без циклів по рядках.

<p align="center"><img src="output/sensitivity_frequency.png" alt="Чутливість" width="80%"></p>

* ✅ При N = 5, 10 і 20 акрів і помірних змінах ваг у топ-5 лишаються **4–5 з 5** базових зон.
* ⚠️ Найсильніше на результат впливає **N**. При 1–2 акрах біля Queens Village і Cambria Heights знаходяться
  ігрові майданчики, тож ці зони випадають. Їх замінюють Breezy Point (11697) і Bloomfield (10314).
* ⚖️ Вага населення 50% додає густонаселені 11236 Canarsie і 10314. Нульова вага населення додає Breezy Point
  (3.5 тис. мешканців). Обидва крайні варіанти гірше відповідають меті міста.

Повна таблиця — [`output/sensitivity_top5.csv`](output/sensitivity_top5.csv).

## ⚠️ Обмеження

* Відстань рахується від **центру** зони, як вимагає завдання. У великих зонах, зокрема 11434 з аеропортом JFK,
  частина мешканців живе ближче до станцій, ніж центр.
* Відстань — по прямій, а не пішохідним маршрутом; реальна дорога довша на ~20–40%.
* Staten Island Railway врахована як метро, бо вона є у файлі станцій.
* Оцінки населення з двох джерел мають різні роки, тому 4 заповнені значення — наближені.

## 📜 Ліцензія

Код — [MIT](LICENSE). Дані належать їхнім джерелам: пакет даних курсу
([masters24-cloud/set-python-hackathon-data](https://github.com/masters24-cloud/set-python-hackathon-data)) і відкриті
дані NYC Department of Health ([nychealth/coronavirus-data](https://github.com/nychealth/coronavirus-data)).

---

<p align="center"><sub>Сенчишен Андрій · група 6 · SET University · 2026 · використання ШІ описано в <a href="AI_LOG.md">AI_LOG.md</a></sub></p>
