# Fitness Tracker — Expo (React Native) Mobile App

## ГЛАВНОЕ ПРАВИЛО — Agent Teams

- **ЛЮБАЯ задача выполняется через Agent Teams** — ЗАПРЕЩЕНО писать код напрямую
- Порядок вызова агентов: Team Lead координирует остальных
- Каждый агент отвечает за свою зону: архитектура, данные, код, дизайн, ревью, безопасность, оптимизация, паттерны, тесты, менеджмент
- Если задача маленькая — всё равно через агентов, без исключений

## Автокоррекция

- При нарушении любого правила из этого файла — **СТОП**
- Записать нарушение в feedback memory
- Усилить соответствующий раздел CLAUDE.md чтобы предотвратить повторение
- Продолжить работу только после коррекции

## 1. Чеклист перед каждой задачей

Перед написанием кода явно сообщать:
- Что собираюсь сделать
- Какие файлы будут затронуты
- Какие тесты напишу или обновлю
- Ждать подтверждения перед началом

**ПЕРЕД написанием нового файла** — прочитать самый похожий существующий файл, проверить какие компоненты/хуки/утилиты уже есть. Не изобретать — переиспользовать.

## 2. Ветки и коммиты

- Каждый новый функционал — новая ветка, checkout от `develop`
- Формат имени ветки: `feature/название-фичи`
- Один коммит = одна завершённая фича или модуль
- Не делать коммит пока тесты не проходят
- Формат: `feat: описание` / `fix: описание` / `refactor: описание`
- После завершения фичи — merge в `develop`, потом `develop` → `release-candidate` → `main`

## 3. Стиль кода

- Одинарные кавычки везде
- Точка с запятой в конце строк
- Отступ: 2 пробела
- Именование: camelCase для переменных, PascalCase для классов/типов/компонентов
- Async/await вместо .then()/.catch()
- Не использовать `any` без крайней необходимости
- **Типы должны отражать реальность, без костылей**:
  - Если поле может быть `undefined` — тип `?` (опциональный), не обязательный
  - ЗАПРЕЩЕНО `as unknown as Type`, `as any`, `// @ts-ignore` для обхода типов
  - Defensive coding: `data.field ?? []` / `data.field ?? {}` для опциональных полей
  - Типы пишутся один раз правильно — потом TypeScript сам ловит ошибки

## 4. Стек технологий

- **Framework**: Expo SDK (latest), React Native
- **Language**: TypeScript (strict mode)
- **React**: React 19
- **Navigation**: Expo Router (file-based routing)
- **Styling**: NativeWind (Tailwind CSS for React Native)
- **State Management**: Zustand (глобальный state)
- **Persistence**: AsyncStorage (обычные данные), MMKV (быстрые данные), expo-secure-store (секреты)
- **Forms**: React Hook Form + Zod (zodResolver)
- **Animations**: React Native Reanimated
- **Images**: expo-image
- **Testing**: Jest + jest-expo + React Native Testing Library
- **Linting**: ESLint

## 5. Структура проекта

```
mobile-app/
  app/                         ← Expo Router file-based routing
    (tabs)/                    ← Tab navigator layout
      index.tsx                ← Home / Dashboard
      workouts.tsx             ← Список тренировок
      progress.tsx             ← Прогресс / Статистика
      profile.tsx              ← Профиль пользователя
    workout/
      [id].tsx                 ← Детали тренировки
      new.tsx                  ← Создать тренировку
    exercise/
      [id].tsx                 ← Детали упражнения
    _layout.tsx                ← Root layout
  components/
    ui/                        ← Атомарные UI-компоненты (Button, Card, Input, etc.)
    workout/                   ← Доменные: WorkoutCard, ExerciseItem, SetRow
    progress/                  ← Доменные: ProgressChart, StatsCard
    layout/                    ← Header, TabBar, SafeContainer
  lib/
    hooks/                     ← Кастомные хуки (useWorkouts, useExercises, useProgress)
    utils.ts                   ← Чистые утилиты (formatDuration, formatWeight, pluralize)
    constants/                 ← Константы (MUSCLE_GROUPS, EXERCISE_TYPES, etc.)
    validations/               ← Zod схемы
  store/
    workout.ts                 ← Zustand store: тренировки
    exercise.ts                ← Zustand store: упражнения
    settings.ts                ← Zustand store: настройки (единицы, тема)
  assets/                      ← Изображения, шрифты, иконки
  __tests__/                   ← Глобальные тесты (если нужны)
```

### Принцип: folder-per-component

- Каждый компонент — своя папка: `ComponentName/ComponentName.tsx` + `.styles.ts` + `.types.ts` + `index.ts`
- `index.ts` — barrel export: `export { ComponentName } from './ComponentName'`
- Под-компоненты (используются ТОЛЬКО родителем) — подпапки внутри родителя
- **`components/`** = переиспользуемые (нужны на 2+ экранах)
- **`app/.../`** = привязаны к одному экрану (co-located)

## 6. Правила компонентов

### JSX правила
- **Условный рендеринг — только через `react-if`**:
  - `condition ? <A/> : <B/>` → `<If condition={...}><Then><A/></Then><Else><B/></Else></If>`
  - `condition && <A/>` → `<When condition={...}><A/></When>`
  - Ранний return (`if (isLoading) return ...`) — оставлять как есть, это flow control
- **Обработчики событий — только именованные функции**:
  - НЕ писать инлайн: `onPress={() => setOpen(false)}`
  - Выносить: `const handleClose = () => setOpen(false);` → `onPress={handleClose}`
  - Имена: `handle` + действие: `handleSubmit`, `handleToggleTheme`, `handleRemoveItem`
  - Для параметрических: функция возвращает функцию: `const handleSelectItem = (id: string) => () => { ... };`
- **Максимум ~40 строк JSX в return** — если больше, разбивать на секции-компоненты
- **Максимум 5-6 пропсов на компонент** — если больше, группировать или разбить компонент
- **`.map()` — многострочный JSX (>5 строк) выносить в отдельный компонент**
- **Константы и интерфейсы — в отдельных файлах** (`.types.ts`, `.constants.ts`)
- **Между блоком импортов и компонентом — 2 пустые строки**
- **Группировка внутри компонента**: сначала хуки, потом обработчики, потом return

### Формы
- **ЗАПРЕЩЕНО** использовать `useState` для управления формами — только `useForm` из `react-hook-form`
- Валидация через Zod: `resolver: zodResolver(schema)`
- Zod схема формы определяется в `.constants.ts`
- Для нестандартных полей — использовать `watch` + `setValue`
- Трансформация данных — в `onSubmit`, не в схеме

### Переиспользование
- Перед созданием нового компонента — проверить существующие
- Если одинаковый JSX встречается 2+ раз — выносить немедленно
- UI-элемент по природе универсальный — сразу в `components/ui/`

## 7. Данные (без бекенда)

- **Всё хранится локально** на устройстве — нет серверного API
- **Zustand** для глобального state (тренировки, упражнения, настройки)
- **AsyncStorage** для обычных данных (история тренировок, настройки)
- **MMKV** для быстрого key-value доступа (кеши, флаги)
- **expo-secure-store** для чувствительных данных (биометрия, пин-код)
- Zustand persist middleware с AsyncStorage/MMKV adapter
- **Модели данных**: тренировки, упражнения, сеты, прогресс, статистика
- Миграции данных: при обновлении схемы — версионировать store, писать миграцию

## 8. Тесты

- **Jest + jest-expo + React Native Testing Library**
- Перед написанием тестов подумать: покрывает ли тест реальное поведение?
- Тестировать happy path, ошибки и граничные случаи
- Не писать тесты "для галочки" — каждый тест должен ловить реальный баг
- **Smoke-тесты для каждого экрана**: рендер без краша, ключевой контент виден
- **Тесты для КАЖДОГО компонента — ОБЯЗАТЕЛЬНО**:
  - Каждый новый/изменённый компонент ОБЯЗАН иметь `ComponentName.spec.tsx` рядом
  - Нет теста = компонент не готов
  - Минимальный набор: рендер без краша, ключевой контент, press-действия, граничные случаи
  - **Defensive-тесты**: обязательно тест с `undefined`/пустыми данными
- **Тесты на каждый фикс бага — ОБЯЗАТЕЛЬНО**:
  - Исправил баг → СРАЗУ тест, который ловит именно этот баг
  - Тест должен падать БЕЗ фикса и проходить С фиксом
- Мокать Expo modules (expo-haptics, expo-secure-store, etc.)
- `fireEvent.press` для тапов, `waitFor` для async
- Запускать перед каждым коммитом: `npm test`

## 9. Безопасность

- **expo-secure-store** для токенов, паролей, пин-кодов — НИКОГДА не AsyncStorage для секретов
- **expo-local-authentication** для биометрии (Face ID / Touch ID / Fingerprint)
- Не логировать чувствительные данные (пароли, токены, биометрические данные)
- Не хранить секреты в коде — только через environment variables или secure store
- Certificate pinning для сетевых запросов (когда появится бекенд)
- Валидация пользовательского ввода на каждом уровне (Zod)

## 10. Производительность

- **FlatList** вместо ScrollView для списков — ВСЕГДА
  - `getItemLayout` для фиксированной высоты элементов
  - `keyExtractor` — обязательно
  - `windowSize` — настраивать для длинных списков
  - `maxToRenderPerBatch`, `initialNumToRender` — оптимизировать
- **React Native Reanimated** — анимации на UI thread (worklets), не на JS thread
- **expo-image** вместо `<Image>` из RN — кеширование, blurhash, transitions
- **React.memo()** на компонентах, которые рендерятся из-за родителя
- **useCallback** для обработчиков, передаваемых в дочерние компоненты
- **useMemo** для тяжёлых вычислений (фильтрация, сортировка, статистика)
- **InteractionManager.runAfterInteractions** для тяжёлых операций после анимаций
- НЕ создавать объекты/массивы внутри JSX — выносить в константы или useMemo

## 11. Design System

### Философия
- **Mobile-first**: каждое решение — для сенсорных экранов
- **iOS HIG + Material Design**: следовать платформенным гайдлайнам
- **Минимализм**: только необходимое, без визуального шума
- **Ясность**: одно главное действие на экране, CTA очевиден

### Touch & Interaction
- **Touch targets**: минимум 44x44px (Apple HIG)
- **Safe areas**: всегда учитывать через `useSafeAreaInsets` или `SafeAreaView`
- **Haptic feedback**: `expo-haptics` на важных действиях (завершение тренировки, удаление)
- **Swipe gestures**: через `react-native-gesture-handler` для естественных жестов

### Цвета и тема
- Dark/Light mode через NativeWind или React Native Appearance API
- **Light**: фон `#f8fafc`, карточки `#ffffff`, primary `#4361ee`
- **Dark**: фон `#0f172a`, карточки `#1e293b`, primary `#6366f1`
- Muted text: `#64748b` (light) / `#94a3b8` (dark)
- Border: `#e2e8f0` (light) / `#334155` (dark)

### Типографика
- Шрифт: системный (San Francisco на iOS, Roboto на Android)
- Заголовки: `text-2xl font-semibold` — НЕ bold
- Тело: `text-sm` (14px) или `text-base` (16px)
- Подписи: `text-xs` + muted color

### Компоненты
- Кнопки: `rounded-xl`, одна primary кнопка на экран
- Карточки: `rounded-2xl` с тенью (`shadow-sm` / `elevation: 2`)
- Инпуты: `rounded-xl`, высота минимум 48px для удобного тапа
- Иконки: `@expo/vector-icons` или `lucide-react-native`, 20-24px

### Отступы
- Padding экрана: `px-4` (16px)
- Gap между карточками: `gap-3` (12px) или `gap-4` (16px)
- Padding карточки: `p-4` (16px)
- Секции разделять: `mt-6` или `mt-8`

## 12. useEffect — минимизировать

- **ЗАПРЕЩЕНО**: `useEffect` для derived state — использовать `useMemo` или вычислять в рендере
- **ЗАПРЕЩЕНО**: `useEffect` + `setState` для обновления на основе другого state
- useEffect допустим ТОЛЬКО для: подписки на внешние события, Appearance listener, AppState, Dimensions
- Логику, привязанную к действию пользователя, вешать на обработчик события

## 13. Утилитарная логика

- Чистые функции (форматирование, вычисления) выносить в `lib/utils.ts`
- Если логика встречается 2+ раза — обязательно вынести
- Примеры: `formatDuration(seconds)`, `formatWeight(kg, unit)`, `pluralize(count, forms)`, `calculateVolume(sets)`

## Команды

| Команда | Описание |
|---------|----------|
| `npx expo start` | Запустить dev server |
| `npx expo start --ios` | Запустить на iOS симуляторе |
| `npx expo start --android` | Запустить на Android эмуляторе |
| `npm test` | Запустить все unit тесты |
| `npm run lint` | ESLint по всему проекту |
| `npx expo install` | Установить зависимости с правильными версиями |
| `npx expo prebuild` | Сгенерировать нативные проекты |

## Переменные окружения

```bash
# Expo
EXPO_PUBLIC_APP_NAME="Fitness Tracker"
```

Файл `.env` — gitignored, `.env.example` — коммитится.

## Gotchas

- **NativeWind**: требует правильной настройки в `babel.config.js` и `tailwind.config.js`
- **Expo Router**: файловая маршрутизация, `_layout.tsx` для layout-ов, `(группы)` для grouping
- **Reanimated**: worklet-функции должны быть помечены `'worklet';`, анимации на UI thread
- **AsyncStorage**: асинхронный, `await` обязателен, не использовать для горячих данных
- **MMKV**: синхронный, быстрый — предпочитать для часто читаемых данных
- **FlatList**: `keyExtractor` обязателен, без него — performance warnings
- **React 19**: `use()` для promises, `useOptimistic` для optimistic UI
- **Safe Areas**: без `SafeAreaView` — контент залезает под notch/Dynamic Island
- **Platform differences**: проверять `Platform.OS` когда поведение отличается iOS vs Android

## Правила для Claude (пользовательские)

- Язык общения: русский
- Уровень: начинающий, объяснять концепции простыми словами
- Предпочитает понимать ЧТО и ПОЧЕМУ, не только КАК
- **КОММИТЫ И ТЕСТЫ — СТРОГО ПОСЛЕ КАЖДОЙ ФИЧИ**: написал → тесты → `npm test` → коммит
- **LINT ПОСЛЕ КАЖДОГО ИЗМЕНЕНИЯ**: `npm run lint`, исправлять ВСЕ ошибки
- **DEFENSIVE CODING**: `?? []` / `?? {}` для опциональных полей
