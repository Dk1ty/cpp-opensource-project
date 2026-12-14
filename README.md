# Учебный проект: Open-Source контрибьют в TheAlgorithms/C-Plus-Plus

## Команда и распределение ролей
- **Акбулатов Вильдан Нургалеевич** — C++ Разработчик (анализ issue, рефакторинг алгоритмов на C++ под стандарты репозитория, написание Doxygen-документации и модульных тестов, прохождение CI-проверок и оформление Pull Request). Основной профиль разработчика: [VildanWW](https://github.com/VildanWW).
- **Кашапов Денис Азатович** — Менеджер проекта / Технический писатель (ведение репозитория отчётности, контроль соблюдения стандартов оформления и `CONTRIBUTING.md`, проверка воспроизводимости сборки, подготовка отчёта и презентаций).

## Постановка задачи
- **Целевой репозиторий:** [TheAlgorithms/C-Plus-Plus](https://github.com/TheAlgorithms/C-Plus-Plus)
- **Выполненные Pull Request (вмержены в `main`):**
  1. **PR #3293** (`data_structures/vector.cpp`): написание вектора со стандартными методами вставки и удаления, перегрузкой оператора `[]`, методом `at()` и другими функциями, написание Doxygen-документации и юнит-тестов через `assert`. [Ссылка на коммит](https://github.com/TheAlgorithms/C-Plus-Plus/commit/5e904bf1ac164e32fd891a1caf53ca8af2619d3e).
  2. **PR #3288** (`strings/brute_force_string_searching.cpp`): рефакторинг алгоритма наивного поиска подстроки, замена типа возвращаемого значения на `int64_t`, добавление Doxygen-комментариев и юнит-тестов через `assert`. [Ссылка на коммит](https://github.com/VildanWW/C-Plus-Plus/commit/5c715daadeb6803b8d125c445b07a0402185f17b).
  3. **PR #3291** (`math/sqrt_double.cpp`): оформление модуля вычисления квадратного корня методом бисекции в `namespace math`, добавление Doxygen-документации и автоматизированных тестов точности с погрешностью `1e-9`. [Ссылка на коммит](https://github.com/VildanWW/C-Plus-Plus/commit/b924df9dd4bcf78b44aa3144a2516f06ed729fae).

## Критерии успеха
1. Код и документация оформлены строго по правилам целевого проекта (`CONTRIBUTING.md`, `clang-format`, `clang-tidy`, Doxygen-комментарии).
2. Модульные тесты (`static void test()`) успешно проходят локально и в автоматическом CI-пайплайне репозитория.
3. Все три Pull Request успешно прошли код-ревью мейнтейнеров и приняты (merged) в основную ветку репозитория.

## Структура проекта и сборка
Проект выполнен в строгом соответствии с архитектурой `TheAlgorithms/C-Plus-Plus`, где реализация алгоритма и юнит-тесты (`static void test()`) инкапсулированы в едином самодостаточном модуле без искусственного разделения на папки `src/` и `tests/`.

### Как запустить и проверить тесты с нуля:
```bash
# Проверка модуля brute_force_string_searching.cpp
g++ -std=c++17 brute_force_string_searching.cpp -o test_search
./test_search

# Проверка модуля sqrt_double.cpp
g++ -std=c++17 sqrt_double.cpp -o test_sqrt
./test_sqrt

# Проверка модуля vector.cpp
g++ -std=c++17 vector.cpp -o test_vector
./test_vector
