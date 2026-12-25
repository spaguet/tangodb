# Lessons

Ошибки и как их избежать в будущем.

## Формат записи

- **Дата:** YYYY-MM-DD
- **Ошибка:** что пошло не так

### 2026-12-25 — В APK текущая дата календаря расписания была белым полем

- **Ошибка:** в Android-приложении раздел «Расписание» показывал текущую дату пустым белым квадратом, соседние дни читались.
- **Причина:** выбранная ячейка (по умолчанию сегодня) одновременно имела `bg-white` и `text-white`. На кнопке в WebView фон `bg-indigo-600` не перекрывал белый, белая цифра пропадала.
- **Как избежать:** цвет фона и текста ячейки календаря задавать явно, без двух конфликтующих классов фона на одной кнопке.

### 2026-11-05 — APK закрывался после разрешения уведомлений

- **Ошибка:** после входа система спрашивала разрешение на уведомления. После «Разрешить» приложение закрывалось. Очистка кэша не помогала: при следующем открытии оно сразу закрывалось.
- **Причина:** напоминания о занятиях по умолчанию включены. `ensureStaffPushRegistration` вызывал `PushNotifications.register()`. В выпускном APK нет `google-services.json`, Firebase не инициализирован, и плагин роняет процесс. Разрешение хранится системой, не в кэше, поэтому каждый запуск снова доходил до `register()`.
- **Как избежать:** не вызывать Capacitor Push, пока в сборке нет Firebase. Локальные напоминания идут через Local Notifications. Новый APK обязателен: падающий код уже в установленном файле и не даёт скачать пачку экранов.

### 2026-11-05 — APK входил в локальную базу, captcha в оболочке пустая

- **Ошибка:** после 2.13.11 на телефоне не было виджета captcha, вход писал «Не удалось выполнить запрос».
- **Причина:** `release-crm-android.mjs` клал `.env.local` в `process.env`, а Vite не перезаписывает уже заданные переменные. В APK попал `VITE_SUPABASE_URL=http://192.168.5.18:54321`. Подмена `server.hostname` на `tangodb.vercel.app` не показывает виджет: локальный сервер Capacitor перехватывает этот хост.
- **Как избежать:** перед release проверять, что URL базы — `https://*.supabase.co`. Hosted-значения держать в `.env.production.local` и давать им приоритет над `.env.local`. Captcha в APK — отдельный WebView на живой сайт, не iframe в `https://localhost`.

### 2026-11-03 — Turnstile в APK: «не удалось подключиться к веб-сайту»

- **Ошибка:** после включения site key в сборке в форме входа внутри iframe Turnstile — стандартная ошибка WebView о недоступности сайта.
- **Причина:** origin оболочки Capacitor — `https://localhost`; challenge Cloudflare в iframe часто не проходит (hostname виджета, сеть, блокировки), даже при third-party cookies.
- **Как избежать:** не встраивать iframe Turnstile в WebView оболочки. Проверка идёт отдельным окном на живой `https://tangodb.vercel.app/native-captcha` (с **2.13.12**). `server.hostname` не подменять на домен сайта и `server.url` на прод не ставить.

### 2026-11-02 — APK показывал «Captcha отключена в режиме разработки»

- **Ошибка:** на телефоне на экране входа текст про dev-режим, кнопки «Войти через браузер» не было.
- **Причина:** `release-crm-android.mjs` собирал `dist` без `VITE_TURNSTILE_SITE_KEY` в `tangodb/.env.local`. `TurnstileWidget` без ключа показывает `auth.captcha.devDisabled`, а `showBrowserLogin` был привязан к `isTurnstileConfigured()`.
- **Как избежать:** перед выпуском студиям — тот же Turnstile site key, что на Vercel, в `.env.local`. Скрипт release по умолчанию падает без ключа. На оболочке всегда показывать вход через браузер; in-app «Войти» без ключа не включать.

### 2026-11-01 — Вход в APK обрывался на Turnstile

- **Ошибка:** с телефона не удавалось войти в CRM из приложения. Форма требовала токен Turnstile, виджет в WebView его не отдавал.
- **Причина:** оболочка открыта как `https://localhost`. Iframe проверки — сторонний, WebView его cookie не принимал. Обхода на сервере нет, а запасной вход через браузер из §12 не был сделан. Фрагмент URL Android в intent не передаёт.
- **Как избежать:** captcha на сервере не выключать. В WebView разрешить сторонние cookie. Если токена нет — Custom Tab на сайт (`native_handoff=1`) и одна сессия обратно через `tangodb://auth-return` (query, локальный `signOut`, `setSession` в оболочке). Возврат только после входа на этой странице, не по уже открытой сессии. Intent-filter есть только в новом APK.

### 2026-10-30 — CRM Android release на агент-машине без JDK

- **Ошибка:** `release-crm-android.mjs` не собрал APK: `JAVA_HOME is not set`, `adb` отсутствует, `updates.tangodb.app` недоступен для автозаливки без R2-секретов.
- **Причина:** выпускной APK и smoke на телефоне требуют JDK, Android SDK, keystore и доступ к update-origin; это не часть git.
- **Как избежать:** на машине разработчика: `android/keystore.properties` + `npm run release:crm-android`; залить `dist-crm-release/` по `UPLOAD.md`; подставить `sha256`/размер в `tangodb-landing/src/config.ts`; проверить Turnstile на APK вручную.

### 2026-10-30 — Спека Android считала, что выход уже стирает офлайн-снимок

- **Ошибка:** `crm_android_app.md` писала, что `useOfflineSecurityReset` удаляет снимок и очередь при выходе и смене студии. На общем телефоне это читалось как уже закрытый риск.
- **Причина:** `useClearOfflineNamespace` замыкает текущий `ns`. Когда сессия или студия уже пропали, `ns === null` и `clear()` выходит сразу. `useOfflineShiftLoader` обнуляет только память. IndexedDB `tangodb-offline` предыдущего ключа остаётся.
- **Как избежать:** удалять предыдущий ключ `${userId}:${organizationId}`, а не текущий пустой. Обрыв сети выходом не считать. Не заводить второе офлайн-хранилище. Канон — `crm_android_app.md` §8 и промпт A1.

### 2026-10-25 — Просмотр зарплат перезаписывал settlements; гейт выплаты ломал uuid

- **Ошибка:** `AdminPayrollTable` на каждый mount вызывал `recalculate_teacher_settlement`; ошибка RPC не показывалась (хук возвращает `{ success: false }`, не throw). `record_teacher_settlement_payment` при запрете редакции делал `RETURN jsonb_build_object(...)` из функции `RETURNS uuid`. Код `edition_forbidden` без записи в `RPC_ERROR_KEY_MAP` превращался в общий fallback.
- **Причина:** автопересчёт «чтобы цифры были свежие»; копипаста jsonb-гейта из `RETURNS jsonb` RPC в uuid-функцию; `resolveMutationError` скрывает неизвестный snake_case.
- **Как избежать:** пересчёт зарплаты — явное действие; тост по результату `mutateAsync`, не только `onError`; в PL/pgSQL гейт редакции для не-jsonb функций — `_edition_raise`; новые коды ошибок RPC — в карту и i18n.

### 2026-10-25 — Отметка персонального урока сбрасывала кэш денег; залы преподавателя тянули всю сетку

- **Ошибка:** `useMarkPersonalLessonAttendance` вызывал полный `invalidatePersonalLessonRelatedQueries` (должники, платежи, календарь). `useAccessibleLocations` при любой подмене включал `useSchedule()` целиком и org-wide `useLessonSubstitutes()`.
- **Причина:** широкая инвалидация «на всякий случай»; зал подмены искали через полный список слотов.
- **Как избежать:** для посещаемости инвалидировать только сущности, которые меняет RPC (`lessons_left` → абонементы); для доступных залов — `location_id` только по `schedule_slot_id` подмен этого преподавателя.

### 2026-10-25 — Правка тарифа и откат слота выглядели как обычный сбой сети

- **Ошибка:** метаданные `prices` и связи `price_disciplines` / `price_teacher_members` писались отдельными запросами; при сбое вставки связей тариф мог остаться без преподавателей, а `restore*` не проверял ошибку. При правке группового слота `rollbackClose` не смотрел результат `UPDATE valid_to`.
- **Причина:** клиентская «транзакция» без атомарности; успех мутации не зависел от отката.
- **Как избежать:** метаданные и связи — одна SQL-функция с теми же проверками, что RLS (`can_manage_prices`, org, write gate); при откате закрытия слота не возвращать success, пока откат не прошёл или пользователь не видит отдельное сообщение о риске.

### 2026-10-25 — Экран абонементов ждал всю историю посещений ради счётчика в карточке

- **Ошибка:** `SubscriptionsPanel` на `/subscriptions` вызывал `useAttendanceRecords()` без месяца и `usePersonalLessons()` без даты; `isLoading` панели блокировал список, хотя `subscriptions.card.visits` рисуется только в раскрытой карточке.
- **Причина:** `computeSubscriptionAttendanceStats` считался на клиенте из полных массивов при монтировании.
- **Как избежать:** запрос истории по `subscription_id` только для `expandedSubId`; не включать эти запросы в общий `isLoading` списка.

### 2026-10-25 — PostgREST `max_rows` молча обрезал org-wide списки

- **Ошибка:** запросы без `.range()` возвращали не больше 1000 строк без ошибки; дебиторы, слоты расписания, связи абонемент–группа, возвраты, расходы и подмены могли терять хвост данных.
- **Причина:** `max_rows = 1000` в `config.toml`; клиент не листал страницы, пока не внедрили `fetchAllPostgrestRows`.
- **Как избежать:** для полных выборок — `fetchAllPostgrestRows`; цепочка `.order()` должна заканчиваться уникальной колонкой (`id`), иначе offset-пагинация пропускает и дублирует строки.

### 2026-10-25 — Чеклист первого дня качал всю операционную историю на дашборде

- **Ошибка:** `FirstDayChecklist` вызывал полные списковые хуки до проверки `showFirstDayChecklist` / `allDone`; у студии с завершённым онбордингом на каждом заходе владельца на дашборд (включая вкладку «Финансы») уходили запросы ко всей посещаемости, расписанию, абонементам и клиентам.
- **Причина:** хуки React Query нельзя отключить ранним `return`; `enabled` не был привязан к `checklistActive`, а `done` считался по `data.length` полных выборок.
- **Как избежать:** для чеклиста — отдельные `queryKey` и `head`/`limit(1)` exists; `checklistActive = organizationId && showFirstDayChecklist`; при `allDone` блок скрывать, но лёгкие exists оставлять, чтобы чеклист вернулся после удаления данных.

### 2026-10-10 — Снятие Mini App не проходило `rentals_check`

- **Ошибка:** `db push` миграции `20261223000001_remove_renter_miniapp.sql` падал на `UPDATE rentals`: `new row violates check constraint "rentals_check"`.
- **Причина:** отмена ставила только `booking_status = 'cancelled'`. Ограничение требует `cancelled_at` и `cancelled_reason`, если статус не `confirmed`.
- **Как избежать:** любой SQL, который переводит аренду в `cancelled`, заполняет оба поля (как кассовые RPC). После правки ещё не применённой миграции пушить тот же файл, не заводить вторую версию.

### 2026-10-05 — Egress и логи Supabase: воркер бронирований крутился всю T−24

- **Ошибка:** с 15 сентября 2026 исходящий трафик и Log Ingestion росли на ~5,6 ГБ логов в сутки при базе 0,2 ГБ и десятках пользователей. Edge invocations оставались десятками тысяч, не миллионами.
- **Причина:** с 14 сентября staff-слоты Mini App остаются `lifecycle = active` до начала. `claim_renter_booking_maintenance` считал такой слот due всё окно T−24, а `renter-booking-worker` вызывал RPC снова, пока батч не пустой, до 110 с каждые 2 минуты. Параллельно любой `UPDATE rentals` (включая `updated_at`) ставил задачу в `calendar_sync_outbox`, и worker календаря вызывал сам себя без потолка.
- **Как избежать:** due-набор отделять от «слот просто зарезервирован». Цикл крона останавливать, если повторный claim не сдвинул состояние, и ограничивать число RPC. Воркер крона не должен вызывать сам себя: интервал крона и есть следующий тик. Ошибку задачи проводить через общий retry с потолком попыток. В календарь ставить задачу только при смене полей события. В `logEvent` не класть массивы строк и длинные тексты ошибок. Не сбрасывать счётчик refresh JWT, если у нового токена сменился только `exp`.

### 2026-09-18 — После клика «Прайс-лист» на кассе не работали кнопки

- **Ошибка:** ссылка «Прайс-лист» на `/subscriptions/sell` не открывала «Тарифы и прайс-лист», после клика переставали нажиматься остальные кнопки, включая левое меню. Повторилось после 2.11.43–2.11.46.
- **Причина:** React Router 7 `BrowserRouter` по умолчанию коммитит смену маршрута через `React.startTransition`. History/URL обновляются сразу, а React-состояние — с низким приоритетом. На тяжёлых экранах (касса абонемента, дашборд) непрерывные обновления TanStack Query не давали переходу закоммититься: URL уже `/prices` или `/attendance`, `Outlet` оставался на старой странице. Overlay-факторы 2.11.45 тоже опасны, но сами по себе не объясняли рассинхрон URL и UI. Жёсткий `window.location.assign` в 2.11.46 уводил с кассы, но SPA-меню после этого оставалось на том же механизме и снова «замирало».
- **Как избежать:** для CRM-оболочки с живыми Query-обновлениями ставить `<BrowserRouter useTransitions={false}>`, чтобы `Outlet` менялся синхронно с URL. Не чинить навигацию точечным `location.assign`. Не класть прозрачные full-screen backdrop под шапочные меню; не вырезать React-порталы из DOM вручную.

### 2026-09-16 — Оплата счёта: «Could not choose the best candidate function»

- **Ошибка:** при оплате счёта арендатора тост с текстом Postgres о выборе между двумя `record_rental_invoice_payment`.
- **Причина:** миграция fiscal добавила 10-arg overload, но 5-arg из `rental_invoices_advances_ui` остался; вызов с `p_operation_date` неоднозначен.
- **Как избежать:** после расширения RPC fiscal-полями — отдельная миграция `DROP FUNCTION` legacy overload (как `20260871000001` для `record_rental_payment`).

### 2026-09-16 — Алерт пополнения не приходит в группу админов после «подтверждения» чата

- **Ошибка:** бот не пишет в группу о заявке пополнения; в CRM статус «нужно подтвердить» не исчезает после нажатия «Это чат для уведомлений».
- **Причина:** `invokeReceiptChatDecision` вызывал `supabase.rpc(rpcName as "get_organization_renter_channel")` — confirm/reject не выполнялись, `telegram_receipt_chat_id` оставался NULL, `_renter_enqueue_staff_topup_submitted` не ставил outbox.
- **Как избежать:** не подменять имя RPC type-cast’ом; для zero-arg RPC вызывать `supabase.rpc("confirm_organization_renter_receipt_chat")` явно или `supabase.rpc(rpcName)` без cast.

### 2026-09-14 — Две staff-брони по 50% съели лишние 125000 с «Доступно»

- **Ошибка:** кошелёк 500000, две аренды по 250000; ожидали резерв 250000 и остаток 250000, на карточке «Доступно» 125000.
- **Причина:** ближайший слот попал в окно T−24: FIFO/`expire_and_catchup` сразу `prepaid_charged` (списание 125000) и earmark остатка ещё 125000. Второй слот держал 125000 в резерве. Правило T−24 нужно самообслуживанию, не CRM-брони персонала.
- **Как избежать:** staff (`created_by IS NOT NULL`) активировать как `active` 50% до `time_start`; T−24 charge только при `created_by IS NULL`.

### 2026-09-14 — Staff Mini App-бронь без долга Mini App и занятый слот после удаления холда

- **Ошибка:** админ бронировал через кнопку Mini App — слот есть, «Долг Mini App» = 0, та же сумма в кассовом «не выставлено в счёт». После удаления холда «Аренда» на то же время давала конфликт занятости.
- **Причина:** `renter_create_booking` ставит `awaiting_payment`/`debt_amount=0`, а не `lifecycle=debt`. `get_renter_rental_finance` считал Mini App кассой. Occupancy смотрела только `booking_status = confirmed` и не отбрасывала `hold_deleted`. 2.11.18 не промотила короткий кошелёк в Mini App.
- **Как избежать:** staff-слот с Telegram → Mini App; нет 50% на холд → долг на полную стоимость; occupancy через `_rental_occupies_hall`; кассовый долг только `channel = cashier`. В CRM не держать отдельную кнопку Mini App рядом с «Аренда».

### 2026-09-13 — Mini App: две кнопки пополнения и потерянный жест Telegram

- **Ошибка:** арендатор слал чек без заявки в CRM или заявку без чека; после submit чат мог не открыться, а буфер — пустой.
- **Причина:** две параллельные CTA; `await` refresh кошелька до `openTelegramLink` / clipboard съедал user-gesture; ошибка handoff попадала в тот же `catch`, что сбой RPC; в чат уходила клиентская сумма, не `result.amount`.
- **Как избежать:** одна CTA = pending + код, затем handoff (clipboard не блокирует open); refresh кошелька после чата; черновик показывать на экране; ошибку чата не выдавать как «заявка не создана».

### 2026-09-13 — Админ создал аренду, кошелёк не удержал 50%

- **Ошибка:** на карточке арендатора кошелёк полный, «Резерв 50%» = 0, вся сумма висит кассовым долгом; после слота остаток тоже не списывается.
- **Причина:** `CreateRentalDialog` / `create_rental` пишет `channel = cashier`. FIFO, T−24 и remainder worker работают только для `channel = miniapp`. Админ выбирал первую кнопку «Аренда» (касса), а не Mini App.
- **Как избежать:** после кассового create персонала, если у арендатора есть `telegram_id`, промотировать слот в Mini App и вызвать `_renter_apply_wallet`. Если `available < 50%` — `lifecycle = debt` на полную стоимость, а не 24ч-холд и не кассовый uninvoiced. Не промотировать слоты с кассовой оплатой или счетами.

### 2026-09-12 — Персональный урок на двух клиентов сохраняет только первого

- **Ошибка:** при создании персонального урока с двумя клиентами второй клиент мог исчезнуть до сохранения; в карточке затем отображался только первый.
- **Причина:** выбор способа оплаты/тарифа вызывал `applyLessonTariff`, которая безусловно подгоняла количество клиентских строк под тип тарифа через `pop()`. Если оператор уже выбрал второго клиента, эта строка удалялась из состояния формы перед `useAddPersonalLessons`.
- **Как избежать:** автоподгонка тарифа может добавлять недостающие поля, но не должна удалять заполненные клиентские строки. Если нужно убрать лишних участников, требовать явного действия оператора.

### 2026-09-11 — Карточка арендатора: «Не удалось загрузить данные» + `renters.error.notFound`

- **Ошибка:** RPC `get_renter_detail` вернул `renters.error.notFound`, хук бросил `Error` с этим ключом, `QueryErrorState` вывел generic «Не удалось загрузить данные» и сырой ключ без перевода.
- **Причина:** ключ уже есть в i18n («Арендатор не найден»), но экран ошибки загрузки не вызывал `t()` / `resolveMutationError` (в отличие от toast-мутаций); `!data` на карточке смешивался с сбоем запроса.
- **Как избежать:** в `QueryErrorState` переводить dotted i18n keys в заголовок; notFound не считать падением загрузки — пустой результат + «К списку».

### 2026-09-11 — Расписание: «сохранено», но групповой урок не меняется

- **Ошибка:** правки Silver (и др.) с окончанием «до даты» показывали успех, в сетке оставалась старая версия; подсказка «с 11.09» при занятии 16.09.
- **Причина:** живой слот с `valid_to` (конец серии) обрабатывался как уже закрытый; metadata UPDATE фильтровал `valid_to IS NULL` и не проверял число строк; `editDate` брался как сегодня, а не дата открытого урока.
- **Как избежать:** live = `isScheduleSlotLiveOnDate` (не `valid_to IS NULL`); версия с `lesson.date` с копированием `valid_to`; после UPDATE — `.select("id")` и ошибка при 0 строк.

### 2026-09-11 — Mini App: резерв пакета 2 дня вместо 3 после T−24 ч

- **Ошибка:** Uliana оплатила пакет на 11/18/25 сентября; карточка показывала «Доступно 100000», «Резерв 50% 200000» вместо резерва на все три дня.
- **Причина:** `_renter_wallet_reserved_prepay` считал только `lifecycle=active` без charge. 11 сентября уже `prepaid_charged` (окно T−24 ч), поэтому её 50% ушли из резерва, а неспаренный remainder того же слота оставался в spendable/FIFO.
- **Как избежать:** UI-резерв = uncharged active prepay + remainder `prepaid_charged`; spendable/available не тратят earmark; remainder charge берёт `wallet − reserved_active`, не чужой active-резерв. Инвариант только на `reserved_active`.

### 2026-09-11 — Расписание: «Не удалось загрузить данные урока» при первой оплате

- **Ошибка:** кнопка «Оплатить» в попапе урока сразу показывала toast, хотя карточка уже отображала клиента и долг.
- **Причина:** `handleOpenPay` требовал строку из отдельного `usePersonalLessons`, который стартует только при открытии попапа; до завершения запроса `data` пустой.
- **Как избежать:** для оплаты использовать уже загруженный `PersonalDisplayLesson` из сетки расписания; полный список уроков — только для серий/удаления, не как hard gate для pay.

### 2026-09-10 — Mini App iPhone: постоянная аренда → «Ошибка сервера»

- **Ошибка:** на iPhone quote/create пакета падали с `rpcFailed` («Ошибка сервера»), на Android/desktop тот же сценарий работал.
- **Причина:** `<select>` с `value="YYYY-MM-DD"` в iOS WKWebView часто возвращает видимый текст опции (локализованную дату). `(payload->>'valid_from')::date` даёт `invalid_datetime_format`, а RPC ловил только `invalid_text_representation` / `P0001`. Плюс `orgIsoWeekday` через Intl `weekday: short` на ru-iOS даёт «пн»/«Mon.» и молча подставляет понедельник.
- **Как избежать:** ISO-дату брать из `selectedIndex`/`days[]`, не из сырого `event.target.value`; weekday — `getUTCDay` от календарной даты; сервер — `_renter_parse_iso_date` и remap немеченых PG-ошибок в `renter.booking.fieldsInvalid`.

### 2026-09-10 — Mini App: «Пополнить» из брони открывает профиль под попапом

- **Ошибка:** при создании записи кнопка «Пополнить» переключала вкладку на «Мой профиль», а попап брони оставался поверх — форму пополнения нельзя было заполнить.
- **Причина:** в 0.1.7 sheet брони оставили открытым (правильно), но `openTopup` по-прежнему делал `setTab("mine")`.
- **Как избежать:** CTA из модали не менять нижний слой навигации; открывать вложенный sheet поверх той же формы.

### 2026-09-09 — Group chat_id и Start gate для staff-алерта Mini App

- **Ошибка:** алерт staff в группу Telegram нельзя класть в `renter_telegram_outbox.telegram_id` с CHECK `> 0`; `prepare_send` при `renter_id` переадресует на личку арендатора; без `/start` Bot API отвечает 403 `bot can't initiate conversation`.
- **Причина:** group/supergroup id отрицательный; FE1 rebind заточен под арендатора; webhook обрабатывал только private chat.
- **Как избежать:** CHECK ослаблять только для `staff_%`; staff enqueue не ребиндить; публичная группа — bind по username; invite — кандидат + Confirm в CRM; `/start` снимает gate_wait у staff-алертов; enqueue staff не должен валить RPC заявки.

### 2026-09-09 — Могильник удаления блокирует новую группу в то же время

- **Ошибка:** после удаления группового слота с первой даты (`valid_to = valid_from`) нельзя создать новое занятие — `schedule.error.groupOverlap`, хотя в сетке пусто.
- **Причина:** CHECK `valid_to >= valid_from` заставил retire занимать стартовую дату; `prevent_schedule_slot_overlap` / `prevent_personal_lesson_overlap` не отличали tombstone от однодневного урока.
- **Как избежать:** retire = `valid_to = valid_from - 1` (ноль занятых дат); однодневный урок = `valid_to = valid_from`; occupancy через `_schedule_slot_is_retired` / `_schedule_slot_active_on_date`; при закрытии с `closingDate === valid_from` не поднимать `valid_to` обратно до `valid_from`.

### 2026-09-08 — Mini App: отменённая бронь остаётся в сетке

- **Ошибка:** после отмены слот в Mini App всё ещё был «своим» (indigo), новую бронь поставить нельзя; «Мои записи» показывали «Отменена».
- **Причина:** `renter_get_occupancy.mine` и `renter_list_mine` не фильтровали `booking_status = cancelled`; `classifyInterval` считал любой overlap в `mine` занятым. `renter_get_occupancy.busy` не использовал `_schedule_slot_active_on_date` (retired/отменённые группы).
- **Как избежать:** occupancy Mini App синхронизировать с `_renter_location_slot_busy` / `_schedule_slot_active_on_date`; `mine` и list_mine — только `confirmed`; клиент — `occupiesMiniAppGrid`.

### 2026-09-08 — Серия аренд: preview OK, save `schedule.rental.conflict`

- **Ошибка:** preview серии писал «конфликтов нет», но `create_rental_series` возвращал `schedule.rental.conflict`.
- **Причина:** в 2.10.14 обновили только `preview_rental_conflicts`; `create_rental_series` при insert повторно проверяет через `schedule_location_has_conflict` со старой логикой групповых слотов.
- **Как избежать:** любые occupancy-предикаты (`preview_*`, `_renter_location_slot_busy`, `schedule_location_has_conflict`) менять синхронно; после правки preview — grep по `schedule_location_has_conflict` и `valid_from <= p_date`.

### 2026-09-08 — Ложный конфликт серии аренд после удаления группового слота

- **Ошибка:** серия аренд с 14.09 блокировалась на первом слоте, хотя в расписании занятий не было.
- **Причина:** удалённый групповой слот retire-ится как `valid_to = valid_from`; `expandSlotsToWeek` его скрывает, а `preview_rental_conflicts` всё ещё считал дату в диапазоне `valid_from..valid_to`.
- **Как избежать:** occupancy-проверки (аренда, mini app, события) использовать `_schedule_slot_active_on_date` / `isRetiredScheduleSlot`; учитывать `schedule_occurrence_cancellations` так же, как сетка расписания.

### 2026-09-08 — Удаление группового: toast без исчезновения из сетки

- **Ошибка:** после «удалено» занятие оставалось в расписании.
- **Причина:** primary delete для повторяющихся групп вызывал `cancel_group_lesson_occurrences` (отмена), а `expandSlotsToWeek` не фильтровал `schedule_occurrence_cancellations`; при «удалить с даты» иногда не проверялось, что `update` затронул строку.
- **Как избежать:** удаление группы — `closeScheduleSlotByDate`; отмена — отдельная кнопка; в expand учитывать cancellations; после update — `.select("id")` и ошибка, если 0 строк.

### 2026-09-08 — Удаление группового слота с первой даты серии

- **Ошибка:** `closeScheduleSlotByDate` при `closingDate === valid_from` ставил `valid_to = valid_from - 1`, что нарушало CHECK `valid_to >= valid_from` (`schedule_slots_check`).
- **Причина:** retire-слоты пытались уйти «до» valid_from; `_retire_schedule_slot_locked` в БД делал то же.
- **Как избежать (устарело 2026-09-09):** сначала retire кодировали как `valid_to = valid_from` из‑за CHECK. Актуальный контракт: tombstone = `valid_to = valid_from - 1`, однодневный урок = `valid_to = valid_from`; hard DELETE слотов с FK на `single_visits` по-прежнему нельзя.
- **Причина:** почему это произошло
- **Как избежать:** что делать иначе

## Записи

### 2026-09-10 — Персональный урок «С оплатой» остаётся неоплаченным в расписании

- **Ошибка:** после брони из расписания с кнопкой «С оплатой» уроки в сетке показывались с красной рамкой долга, хотя платёж проходил.
- **Причина:** `useAddPersonalLessons` инвалидировал кэш сразу после insert (`paid=no`), refetch мог завершиться уже после RPC оплаты и перезаписать свежие `paid_amount`/`paid=yes` устаревшими данными; при равном делении оплачивалась только доля первого клиента; idempotency key был один на урок, а не на charge.
- **Как избежать:** при create+pay в одном UX-потоке откладывать `invalidatePersonalLessonRelatedQueries` до успешной оплаты; проводить платёж по charge balances с `p_charge_id`; для equal split при «С оплатой» закрывать все начисления.

### 2026-09-08 — Dev Console developer_access_required при верном app_metadata

- **Ошибка:** `albertkoall@gmail.com` с `platform_role: developer` в `auth.users` получал `developer_access_required` в Dev Console.
- **Причина:** Edge Functions проверяли только `user.app_metadata` из `auth.getUser()` (может отставать) и `DEV_CONSOLE_ALLOWLIST`; часто пользователь был залогинен под другим email без developer-роли.
- **Как избежать:** `isDeveloperVerified` с fallback на `is_platform_developer` RPC; в Dev Console показывать signed-in email на экране отказа; CRM owner/admin ≠ platform developer.

- **Ошибка:** пользователь с несколькими membership попадал в последнюю/чужую CRM без выбора; при `rememberMe=false` клиент мог поднять старую Supabase-сессию из `localStorage` через fallback.
- **Причина:** `LoginPage` доверял `organization_id` из JWT, который строится от серверной `user_active_organizations`, а `authStorage.getItem()` для session mode читал `sessionStorage ?? localStorage`.
- **Как избежать:** после email-входа multi-membership всегда вести через явный `/select-organization`; `sessionStorage` и `localStorage` для GoTrue-сессии не смешивать; stale `user_active_organizations` исправлять сбросом active row, не удалением membership.

### 2026-09-07 — invalid_issuer_signature при выдаче lifetime key

- **Ошибка:** Dev Console → Keys → `invalid_issuer_signature`, хотя секрет `DEV_CONSOLE_ISSUER_SIGNATURE` задан в Supabase.
- **Причина:** Значение секрета нельзя прочитать обратно; введённая «подпись выдающего» не совпадает с тем, что было задано при включении фичи (июль 2026). Старая валидация всегда перехешировала expected — формат «HMAC в секрете» не поддерживался.
- **Как избежать:** Хранить passphrase в менеджере паролей; при потере — `npx supabase secrets set DEV_CONSOLE_ISSUER_SIGNATURE="…"` и то же значение в поле Dev Console. Для проверки: `node scripts/hash-issuer-signature.mjs "…"`.

### 2026-09-06 — Concurrent SQL-тесты оставили Lifetime в production

- **Ошибка:** В Dev Console /Tenants пять тестовых организаций (`FA3 Concurrent Org`, `FA7 Parallel Topup Org`, `FDB4 Concurrent/Expire/Cancel Race Org`) числились с бейджем Lifetime, хотя лицензию никто не покупал. Рядом остались `auth.users` `*@test.local` с паролем `testpass123` и helper-RPC (`_hall_rent_test_set_jwt`, `_test_fa3_hold_wallet_mutate`, …) с EXECUTE у `anon`/`authenticated`.
- **Причина:** FZ/FA3/FA7/FDB4 concurrent-тесты нельзя обернуть в `BEGIN/ROLLBACK` — параллельные `psql` должны видеть закоммиченные строки. Фикстуры специально ставят `organizations.status = licensed` и `organization_licenses.license_type = lifetime`, потому что гейт Mini App требует купленный CRM. Скрипты гоняли по `DATABASE_URL` linked production (changelog FZ: `db push` + тесты на linked DB) и не делали teardown.
- **Как избежать:** SQL-тесты только через `npm run test:db:*` / `psql-local-test.mjs` на local `supabase start`. Не класть production pooler в `DATABASE_URL` для тестов. `db:reset-test` и `hall-rent-integration-check` не ходят в `--linked`. Concurrent-раннеры в `finally` чистят фикстуры. Override только `ALLOW_PROD_DB_TESTS=1` / `ALLOW_PROD_DB_RESET=1`.

### 2026-09-06 — Occupancy view + unpaid filter = вечная загрузка

- **Ошибка:** У преподавателя в расписании бесконечно «Загрузка неоплаченных уроков...».
- **Причина:** `personal_lessons_teacher_v` после occupancy отдаёт чужие уроки зала с `paid = 'no'`. `useScheduleDebtors` грузил все `paid=no` без `teacherMemberId` и пагинировал всю историю (RLS/view таймаут, TanStack Query так и остаётся в `isLoading`).
- **Как избежать:** списки долгов преподавателя фильтровать на PostgREST (`teacherMemberId`, `excludeCancelled`); не сканировать occupancy-view без даты/педагога. Полноэкранный `LoadingState` не ставить под сеткой — компактный баннер.

### 2026-09-06 — PostgREST embed составного FK

- **Ошибка:** Расписание не грузилось: `Could not find a relationship between 'lesson_occurrence_substitutes' and 'schedule_slots' in the schema cache`.
- **Причина:** `select` с вложенным `schedule_slots!…fkey(location_id)` по составному FK `(organization_id, schedule_slot_id)`. PostgREST schema cache такое resource embedding не отдаёт (имя FK ещё и обрезается).
- **Как избежать:** не эмбедить через составные tenant FK; читать плоские колонки и стыковать `location_id` на клиенте из уже загруженных `schedule_slots`.

### 2026-09-05 — Инвайт: stale `__TDB_INVITE_TOKEN__` блокирует новую ссылку

- **Ошибка:** Актуальная ссылка из «Команда» всё равно давала «Приглашение недействительно или истекло», хотя `preview-invite` по новому токену отвечал 200.
- **Причина:** `parseInviteTokenFromLocation` брал boot-stash **раньше** hash; при смене `#token=` без полной перезагрузки (или после первого отозванного инвайта) в stash оставался старый `TDB-INV-…`.
- **Как избежать:** приоритет URL (query/hash) над stash; stash — только fallback после wipe Telegram; на `hashchange` сбрасывать preview.

### 2026-09-05 — Инвайт преподавателя: «недействительно или истекло»

- **Ошибка:** Ссылка `/accept-invite#token=TDB-INV-…` показывала «Приглашение недействительно или истекло», хотя инвайт был свежий.
- **Причина:** `telegram-web-app.js` грузится на всех страницах CRM и переписывает `location.hash` до React — токен из fragment терялся. Парсер брал весь хвост после `#token=` и ломался, если Telegram дописывал свои параметры. При уже открытой сессии CRM (владелец проверяет ссылку) `preview` пропускался, `accept-invite` падал на чужом email и маскировался под generic/expired.
- **Как избежать:** снимать `#token=` синхронным `/invite-token-boot.js` до Telegram SDK; парсить hash через `URLSearchParams`; всегда делать `preview-invite` до accept; mismatch email → «выйти и продолжить», не «истекло».

### 2026-09-05 — CRM PNG: Telegram-ошибка в обычном Chrome

- **Ошибка:** В мобильном Chrome «Скачать PNG» показывало «Разрешите загрузку файлов в Telegram».
- **Причина:** `telegram-web-app.js` грузится всегда, поэтому `Telegram.WebApp.downloadFile` существует и вне Mini App; путь шёл в native Telegram API без `initData`.
- **Как избежать:** Telegram download только при непустом `WebApp.initData`; в браузере — same-origin HTTP download (`Content-Disposition: attachment`), не share sheet и не `downloadFile`.

### 2026-09-05 — CRM PNG в Mini App: share sheet вместо сохранения

- **Ошибка:** На Android «Скачать PNG» в CRM Mini App открывал системный share, хотя QR в Mini App арендатора сохранялся на устройство.
- **Причина:** `Telegram.WebApp.downloadFile` принимает только HTTPS с домена Mini App; в CRM передавался signed URL `supabase.co`. Bucket `exports` не разрешал `image/png`, upload тихо падал. Callback `downloading` считался успехом, затем `<a download>` / share sheet.
- **Как избежать:** как QR — same-origin proxy `/api/export-file` с allowlist `exports` signed URL, self-contained `api/*`; HEAD (image/*, ≥200 B) до `downloadFile`; UI success только на `status === "success"`; MIME PNG в bucket.

### 2026-09-05 — PNG расписания: белый файл

- **Ошибка:** «Скачать PNG» сохранял пустую белую картинку.
- **Причина:** `html-to-image` не рисует цвета Tailwind v4 (`oklch`) и копирует off-screen `left: -10000px` в SVG-клон — в кадре ничего нет.
- **Как избежать:** не снимать DOM CRM через `html-to-image`/`html2canvas`; для расписания рисовать сетку на canvas по данным (`exportSchedulePng`).

### 2026-09-05 — Mini App: два аккаунта → один профиль

- **Ошибка:** Вход с другого Telegram-аккаунта показывал профиль первого пользователя.
- **Причина:** `App.tsx` при наличии persisted GoTrue-сессии в `localStorage` (ключ `tangodb-renter-auth-{orgId}`) пропускал `mintRenterSession` и сразу вызывал `renter_bootstrap` — сессия привязана к первому `telegram_id`.
- **Как избежать:** перед reuse сессии сверять `app_metadata.telegram_id` с `user.id` из текущего `initData`; при расхождении — `signOut` и полный mint (сервер создаёт/находит renter по `telegram_id`).

### 2026-09-04 — CRM: две «Подписи» и ошибка удаления QR

- **Ошибка:** В настройках аренды два QR с одинаковой подписью «Подпись (банк, кошелёк)»; удаление → `renter.qr.deleteFailed`.
- **Причина:** Пустой `label` в списке подставлял i18n-ключ поля формы; `DELETE` из `organization_rental_qr_assets` падал на FK `renter_topup_requests.qr_asset_id` для resolved заявок.
- **Как избежать:** для пустого label — дата загрузки, не текст label поля; перед удалением QR отвязать `qr_asset_id` у confirmed/rejected; pending по-прежнему блокирует delete.

### 2026-09-04 — Mini App показывал «чужой» QR вместо загрузки студии

- **Дата:** 2026-09-04
- **Ошибка:** В кабинете арендатора отображался другой QR, не тот PNG, который владелец загрузил в CRM.
- **Причина:** `renter_list_active_qr` отдавал `signed_url` из SQL `_renter_qr_signed_url` (часто невалидный JWT на hosted); при сбое `createSignedUrl` Mini App подставлял этот URL или base64 из Edge вместо файла в Storage.
- **Как избежать:** для Mini App источник истины — только `storage_path` + клиентский `createSignedUrl` или Edge `signed_url`; RPC `signed_url` не использовать; `qrDisplaySrc` — только https signed URL, без base64.

### 2026-09-04 — Mini App QR proxy 500 → Telegram сохранял TXT

- **Дата:** 2026-09-04
- **Ошибка:** `/api/qr-file` падал с `FUNCTION_INVOCATION_FAILED`; Telegram предлагал скачать `studio-qr-*.png` размером ~96 B как TXT; UI писал «QR сохранён».
- **Причина:** Edge handler импортировал `../src/lib/qrProxy` — на Vercel это не бандлится и функция крашится; callback `downloadFile` со статусом `downloading` считался успехом; тело ответа Vercel error (~96 B) уходило в файл.
- **Как избежать:** `api/*` — только self-contained код; перед `downloadFile` — HEAD на прокси (image/*, size ≥ 200); success UI только на `status === "success"`.

### 2026-09-04 — Mini App QR: не тот макет и «Сохранить» ничего не писало на диск

- **Дата:** 2026-09-04
- **Ошибка:** В кабинете арендатора показывался не тот QR, что студия загрузила в CRM; кнопка «Сохранить QR» не сохраняла файл.
- **Причина:** preview предпочитал Edge `content_base64` (перекодировка могла исказить картинку) вместо Storage signed URL, которым пользуется CRM; `Telegram.WebApp.downloadFile` принимает только HTTPS с домена Mini App, а `data:`/`supabase.co` + ложный success у `<a download>` в WebView ничего не сохраняли.
- **Как избежать:** для превью брать тот же signed URL, что CRM; для Telegram download — same-origin proxy (`/api/qr-file`) с allowlist только `org-rental-qr` signed URL; success только из callback `downloadFile`, не из `click()` якоря.

### 2026-09-04 — Mini App QR застревал на «Загрузка…»

- **Дата:** 2026-09-04
- **Ошибка:** В форме пополнения Mini App выбран активный QR студии, но картинка не появлялась — бесконечный текст «Загрузка…».
- **Причина:** `renter-qr-upload` отвечал CORS только из `ALLOWED_ORIGINS` (CRM), origin Mini App (`RENTER_MINIAPP_ORIGIN`) отклонялся; SQL `_renter_qr_signed_url` на hosted часто `null` без `jwt_secret` GUC; `StudioQrPreview` заново вызывал sign при каждом обновлении списка и не останавливался, если URL так и не появился.
- **Как избежать:** функции, которые вызывает и CRM, и Mini App — union CORS (`ALLOWED_ORIGINS` ∪ `RENTER_MINIAPP_ORIGIN`) и полный allow-list заголовков `functions.invoke`; для Telegram WebView отдавать QR inline (`data:` / base64), не только Storage signed URL; preview — одна попытка, затем ошибка, не вечный loading.

### 2026-09-04 — Mini App QR preview пропадал после замены QR

- **Дата:** 2026-09-04
- **Ошибка:** В форме пополнения Mini App при активном QR студии картинка могла не отображаться, хотя `<select>` визуально показывал QR.
- **Причина:** `topupQrId` сохранял старый id после замены/деактивации QR; React `<select value>` без matching option визуально падал на первый option, но preview искал `q.id === topupQrId` и не рендерил `<img>`.
- **Как избежать:** После каждой загрузки динамического списка синхронизировать выбранный id с текущими options: сохранить только существующий id, иначе выбрать первый доступный или сбросить состояние; покрывать refresh/replace сценарий тестом.

### 2026-09-04 — FDB2 откатил FA1 debt assign; overload PG functions (FZ)

- **Ошибка:** `renter_miniapp_p0_reproduction_test` падал (debt=1000 вместо 600); FA4/FDB cancel — `function _renter_mark_terminal is not unique`; FB3 confirm — `_renter_credit_wallet_topup is not unique`.
- **Причина:** FDB2 скопировал `_renter_early_close_pack` с `debt_amount += delta` вместо FA1 `debt_amount = delta`; FDB3/FA6 добавили 5/7-аргументные версии с `DEFAULT`, не сделав `DROP` старых overload.
- **Как избежать:** при `CREATE OR REPLACE` с новым optional-аргументом — явный `DROP FUNCTION` старой сигнатуры; при правке early-close — прогонять `test:db:renter-miniapp-p0` и stage-a gate; хвост FZ до деплоя миграций на prod.

### 2026-09-04 — initData chat/receiver и webhook secret order (FE5)

- **Дата:** 2026-09-04
- **Ошибка:** подписанный launch с полями `chat`/`receiver` отклонялся целиком; webhook парсил JSON до проверки secret; group `my_chat_member` мог проставить `bot_started`; replay initData обходил suspension; bind race оставлял orphan auth user; QR topup проходил без allowlisted chat; CRM client redirect после HTML с `frame-ancestors 'self'`.
- **Причина:** жёсткий deny-list полей initData; порядок обработки webhook; отсутствие private-only classifier; idempotent ветка mint без повторной проверки `organization_allows_writes`; неполная очистка проигравшего createUser; server gate topup не дублировал UI; handoff только на клиенте.
- **Как избежать:** identity только из `user.id` после HMAC; group launch — отдельный код ошибки; secret header до `req.json()`; `classifyTelegramWebhookUpdate` только private; replay mint перепроверяет suspension; bind возвращает `existing_auth_user_id` и Edge удаляет orphan; `renter.topup.chatRequired` для QR; Vercel 302 + Vite dev middleware вместо client redirect.

### 2026-09-04 — Storage SELECT обходил active-only QR (P1-24)

- **Дата:** 2026-09-04
- **Ошибка:** `_org_rental_qr_storage_readable` разрешал renter читать любой объект `org-rental-qr` своей организации, включая деактивированные и заменённые QR; signed URL жил ~1 ч.
- **Причина:** политика проверяла только org-префикс пути; TTL 3600 с в Storage fallback и Edge sign.
- **Как избежать:** для `actor=renter` требовать `organization_rental_qr_assets.is_active` + совпадение `storage_path`; TTL signed URL = 300 с; SQL-тест `renter_miniapp_fe2_qr_storage_active_test.sql`.

### 2026-09-04 — outbox шлёт на снимок telegram_id после rebind (P1-22)

- **Дата:** 2026-09-04
- **Ошибка:** `renter_telegram_outbox` хранил `telegram_id` при enqueue; drain отправлял на старый адрес после перепривязки арендатора.
- **Причина:** recipient не пересчитывался между enqueue и send; gate проверял только снимок в строке outbox.
- **Как избежать:** перед send вызывать `renter_telegram_outbox_prepare_send` (текущий `renters.telegram_id`); SQL-тест rebind enqueue→drain (`renter_miniapp_fe1_outbox_rebind_test.sql`).

### 2026-09-03 — hold cooldown переносился между датами (P1-06)

- **Дата:** 2026-09-03
- **Ошибка:** удалённый холд понедельника укорачивал таймер новой брони в пятницу в том же зале — `_renter_inherited_hold_expires_at` не фильтровал `rental_date`.
- **Причина:** наследование сравнивало org, renter, location и часы, но не календарную дату.
- **Как избежать:** в inherited expiry всегда передавать `p_date`; SQL-тесты same date / different date (`renter_miniapp_fb4_hold_date_cancel_test.sql`).

### 2026-09-03 — FA6 снова вставил `rental_advances.notes`

- **Дата:** 2026-09-03
- **Ошибка:** `staff_renter_wallet_topup` и `reverse_renter_wallet_topup` после FA6 падали на `column notes does not exist`; stage A (FA7) не проходил.
- **Причина:** в таблице `rental_advances` нет `notes` (уже ловили в `20261042000003` / `20261053000001`); FA6 миграция скопировала INSERT/UPDATE с `notes`.
- **Как избежать:** при любом touch wallet topup/reversal сверять схему `rental_advances`; external ref — только в `renter_wallet_ledger`; regression — `npm run test:db:renter-miniapp-stage-a`.

### 2026-09-03 — staff-topup без review и без компенсации (FA6 / P0-01 operational)

- **Ошибка:** direct staff-topup в карточке арендатора зачислял кошелёк одним кликом; ошибочное зачисление нельзя было компенсировать видимой audit-операцией.
- **Причина:** не было read-only preview RPC и append-only `topup_reversal`; UI вызывал `staff_renter_wallet_topup` сразу.
- **Как избежать:** `preview_staff_renter_wallet_topup` + confirm-диалог с эффектом; `reverse_renter_wallet_topup` создаёт `topup_reversal` (не DELETE ledger), с причиной и `member_can_record_rental_payment`; CRM не обходит review.

### 2026-09-03 — pack idempotency без сверки payload (FA5 / P1-17)

- **Ошибка:** повтор `renter_create_recurring_pack` с тем же `idempotency_key`, но другими weekdays/time, возвращал старую серию как успех; `unique_violation` handler тоже не сравнивал payload.
- **Причина:** идемпотентность сверяла только `location_id`, `valid_from/to`, `renter_id`, но не pattern (weekdays, time); concurrent path возвращал `already_applied` без fingerprint.
- **Как избежать:** хранить `rental_series.payload_fingerprint` (canonical md5: location, dates, sorted weekdays, normalized time, renter); при hit и в `unique_violation` сравнивать fingerprint → `idempotencyMismatch`; legacy rows без колонки — reconstruct из `rental_series_patterns`.

### 2026-09-03 — debt lifecycle при нулевом долге и FIFO внутри cancel-pack (FA4 / P1-16, P1-18)

- **Ошибка:** после полного `debt_settle` remainder-долг оставался `lifecycle=debt` при `debt_amount=0`; `renter_cancel_pack` / ban откатывались, когда mid-loop FIFO активировал следующий `awaiting_payment` и `delete_hold` падал с `renter.cancel.notHold`.
- **Причина:** `_renter_debt_settle` менял lifecycle на `settled` только при `remainder_charged_at IS NOT NULL`; каждый slot cancel вызывал `_renter_apply_wallet` → FIFO внутри snapshot-цикла.
- **Как избежать:** при `debt_amount=0` всегда `lifecycle=settled` (+ `remainder_charged_at` при remainder-долге); CHECK `debt ∧ amount=0`; batch cancel/ban с `p_defer_wallet` и один `_renter_apply_wallet` после всех terminal transitions; тесты mixed active+awaiting.

### 2026-09-03 — create gates только до lock (FA3 / P1-15)

- **Ошибка:** `renter_create_booking` / `renter_create_recurring_pack` проверяли debt/ban/status до `_renter_acquire_miniapp_locks`; при ожидании lock конкурентный долг/бан/disable не блокировали create.
- **Причина:** mutable gates читались один раз до критической секции; после получения lock состояние арендатора не перечитывалось.
- **Как избежать:** после location-date + wallet lock повторить `_renter_create_gates`; конкурентные тесты create ↔ debt/ban/disable; не менять порядок lock (sorted location dates, затем wallet).

### 2026-09-03 — staff-topup SELECT-then-credit и UUID в mutateFn (FA2 / P0-01)

- **Ошибка:** прямое пополнение кошелька сотрудником задваивалось при lost-response retry (новый UUID) и при двух конкурентных вызовах с одним ключом (оба проходили `check_operation_idempotency` до lock, второй `store` — `ON CONFLICT DO NOTHING`).
- **Причина:** `check_operation_idempotency` — STABLE SELECT до `_renter_acquire_miniapp_locks`; `crypto.randomUUID()` внутри `useStaffRenterWalletTopup.mutateFn` на каждый вызов.
- **Как избежать:** claim (INSERT pending) **после** wallet lock, **до** credit; `store` завершает pending; клиент создаёт operation key при открытии формы и шлёт тот же ключ при retry; не путать с `disabled={isPending}` на один in-flight.

### 2026-09-03 — early-close `debt_amount +=` и reuse фазы `debt_settle` (FA1 / P0-02, P0-03)

- **Ошибка:** раннее закрытие пакета при remainder-долге удваивало долг (`400 + 600 = 1000` вместо `600`); повторный settle после нового долга обнулял `debt_amount` без debit, тихо reusing ledger-строку `phase = debt_settle`.
- **Причина:** `v_already` не включал существующий remainder-долг, но `debt_amount` прибавлялся к `v_delta`; уникальный индекс `(rental_id, phase)` + `_renter_wallet_insert_entry` при `unique_violation` возвращал id старой строки без проверки суммы.
- **Как избежать:** для surcharge присваивать `debt_amount = v_delta - v_take`, не `+=`; каждое возникновение долга — отдельная фаза (`debt_charge_seq` + `debt_settle:<seq>`); при phase-conflict проверять совпадение суммы, иначе ошибка.

### 2026-09-03 — QR Mini App нельзя держать на одноразовом URL, а `rental_advances.notes` надо проверять во всех RPC

- **Ошибка:** арендатор не видел QR и не мог скачать его на устройство; CRM «Принять аванс» снова падала на `column "notes" of relation "rental_advances" does not exist`.
- **Причина:** клиент Mini App жил на короткоживущем signed URL без принудительного перевыпуска при повторном показе/скачивании. Параллельно Mini App-topup уже была починена без `notes`, но отдельные CRM RPC/JSON всё ещё читали и писали несуществующую колонку `rental_advances.notes`.
- **Как избежать:** для приватных QR выдавать свежий signed URL по user action через Edge/service-role, а не рассчитывать, что старый URL ещё жив. При follow-up по схеме аренды проверять все RPC и представления, которые трогают `rental_advances`, а не только один путь topup.

### 2026-09-02 — Mini App аренды открывал логин CRM

- **Ошибка:** ссылка `t.me/<bot>/booking?startapp=<org>` показывала «Вход в CRM» вместо кабинета арендатора с входом по Telegram ID.
- **Причина:** Vercel-проект `tangodb-renter` собирался из корня репозитория (корневой `vercel.json` = CRM). BotFather URL `https://tangodb-renter.vercel.app` был верный, но на origin лежала CRM. Telegram Desktop WebView не режется `frame-ancestors 'self'`.
- **Как избежать:** Root Directory проекта Mini App = `tangodb-renter`; после деплоя проверять `<title>` «аренда зала», не «Панель Управления». CRM с `tgWebAppStartParam` UUID не монтировать логин команды — handoff на origin кабинета.

### 2026-09-02 — блок Mini App: технические подсказки вместо сценария

- **Ошибка:** владелец не понимал, группа это или личный чат, и нужно ли ему своё Mini App.
- **Причина:** под полями стоял allowlist URL и путь BotFather, без «зачем» и без «своё приложение писать не нужно».
- **Как избежать:** в полях — назначение (чат для чеков, короткое имя в боте); пошаговый путь — под спойлером.

### 2026-09-02 — правило зала «истекло», хотя урок внутри срока

- **Ошибка:** оплата урока 28.08 требовала подтверждения, правило действовало до 31.08. Правки 2.9.21–2.9.24 не проявлялись в UI.
- **Причина:** SQL на проде уже сравнивал **дату урока** (`ack` для 28.08 = false). Фронт на Vercel остался на **2.9.20**: деплой 2.9.24 упал (`filterNewPersonalSeriesSlots` импортируется, но не экспортирован). Старый клиент вызывает `get_venue_cost_rule_status` **без** даты урока → сравнение с сегодня.
- **Как избежать:** после push проверять статус Vercel (не только git); `npm run build` на том же дереве, что уходит в коммит; гейт оплаты — дата записи, не `current_date`.


### 2026-09-02 — пара в CRM, один человек в Google Calendar

- **Ошибка:** в сетке «Вероника & Аня», в Google Calendar только первый человек.
- **Причина:** заголовок события склеивал имена через запятую (недельный вид Google показывает первый токен); после 2.8.15 имена убрали из описания; `&` в HTML-описании Google съедает хвост; reconcile не трогает уже synced события.
- **Как избежать:** в Google-заголовке и описании соединять людей через « и »; дублировать список в `Клиенты:`; при смене формата ставить outbox `upsert` по будущим урокам, не `refresh_member`.

### 2026-09-02 — пересечение при правке персоналки (клиент / weekly / GCal)

- **Ошибка:** добавление второго клиента в существующий слот блокировалось пустым плательщиком; при «повторять еженедельно» сохранение падало с неясным пересечением; freebusy предупреждал о занятости Google на этом же уроке.
- **Причина:** эффект плательщика обнулял значение вместо первого клиента; weekly на edit пытался INSERT уже существующие даты, а конфликт проверялся только по текущей неделе; freebusy не исключал слот, который уже синхронизирован в Google.
- **Как избежать:** при 2+ клиентах дефолт плательщика = первый клиент; новые даты серии — только свободные слоты, с refetch диапазона; toast конфликта с ФИО и интервалом; freebusy не проверять неизменённый текущий слот.

### 2026-09-02 — сырой i18n-ключ в toast (camelCase)

- **Ошибка:** toast показывал `hooks.error.personalOverlap` и `integrations.googleCalendar.errorEdgeFunctionUnreachable` вместо перевода.
- **Причина:** `isI18nKey` разрешал только `[a-z0-9_]`; сегменты вроде `personalOverlap` / `googleCalendar` не считались ключами, и `resolveMutationError` отдавал строку как есть.
- **Как избежать:** regex ключей — `[a-z][a-zA-Z0-9_]*` на сегмент; mutation toast только через `resolveMutationError`, не `res.error` напрямую.

### 2026-09-02 — отмена группы vs FK single_visits

- **Ошибка:** отмена даты группового занятия падала на `single_visits_organization_id_schedule_slot_id_fkey`.
- **Причина:** `_apply_group_slot_cancellations_locked` делал `DELETE` слота перед split/reinsert; `single_visits.schedule_slot_id` — `ON DELETE RESTRICT`.
- **Как избежать:** не удалять строку `schedule_slots` при split — UPDATE первого сегмента, INSERT остальных; полное закрытие — `valid_to = valid_from - 1`.

### 2026-08-31 — R6 SQL-тест: дубль member и CHECK period (ops)

- **Ошибка:** `renter_miniapp_r6_addon_purchase_test.sql` падал на production: duplicate `(organization_id, user_id)` и `organization_addons_check` при `period_end < period_start`.
- **Причина:** два INSERT в `organization_members` с одним owner; expired-addon сценарий менял только `period_end`.
- **Как избежать:** один INSERT с явными `id` + `ON CONFLICT (organization_id, user_id)`; для expired — сдвигать и `period_start`, и `period_end`.

### 2026-08-30 — rental_advances.notes не существует (R2 credit topup)

- **Ошибка:** `_renter_credit_wallet_topup` падал на `column "notes" of relation "rental_advances" does not exist`.
- **Причина:** в INSERT скопировали несуществующую колонку; тот же промах уже чинили в `20260873000001`.
- **Как избежать:** колонки `rental_advances` — amount/allocated_amount/currency/method/idempotency_key/created_by/operation_date. Заметки не писать. Перед INSERT сверять CREATE TABLE + поздние ALTER, не «как invoices».

### 2026-08-30 — Storage protect_delete (R2 QR)

- **Ошибка:** `delete_organization_rental_qr_asset` падал на `Direct deletion from storage tables is not allowed`.
- **Причина:** hosted Storage ставит `storage.protect_delete()`; `DELETE FROM storage.objects` из SQL запрещён.
- **Как избежать:** метаданные в RPC; объект — Storage API (service_role Edge). Не копировать DELETE из `renter_documents` на новые bucket.

### 2026-08-30 — фикстуры R1c: archived_at, jsonb text, занятость зала

- **Ошибка:** SQL-тесты R1c падали на `renters_archived_at_consistency`, на `(jsonb ->> 'success') IS NOT TRUE` и на `renter.booking.conflict` у пакета.
- **Причина:** `status=archived` требует `archived_at IS NOT NULL`. `->>` даёт text, не boolean. Occupancy считается по залу, не по арендатору: разовая на 08:00 блокирует пакет 08:00 в том же зале.
- **Как избежать:** архивного арендатора вставлять с `archived_at`. Для JSON сравнивать `->> 'success' IS DISTINCT FROM 'true'` или `(-> 'success')::boolean`. Пакет/quote в тестах ставить на свободный интервал, не на время `_r1c_slot_at`.

### 2026-08-30 — SQL three-valued logic: CHECK и `IF NOT` пропускают NULL (R0 Mini App)

- **Ошибка:** `INSERT rentals channel=miniapp` без `lifecycle` проходил CHECK; `renter_miniapp_addon_is_active(чужой org)` для renter JWT возвращал true.
- **Причина:** `CHECK (miniapp AND lifecycle IN (...))` при `lifecycle IS NULL` даёт NULL, а CHECK принимает всё, что не FALSE. `IF NOT (auth_organization_id() = p_org OR …)` при NULL org-claim тоже NULL — ветка отказа не выполняется.
- **Как избежать:** для дискриминатора писать `(channel = 'cashier') = (lifecycle IS NULL) AND …`. Для boolean-гейта: `IF v_visible IS NOT TRUE THEN RETURN false` (NULL ≠ pass). В SQL-тестах R0 сразу проверять INSERT miniapp без lifecycle и helper с чужим `p_org` на renter JWT.

### 2026-08-28 — L1/L25: секреты и Realtime в Dashboard, не в git (S40)

- **Ошибка:** notify-email разработчика жил в исходнике Edge; локальный Realtime был включён без подписок SPA.
- **Причина:** fallback-константа в функции; `config.toml` копирует шаблон с `enabled = true`.
- **Как избежать:** `DEVELOPER_NOTIFY_EMAIL` только в Supabase Secrets; SPA не шифровать. Hosted Realtime: не публиковать tenant-таблицы сверх дефолта, CRM не подписывается на `postgres_changes`.

**Чеклист Supabase Dashboard (production, S40):**

| Настройка | Требование |
|-----------|------------|
| Edge Secrets | `DEVELOPER_NOTIFY_EMAIL` задан (иначе заявка сохраняется, письмо нет — если нет email в `platform_payment_methods.config.contacts`) |
| Realtime publications | не добавлять tenant-таблицы; SPA не использует канал |
| Data API | `crm_product_versions` без SELECT у `authenticated` (миграция S40) |

### 2026-08-28 — M1: модуль — UI, роль — API (S36)

- **Ошибка:** скрытие `/finance`, баннер `isReadOnly` и флаги в `permissions.ts` воспринимались как защита API.
- **Причина:** `PanelAccessRoute` / JSONB `modules` живут только в SPA; PostgREST смотрит RLS и роль (`can_read_financial`, `organization_allows_writes`).
- **Как избежать:** модули (`finance_basic` и др.) не класть в RLS — сломает accountant при выключенном пункте меню. Деньги и write закрывать ролью + RPC/RLS (S07–S33). Storage `exports` — `can_export_data()` (уже S25). Не строить DLP на табличный SELECT (H8).

### 2026-08-28 — H7: R4 на финансы ≠ маскирование PII contacts (S32)

- **Ошибка:** masking views R4 сняли финансовые колонки с абонементов/персоналок, но teacher `SELECT *` на `clients` отдавал телефон, telegram, email и данные опекунов.
- **Причина:** журнал, сетка и продажа берут ФИО из той же строки `clients`; R4 закрыли деньги, контактную карточку не трогали.
- **Как избежать:** сначала view без contact PII и перевод `useClients` / `useClientDirectory` (teacher) на view, потом `DROP` teacher SELECT на base. Не DROP раньше хука — пустые ФИО. Teacher UPDATE не должен слать пустые phone/email/guardian с формы, иначе затрёт PII, которых нет во view.

### 2026-08-27 — M17: recovery-код в JSON и history.state (S31)

- **Ошибка:** `create-self-service-demo-org` отдавал plaintext `recovery_code`; `RegisterPage` клал его в `navigate(..., { state })`, код жил в `history.state` после онбординга (XSS / расширение).
- **Причина:** удобный проброс между GuestRoute `/register` и экраном кода без отдельного in-memory канала; повторный показ не был отрезан от memberships-редиректа.
- **Как избежать:** один показ из ответа в React state; между страницами — take-once память модуля, не `location.state` / storage; копия только письмом; `already_has_org` без plaintext; не уводить с экрана кода, пока пользователь не нажал продолжить.

### 2026-08-27 — ссылка инвайта пропадала после обновления страницы

- **Ошибка:** после ручного инвайта URL жил только в React state; reload стирал ссылку, а в БД был только hash.
- **Причина:** сознательный отказ хранить plaintext после S01/M2.
- **Как избежать:** для ручной доставки хранить `invite_url` в строке инвайта, отдавать только через `organization_invites_team_v` (`can_manage_team`); чистить URL при accept/revoke. Не класть `token_hash` в view.

### 2026-08-27 — инвайт только письмом без Resend: ссылка теряется

- **Ошибка:** после S01/M2 `invite-member` не отдавал `invite_url`; без `RESEND_API_KEY` инвайт создавался, письмо не уходило, plaintext-токен нельзя было восстановить.
- **Причина:** единственный канал ссылки — email, а секрет Resend в production не был задан; домен для отправителя тоже не настроен.
- **Как избежать:** пока нет почтового домена — показывать ссылку **один раз** в UI для копирования; не класть её в список ожидающих и не в storage. Email-отправку инвайтов не включать без верифицированного домена.

### 2026-08-27 — M31+M32+L10: auto-expose ALL = REST write при дырявой RLS (S27)

- **Ошибка:** на production Supabase auto-expose давал `GRANT ALL` новым таблицам ролям `anon`/`authenticated`; любая слабая RLS-политика превращалась в REST write/read.
- **Причина:** implicit default Supabase до 2026-05-30; точечные REVOKE S05–S26 не закрывали будущие таблицы и не снимали ALL у `anon`.
- **Как избежать:** `auto_expose_new_tables = false` в `config.toml` + Dashboard «Expose new tables = OFF»; после точечных REVOKE — ковровый `REVOKE ALL` у `anon` и явный именованный `GRANT SELECT`/write для SPA (не «и т.д.» — снимает views и GCal/должников); `ALTER DEFAULT PRIVILEGES REVOKE ALL`; не возвращать write на RPC-only таблицы.

### 2026-08-27 — M34+M49: DEFINER oracle по UUID; ковровый REVOKE EXECUTE у authenticated (S22)

- **Ошибка:** `subscription_client_display_for_date`, `is_active_member`, `organization_allows_reads` и др. DEFINER RPC с `GRANT … TO authenticated` отдавали данные чужой орг при известном UUID; `CREATE FUNCTION` по умолчанию даёт EXECUTE роли `PUBLIC` (в т.ч. `anon`).
- **Причина:** membership/`auth_organization_id()` не сверялся с клиентским `p_org_id`; миграции не всегда делали `REVOKE FROM PUBLIC`; буквальный S22 шаг 5 «REVOKE ALL FUNCTIONS FROM authenticated» роняет RLS-хелперы и кассу.
- **Как избежать:** в DEFINER при JWT: `p_org_id IS DISTINCT FROM auth_organization_id()` → false/пусто; `apply_scheduled` — только JWT org; внутренние oracle (`organization_has_*`, `is_platform_developer`) — `REVOKE` у `authenticated`/`anon`/`PUBLIC`; массовый revoke только `PUBLIC`+`anon`, не `authenticated`.

### 2026-08-27 — H11: teachers_can_edit_clients только в permissions.ts (S15)

- **Ошибка:** преподаватель мог INSERT/UPDATE/DELETE `clients` через PostgREST при `teachers_can_edit_clients=false`; `teacher_can_write_clients()` проверял только JWT-scope, не org-флаг; `subscriptions_update_teacher` не валидировал `client_id2/3` в WITH CHECK.
- **Причина:** флаг завели в UI (`canTeacherWriteClients`), SQL-политики не синхронизировали; одноимённая SQL-функция означала «есть scope», не «разрешено настройкой».
- **Как избежать:** org-флаги §9 дублировать в RLS/RPC как `teacher_can_write_subscriptions`; scope вынести в отдельный хелпер; DELETE клиентов teacher запретить; client_id* абонемента — WITH CHECK через `teacher_can_access_client` (страховка при возможном REVOKE S08).

### 2026-08-27 — H2 + H6 + M20: демо-ключ в JSON, in-memory rate limit, Turnstile fail-open (S13)

- **Ошибка:** `request-demo-key` возвращал `{ key: "TDB-DEMO-..." }` в HTTP-ответе; `rateLimit.ts` хранил счётчики в `Map` (не переживал масштабирование); `turnstile.ts` при пустом `TURNSTILE_SECRET_KEY` возвращал `{ ok: true }` на production.
- **Причина:** ключ «на всякий случай» в JSON для UI fallback; простой in-process limiter без shared store; dev-friendly skip captcha без проверки окружения.
- **Как избежать:** демо-ключ только в email; rate limit через `edge_rate_limit_buckets` + `check_edge_rate_limit` (service_role); IP только `cf-connecting-ip`; без секрета Turnstile — `{ ok: false }` вне local dev (`ENVIRONMENT=local` или localhost URL); лог `turnstile_secret_missing` при деплое.

### 2026-08-27 — H3/M8: JWT в localStorage по умолчанию; MFA не включена (S28)

- **Ошибка:** `readRememberMePreference()` при отсутствии ключа возвращала `true`; `signInWithEmail(..., rememberMe = true)` — вызов без галочки (AcceptInvitePage) писал refresh в `localStorage`. MFA TOTP/WebAuthn в `config.toml` были `enroll_enabled = false`.
- **Причина:** дефолт «удобнее оставаться в системе» без явного согласия; MFA в шаблоне Supabase CLI выключена; session timebox уже задан в S12.
- **Как избежать:** default remember-me = **false** в `readRememberMePreference` и дефолте `signInWithEmail`; галочка = явное согласие на `localStorage`. В `config.toml`: TOTP `enroll_enabled`/`verify_enabled` = true (optional). WebAuthn MFA на текущем плане Supabase не поддерживается (422 при `config push`). Оператор сверяет production Dashboard:

**Чеклист Supabase Dashboard → Authentication (production, MFA optional):**

| Настройка | Требование |
|-----------|------------|
| Session timebox | **24h** в `config.toml`; на hosted Free push даёт 402 — задать в Dashboard при Pro |
| MFA TOTP | enroll + verify **ON** (optional для пользователей) |
| MFA WebAuthn / passkeys | **OFF** на текущем плане Supabase (422 при push); TOTP optional достаточно |
| MFA required for all | **OFF** без продуктового решения; для owner — optional/recommended |
| Remember-me default | клиент **false**; JWT в `localStorage` только после галочки |

### 2026-08-27 — H5: слабая политика Auth в `config.toml` (S12)

- **Ошибка:** локальный `config.toml` допускал пароль 6 символов, регистрацию без confirm email, `max_frequency` 1s, без session timebox; production мог совпадать с этим шаблоном.
- **Причина:** дефолты Supabase CLI не синхронизированы с UI (RegisterPage уже требует 8) и с требованиями продукта; GoTrue captcha нельзя включать до S37 (`signUpWithEmail` без captcha token → 400).
- **Как избежать:** держать `config.toml` как эталон staging; **не** включать `[auth.captcha]` / Dashboard Captcha до S37. Оператор сверяет production Dashboard вручную:

**Чеклист Supabase Dashboard → Authentication (production, без Captcha):**

| Настройка | Требование |
|-----------|------------|
| Confirm email | **ON** |
| Minimum password length | **≥ 8** |
| Password requirements | буквы + цифры (или строже) |
| Secure password change | **ON** |
| Session timebox | задан (например 24h), не «без лимита» |
| Email rate limit (`max_frequency`) | **≥ 60s** между письмами |
| Redirect URLs allowlist | только prod origin (`https://tangodb.vercel.app`), **без** `*.vercel.app` preview |
| Captcha (GoTrue) | **OFF** до S37 (закрыто в S37 — см. чеклист ниже) |
| Refresh token reuse interval | **0** (S38/L19; не копировать CLI default 10s) |

### 2026-08-28 — M4/M9/M10/M14/M18: публичные Edge, signup captcha, ошибки, enumeration (S37)

- **Ошибка:** `signUpWithEmail` шёл в GoTrue без captcha token; `parseAuthError`/`ErrorBoundary` показывали сырой Postgres/GoTrue; `request-demo-key` и `verify-self-service-registration` отвечали 409 «already requested/used»; waitlist писал чужой `organization_id`.
- **Причина:** Turnstile был только на RegisterPage → verify-self-service; GoTrue captcha откладывали до волны 4; публичные 409 удобны для UI и одновременно enumerating; waitlist доверял body.
- **Как избежать:** `[auth.captcha]` Turnstile + `options.captchaToken` на signup/sign-in/recover (и Dev Console login). Токен одноразовый — не слать тот же Turnstile и в verify-self-service, и в signUp. Неизвестные ошибки — i18n generic + `reportClientError`. Public demo endpoints — одинаковый 200. Waitlist org id — только активный member.

**Чеклист Supabase Dashboard → Authentication (production, Captcha ON) — после деплоя SPA 2.8.116:**

| Настройка | Требование |
|-----------|------------|
| Captcha protection | **ON** |
| Provider | **Turnstile** |
| Secret | тот же, что `TURNSTILE_SECRET_KEY` Edge / Cloudflare site |
| CRM `VITE_TURNSTILE_SITE_KEY` | задан на Vercel (tangodb) |
| Dev Console `VITE_TURNSTILE_SITE_KEY` | задан на Vercel (tangodb-dev-console) — иначе вход в консоль 400 после Captcha ON |
| Confirm email / password / timebox / allowlist | без изменений с S12 |
| Refresh token reuse interval | **0** (S38/L19; Dashboard → Auth → Sessions / Refresh token reuse) |

Порядок: сначала задеплоить SPA с `captchaToken`, потом включить Captcha в Dashboard. Наоборот — логин/регистрация 400.

### 2026-08-27 — H29: закрытый кассовый период только на аренде

- **Ошибка:** `finance_period_closed_until` в SQL проверялся только в rental RPC; абонементы, персоналки, drop-in, мастер-классы, возвраты, списание AR (`write_off_personal_lesson_debt`) писались в «закрытом» месяце.
- **Причина:** `_is_finance_period_closed` добавили в rental-контуре (2.8.x), основную кассу не подключили; UI `isFinancePeriodClosed` был только в аренде.
- **Как избежать:** период на все money-in RPC + `update_payment_in_place` / `restate_*` / `write_off`; storno/correct оставить как correction path; UI продаж — тот же gate, что rental; дату операции брать из урока/визита/org TZ, не `current_date` сервера.

### 2026-08-27 — H21/H22/H26: FOR ALL на `payments` / `personal_lessons` = REST write без кассы и R4

- **Ошибка:** reception/admin могли PATCH `payments` и `personal_lessons.paid`/`price` через PostgREST; teacher-сетка недели читала base `personal_lessons` (R4); `FOR ALL` write-политики давали UPDATE/DELETE уроков без RPC.
- **Причина:** `GRANT` write + RLS `FOR ALL` на `personal_lessons_write_*`; teacher view без `cancelled_at`/`price_id` → хук обходил view при `excludeCancelled`; SELECT `payments` «только financial» ломает операционный дашборд admin.
- **Как избежать:** `REVOKE` write на `payments` (SELECT оставить); view teacher дополнить `cancelled_at`+`price_id`, хук всегда на view; `FOR ALL` → INSERT-only + `REVOKE UPDATE/DELETE`; `teacher_can_write_personal_lessons()` на INSERT; не сужать RLS SELECT payments до `can_read_financial()`.

### 2026-08-27 — H14/H15: REST write на `attendance` / `subscriptions` обходит RPC и org-флаги

- **Ошибка:** teacher/director могли PATCH `attendance` и `subscriptions.lessons_left` через PostgREST, минуя `mark_attendance` и списание уроков; teacher мог DELETE абонемент; `finish_subscription`/freeze не проверяли `teachers_can_sell_subscriptions`.
- **Причина:** `GRANT INSERT, UPDATE, DELETE` на таблицы + RLS write-политики; RPC уже проверяли `directors_can_mark_attendance`, но REST write оставался; rollback `.delete()` в `useAddSubscription` — мёртвый код (группа идёт в `create_group_subscription`).
- **Как избежать:** `REVOKE` write на `attendance`; `REVOKE UPDATE/DELETE` на `subscriptions` (INSERT для не-группы оставить); в `finish_subscription` и `member_can_manage_subscription_freeze` — `teacher_can_write_subscriptions()`; списание `lessons_left` только внутри RPC журнала, не триггером на REST.

### 2026-08-27 — H12: reception (`restricted_admin`) проходит `can_manage_team` / settings PATCH

- **Ошибка:** admin с `meta.restricted_admin` (reception) мог менять `organization_settings` (сброс `finance_period_closed_until`, `modules`, `teachers_can_*`) и вызывать командные RPC, как полный admin.
- **Причина:** R6 закрыл `can_read_operational` / `can_write_all_business`, но `can_manage_team` / `can_manage_settings` и политика `organization_settings_update_admin` не проверяли `is_restricted_admin()`.
- **Как избежать:** во всех tenant `can_manage_*` и политиках settings — `AND NOT is_restricted_admin()`; в `create_organization_invite` / `update_team_member` явный guard; кассовые reception-RPC не открывать.

### 2026-08-27 — H10: REST PATCH `organizations.demo_expires_at` / `owner_user_id`

- **Ошибка:** owner/director/admin могли прямым `UPDATE organizations` продлить истёкшее демо (`demo_expires_at` в будущее или `NULL`) и сменить `owner_user_id`/`status` без лицензии.
- **Причина:** `GRANT SELECT, UPDATE ON organizations TO authenticated` + политика `organizations_update_admin` без ограничения колонок; `organization_allows_writes` смотрит `demo_expires_at`, но UPDATE был открыт.
- **Как избежать:** `REVOKE UPDATE` на `organizations` у клиентских ролей; биллинговые поля — только `service_role`/DEFINER license RPC; отображаемое имя — `organization_settings.branding_name`, не `organizations.name`.

### 2026-08-27 — H9/H13: REST PATCH `organization_members.role` / эскалация scope/meta

- **Ошибка:** `can_manage_team()` в RLS разрешал прямой `UPDATE` любых колонок, включая `role=owner` и `scope.can_view_all_clients`; RPC валидировал роли, но REST обходил.
- **Причина:** `GRANT INSERT, UPDATE, DELETE ON organization_members TO authenticated` + политики без ограничения колонок; `p_scope`/`p_meta` в RPC без whitelist.
- **Как избежать:** `REVOKE` write на `organization_members`; мутации только DEFINER RPC; триггер по `current_user IN ('authenticated','anon')`, не `auth.uid()`; `normalize_member_scope` / `normalize_member_meta` в RPC и Edge invite.

### 2026-08-27 — H33: `platform_role` в JWT CRM = PostgREST на все тенанты

- **Ошибка:** `custom_access_token_hook` копировал `app_metadata.platform_role` в top-level JWT claim; политики `auth_platform_role() = 'developer'` открывали `platform_audit_log`, write `crm_product_versions`, SELECT всех `organization_version_migrations`; `is_dev_console_operator()` читает `auth.users.raw_app_meta_data` — снятие claim **не** закрывало UPDATE `platform_payment_methods`.
- **Причина:** платформенная роль в клиентском JWT даёт developer из CRM SPA полный PostgREST-доступ к platform-таблицам; UPDATE кошельков завязан на `raw_app_meta_data`, не на claim.
- **Как избежать:** не класть `platform_role` в CRM JWT; Dev Console — только Edge + `getUser().app_metadata` / allowlist; platform write только `service_role`; SELECT `platform_payment_methods.config` для purchase UI оставлять отдельно (L22).

### 2026-08-27 — H31: spoof `p_actor_user_id` в DEFINER migrate_organization_version

- **Ошибка:** любой authenticated мог вызвать `migrate_organization_version` с `p_actor_user_id` = UUID platform-developer и мигрировать (или dry_run oracle) любую орг без членства.
- **Причина:** `v_actor := coalesce(p_actor_user_id, auth.uid())` в `SECURITY DEFINER`; `GRANT EXECUTE … TO authenticated`; проверка `is_platform_developer(v_actor)` без членства в целевой орг.
- **Как избежать:** никогда доверять `p_actor_user_id` из клиента — для JWT всегда `auth.uid()`; `p_actor_user_id` только при `auth.uid() IS NULL` (service_role / Dev Console Edge). `REVOKE EXECUTE` у PostgREST-ролей; платформенные операции только через Edge + service_role.

### 2026-08-26 — H23: SECURITY DEFINER + GRANT authenticated + p_org_id NULL = кросс-тенант write

- **Ошибка:** любой залогиненный пользователь мог вызвать `expire_monthly_subscriptions` через PostgREST с `p_org_id: null` (все школы) или чужим UUID и массово переводить monthly-абонементы в `finished`.
- **Причина:** `SECURITY DEFINER` без проверки членства; `GRANT EXECUTE … TO authenticated`; параметр `p_org_id DEFAULT NULL` расширял UPDATE на всю таблицу.
- **Как избежать:** не давать клиенту EXECUTE на внутренние DEFINER-хелперы — только `REVOKE` у PostgREST-ролей. Не «чинить» guard'ом `auth.uid() IS NULL` / `service_role` в теле: `mark_attendance` вызывает `PERFORM` с JWT преподавателя. Внутренний `PERFORM` из других DEFINER оставить.

### 2026-08-26 — C1: инвайт перезаписывал пароль существующего пользователя

- **Ошибка:** принятие приглашения на email, который уже есть в `auth.users`, вызывало `updateUserById({ password })`, логинило жертву и возвращало `access_token` / `refresh_token` в JSON. Учётка создавалась confirmed без пароля ещё до accept. Пригласивший получал plaintext `invite_url`.
- **Причина:** complete-invite обслуживал и нового, и существующего пользователя одним «задать пароль + выдать сессию»; invite-member заранее вызывал `createUser({ email_confirm: true })`; короткий токен и URL в ответе API.
- **Как избежать:** существующий пользователь принимает инвайт только со своей сессией (без смены пароля). Новую учётку создавать в complete-invite в момент accept, не раньше. Не возвращать JWT и invite_url клиенту. Токен — CSPRNG ≥128 бит; письмо — единственный канал ссылки.

### 2026-08-26 — Google Calendar: новый календарь на каждый 404 и «срок истёк»

- **Ошибка:** при синхронизации появлялись лишние календари `TangoDB / …`; токен периодически «истекал»; автосинк был медленным и часто требовал кнопку «Синхронизировать будущие уроки».
- **Причина:** worker на 404 insert (в т.ч. недоступный primary при `calendar.app.created`) всегда вызывал `calendars.insert` без поиска уже существующего календаря и без `calendars.get`; каждый job делал refresh access token; cron брал 20 задач раз в 2 минуты и не дренировал очередь; ручной sync только enqueue, без немедленного kick.
- **Как избежать:** перед create — `calendars.get` и reuse по имени `TangoDB /`; кэшировать access token (память + БД) и сохранять rotated refresh token; drain нескольких batch в одном вызове + `calendar-sync-kick` после мутаций; primary не selectable при app-created scope.

### 2026-09-08 — дашборд «Обзор и статистика»: таймаут и `[object Object]`

- **Ошибка:** у владельца (Omow dance) операционный дашборд долго грузился, затем «Не удалось загрузить данные / [object Object]».
- **Причина:** `DashboardPage` вызывал `usePersonalLessons()` без фильтра — тянулась вся история персональных уроков org → statement timeout; `queryError` делал `String(PostgrestError)` → `[object Object]`.
- **Как избежать:** на операционном дашборде только `paidFilter: "no"` (нужны лишь должники); для teacher scoped — `dateRange` с сегодня; ошибки Supabase нормализовать через `toQueryError` / `.message`.

### 2026-08-26 — дебиторы: statement_timeout после write-off

- **Ошибка:** Финансы → Дебиторы (и дашборд) — «Не удалось загрузить данные»: `canceling statement due to statement timeout`.
- **Причина:** `20260931000001` переписал `personal_lesson_charge_net_payment` как `OR` + коррелированный `EXISTS` по всем платежам org. `financial_debtors_v` звал функцию трижды на каждое начисление (`amount`, `paid_amount`, `WHERE`). Без индекса по `payments.personal_lesson_charge_id` это nested loop «начисления × платежи».
- **Как избежать:** хелпер оплаты charge — два отдельных SUM (по `personal_lesson_charge_id` и по unlinked `lesson_id+client_id`), не `OR`/`EXISTS` по всей таблице. Списки дебиторов — hash-агрегат платежей на org, не per-row RPC. После смены предиката в функции, которую читает view, сразу смотреть `EXPLAIN` и лимит statement_timeout.

### 2026-08-26 — «Удалить» в дебиторке: schema cache

- **Ошибка:** прод-SPA звал `write_off_personal_lesson_debt`, PostgREST отвечал «function not found in the schema cache».
- **Причина:** фронт **2.8.73/2.8.74** ушёл в Vercel, миграция `20260931000001` в git была, на БД не apply.
- **Как избежать:** RPC и SPA одним релизом; после merge в main сразу `supabase db push --linked`. Не оставлять CREATE OR REPLACE с тем же `(uuid,uuid,text,text)`, но другим порядком имён аргументов — нужен DROP, иначе тело подменится, а `p_lesson_id` останется вторым параметром.

### 2026-08-23 — долг 150 000 после смены платежа 950 000 → 800 000

- **Ошибка:** у клиента осталась дебиторка 150 000 после исправления платежа; новую назначенную сумму нельзя было зафиксировать, ошибочный долг нельзя удалить и не было видно, откуда он взялся.
- **Причина:** `correct_payment` делал сторно+замену и не трогал `personal_lesson_charges.billed_amount`; `restate_personal_lesson_amount` смотрел `paid_amount` урока и работал только при одном charge; на экране дебиторов не было списания и журнала движений.
- **Как избежать:** любая смена суммы платежа по персональному уроку должна пересчитывать billed = net paid (или явный restate); списание долга — отдельный RPC с аудитом; в карточке долга показывать формулу и таймлайн charge / платежи / сторно / restate.

### 2026-08-22 — удаление ошибочного возврата падало с нечитаемой ошибкой

- **Ошибка:** при «Удалить возврат» внизу экрана мелкий toast с техническим текстом (`corrections.payment-stored-procedure-failed` или constraint violation), под модалкой его не видно.
- **Причина:** RPC `remove_orphan_payment_storno` после DELETE писал в `audit_log` операцию `DELETE_ORPHAN_STORNO`, а CHECK допускает только `INSERT|UPDATE|DELETE` — транзакция откатывалась.
- **Как избежать:** для `audit_log.operation` использовать только допустимые значения; тип коррекции — в `new_data.correction_kind`; для DELETE платежа достаточно audit-триггера на `payments`. Confirm/toast рендерить через `createPortal(document.body)` — иначе `overflow-y-auto` на `<section>` в `App.tsx` обрезает `position: fixed` toast внизу экрана. Не прятать корзину на возврате, если оригинал в статусе `replaced`: это как раз ошибочный void+replace; RPC должен свернуть замену (удалить сторно + superseded original, оставить replacement).

### 2026-08-21 — «Источник» в журнале платежей съезжал влево/вправо

- **Ошибка:** значения столбца «Источник» на разных строках стояли не по одной вертикали; на строке возврата была широкая кнопка «Удалить ошибочный возврат».
- **Причина:** каждая строка — отдельный CSS grid с `auto`-треками. Широкая текстовая кнопка раздувала последний столбец, `fr`-колонки (клиент / источник) получали разную ширину.
- **Как избежать:** действие в строке — иконка того же размера, что карандаш; шаблон колонок общий и с фиксированными треками на способ/сумму/действие; пустой слот `w-8`, если кнопки нет.

### 2026-08-21 — Назначенная сумма урока не менялась при правке платежа

- **Ошибка:** после смены суммы платежа 950 000 → 800 000 начисление осталось 950 000, появился долг 150 000; ошибочный возврат нельзя было удалить в UI.
- **Причина:** `correct_payment` пишет сторно+замену и не трогает `personal_lesson_charges.billed_amount`; кнопка удаления была иконкой и скрывалась `isOrphanPaymentStorno`; confirm-диалог был под модалкой (`z-50` vs `z-70`).
- **Как избежать:** правки суммы/способа — in-place RPC; billed синхронизировать с net paid; удаление возврата — текстовая кнопка на строке; confirm выше модалки.

### 2026-08-21 — Смена способа платежа без возврата + удаление ошибочного сторно

- **Ошибка:** при правке способа оплаты создавался возврат; пользователь ожидал только UPDATE method.
- **Причина:** (1) default mode void в диалоге (2.8.65); (2) `correct_payment` всегда делает сторно+замену — даже при смене только способа.
- **Как избежать:** `update_payment_method` для method-only; popup подтверждения с явным списком строк; `remove_orphan_payment_storno` для ошибочных void без замены.

### 2026-08-21 — Коррекция способа платежа записывалась как возврат

- **Ошибка:** при правке способа оплаты в журнале платежей создавался сторно (−800 000 ₫ «Возврат»), оригинальный платёж оставался «Действует».
- **Причина:** `PaymentCorrectionDialog` по умолчанию в режиме «Аннулировать (сторно)»; поля новой суммы/способа скрыты; пользователь подтверждал без переключения на «Исправить».
- **Как избежать:** для иконки «карандаш» — default mode `correct`, инициализация `newAmount`/`newMethod` из платежа, причина `wrong_method`; сторно — явный выбор; проверка «ничего не изменилось».

### 2026-08-21 — LessonInfoPopup без скролла на низком экране

- **Ошибка:** карточка урока в расписании выходила за viewport; кнопка «Переоткрыть» оказывалась у края или за ним, скролла не было.
- **Причина:** после расшифровки долга и истории платежей контент вырос, а у `LessonInfoPopup` остался `overflow-hidden` без `max-h-[90vh]`.
- **Как избежать:** у модалей расписания сразу ставить `max-h-[90vh] overflow-y-auto` (как в `PayPersonalLessonModal` / `EditLessonPopup`); `overflow-hidden` без max-height обрезает контент.

### 2026-08-21 — Расписание: красная ячейка после оплаты персонального урока

- **Ошибка:** после оплаты урока в «Расписании» ячейка оставалась с красной обводкой, долг «висел», без расшифровки откуда он.
- **Причина:** (1) `LessonBlock` смотрел только на `paid === "no"`, а не на остаток `price − paid_amount`; частичная оплата (например 800 из 950 по тарифу) корректно оставляла `paid=no`, но UI не объяснял формулу. (2) `handleScheduleRefresh` вызывал `scheduleQuery.refetch()` — это refetch **групповых слотов**, персональные уроки недели не перечитывались, если invalidate кэша не успевал/не попадал.
- **Как избежать:** рамку долга считать по remaining, когда суммы есть; `refetch` недели должен включать personal/events/rentals; в модалке оплаты показывать начисление, историю платежей и формулу долга.

### 2026-08-21 — PayPersonalLessonModal pay-all: idempotency key не UUID

- **Ошибка:** «Оплатить за всех участников» в попапе оплаты — `invalid input syntax for type uuid: "uuid:uuid"`.
- **Причина:** P14 добавил `${batchKey}:${chargeId}` в `p_idempotency_key`; колонка/RPC — тип `uuid`, не text.
- **Как избежать:** как в `PersonalLessonSaleForm` — стабильный `crypto.randomUUID()` на charge в ref/map; не склеивать UUID через `:`.

### 2026-08-21 — GCal sync UI: orphaned `pending` link без outbox job

- **Ошибка:** урок с `sync_status = pending` в `google_calendar_event_links`, но без активной задачи в outbox, показывал спиннер «Ожидает синхронизации» и опрашивал RPC каждые 15 с.
- **Причина:** `resolveLessonGoogleSyncUiStatus` трактовал `sync_status === "pending"` как UI `pending` даже без `has_pending_job`; `refetchInterval` крутился на любой UI `pending`.
- **Как избежать:** UI `pending` только при `has_pending_job`; orphaned link → `stale`; poll только при `has_pending_job`; invalidate `entry-sync-status` после CRUD персональных уроков.

### 2026-08-20 — org-scoped React Query key и invalidate/setQueriesData

- **Ошибка:** после мутаций UI не обновлялся (кнопки посещаемости, payroll, Google Calendar) без F5.
- **Причина:** `withOrgId([base, …filters])` ставит org id **последним** сегментом, а `withOrgId(base)` / `{ queryKey: withOrgId(base) }` ищет org id **вторым** — TanStack Query partial match не срабатывает.
- **Как избежать:** для cancel/get/set/invalidate org-кэша с фильтрами в ключе — `orgScopedQueryFilter(baseKey, organizationId)` из `lib/orgQueryFilter.ts`; не использовать `withOrgId(base)` как префикс для filtered queries.

### 2026-08-20 — Insert/update таблиц после createClient<Database>

- **Ошибка:** `Record<string, unknown>` не assignable к `RejectExcessProperties` при `.from("prices").update` / `.insert`.
- **Причина:** после `createClient<Database>` PostgREST ждёт `Tables.*.Insert` / `Update`, не динамический Record.
- **Как избежать:** собирать row как `Database["public"]["Tables"]["<table>"]["Insert"]` или `Update`; jsonb-аргументы RPC — `asJson`, не `any`. Junction-поля (disciplineIds, teacherMemberIds) — через sync-хелперы, в row prices только колонка `discipline_id` (`length === 1 ? id : null`).

### 2026-08-20 — Jsonb доменных интерфейсов: asJson на запись, normalizeTeacherScope на чтение

- **Ошибка:** `OrgModules`, `TeacherScope`, `MemberMeta` не assignable к `Json` при RPC/update; прямой cast `row.scope as TeacherScope` — TS2352.
- **Причина:** доменные интерфейсы без index signature; jsonb в Database — узкий `Json`.
- **Как избежать:** запись — `asJson(value)`; чтение scope — `normalizeTeacherScope(raw)`; meta — `as unknown as MemberMeta` только для plain object. В `SettingsProvider` деструктурировать `modules` из patch, не `{ ...patch, modules: asJson(...) }`.

### 2026-08-20 — Сгенерированные типы Database: шум Json vs реальная колонка

- **Ошибка:** `createClient<Database>` сразу дал ~35 ошибок tsc. Почти все — `Record<string, unknown>` / доменные интерфейсы (`OrgModules`, `TeacherScope`) не assignable к jsonb `Json`, плюс union `.from("table" | "view")`. Реальная опечатка колонки одна: `attendance.status` вместо `attendance_status` в офлайн-сверке (SELECT всегда падал). Отдельно — четыре TS2554 на module `t()` (см. запись ниже); это не шум Database-типов.
- **Причина:** клиент жил без generics; JSONB и динамический table/view не совпадают с узкими TS-типами приложения.
- **Как избежать:** после `db:gen-types` чинить только имена RPC/колонок. Не засыпать хуки `as any`. Jsonb-пейлоады — `Json` или `as Json`, table|view — раздельные query-ветки, не union-строка в `.from()`. Не списывать соседние TS2554 на каскад `TS2589`, пока не сверена сигнатура вызова.

### 2026-08-20 — Module `t()` без locale: TS2554 и сломанный перевод

- **Ошибка:** `t("common.client")` / `t("schedule.lessonInfo.clientNotSpecified")` в `personalLessonClients.ts` и `scheduleLessonAccess.ts`. `tsc` — TS2554 (ожидалось 2–3 аргумента). В рантайме строка ключа уходит в `locale`, ключ — `undefined`. Сначала это приняли за каскад `TS2589` (deep instantiation после union `.from()`).
- **Причина:** module-level `t` в `src/lib/i18n/core.ts` — `t(locale, key, params?)`. Одноаргументный `t` есть только у хука `useI18n`. Совпадение текста ошибки с «каскадом» после TS2589 не проверяли по сигнатуре.
- **Как избежать:** в `lib/` всегда `t(locale, key)` (`null` / `getGuestLocale()`, если locale нет на руках). Не менять сигнатуру `t()` в `core.ts` ради короткого вызова. Не считать TS2554 на `t("key")` каскадом, пока не открыт `core.ts`.

### 2026-08-20 — Мёртвый хелпер прямого paid-update

- **Ошибка:** `useUpdatePersonalPaid` делал `.update({ paid })` без payment RPC; вызовов не было, но хук оставался экспортированным. Повторное вешание на кнопку обошло бы ledger (урок `price=0` без платежа).
- **Причина:** опасный путь оставили «на всякий случай» после перехода на канонические RPC; заглушка `useRecordPayment` тоже жила без callers.
- **Как избежать:** не держать мёртвые write-хелперы, которые обходят ledger. Статус `paid` — только через канонические RPC (`record_personal_lesson_payment` / `sync_personal_lesson_paid_status` и аналоги).

### 2026-08-20 — CodeGraph MCP пропал из агента

- **Ошибка:** в чате агента не было сервера `codegraph` / `codegraph_explore`; аудит писал, что индекса нет.
- **Причина:** индекс `.codegraph/` был (gitignore), CLI работал. MCP stdio остановился 2026-08-18 после `snapshot_recovery`; в `.cursor/mcp.json` стояло `--path .`, а Cursor после recovery стартует MCP не из корня воркспейса — индекс не находится, процесс не поднимается. Glob `.codegraph/` агенту не показывает gitignored-каталог.
- **Как избежать:** в Cursor MCP для CodeGraph — абсолютный `--path` к репо и полный путь к `codegraph.cmd`; после зависания — Refresh в Settings → MCP или Reload Window. Статус индекса: `codegraph status`.

### 2026-08-20 — mark_attendance после early-return onMutate

- **Ошибка:** `useMarkAttendance` в `onMutate` выходил без optimistic update (`oldStatus===status`, freeze, `lessonsLeft`, нет sub), но `mutationFn` всё равно звал `mark_attendance` / `correct_attendance`. Сервер мог применить отметку, а кэш оставался старым до refetch.
- **Причина:** гарды жили только в `onMutate`; TanStack Query сначала ждёт `onMutate`, затем всегда вызывает `mutationFn`.
- **Как избежать:** общие гарды (`evaluateMarkAttendanceGuard`) до RPC; решение `onMutate` передавать в `mutationFn` (WeakMap по объекту vars), потому что после optimistic update кэш уже с новым статусом и повторная проверка по кэшу ложно пропустит RPC.

### 2026-08-20 — Write-on-read абонементов из каждого queryFn

- **Ошибка:** `useSubscriptions` на каждый fetch вызывал `apply_scheduled_subscription_member_changes` без проверки `{ error }`. Список абонементов рисовался как успешный, даже если смена партнёра не применилась. Несколько экранов (`SubscriptionsPanel`, `AttendancePanel` через `useSubsForDate`, `PayPersonalLessonModal`, …) монтировали хук параллельно; вместе с H7 `invalidateQueries()` RPC писали в БД с каждого refetch.
- **Причина:** мутационный RPC внутри read-`queryFn`; ошибка глоталась; нет once-per-org guard.
- **Как избежать:** список — чистый SELECT; apply — один раз при входе в org (bootstrap, как `useEnsureOwnMemberProfile`); `{ error }` не глотать (`reportClientError` / `{ success: false }`); не класть write в `queryFn`.

### 2026-08-20 — Query keys Google Calendar и personalLessons без org-scope

- **Ошибка:** после смены организации TanStack Query показывал binding/метрики синка Google Calendar, badge entry-sync-status и optimistic attendance персональных уроков из кэша предыдущей org.
- **Причина:** ключи `["google-calendar", "org-binding"]`, `team-sync-metrics`, `entry-sync-status` и `onMutate` в `useMarkPersonalLessonAttendance` не включали `organizationId`; invalidate/setQueriesData шли по глобальным префиксам.
- **Как избежать:** org-binding и team/org metrics — `withOrgId` + `enabled` от org; `googleCalendarSyncStatusQueryKey(organizationId, target)`; optimistic update только по `withOrgId(personalLessonsQueryKey)`; accounts пользователя оставлять без org.

### 2026-08-20 — Групповой слот: close без reopen на ветке successor

- **Ошибка:** при ошибке `update` successor после `closeScheduleSlotByDate` занятие исчезало из сетки (`valid_to` оставался установленным).
- **Причина:** ветка «есть successor» не делала rollback `valid_to = null`, в отличие от ветки insert; два последовательных запроса без транзакции.
- **Как избежать:** при любой ошибке после close — reopen исходного слота (`valid_to = null`); см. также 2026-06-22 (`useEditGroupSchedule` без rollback при failed INSERT). Для атомарности — RPC/транзакция в БД.

### 2026-08-20 — Тариф без дисциплин/преподавателей после сбоя sync

- **Ошибка:** `syncPriceTeacherMembers` / `syncPriceDisciplines` делали DELETE, затем INSERT; при падении INSERT связи оставались пустыми. `useCreatePrice` после успешного `prices.insert` при ошибке sync возвращал ошибку, но тариф оставался в прайсе.
- **Причина:** клиентские junction-sync без транзакции и без отката; create-price не удалял «полупустой» row.
- **Как избежать:** перед DELETE сохранять snapshot строк; при любой ошибке после DELETE — восстанавливать snapshot. При create-price при сбое sync — `DELETE` созданного тарифа (CASCADE снимет junction). Предпочтительнее серверный RPC в одной транзакции, если появится повторяющийся контур.

### 2026-08-20 — Повтор «до даты» без cap: бесконечный while и сотни freebusy

- **Дата:** 2026-08-20
- **Ошибка:** режим «до даты» без верхней границы генерировал сотни ISO-дат → последовательные Edge freebusy, тяжёлый conflict SELECT и bulk insert; не-ISO `endDate` мог зациклить `while` (лексикографика); freebusy не abort при unmount.
- **Причина:** нет `isIsoDateString` guard в expand; DatePicker weekly-end без `max`; нет client-side cap слотов; `invokeFunction` без timeout/AbortSignal; cleanup freebusy только debounce-timer.
- **Как избежать:** `dateRecurrenceLimits.ts` (cap 52/200, ISO guard, +12 мес); conflict-query только при `slots.length <= cap`; отказ insert в `useAddPersonalLessons`; AbortSignal + deadline в `useGoogleCalendarFreebusy`.

### 2026-08-20 — GCal sync UI: `detached` показывался как вечный `pending`

- **Дата:** 2026-08-20
- **Ошибка:** урок с `sync_status = detached` (событие удалено в Google) в попапе крутил спиннер «Ожидает синхронизации» и опрашивал RPC каждые 15 с бесконечно.
- **Причина:** `resolveLessonGoogleSyncUiStatus` в `else` возвращал `"pending"` для любого статуса вне `synced`/`failed`/`pending`; `refetchInterval` крутился на всё `ui === "pending"`.
- **Как избежать:** явные ветки `detached` и `unknown`; poll только при реальном pending job; cap на число poll-тиков → `stale` без interval.

### 2026-08-20 — PostgREST max_rows: тихая потеря данных в списках

- **Дата:** 2026-08-20
- **Ошибка:** справочники и журналы (clients, subscriptions, attendance, personal_lessons, payments) обрезались на 1000 строк без ошибки — UI показывал урезанный массив как полный.
- **Причина:** `max_rows = 1000` в PostgREST; клиент не читал `Content-Range` и не использовал `.range()` для следующих страниц.
- **Как избежать:** общий хелпер `fetchAllPostgrestRows` с циклом `.range()`; не поднимать `max_rows` вместо пагинации; ошибки PostgREST пробрасывать, не маскировать пустым `data`.

### 2026-08-20 — Reconnect-эффект в App: self-triggering цикл на 3 с

- **Дата:** 2026-08-20
- **Ошибка:** после восстановления связи toast «связь восстановлена» и invalidate/reconciliation срабатывали многократно в течение ~3 с (`justConnectionRestored`), штормили PostgREST.
- **Причина:** `showToast` → `setToast` → ререндер → новые `openReconciliation` / `invalidateAfterOfflineSync` (из-за немемоизированного `withOrgId`) → эффект снова; `counts.*` в deps усиливали повторы.
- **Как избежать:** `useCallback` для `withOrgId`, `openReconciliation`; ref на rising edge `justConnectionRestored`; не включать `counts` в deps — читать внутри обработчика импульса.

### 2026-08-20 — Цикл refreshSession при рассинхроне JWT и UI от JWT-роли

- **Дата:** 2026-08-20
- **Ошибка:** при `jwtRole !== membership.role` эффект в `OrganizationProvider` крутил бесконечный refresh (deps на объект `session`); UI показывал JWT-роль выше membership; `member_id` mismatch не ловился; после refresh — голый `invalidateQueries()`.
- **Причина:** `refreshSession()` всегда создаёт новый объект session даже при тех же claims; JWT-first для `role`/`memberId`; сравнение только ролей в эффекте.
- **Как избежать:** deps на fingerprint claims (`member_role` + `member_id` + `exp`), in-flight + лимит попыток; UI из membership при наличии строки; scoped invalidate; баннер и блок finance/settings при mismatch.

### 2026-08-20 — Оптимистичная посещаемость остаётся при soft-fail RPC

- **Дата:** 2026-08-20
- **Ошибка:** после ошибки RPC (`{ success: false }`) UI показывал toast, но список посещаемости и `lessonsLeft`/статус абонемента оставались в оптимистичном состоянии до следующего refetch.
- **Причина:** `mutationFn` возвращал `{ success: false }` без throw; TanStack Query вызывает `onError` только при reject, поэтому откат из `onMutate` не срабатывал.
- **Как избежать:** при soft-fail вызывать тот же `rollback` в `onSettled`, если `result.success === false`; инвалидировать кэш только при `success === true`. Контракт `{ success, error }` для `mutateAsync` сохранять, если UI проверяет `!res.success`.

### 2026-08-18 — Google Calendar: групповые уроки — один день в календаре, остальные не повторяются

- **Ошибка:** в Google Calendar групповой «Танго» 20:00 по понедельникам «размножался» каждую неделю (или оставался один recurring orphan), а среда/пятница не повторялись — в CRM только одна дата на слот в `google_calendar_event_links`.
- **Причина:** `removeStaleRecipientLinks` при upsert group occurrence удалял links/Google-события **всех других дат** того же `schedule_slot`, оставляя только последний обработанный occurrence.
- **Как избежать:** в `removeStaleRecipientLinks` сравнивать recipient только среди links с `occurrence_date === current.occurrenceDate`; для полного пересоздания использовать `refresh_member` (purge managed events + links, затем reconcile).

### 2026-08-17 — Google Calendar: «requires reconnection» после переподключения

- **Ошибка:** в карточке урока оставалась ошибка `Google account requires reconnection`, хотя пользователь прошёл OAuth заново.
- **Причина:** callback помечал аккаунт `active`, даже если Google не вернул новый `refresh_token`, и переиспользовал отозванный credential; worker при `status=revoked` не пытался refresh; reconcile после reconnect не запускался.
- **Как избежать:** при `revoked`/`error` требовать новый refresh token в callback; всегда пробовать refresh по сохранённому credential; после reconnect enqueue `reconcile_member` и auto-sync в Integrations.

### 2026-08-15 — Deep link в расписание открывал раздел, а не сетку с записью

- **Дата:** 2026-08-15
- **Ошибка:** кнопки «Открыть в расписании» из дебиторки вели на `/schedule`, но неделя/зал не раскрывались и запись не находилась.
- **Причина:** consume-эффект ждал `isFetching` только слотов недели и сразу чистил URL; персональные уроки и аренда ещё грузились, поиск не находил запись, сетки залов оставались свёрнутыми.
- **Как избежать:** ждать полный `useScheduleForWeek.isLoading` (слоты + персональные + аренда), ставить неделю из `?date=` до первого fetch, передавать `location`, раскрывать секцию зала и подсвечивать блок; popup не открывать автоматически.

### 2026-08-15 — Абонемент исчезает из журнала после последнего «Пришёл»

- **Дата:** 2026-08-15
- **Ошибка:** при отметке «Пришёл» на последнем занятии абонемент пропадал из списка журнала и не учитывался в счётчике пришедших.
- **Причина:** `computeSubsForDate` фильтровал только `subscriptionIsActiveForDate` (`lessonsLeft > 0`, `status === active`); после списания занятия оптимистичный кэш ставил `lessonsLeft = 0` и `status = finished`.
- **Как избежать:** в списке посещаемости на дату показывать абонементы с уже сохранённой отметкой на эту дату, даже если баланс исчерпан.

### 2026-08-10 — Кнопка «Урок оплачен» не нажимается при повторном открытии модалки

- **Дата:** 2026-08-10
- **Ошибка:** после успешной оплаты урока повторное открытие модалки показывало кнопку «Урок оплачен», клик ничего не делал.
- **Причина:** `usePaymentSubmitState` оставался в phase `saved` между открытиями модалки (компонент не размонтируется), а `handlePaySingle` выходит сразу при `phase === "saved"`.
- **Как избежать:** сбрасывать `paymentSubmit` при смене `lessonId`/открытии модалки; не полагаться на unmount для локального UI-state в always-mounted модалках.

### 2026-08-08 — Платёж в журнале при записи урока «Без оплаты»

- **Дата:** 2026-08-08
- **Ошибка:** после создания персонального урока в расписании без оплаты в разделе «Платежи» появлялась строка оплаты.
- **Причина:** `willRecordCashPayments` срабатывал для любого режима, кроме «пакет» (`bookingPaymentMode !== "package"`), включая `null`; `useAddPersonalLessons` всегда инвалидировал кэш `payments` после insert; venue-подтверждение могло повторно вызвать `handleBook(true)` без явного намерения оплатить.
- **Как избежать:** записывать оплату только при `immediatePaid && bookingPaymentMode === "single" && price > 0`; после создания неоплаченного урока не инвалидировать `payments`; хранить intent бронирования для venue-диалога; `paid` в маппере по умолчанию `no`.

### 2026-08-07 — `calendar.app.created` не даёт писать в основной календарь

- **Дата:** 2026-08-07
- **Ошибка:** worker получал Google API `404 Not Found` при вставке события в основной календарь пользователя.
- **Причина:** binding указывал на primary calendar, а OAuth-аккаунт имел strict scope `calendar.app.created`, который разрешает управлять только календарями, созданными приложением.
- **Как избежать:** в strict-scope режиме использовать выделенный календарь TangoDB; worker при 404 без существующего link создаёт такой календарь, атомарно обновляет binding и повторяет insert.

### 2026-08-07 — Просроченный lease блокировал всю очередь Google Calendar

- **Дата:** 2026-08-07
- **Ошибка:** `calendar-sync-worker` возвращал `Claim failed`, и готовые `pending` задачи не обрабатывались.
- **Причина:** пока задача была `processing`, повторный enqueue создавал отдельную `pending` строку с тем же `dedupe_key`; при истечении lease `claim_calendar_sync_jobs` пытался перевести старую строку в `retry` и нарушал partial unique index `idx_calendar_sync_outbox_pending_dedupe`.
- **Как избежать:** перед возвратом просроченных lease в `retry` удалять устаревшую `processing` строку, если уже существует более новая `pending/retry` задача с тем же tenant-safe dedupe key.

### 2026-08-07 — pg_cron calendar-sync-worker: 403 при успешной обработке

- **Дата:** 2026-08-07
- **Ошибка:** `net._http_response.status_code = 403`, body содержит и `ok:true, processed:N`, и `error: origin_not_allowed`
- **Причина:** `jsonResponse` требовал `Origin` из `ALLOWED_ORIGINS`; pg_cron/pg_net вызывают Edge Function без Origin, поэтому успешный ответ worker перезаписывался в 403
- **Как избежать:** для server-to-server вызовов (cron secret) не применять browser CORS gate к телу ответа; проверять `net._http_response.content`, а не только HTTP status

### 2026-08-07 — Integrations: boot overlay при ошибке Edge Function

- **Дата:** 2026-08-07
- **Ошибка:** на `/settings/integrations` toast «Failed to send a request to the Edge Function» и полноэкранное «Не удалось загрузить TangoDB»
- **Причина:** после GCAL Prompt 13 `GoogleCalendarFreebusySection` автоматически вызывала `google-calendar-list-calendars` при открытии страницы; любой сбой сети/функции давал `unhandledrejection`, а `main.tsx` трактовал **любой** rejection как фатальный boot error
- **Как избежать:** не вешать глобальный boot-overlay на `unhandledrejection`; Edge Function вызывать по действию пользователя; маппить transport-ошибки Supabase в i18n-ключи

### 2026-08-06 — event_session: дубли в Google при смене org/member binding

- **Дата:** 2026-08-06
- **Ошибка:** при смене `created_by` или org-level календаря мероприятия старый Google event и link оставались в прежнем binding
- **Причина:** `upsertEventSession` не вызывал очистку stale links (в отличие от personal/group, где есть `removeStaleLinks`)
- **Как избежать:** для multi-recipient sync использовать `removeStaleRecipientLinks` с актуальными member/org binding id перед upsert

### 2026-08-06 — Расходы: column expenses.payee does not exist

- **Дата:** 2026-08-06
- **Ошибка:** раздел «Расходы» падал с `column expenses.payee does not exist`
- **Причина:** фронт и хук `useExpenses` уже использовали поля `payee` / `document_number`, но миграция `20260889000001_expenses_payee_document.sql` не была применена к удалённой БД
- **Как избежать:** после добавления колонок в коде сразу прогонять `npm run db:push` (или убедиться, что миграция в CI/deploy)

### 2026-08-04 — sync_personal_lesson_paid_status могла сбросить paid='yes' для price=0 уроков

- **Дата:** 2026-08-04
- **Ошибка:** `sync_personal_lesson_paid_status` ставила `paid = CASE WHEN v_net > 0 THEN 'yes' ELSE 'no' END` без учёта `price`. Для урока, покрытого абонементом (`price = 0`, `paid` выставлен вручную в `'yes'` при создании без реальной строки `payments`), любой вызов синка (например, из `void_personal_lesson_payment`) обнулял бы `paid` в `'no'`, хотя реальных изменений оплаты не было.
- **Причина:** функция не различала «оплата урока с ценой» и «урок покрыт абонементом, цена 0» — оба случая сводились к одной и той же проверке `net > 0`.
- **Как избежать:** для `price = 0` не трогать `paid` в синке вообще (оставлять как есть); менять `paid` по `net`/`price` только когда `price > 0`. При реализации частичной оплаты (`paid_amount`) это учтено сразу в новой версии функции.

### 2026-08-03 — Idempotency key персонального урока: не UUID

- **Дата:** 2026-08-03
- **Ошибка:** при записи персонального урока с оплатой — `invalid input syntax for type uuid: "uuid:uuid"`
- **Причина:** `PersonalLessonSaleForm` передавал в RPC `p_idempotency_key` строку `${sessionKey}:${lessonId}`; PostgreSQL ожидает тип `uuid`
- **Как избежать:** для payment RPC с `p_idempotency_key uuid` использовать один `crypto.randomUUID()` на операцию; для пакета уроков — стабильный UUID на каждый `lessonId` (ref/map), как в `PayPersonalLessonModal`

### 2026-08-03 — Белый экран: Vite не инлайнит env через переменную

- **Дата:** 2026-08-03
- **Ошибка:** после деплоя белый экран, в консоли `supabaseUrl is required`
- **Причина:** в `supabase.ts` URL читался как `const env = import.meta.env; env.VITE_SUPABASE_URL` — Vite статически подставляет только прямой доступ `import.meta.env.VITE_*`
- **Как избежать:** всегда использовать `import.meta.env.VITE_FOO` напрямую в клиентском коде; не проксировать через объект/переменную

### 2026-08-02 — Касса аренды: не подменять finance.read голым payments.write

- **Ошибка (потенциальная):** выдать оплату аренды через `can("payments.write")` / `member_can_accept_payments()`.
- **Причина:** `restricted_admin` уже проходит `payments.write`; teacher может пройти `member_can_accept_payments()` при sell-флагах.
- **Как избежать:** канонический gate `rentals.payments.write` / `member_can_record_rental_payment()` = finance **или** (manage_rentals ∧ admin payment-accept); reception — только после явной политики этапа 12.

### 2026-07-31 — Finance: Cannot read properties of undefined (reading 'toLocaleString')

- **Ошибка:** раздел «Финансы» → «Коррекции» падал с `toLocaleString` на undefined.
- **Причина:** RPC `get_corrections_report` возвращает snake_case (`created_at`), а UI читал camelCase (`createdAt`) и передавал undefined в `formatDateTime`.
- **Как избежать:** маппить JSON из PostgREST/RPC в типы фронта; в `formatDateTimeLocale` / `formatCurrency` не вызывать Intl на null/undefined.

### 2026-07-31 — preview_calendar_event_conflicts: «Не удалось проверить конфликты»

- **Ошибка:** при создании мероприятия popup показывал «В это время уже есть занятия…» и «Не удалось проверить конфликты», хотя слот свободен.
- **Причина:** миграция `hall_rentals` вернула RPC `preview_calendar_event_conflicts(jsonb)` с одним аргументом; клиент вызывает `(p_sessions, p_exclude_event_id)` — PostgREST не находит подходящую функцию. Текст про конфликты показывался до результата проверки.
- **Как избежать:** при `CREATE OR REPLACE FUNCTION` не менять сигнатуру RPC, которую уже вызывает фронт; после добавления overload — `DROP` старых версий; UI preview — условный текст только при реальных конфликтах.

### 2026-07-30 — mark_attendance: cannot cast type record to subscriptions

- **Ошибка:** при отметке посещения в журнале — `cannot cast type record to subscriptions`.
- **Причина:** в `mark_attendance` переменная `v_sub` была объявлена как `RECORD`, но передавалась в `resolve_subscription_freeze_policy(p_sub subscriptions)`, который требует тип строки таблицы `subscriptions`.
- **Как избежать:** для RPC/функций с аргументом `table_name%ROWTYPE` или `table_name` всегда объявлять переменную как `subscriptions%ROWTYPE`, не `RECORD`.

### 2026-09-07 — Purge org падает на calendar_sync_outbox FK

- **Ошибка:** `purge_single_organization` / Dev Console «Purge failed» для org с Google Calendar sync (например «Test studio 2»).
- **Причина:** CASCADE DELETE по `personal_lessons` / `schedule_slots` / `rentals` вызывает `%calendar_sync%` триггеры, которые INSERT в `calendar_sync_outbox` с `organization_id` уже удалённой org → FK `calendar_sync_outbox_organization_id_fkey`.
- **Как избежать:** В `_purge_demo_organization_core` отключать `%calendar_sync%` триггеры вместе с `audit_%` (migration `20261107000001`).

### 2026-06-30 — Dev Console «Purge failed» при удалении demo org

- **Ошибка:** Dev Console показывал «Purge failed» при удалении demo org (например «Test studio»).
- **Причина:** S5 purge делает `DELETE FROM organizations` (CASCADE). Audit-триггеры на дочерних таблицах пытались `INSERT INTO audit_log` с `organization_id`, пока строка org уже удалялась → нарушение FK `audit_log_organization_id_fkey`.
- **Как избежать:** Перед org DELETE отключать `audit_%` триггеры (как в `reset_for_test_run.sql`), затем включать обратно. Альтернатива — не логировать DELETE in audit при отсутствующей org, но отключение триггеров проще и предсказуемее для полного purge.

### 2026-06-30 — Повторное сохранение группового урока и schedule_slot_overlap

- **Ошибка:** После «Сохранить» в редактировании группового урока изменения не видны; при повторной попытке — «Не удалось сохранить изменения; слот мог остаться закрытым: schedule_slot_overlap».
- **Причина:** Версионирование закрывало слот (`valid_to = editDate`) и создавало новую строку с `valid_from = editDate + 1`, но форма при повторном открытии брала закрытую версию по `lesson.slotId` и снова пыталась close+insert → пересечение с уже созданной активной версией. Откат `valid_to = null` тоже падал на overlap-триггере.
- **Как избежать:** В форме редактирования выбирать активную версию слота (`pickGroupSlotsForEdit`, при наличии — по `scheduleGroupId`). В `useEditGroupSchedule` при уже закрытом слоте обновлять successor или только insert без повторного close. Метаданные без смены дня/времени — прямой UPDATE активных слотов.

### 2026-06-28 — Прямой INSERT в payments при продаже абонемента

- **Ошибка:** Toast «new row violates row-level security policy for table "payments"» при продаже абонемента преподавателем; абонемент создавался.
- **Причина:** `useRecordSubscriptionPayment` вызывал прямой INSERT для всех ролей кроме `teacher`; при рассинхроне JWT/роли или старом bundle снова шёл client-side INSERT без INSERT policy на `payments`.
- **Как избежать:** Оплату абонемента всегда записывать через SECURITY DEFINER RPC `record_subscription_payment`; не дублировать INSERT в клиенте по роли.

### 2026-06-28 — Tenant trigger + teacher RLS на payments

- **Ошибка:** При продаже абонемента преподавателем toast «subscription_id does not belong to organization», хотя абонемент создавался успешно.
- **Причина:** RPC `record_subscription_payment` (SECURITY DEFINER) обходит RLS при INSERT, но BEFORE trigger `enforce_tenant_row_org_consistency` выполняется в контексте вызывающего пользователя; у teacher нет прямого SELECT на `subscriptions` (только view `subscriptions_teacher_v`), поэтому EXISTS в trigger возвращал false.
- **Как избежать:** Cross-table consistency triggers, которые проверяют FK по org_id, делать SECURITY DEFINER; authorization оставлять в RLS/RPC, а trigger — только integrity check без RLS.

### 2026-06-28 — Teacher invite без scope блокировал CRM

- **Ошибка:** Преподаватель принимал приглашение, становился членом команды, но видел «Нет доступа к обзору для вашей роли» и не мог пользоваться CRM.
- **Причина:** Форма приглашения не передавала `scope`; в БД сохранялся пустой scope, а RBAC трактует это как deny-by-default.
- **Как избежать:** Для роли teacher всегда показывать редактор scope при invite/edit; на backend для teacher без scope применять явный default (`all_disciplines/all_locations`), не полагаться на пустой JSON.

### 2026-06-28 — Recovery-code не должен блокировать создание tenant

- **Ошибка:** Self-service регистрация могла оставить пользователя в Supabase Auth без tenant, если Edge Function падала на генерации или хэшировании аварийного recovery-code.
- **Причина:** Recovery-code создавался до RPC `create_self_service_demo_org`; ошибка вспомогательного security-артефакта возвращала `Service unavailable` и останавливала основной provisioning.
- **Как избежать:** В post-confirm provisioning отделять обязательное создание org/member от необязательных артефактов восстановления: сбой recovery-code логировать и продолжать создание tenant, а UI должен вести существующий auth-профиль без org обратно в retry flow.

### 2026-06-28 — После self-service создания org не обновлялся браузерный JWT

- **Ошибка:** Регистрация могла создать demo org/member на backend, но пользователь не проходил дальше, потому что фронтенд оставался со старой Supabase-сессией без org-claims.
- **Причина:** `supabase.auth.refreshSession()` внутри Edge Function не обновляет refresh/access token в браузере; `RegisterPage` после `createDemoOrganization()` сразу переходил дальше без клиентского refresh и reload org context.
- **Как избежать:** После backend provisioning, который меняет active org/JWT claims, всегда обновлять браузерную Supabase-сессию и refetch organization context перед навигацией.

### 2026-06-27 — parseTelegramAuthError не переводил «Authentication failed»

- **Ошибка:** Пользователь видел «Authentication failed» (на английском) вместо локализованного сообщения при ошибке Telegram-авторизации.
- **Причина:** `parseTelegramAuthError` в `AuthProvider.tsx` не имел кейса для `"Authentication failed"` / `"Service unavailable"` / `"Could not create demo organization"` — все эти строки возвращались as-is.
- **Как избежать:** Для каждой возможной backend-ошибки в `parseTelegramAuthError` и `parseAuthError` добавлять явный маппинг или общий fallback на `auth.error.generic`; не полагаться на то, что backend вернёт локализованную строку.



- **Ошибка:** Вход из Telegram Mini App мог завершаться `Authentication failed`, если старый профиль был привязан не строковым `app_metadata.telegram_id`, а числовым ID, `user_metadata.telegram_id` или значением в `organization_members.telegram`.
- **Причина:** `telegram-auth` сравнивал только строковый `app_metadata.telegram_id` и username fallback, не учитывая числовой ID и `tg://user?id=...`.
- **Как избежать:** Для внешних идентификаторов всегда нормализовать все поддержанные форматы хранения и искать по canonical ID + username fallback перед созданием synthetic user.

### 2026-06-27 — Verify email был тупиком после сбоя создания демо

- **Ошибка:** После регистрации пользователь мог попасть на `/auth/verify-email` с `Service unavailable` и текстом про подтверждённый email без действия для восстановления.
- **Причина:** Автосоздание демо-CRM выполнялось один раз; после ошибки страница показывала fallback-текст без кнопки retry, а backend-ошибка не локализовалась.
- **Как избежать:** Для post-auth provisioning добавлять повторяемое действие и переводить известные edge-function ошибки через `parseAuthError`.

### 2026-06-27 — ON CONFLICT без предиката partial unique index

- **Ошибка:** При «Отметить и оплатить» RPC `record_single_visit` падал с «there is no unique or exclusion constraint matching the ON CONFLICT specification».
- **Причина:** В `payments` уникальность по `(organization_id, single_visit_id)` задана partial index с `WHERE single_visit_id IS NOT NULL`, а `INSERT ... ON CONFLICT (organization_id, single_visit_id)` не указывал тот же предикат.
- **Как избежать:** Для partial unique index в `ON CONFLICT` всегда повторять `WHERE`-условие индекса; для новых upsert-паттернов сверять определение индекса и conflict target.

### 2026-06-27 — Native validation оставалась на языке браузера

- **Ошибка:** В английском UI форма добавления клиента показывала системное «Заполните это поле.».
- **Причина:** `required` блокировал `onSubmit` до локализованной проверки, а язык native validation зависит от окружения браузера.
- **Как избежать:** Для кастомных i18n-форм использовать `noValidate` и показывать ошибки через `t()`, либо явно задавать custom validity на каждый required field.

### 2026-06-27 — Старый Telegram-профиль не находился без app_metadata.telegram_id

- **Ошибка:** Пользователь с существующим email-профилем мог получить `Authentication failed` при входе через Telegram.
- **Причина:** `telegram-auth` искал auth user только по `app_metadata.telegram_id` или synthetic `tg_*@tangodb.auth`; старые профили команды с заполненным Telegram username, но без metadata, не подхватывались.
- **Как избежать:** При Telegram-login сначала искать по metadata, затем fallback по нормализованному `organization_members.telegram`, после успешного совпадения синхронизировать `app_metadata.telegram_id`.

### 2026-06-27 — Payroll показывал только преподавателей

- **Ошибка:** В «Зарплаты» owner/director/admin/accountant не попадали в таблицу и начисления, даже если проводили уроки или им нужен оклад.
- **Причина:** UI фильтровал `role === "teacher"`, RPC `recalculate_teacher_settlement` проходил только по teacher, а tenant trigger запрещал ставки не-teacher.
- **Как избежать:** Зарплатный контур должен опираться на `organization_members`, а не на роль teacher. Если поле называется legacy `teacher_*`, явно документировать расширенную семантику и проверять все роли в UI + RPC + trigger.

### 2026-06-27 — Нельзя было записать аванс члену команды

- **Ошибка:** Выплата сверх начисленного блокировалась в UI и БД, поэтому авансы приходилось обходить через «Расходы» без привязки к человеку.
- **Причина:** `teacher_settlements` имел CHECK `amount_paid <= amount_accrued`, а `RecordPaymentModal` запрещал сумму больше остатка.
- **Как избежать:** Для payroll с авансами хранить выплаты как ledger/payment rows и разрешать `amount_paid > amount_accrued`; в UI показывать отрицательный остаток как аванс.

### 2026-09-06 — «Задайте пароль» на инвайте не менял пароль существующего аккаунта

- **Ошибка:** Преподаватель вводил пароль на accept-invite, но вход на `/login` давал «Неверный email или пароль».
- **Причина:** `omowdance@gmail.com` уже был в auth с июня; `preview-invite` из‑за падения `listUsers` показывал форму «новый пароль», а `complete-invite` при существующем аккаунте возвращал `needs_login` без `updateUser`.
- **Как избежать:** lookup email через `dev_console_user_id_by_email_exact`; в `complete-invite` для existing user — `updateUserById` + accept invite; явное сообщение, если пароль не был сохранён.

### 2026-09-05 — Supabase Auth site_url уводил recovery в localhost

- **Ошибка:** Письмо восстановления пароля открывало `http://127.0.0.1:3000/#error=access_denied&error_code=otp_expired...` вместо production CRM.
- **Причина:** Hosted Supabase Auth `site_url` был `http://127.0.0.1:3000`; при невалидной/просроченной OTP-ссылке GoTrue падал на базовый `site_url`.
- **Как избежать:** Production Auth `site_url` и `uri_allow_list` держать на `https://tangodb.vercel.app`; в `supabase/config.toml` не хранить localhost как базовый Auth URL, чтобы config push не откатывал hosted settings.

### 2026-09-05 — Восстановление пароля у приглашённого преподавателя без аккаунта

- **Ошибка:** Преподаватель на `/auth/forgot-password` видел нейтральное «Если аккаунт существует…», но письмо не приходило; в Dev Console — тишина.
- **Причина:** Аккаунт создаётся только через `complete-invite` (accept-invite); до этого `resetPasswordForEmail` не шлёт письмо, а UI маскировал любые ошибки под success и не объяснял про инвайт.
- **Как избежать:** После success показывать отдельный экран с подсказкой «сначала примите приглашение»; технические сбои (SITE_URL, сеть, rate limit) — явная ошибка; `console.info` в DEV при успешном запросе.

### 2026-06-26 — Forgot password раскрывал существование email (S8)

- **Ошибка:** `ForgotPasswordPage` показывал ошибку Supabase (`User not found` и т.п.), если email не зарегистрирован.
- **Причина:** Ошибка пробрасывалась из `resetPasswordForEmail` в UI.
- **Как избежать:** Всегда показывать нейтральное сообщение «Если аккаунт существует…»; не отображать auth-ошибки на public recovery forms (§8.8).

### 2026-06-26 — Dev Console PostgREST search injection (S7)

- **Ошибка:** `dev-console-search-orgs` и `dev-console-search-billing` вставляли raw user query в `.or(\`name.ilike.%${q}%\`)` — символы `,`, `(`, `)`, `%`, `_` ломали фильтр или расширяли ilike.
- **Причина:** Быстрый MVP-поиск без экранирования; в `dev-console-list-tenants` sanitize был частичным (без `,()`).
- **Как избежать:** Общий `_shared/postgrestSearch.ts`: `sanitizePostgrestSearchTerm` + `buildIlikeOrFilter`; email-поиск — только через RPC `dev_console_user_ids_by_email`.

### 2026-06-26 — ACTIVATION_DEBUG default true (S7)

- **Ошибка:** Edge Function `activate-access-key` по умолчанию возвращала `debug` с SQL/RPC message клиенту (`ACTIVATION_DEBUG ?? "true"`).
- **Причина:** Debug включён для локальной разработки и не переключён перед production hardening.
- **Как избежать:** Default `"false"`; явный `ACTIVATION_DEBUG=true` только в local `.env`; audit metadata без `message` когда debug off.

### 2026-06-28 — Dev Console orphan cleanup «Cleanup failed»

- **Ошибка:** Удаление orphan-пользователей в Dev Console падало с «Cleanup failed».
- **Причина:** После добавления `p_user_ids` осталась перегрузка `dev_console_cleanup_orphan_auth_users(uuid, boolean)` — PostgREST/RPC неоднозначность. Плюс FK `organizations.owner_user_id`, `access_keys.created_by`, `platform_audit_log.actor_user_id` блокировали `DELETE FROM auth.users` у бывших owner с inactive membership.
- **Как избежать:** При расширении сигнатуры RPC — `DROP FUNCTION` старой перегрузки в той же или следующей миграции. Перед purge auth user сбрасывать все NO ACTION ссылки на `auth.users`. Проверять реальные колонки таблицы (`self_service_demo_challenges.owner_email_hash`, не `user_id`).

### 2026-06-26 — activate_access_key overload ambiguity после S5

- **Ошибка:** `function activate_access_key(text, unknown) is not unique` при вызове с двумя аргументами; `db push` fix-миграции падал с `input parameters after one with a default value must also have defaults`.
- **Причина:** Одновременно существовали SQL-обёртка `activate_access_key(text, text)` и PL/pgSQL `(text, text, uuid DEFAULT NULL)` — PostgreSQL не выбирает перегрузку. Попытка убрать DEFAULT только у 3-го параметра нарушила правило DEFAULT-параметров.
- **Как избежать:** Один публичный overload `activate_access_key(text, text DEFAULT NULL, uuid DEFAULT NULL)`; `DROP FUNCTION activate_access_key(text, text)` перед заменой. Не дублировать 2-arg wrapper при 3-arg с defaults.

### 2026-06-24 — Удаление группового слота оставляло занятие в сетке

- **Ошибка:** После «Удалить» в popup группового урока toast показывал успех, но блок оставался в расписании на выбранную дату.
- **Причина:** `useDeleteScheduleSlot` ставил `valid_to = дата занятия`, а `expandSlotsToWeek` показывает слот включительно до `valid_to` (`dateISO > validTo`).
- **Как избежать:** При удалении с даты E закрывать слот как `valid_to = E - 1 day`; если слот начался в E — hard delete. Не путать с edit-версионированием, где старая версия видна включительно E.

### 2026-06-22 — «1 800 000 ₫» в блоке неоплаченных уроков

- **Ошибка:** В шапке блока долгов отображалось «1 800 000 ₫» при одном уроке за 800 000 ₫.
- **Причина:** Количество (`1`) и сумма (`800 000 ₫`) стояли рядом без подписей — визуально сливались в одно число.
- **Как избежать:** Для пар «количество + сумма» всегда использовать подпись или разделитель (`1 урок · 800 000 ₫`), не голые числа.

### 2026-06-22 — PostgREST join personal_lessons → clients на /schedule

- **Ошибка:** «Could not find a relationship between personal_lessons and clients in the schema cache» при загрузке расписания.
- **Причина:** v2 composite FK `(organization_id, client_id1)`; синтаксис `clients!client_id1` работает только с простым FK на `clients.id`.
- **Как избежать:** Не embed-join clients в SELECT personal_lessons; имена через `useClientDirectory` + `enrichLessonClientDisplay` (уже было в коде, join — лишний).

### 2026-06-22 — useEditGroupSchedule без rollback при failed INSERT

- **Ошибка:** При ошибке INSERT новой версии слота старая запись оставалась с `valid_to = editDate`, занятие исчезало из расписания без замены.
- **Причина:** Два последовательных запроса Supabase без транзакции; rollback не выполнялся.
- **Как избежать:** При failed INSERT восстанавливать `valid_to = NULL` у исходного слота; для атомарности — RPC/транзакция в БД.

### 2026-06-22 — paid всегда «no» у teacher в usePersonalLessons

- **Ошибка:** Все персональные уроки преподавателя отображались с красной рамкой (долг), статус оплаты в попапе всегда «Не оплачен».
- **Причина:** `mapPersonalLesson` при `maskFinancial` принудительно ставил `paid: "no"`; view `personal_lessons_teacher_v` не включал колонку `paid`.
- **Как избежать:** Маскировать только `price`, не `paid` (операционный статус); добавить `paid` в teacher view без `price`. Новую колонку во view — только в конец SELECT (PostgreSQL 42P16).

### 2026-06-20 — Settings guards с неполными PermissionOptions (RBAC-2)

- **Ошибка:** Прямой URL `/settings/data` при `admin_can_export=true` редиректил, хотя пункт был в nav `SettingsLayout`.
- **Причина:** `routeGuards.tsx` и `SettingsIndexRedirect.tsx` собирали options вручную — только `scope`, `teachersCanManageDisciplines`, `isReadOnly`; без `adminCanExport`, `restrictedAdmin` и др.
- **Как избежать:** Для любой проверки прав использовать `permissionOptionsFromSettings()` — один источник с `usePermissions` и `SettingsLayout`. Добавлять regression в `assertReceptionPermissions()`.

### 2026-06-19 — Приглашение преподавателю не приходит на email

- **Ошибка:** После отправки приглашения в «Настройки · Команда» письмо не приходит на почту преподавателя.
- **Причина:** `sendInviteEmail` в Edge Function `invite-member` была заглушкой (только console.log, `return false`).
- **Как избежать:** Для prod задать `RESEND_API_KEY` и `EMAIL_FROM` в secrets Supabase; UI показывает ссылку и предупреждение, если `email_sent === false`.

### 2026-06-19 — Групповой абонемент виден в журнале другой дисциплины

- **Ошибка:** Клиент с абонементом на «Танго» отображался в журнале посещений группового урока «Бальные танцы».
- **Причина:** `computeSubsForDate` фильтровал только по `category: "group"`, без `disciplineId`; `computeScheduleDatesForMonth` не передавал дисциплину слота расписания в журнал.
- **Как избежать:** При открытии группового урока в журнале передавать `disciplineId` слота в фильтр абонементов; в RPC `mark_attendance` проверять совпадение дисциплины при переданном `p_discipline_id`.

### 2026-06-19 — subscriptions_check при продаже абонемента

- **Ошибка:** `new row for relation "subscriptions" violates check constraint "subscriptions_check1"`.
- **Причина:** v2 CHECK требует `pair_month IN ('', 'm1', 'm2', 'm3')` и `type IN ('solo', 'pair', 'pair_hm')` для групповых. Код записывал `pair_month = "1"` вместо `"m1"`, а кастомные тарифы `tariff_*` попадали в поле `type` как есть.
- **Как избежать:** Маппить price.type → subscription.type/pair_month явно; в БД pair_month только с префиксом `m`.

### 2026-06-19 — invalid input syntax for type uuid: "8" при продаже абонемента

- **Ошибка:** При нажатии «Продать абонемент» Supabase возвращал `invalid input syntax for type uuid: "8"`.
- **Причина:** В v2-схеме `disciplines.id`, `prices.id`, `subscriptions.discipline_id` и `price_id` — UUID. Фронтенд использовал `parseInt()` в `<select>`; для UUID вида `8f3b2c1a-...` parseInt возвращал `8`.
- **Как избежать:** ID из Supabase v2 хранить как `string` (UUID), не приводить к `number` и не использовать `parseInt` для значений `<option value>`.

### 2026-06-19 — Перезагрузка при «Новая дисциплина» в форме расписания

- **Ошибка:** Кнопка «Подтвердить» в модалке «Новая дисциплина» перезагружала страницу, дисциплина не сохранялась.
- **Причина:** `<form>` модалки рендерилась внутри `<form>` «Внести новое занятие» (через `DisciplineSelect`). Вложенные формы в HTML недопустимы — submit попадал во внешнюю форму.
- **Как избежать:** Модалки с собственной формой рендерить через `createPortal(..., document.body)`, чтобы DOM-форма не была вложена в родительскую.

### 2026-06-19 — RLS при создании дисциплины

- **Ошибка:** `new row violates row-level security policy for table "disciplines"` при «Новая дисциплина».
- **Причина:** INSERT без `organization_id`; RLS WITH CHECK требует `organization_id = auth_organization_id()` (та же проблема, что у prices).
- **Как избежать:** При INSERT в tenant-таблицы всегда передавать `organization_id` из `useOrgQueryScope`; для таблиц без явного DEFAULT — добавить `ALTER COLUMN organization_id SET DEFAULT auth_organization_id()`.

### 2026-06-19 — RLS при создании тарифа

- **Ошибка:** `new row violates row-level security policy for table "prices"` при добавлении тарифа.
- **Причина:** INSERT без `organization_id`; RLS WITH CHECK требует `organization_id = auth_organization_id()`. Дополнительно CHECK в v2-схеме не пропускал типы `tariff_*`.
- **Как избежать:** При INSERT в tenant-таблицы всегда передавать `organization_id` из `useOrgQueryScope`; для prices — держать CHECK в sync с `generateTariffTypeKey()`.
