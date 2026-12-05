---
title: "Разработка плагинов"
description: "Самодостаточное руководство: HTML-виджеты и автономные плагины на Go (WebAssembly) для OverlayComposer."
weight: 7
---

Эта страница написана так, чтобы хватало её одной, в том числе ИИ-агенту, которому дали только эту ссылку (сырая версия Markdown заканчивается на `index.md`). Здесь два вида плагинов, выбери один:

| | Плагин-виджет (HTML) | Автономный плагин (WebAssembly) |
|---|---|---|
| Что это | папка с `plugin.json` и веб-страницей | один файл `.wasm`, работает внутри программы |
| Язык | HTML, JS, CSS (любой веб-стек) | Go (есть SDK); Rust и другие через ABI |
| Где работает | в изолированном iframe оверлея | на сервере, без окна |
| Подходит для | того, что рисуется на стриме: чат, счётчики, алерты | логики, которая должна работать всегда: награды Twitch, очереди, таймеры, HTTP-запросы, сообщения бота, события |
| Свой интерфейс | он и есть интерфейс | да: виджеты и страница настроек упаковываются в тот же файл |

Их можно сочетать: автономный плагин может нести свои виджеты, а виджет общается со своим плагином через `oc.plugin`.

---

## Часть 1. Плагин-виджет (HTML)

### Папка

```
plugins/
  my-widget/
    plugin.json
    index.html
    app.js
```

Папка плагинов открывается из **Add Source → Open plugins folder**. Виджет раздаётся по адресу `/plugins/<id>/`.

### plugin.json

```json
{
  "id": "my-widget",
  "name": "My widget",
  "version": "1.0.0",
  "description": "What the widget does",
  "entry": "index.html",
  "defaultSize": { "width": 480, "height": 200 },
  "permissions": ["chat.read", "storage"],
  "settings": [
    { "key": "channel", "label": "Channel", "type": "string", "default": "" },
    { "key": "size", "label": "Font size", "type": "number", "default": 32, "min": 8, "max": 200 },
    { "key": "color", "label": "Color", "type": "color", "default": "#ffffff" },
    { "key": "mode", "label": "Mode", "type": "select", "default": "a",
      "options": [ { "value": "a", "label": "Mode A" }, { "value": "b", "label": "Mode B" } ] }
  ]
}
```

- `id`: `a-z A-Z 0-9 _ -`, до 64 символов, равен имени папки. `version`: semver, **поднимай при каждом изменении** (обновления предлагаются по версии).
- `entry`: страница, которая открывается по `/plugins/<id>/` (по умолчанию `index.html`).
- Типы настроек: `string`, `text`, `number`, `range`, `bool`, `color` (`#rrggbb`), `font`, `select` (нужны `options`). `min`, `max`, `step` для `number` и `range`; `group` — заголовок секции; `help` — подпись.
- Редактор сохраняет только изменённые пользователем значения, поэтому **значения по умолчанию должен знать и сам виджет**. Держи их равными значениям из манифеста.
- Настройки приходят виджету **query-параметрами** его адреса: `?size=32&color=%23ffffff`. Число — `32`, bool — `true` или `false`.

### index.html

```html
<!doctype html>
<meta charset="utf-8">
<style>body { margin: 0; background: transparent; color: #fff; font: 32px sans-serif; }</style>
<div id="out"></div>
<script src="/plugin-sdk/oc.js"></script>
<script>
  const size = oc.param("size", 32);          // reads the query, cast to the type of the default
  document.body.style.fontSize = size + "px";
  oc.chat.on("message", (m) => {
    document.getElementById("out").textContent = m.displayName + ": " + m.text;
  });
  oc.chat.subscribe();                         // chat of the streamer's channel
</script>
```

Фон страницы должен быть прозрачным: она рисуется поверх стрима. `oc.js` создаёт глобальный `oc`. **Полное описание типов — один файл `oc.d.ts`**, его отдаёт запущенная программа по `/plugin-sdk/oc.d.ts` (и он лежит в репозитории как `web/sdk/oc.d.ts`); отдай его редактору или агенту.

### API `oc`

| Вызов | Разрешение | Что делает |
|---|---|---|
| `oc.ready` | нет | промис со сведениями `{pluginId, sourceId, settings, permissions, preview}` |
| `oc.param(key, default)` | нет | настройка из query, приведённая к типу `default` |
| `oc.chat.subscribe({channel?})` | `chat.read` | начать читать чат; события через `oc.chat.on("message" \| "delete" \| "clear" \| "status", fn)` |
| `oc.chat.say(text, {channel?, as?, replyTo?})` | `chat.send` | написать от имени бота (`as: "bot"`, по умолчанию) или стримера |
| `oc.storage.get/set/delete/list(prefix)` | `storage` | JSON-значения плагина на этом компьютере |
| `oc.storage.update(key, fn)` | `storage` | безопасное «прочитал → изменил → записал» |
| `oc.storage.onChange(fn)` | `storage` | другая копия виджета изменила данные |
| `oc.net.localGet(target, path)` | `net.local` | GET к программе на этом компьютере (нужно правило `netLocal` в манифесте) |
| `oc.lifecycle.onStop(fn)` | нет | до 3 секунд на сохранение данных при выходе из программы |

Заметки: ключ хранилища — до 128 символов `A–Z a–z 0–9 _ . : / -`, значение — любой JSON до 256 КБ, квота — 5000 ключей и 8 МБ. В предпросмотре редактора `say` отключён (ответы дублировались бы). Отправка ограничена примерно 18 сообщениями за 30 с на бота.

```js
oc.chat.on("message", async (m) => {
  if (m.text.startsWith("!task ")) {
    await oc.storage.update("tasks", (list = []) => [...list, m.text.slice(6)]);
  }
});
oc.storage.onChange((c) => { if (c.key === "tasks") render(c.value || []); });
```

### Песочница

Виджет работает в iframe с `sandbox="allow-scripts allow-forms allow-popups allow-modals"` и **без** `allow-same-origin`. У него «непрозрачный» origin: нет `localStorage`, cookie и доступа к API программы. `fetch` и `WebSocket` к внешним адресам работают (другая сторона должна разрешать CORS). Собственные файлы плагина (`/plugins/<id>/…`) отдаются с CORS `*`.

### Публикация

Положи плагин в репозиторий GitHub как `plugins/<id>/` (с `plugin.json` и файлом входа) и поделись адресом репозитория: пользователи добавляют его в **Add Source → Plugin store…**. Пример — [compico/oc-plugins](https://github.com/compico/oc-plugins) (`fps-meter`). Если виджет заменён другим плагином, сообщите об этом файлом `deprecated.json` (см. «Публикация автономного плагина»). Файл `changelog.json` рядом с `plugin.json` показывается пользователям после обновления: `[{ "version": "1.2.0", "date": "2026-10-27", "changes": ["что нового"], "migration": "что сделать после обновления" }]`.

---

## Часть 2. Автономный плагин на Go

Автономный плагин **пассивен**: он объявляет маршруты и обработчики, а вызывает их хост. Сам он ничего не слушает и в фоне не работает. Долгоживущими ресурсами (таймерами, сетевыми запросами, соединением с Twitch) владеет хост.

### Подготовка

Нужен Go 1.24 или новее (`//go:wasmexport`). У SDK нет зависимостей.

```
mkdir hello && cd hello
go mod init example.com/hello
go get github.com/compico/overlaycomposer/pkg/ocplugin
```

`main.go`:

```go
package main

import "github.com/compico/overlaycomposer/pkg/ocplugin"

func init() {
	p := ocplugin.New(ocplugin.Meta{
		ID:          "hello", // a-z 0-9 -, up to 64 characters; also the URL segment
		Name:        "Hello",
		Version:     "0.1.0", // semver
		Permissions: []string{ocplugin.PermStorage},
	})
	p.GET("/greet", func(c *ocplugin.Ctx) error {
		n, _, _ := ocplugin.Load[int]("count")
		_ = ocplugin.Store("count", n+1)
		return c.JSON(200, map[string]any{"hello": c.Query("name"), "count": n + 1})
	})
}

func main() {} // required to build a reactor; stays empty
```

Сборка:

```
GOOS=wasip1 GOARCH=wasm go build -buildmode=c-shared -o hello.wasm .
```

Установка: скопируй `hello.wasm` в папку плагинов (**🧩 Plugins → Open folder**), нажми **Rescan**, затем выдай запрошенные разрешения (**🧩 Plugins**, карточка плагина). Проверка: `http://127.0.0.1:8000/plugins/hello/api/greet?name=oc` вернёт `{"count":1,"hello":"oc"}`.

Правила, без которых не заработает:

- `New` вызывается **один раз, из `init()`**; в одном `.wasm` один плагин. Пути маршрутов начинаются с `/`.
- id плагина не должен совпадать с id HTML-плагина.
- Плагин на Go весит около 3 МБ (рантайм Go); это нормально.

### Что нужно учитывать в устройстве плагина

- **Вызовы идут по одному**, на вызов не больше 10 с. Паника, trap или таймаут пересоздают экземпляр; 5 сбоев за минуту переводят плагин в `failed` до ручного перезапуска.
- **Состояние храни в хранилище хоста** (`Store`/`Load`), а не в переменных: экземпляр пересоздаётся после сбоя, после смены разрешений и после смены настроек.
- **`OnInit` выполняется много раз.** Пока пользователь не выдал разрешение, операции хоста возвращают `permission denied`. В `OnInit` это обычное состояние: не возвращай ошибку (ошибка из `OnInit` переводит плагин в `failed`).
- **Обработчик маршрута отвечает сразу.** Долгая работа идёт через операции хоста, результат которых приходит позже событием (`Fetch` → `OnHTTPResponse`, `SetTimer` → `OnTimer`).
- В `wasip1` нет потоков: горутины работают только внутри вызова хоста.
- `time.Now()` и `crypto/rand` работают как обычно (время в UTC).
- Лог: `ocplugin.Info/Warn/Error/Debug(msg, "ключ", значение, …)`, а также stdout/stderr, попадают в лог программы как `plugin=<id>`.

### Маршруты и запросы

```go
p.POST("/add", func(c *ocplugin.Ctx) error {
	var in struct{ Text string `json:"text"` }
	if err := c.Bind(&in); err != nil {
		return c.Error(400, "bad json")
	}
	if in.Text == "" {
		return c.Error(422, "text is empty")
	}
	return c.JSON(201, map[string]any{"ok": true})
})
```

`p.GET/POST/PUT/PATCH/DELETE(path, handler)` становятся `/plugins/<id>/api<path>`. У `Ctx` есть `Query(key)`, `Bind(&v)`, `JSON(status, v)`, `NoContent()`, `Error(status, msg)` и поля `Method`, `Path`. Возвращённая `error` превращается в голый 500 (подробности только в лог). Паника в обработчике превращается в 500, плагин продолжает работать. Ответ всегда `application/json`.

Безопасность маршрутов: запрос с чужого origin (в том числе из iframe виджета) программа отклоняет, другим устройствам нужен токен сопряжения, поэтому **GET-обработчики не должны иметь побочных эффектов** (их может вызвать любая страница). Любой ввод считай недоверенным.

### Операции хоста (разрешения)

Разрешения перечисляются в `Meta.Permissions`, выдаёт их пользователь.

| Разрешение | SDK | Что делает |
|---|---|---|
| `storage` (`PermStorage`) | `Load[T](key)`, `Store(key, v)`, `Remove(key)` | JSON-значения в базе программы (личные для плагина) |
| `timer` (`PermTimer`) | `SetTimer(id, d, repeat)`, `ClearTimer(id)`, `p.OnTimer(id, f)` | от 50 мс до 24 ч, до 16 таймеров, тот же id заменяет |
| `net.http` (`PermNetHTTP`) | `Fetch(id, FetchRequest{Method, URL, Body})`, `p.OnHTTPResponse(id, f)` | только `http(s)`; тело запроса до 256 КБ, ответ до 1 МБ, 15 с, 8 одновременно, до 3 редиректов; **адреса loopback, частных сетей, link-local и CGNAT запрещены** |
| `twitch.redemption` (`PermRedeem`) | `p.OnRedemption(f)`, `FulfillRedemption(rewardID, id)`, `CancelRedemption(rewardID, id)` | награды за баллы канала; отмена возвращает баллы |
| `events.publish` (`PermPublish`) | `Publish(topic, v)`, `PublishRetained(topic, v)` | события для виджетов, аддонов и Deck |
| `chat.send` (`PermChat`) | `Say(text)`, `SayReply(messageID, text)` | сообщение в канале стримера **от имени бота** (`SayReply` — ответом на сообщение): до 300 символов, всплеск 3, затем одно в 3 с; канал и аккаунт выбирает хост |
| `chat.command.read` (`PermChatCommandRead`) | `p.OnChatCommand(f)`, `Meta.Commands` | команды чата вроде `!np`; остальной чат плагину недоступен (см. ниже) |
| `twitch.channel` (`PermChannel`) | `GetChannel()`, `UpdateChannel(ChannelUpdate{Title, GameID})`, `SearchCategories(query, first)`, `TopCategories(first)` | название и категория канала стримера и поиск категорий Twitch. Название — 1…140 символов, `GameID` `"0"` снимает категорию. Для изменения нужно право Twitch `channel:manage:broadcast` (приложение просит стримера переподключиться; пока этого нет, `UpdateChannel` отвечает `connect it again`); чтение и поиск ничего лишнего не требуют. **Поиск — осторожно:** Twitch ищет по началу слов и терпим к опечаткам, но аббревиатур (`ds` → Dark Souls) **не понимает**, поэтому плагин, которому они нужны, ранжирует сам по каталогу (`TopCategories`: топ-100, хост кэширует на час, плюс выбранное пользователем и то, что уже вернул поиск). Хост экономит запросы: запрос короче двух символов в Twitch не уходит, одинаковые запросы берутся из кэша (10 минут), на плагин действует лимит (поиск — всплеск 5, затем 1 в секунду; изменение — всплеск 3, затем 1 в 2 секунды). Debounce при вводе — забота виджета. Вызовы синхронные |
| `chat.moderate` (`PermChatModerate`) | `DeleteMessage(messageID)`, `Timeout(userID, seconds, reason)`, `Ban(userID, reason)` | модерация чата канала стримера **от имени стримера**: `messageID` и `userID` берутся из `ChatMessage.ID` / `.UserID`; timeout — 1…1209600 с; `reason` до 500 символов. Вызовы **синхронные**: ответ приходит после ответа Twitch (до 10 с), поэтому ошибка (уже удалено, модератора нельзя забанить, нет прав Twitch) доходит до плагина. Лимит: всплеск 5, затем одно в секунду. Twitch нужны `moderator:manage:chat_messages` и `moderator:manage:banned_users`: после обновления приложение просит стримера переподключиться; пока этого нет, вызовы отвечают `connect it again` |
| `chat.sendAsStreamer` (`PermChatAsStreamer`) | `SayAsStreamer(text)` | сообщение в чате канала **от имени стримера** (не бота): те же ограничения, что у `Say` (до 300 символов, всплеск 3, затем 1 в 3 секунды). `chat.send` для этого не подходит, а это право не разрешает `Say`. У аккаунта стримера нужное право Twitch (`chat:edit`) уже есть, переподключать не нужно |
| `chat.automod` (`PermChatAutoMod`) | `OnAutoMod(func(AutoModEvent))`, `AllowHeld(messageID, userID)`, `DenyHeld(messageID, userID)` | сообщения, которые AutoMod Twitch задержал до проверки: `OnAutoMod` получает `AutoModEvent` (`event`: `hold` — ждёт решения, `update` — решение принято или время вышло, `status`: `approved`/`denied`/`expired`; `messageId`, `userId`, `login`, `name`, `text`, `reason`, `category`, `level`, `boundaries`), `AllowHeld`/`DenyHeld` решают за стримера (синхронно, всплеск 5, затем 1 в секунду, как у модерации). В `OnChatMessage` такие сообщения **не приходят**. Нужно право Twitch `moderator:manage:automod` (приложение попросит стримера переподключить Twitch). Текст и ники — недоверенные данные зрителей |
| `twitch.events` (`PermTwitchEvents`) | `p.OnChannelEvent(func(ChannelEvent))` | события канала, только чтение: у `ChannelEvent` `kind` (`follow`, `sub`, `resub`, `gift`, `cheer`, `raid`), `id` (уникален), `userId`, `login`, `name`, `anonymous` (анонимные подарки и биты приходят без пользователя), `tier` (`1`/`2`/`3`), `count` (`gift` — сколько подарено, `cheer` — битсов, `raid` — зрителей, `resub` — месяцев всего), `streak`, `message` (`resub`, `cheer`), `at`. У `raid` пользователь — канал, откуда пришёл рейд (только входящие). Подаренная подписка не приходит отдельным `sub` на каждого получателя: вместо этого один `gift` с количеством. Каждый вид подписывается отдельно: нет права Twitch (`moderator:read:followers`, `channel:read:subscriptions`, `bits:read`; приложение попросит стримера переподключить Twitch) или канал не аффилиат — пропадает только этот вид. `login`, `name` и `message` — данные зрителей, им нельзя доверять |
| `chat.read` (`PermChatRead`) | `p.OnChatMessage(f)` | **весь чат** канала стримера, сообщения всех зрителей (см. «Весь чат» ниже); не зависит от `chat.command.read` |

Неудавшаяся операция возвращает `error` (например, `permission denied`).

### Таймер

```go
p.OnInit(func() error {
	_ = ocplugin.SetTimer("tick", 30*time.Second, true) // denied before the grant: that is fine
	return nil
})
p.OnTimer("tick", func() { ocplugin.Info("tick") })
```

### HTTP-запрос

```go
_ = ocplugin.Fetch("rates", ocplugin.FetchRequest{URL: "https://example.com/api/rates"})
p.OnHTTPResponse("rates", func(r ocplugin.HTTPResponse) {
	if r.Error != "" || r.Status != 200 {
		return
	}
	_ = ocplugin.Store("rates", r.Body) // r.Body is a string
})
```

### Награда Twitch

```go
p := ocplugin.New(ocplugin.Meta{
	ID: "orders", Name: "Orders", Version: "0.1.0",
	Permissions: []string{ocplugin.PermStorage, ocplugin.PermRedeem, ocplugin.PermChat},
	ConfigSchema: map[string]any{
		"rewardId": map[string]any{"type": "string", "format": "twitch.reward", "title": "Reward"},
	},
})
p.OnRedemption(func(r ocplugin.Redemption) {
	// r.Input is text typed by the viewer: untrusted
	var cfg struct{ RewardID string `json:"rewardId"` }
	_ = p.Config(&cfg)
	if r.RewardID != cfg.RewardID {
		return
	}
	// ... validate r.Input, save the order with Store ...
	_ = ocplugin.FulfillRedemption(r.RewardID, r.ID) // or CancelRedemption: the points are returned
	_ = ocplugin.Say("@" + r.UserName + " accepted")
})
```

У `Redemption` есть поля `ID, RewardID, RewardTitle, UserID, UserLogin, UserName, Input, Status, RedeemedAt`. Награда должна быть **создана самой программой** (в настройках плагина: **New reward…**), иначе Twitch не даст менять её статус. Программа сама подписывается на EventSub Twitch, пока у включённого плагина есть разрешение `twitch.redemption`; повторные доставки одного погашения отбрасываются по id.

### Команды чата

Плагин может отвечать на команды вроде `!np`. Чат ему **не** выдаётся: он объявляет нужные команды и получает только их.

```go
p := ocplugin.New(ocplugin.Meta{
	ID: "np", Name: "Now playing", Version: "0.1.0",
	Permissions: []string{ocplugin.PermChatCommandRead, ocplugin.PermChat},
	Commands:    []string{"np"}, // без "!": строчные a-z, 0-9, _, до 32 символов, не более 16 команд
})
p.OnChatCommand(func(c ocplugin.ChatCommand) {
	if c.Command != "np" {
		return
	}
	_ = ocplugin.SayReply(c.MessageID, "Now playing: …") // Twitch покажет ответом на сообщение; нужно chat.send
})
```

- Нужны разрешение `chat.command.read` (`PermChatCommandRead`) и непустой `Meta.Commands`. Вызов `OnChatCommand` подписывает плагин на `chat.command`. `Commands` без подписки отклоняется.
- Хост читает чат канала по умолчанию и выбирает сообщения, где `!` стоит сразу перед именем команды: `!np` и `!info @compico` — команды, а `! np`, `!!np` и `!привет` — нет. Сообщения `/me` и сообщения самого бота командами не считаются.
- В `ChatCommand`: `Command` (строчными, без `!`), `Args` (слова после команды, до 16 по 200 символов, регистр сохранён), `Channel`, `UserID`, `User`, `DisplayName`, `MessageID`, `IsBroadcaster`, `IsMod`, `IsVip`, `IsSub`, `Timestamp` (мс).
- **Аргументы и ники — текст зрителей, им нельзя доверять.** Кто может вызвать команду (`IsMod`, `IsSub`…) и как часто, решает сам плагин.
- `SayReply(messageID, text)` — это `Say` с id сообщения, на которое отвечаем; ограничения `chat.send` те же.

### Настройки (configSchema)

`Meta.ConfigSchema` описывает форму, которую показывает программа: поля типа `string`, `integer`/`number`, `boolean` с `title` и `description`. `"format": "twitch.reward"` даёт выбор награды. Значения читай через `p.Config(&struct{...})` (доступно с `OnInit`); сохранение настроек перезапускает плагин.

### Публикация событий

Объяви топики в `Meta.Events` и добавь разрешение `events.publish`:

```go
Events: []ocplugin.EventDecl{{ID: "now", Name: "Now playing"}, {ID: "commands"}},
```

`ocplugin.Publish("commands", v)` публикует событие; `PublishRetained("now", v)` ещё и хранит последнее значение, чтобы новый подписчик получил его сразу (для состояния, не для команд). Топик: `a-z0-9._-`, до 64 символов, до 32 на плагин; данные — JSON до 64 КБ; в среднем около 20 событий/с на плагин.

Подписчики:

- виджет или страница настроек того же плагина: `oc.plugin.subscribe("now", (data, meta) => …)`, где `meta` — `{topic, seq, retained}`;
- внешняя программа: WebSocket `ws://127.0.0.1:8000/plugins/<id>/ws`. Кадры — текстовый JSON: отправь `{"t":"sub","topic":"now"}`, получай `{"t":"event","topic":"now","data":…,"seq":7,"retained":true}`; время от времени шли `{"t":"ping"}` и переподключайся при потере связи (после `sub` retained-значение приходит снова). Допустимые origin: пустой, тот же хост, `music-application://desktop`.

### Кнопки для Deck

Плагин может предложить готовые действия для плиток [Deck](../deck/). Редактор Deck показывает их в списке **What it does**. Нажатие плитки заставляет приложение вызвать **объявленный плагином** маршрут с **объявленным плагином** телом. Устройство с панелью называет только плагин и действие, поэтому попросить плагин о чём-то другом оно не может.

```go
ocplugin.Meta{ID: "music", Name: "Music", Version: "1.0.0", Actions: []ocplugin.Action{
	{ID: "toggle", Title: "Play / pause", Icon: "play", Path: "/control", Body: []byte(`{"action":"toggle"}`)},
	{ID: "skip-ban", Title: "Skip and ban", Icon: "ban", Path: "/control", Body: []byte(`{"action":"skip_ban"}`), Danger: true},
}}
```

- `ID`: a-z, 0-9, `_`, `-`, до 32 символов, уникален в плагине. `Title`: до 40 символов, подпись по умолчанию. `Icon`: значок Deck (`play`, `pause`, `next`, `ban`, `scene`, `home`, `mic`).
- `Method` (по умолчанию `POST`) и `Path` должны быть маршрутом, который плагин объявил (`p.POST("/control", …)`), иначе плагин не запустится. `Body` — готовый JSON до 1 КБ. До 32 действий.
- `Danger: true` для необратимого или заметного зрителям: плитка по умолчанию просит второе касание.
- `ActiveWhen` подсвечивает плитку по состоянию плагина: `{Topic, Field?, Equals?}`. `Topic` — топик событий, объявленный в `Meta.Events`; `Field` — путь вида `a.b` к полю объекта события (пусто — само значение); `Equals` — строка, число или bool для сравнения (без него плитка горит при «истинном» значении). Пример: `ActiveWhen: &ocplugin.ActiveWhen{Topic: "now", Field: "playing", Equals: json.RawMessage(`true`)}`. Приложение само подписывается на топик, пока плитка есть на Deck, и берёт последнее значение, в том числе retained; у остановленного плагина плитки не подсвечиваются.
- `Display` выводит на плитку текст из событий: `{Topic, Fields}`, до 4 путей `a.b`. Каждое поле даёт строку (строка как есть, число — числом, массив строк — через запятую, пустые пропускаются, до 80 символов); первая строка жирная. Подходит для крупной плитки «сейчас играет»: `Display: &ocplugin.Display{Topic: "now", Fields: []string{"now.title", "now.artists"}}`.
- Если маршрут ответил статусом 400 и выше, плитка покажет `{"error":"…"}` короткой фразой (до 120 символов): не кладите в неё пути и подробности.

### Интерфейс внутри .wasm: виджеты и страница настроек

Положи HTML, JS, CSS, картинки и шрифты в папку (например, `ui/`), объяви их в `Meta` и упакуй папку **в тот же `.wasm`** утилитой `ocpack`:

```go
Widgets:  []ocplugin.Widget{{ID: "queue", Name: "Queue", Entry: "queue.html", Width: 360, Height: 240}},
Settings: "settings.html", // a page shown under 🧩 Plugins → Settings
```

`Widget.Surfaces` говорит, где можно показывать виджет: `ocplugin.SurfaceOverlay` (сцена, OBS; по умолчанию), `SurfaceDashboard` (окно управления по адресу `/`), `SurfaceDeck`. Один плагин может нести несколько виджетов для разных областей на общем коде (например, чат для OBS и чат с модерацией для Dashboard). Область виджет узнаёт из `info.surface` (`oc.ready`). В Dashboard у виджета нет настроек и нет источника на сцене: его источник — `dashboard:<id виджета>`, и хост разрешает ему обращаться только к своему плагину.

```
# in a clone of github.com/compico/overlaycomposer
go run ./cmd/ocpack pack hello.wasm ./ui          # appends the oc.assets section; running again replaces it
go run ./cmd/ocpack list hello.wasm
```

В GitHub Actions используй `uses: compico/overlaycomposer/actions/ocpack@<тег-или-коммит>` с входами `wasm:` и `ui:`. Правила: относительные пути с `/` и символами `A–Z a–z 0–9 . _ ~ @ -`, без `..`, без скрытых файлов; расширения только `html htm js mjs css json txt png jpg jpeg gif webp svg ico woff woff2 mp3 ogg wav`; до 256 файлов, до 2 МБ на файл, 8 МБ всего. Если файла из `Entry` или `Settings` нет, плагин не загрузится.

Страницы раздаются по `/plugins/<id>/ui/<путь>` (относительные ссылки вроде `app.js` работают). Виджеты появляются в **Add Source → Widgets** с пометкой *standalone*. В странице подключи SDK и вызывай свой плагин:

```html
<script src="/plugin-sdk/oc.js"></script>
<script>
  oc.plugin.get("/queue").then(({ body }) => render(body));   // GET /plugins/<id>/api/queue
  oc.plugin.post("/started", { id: "abc" });
  oc.plugin.subscribe("now", (data) => show(data));
</script>
```

`oc.plugin.call/get/post` идут через страницу оверлея, а не через `fetch` из песочницы; они достают только маршруты, объявленные **этим** плагином (до 8 одновременных вызовов, 15 с). Предпросмотр редактора тоже вызывает плагин (`oc.ready` даёт `info.preview === true`): не отправляй из предпросмотра действия, меняющие состояние. На странице настроек доступны также `oc.storage.*` (с разрешением `storage`) и те же `oc.plugin.*`.

Каждая страница плагина отдаётся с `Content-Security-Policy: sandbox allow-scripts`; к API программы она обратиться не может.

### Настройки виджета

У виджета могут быть свои настройки: у каждого источника на сцене они свои, редактор строит по ним форму (в том числе выпадающий список), а виджет получает значения как `?key=value`. Формат тот же, что у `settings` в `plugin.json` HTML-плагина (типы `string`, `text`, `number`, `range`, `bool`, `color`, `font`, `select`), до 32 настроек на виджет:

```go
Widgets: []ocplugin.Widget{{ID: "graph", Name: "Graph", Entry: "index.html", Settings: []ocplugin.WidgetSetting{
	{Key: "style", Label: "Style", Type: "select", Default: "ribbon",
		Options: []ocplugin.SettingOption{{Value: "ribbon", Label: "Ribbon"}, {Value: "bars", Label: "Bars"}}},
}}},
```

В виджете: `oc.param("style", "ribbon")`. Редактор сохраняет только изменённые значения, поэтому умолчание должно быть и в коде виджета. `configSchema` остаётся для общего для всего плагина (адреса, токены).

### Программа на этом компьютере (net.local)

`net.http` ходит только в интернет. Если плагину нужна программа на этом же компьютере (например, tosu отдаёт файлы карт на `127.0.0.1:24050`), объявите её и попросите `net.local`:

```json
"permissions": ["net.local"],
"netLocal": [{"target": "127.0.0.1:24050", "setting": "tosuHost", "paths": ["/files/beatmap/"]}]
```

`target` — `host:port` на этом компьютере (`127.0.0.1`, `localhost` или `[::1]`, до 4); `setting` — необязательное имя строковой настройки, чтобы пользователь мог сменить адрес; `paths` — необязательные префиксы пути. `http.fetch` на объявленный адрес требует именно `net.local` (`net.http` его не заменяет), идёт по `http`, без редиректов, ответ может быть до 8 МБ. Любой другой локальный адрес остаётся закрыт, а пользователь видит, к каким адресам плагин получит доступ.

Локальные программы часто не пускают websocket из виджета в песочнице (браузер шлёт `Origin: null`), а опрос через `Fetch` будит `.wasm` на каждый запрос. Для этого в `netLocal[].streams` можно объявить поток: `{"path": "/websocket/v2", "topic": "live", "fields": {"time": "beatmap.time.live"}, "minIntervalMs": 250}`. Хост сам подключается, только пока у топика есть подписчики, берёт из каждого JSON-кадра перечисленные `fields` и публикует их в топик (он объявлен в `events`, последнее значение хранится); виджет читает его через `oc.plugin.subscribe`, а `.wasm` не вызывается. До 2 потоков на плагин и 16 полей на поток.

### Тесты

Слой SDK собирается только под `wasip1`, но обработчики — обычные функции. Подмени хост в обычном `go test`:

```go
func TestGreet(t *testing.T) {
	store := map[string]json.RawMessage{}
	ocplugin.SetHost(func(op string, arg []byte) []byte {
		switch op {
		case "storage.get":
			var a struct{ Key string }
			_ = json.Unmarshal(arg, &a)
			if v, ok := store[a.Key]; ok {
				return []byte(`{"found":true,"value":` + string(v) + `}`)
			}
			return []byte(`{"found":false}`)
		case "storage.set":
			var a struct {
				Key   string
				Value json.RawMessage
			}
			_ = json.Unmarshal(arg, &a)
			store[a.Key] = a.Value
		}
		return []byte(`{}`)
	})
	// call your logic (kept in separate functions) and assert
}
```

Логику (очереди, разбор) держи в функциях, не трогающих SDK, и тестируй их напрямую; `wasm/music` в [oc-plugins](https://github.com/compico/oc-plugins/tree/main/wasm/music) — полный пример.

### Публикация автономного плагина

В [compico/oc-plugins](https://github.com/compico/oc-plugins) (или в своём репозитории, устроенном так же): плагин лежит в `wasm/<id>/` со своим `go.mod` (имя папки равно `id`), необязательной `ui/` и `README.md`.

- `node scripts/wasm.mjs build <id>` выполняет `go vet`, `go test`, собирает `dist/<id>.wasm` (упаковывая `ui/` через `ocpack`) и печатает метаданные, прочитанные из файла. `npm test` проверяет все манифесты.
- Поднимай `Version` при каждом изменении кода. После merge в `main` CI создаёт релиз `<id>-v<версия>` с `<id>.wasm` и sha256; PR, который меняет код без повышения версии, не проходит проверку.
- В релизе пять файлов: `<id>.wasm`, `<id>.wasm.sha256`, `<id>.json` (id, версия, sha256, размер и метаданные, прочитанные из файла) и `<id>.changelog.json`. По ним строится каталог магазина; черновики и предрелизы пропускаются.
- **Журнал изменений.** `wasm/<id>/changelog.json` — тот же формат, что у HTML-плагина: `[{ "version": "1.2.0", "date": "2026-11-17", "changes": ["что нового"], "migration": "что сделать после обновления" }]`. Перед обновлением пользователь видит записи **всех** пропущенных версий, поэтому пишите каждую версию так, чтобы её можно было прочесть отдельно; `migration` показывается как **What to do after updating**.
- **Вывод плагина из обращения.** Чтобы сообщить, что плагин заменён, добавьте в корень репозитория `deprecated.json`: `[{"id": "osu-skills", "kind": "wasm", "since": "2026-11-17", "reason": "почему и что делать", "replacedBy": {"id": "osu-tools", "kind": "wasm", "repo": "compico/oc-plugins", "url": "https://…"}}]`. `kind` — `widget` для плагинов магазина или `wasm` для автономных; `since` и `replacedBy` необязательны; `url` только https. У тех, кто плагин уже поставил, появится пометка **Deprecated** с причиной, кнопка на замену и заметка в колокольчике. Запись работает и после удаления плагина из репозитория и читается только у источников, которые добавил сам пользователь.
- Пользователи ставят плагин во вкладке **Store** окна **Plugins** или копируют файл вручную (см. [Виджеты и плагины](../plugins/)). Магазин сверяет sha256, показывает новые права и сам их не выдаёт.

---

### Весь чат

Для плагинов, которые показывают или хранят чат (виджет чата, история, модерация). `chat.read` даёт **все** сообщения, и окно прав говорит об этом прямо; если нужны только команды, берите `chat.command.read`. Хост читает чат канала по умолчанию (аккаунт стримера) и передаёт события плагину.

```go
p := ocplugin.New(ocplugin.Meta{
	ID: "chat", Name: "Chat", Version: "0.1.0",
	Permissions: []string{ocplugin.PermChatRead},
})
p.OnChatMessage(func(e ocplugin.ChatEvent) {
	if e.Event != "message" {
		return
	}
	for _, part := range e.Message.Parts { // текст уже нарезан на куски
		if part.Emote != "" {
			_ = part.URL // адрес картинки смайла
		} else {
			_ = part.Text
		}
	}
})
```

- Вызов `OnChatMessage` подписывает плагин на `chat.message`; подписка требует разрешения `chat.read`.
- Вызов `OnAutoMod` подписывает плагин на `chat.automod`; подписка требует разрешения `chat.automod`.
- Вызов `OnChannelEvent` подписывает плагин на `twitch.events`; подписка требует разрешения `twitch.events`.
- `ChatEvent.Event`: `message` (поле `Message`), `delete` (`TargetID` — удалённое сообщение, либо `Login` — все сообщения пользователя), `clear` (весь чат, либо `Login` — у пользователя) или `status` (`connected`, `error` — состояние связи с чатом).
- **Смайлы готовы к выводу.** `Message.Parts` — текст, уже нарезанный хостом по порядку: `{"text": "Привет! "}` или смайл `{"emote": "25", "name": "Kappa", "url": "https://static-cdn.jtvnw.net/emoticons/v2/25/default/dark/3.0"}`. Позиции считать не нужно, и подделать смайл нельзя: зритель, напечатавший имя смайла, получит просто текст. Смайлы 7TV, BTTV и FrankerFaceZ приходят такими же кусками: хост в фоне загружает глобальные наборы и набор канала (по `room-id` сообщения), кэширует их (канал — 30 минут, глобальные — 6 часов) и сопоставляет слова сообщения с именами смайлов точно (регистр важен). У такого куска есть `provider` (`7tv`, `bttv` или `ffz`; у смайлов Twitch его нет) и `zeroWidth` (рисуйте поверх предыдущего смайла, как видят зрители с расширениями). Смайл Twitch главнее остальных, смайл канала главнее глобального, при одинаковом имени 7TV главнее BTTV, а BTTV главнее FFZ. Пока набор не загружен (сразу после запуска), его слова остаются обычным текстом.
- **Значки.** \`Message.BadgeImages\` — картинки значков в порядке \`Badges\`: \`{"set": "subscriber", "version": "12", "title": "12-Month Subscriber", "url": "https://static-cdn.jtvnw.net/badges/v1/…/3"}\`. Хост берёт их у Twitch (глобальные наборы и набор канала, токеном аккаунта стримера, отдельного разрешения не нужно), кэширует (канал — час, глобальные — шесть часов) и подгружает в фоне: сразу после запуска или без подключённого аккаунта стримера список пуст. Пропускаются только ссылки на \`static-cdn.jtvnw.net/badges/v1/…\`.
- **Служебные сообщения.** Событие \`ChatEvent.Event\` \`notice\` несёт \`Message\` с \`Notice\` (\`ChatNotice\`): подписка, продление, подарок, раздача подписок, входящий рейд или серия просмотров (watch streak, «N стримов подряд»). \`Kind\` — \`sub\`, \`resub\`, \`subgift\`, \`submysterygift\`, \`raid\` или \`watchstreak\` (\`NoticeSub\` и так далее); \`Text\` — готовый текст Twitch (недоверенный); \`Tier\` — \`1\`, \`2\`, \`3\` или \`prime\`; \`Months\`; \`Streak\` (у \`resub\` — месяцев подряд, если зритель открыл; у \`watchstreak\` — стримов подряд); \`Count\` (у \`submysterygift\` — сколько подарено, у \`raid\` — зрителей); \`Recipient\`. Сообщение, которое зритель приложил, лежит в \`Message.Text\` и \`Message.Parts\`. У \`raid\` пользователь — канал, откуда пришёл рейд. Каждый получатель раздачи отдельным сообщением не приходит: вся раздача — одно \`submysterygift\`. Остальные служебные сообщения (анонсы, модиверсари и т. д.) пока не доставляются. Плагин, не знающий \`notice\`, пропускает его как неизвестное событие.
- В `ChatMessage` есть также `ID`, `Login`, `DisplayName`, `Color`, `Text`, `Action` (`/me`), `Badges`, `IsBroadcaster`, `IsMod`, `IsVip`, `IsSub`, `FirstMsg`, `ReplyTo`, `Timestamp` (мс) и `FromBot` (сообщения самого бота тоже приходят).
- **Текст, ники, цвета и смайлы — данные зрителей, им нельзя доверять**; не собирайте из них HTML через `innerHTML`.
- События ставятся в одну очередь с остальными (256 событий): плагин, не успевающий за чатом, теряет лишнее. Для виджета храните историю в плагине (список в памяти и маршрут, который её отдаёт), а новые сообщения публикуйте через `Publish`; готовый плагин [`twitch-tools`](https://github.com/compico/oc-plugins/tree/main/wasm/twitch-tools) устроен именно так (он же показывает, как модерирует виджет Dashboard: виджет называет только id сообщения, а пользователя плагин берёт из своей истории; и как виджет настройки стрима ищет категории с debounce и локальным ранжированием).

### Версия API плагинов

`oc_meta.apiVersion` — версия API плагинов, **которая нужна плагину**. Go SDK выставляет её сам: `1` по умолчанию, `2`, если плагин использует `chat.read`, `chat.moderate`, `chat.sendAsStreamer`, `chat.automod`, `twitch.events`, `twitch.channel` или `chat.message`. Overlay Composer принимает плагины от `1` до версии, которую поддерживает сам (в окне настроек она написана: **Plugin API: N**). Плагин, которому нужна более новая, не загружается: магазин показывает **Update the app** вместо **Install**, а приложение пишет, какая версия API нужна. Версии: `1` — всё до релиза `v2026.11.23.6`; `2` — `chat.read`, `chat.moderate`, `chat.sendAsStreamer`, `chat.automod`, `twitch.events`, `twitch.channel`, `chat.message` и области виджета (`Surfaces`). Приложения старее (до `v2026.11.23.6` включительно) знают только версию `1` и отвечают плагину с `apiVersion` 2 так: `apiVersion 2 is not supported (host speaks 1)`.

## Часть 3. Другие языки (ABI)

Файл `.wasm` для цели `wasip1` (reactor) с этими экспортами и одним импортом работает на любом языке. Всё, кроме сигнатур, — JSON, поэтому новые возможности не ломают готовые плагины. `i64` — это `(ptr << 32) | len` буфера в памяти плагина, `0` — пусто.

| Экспорт | Назначение |
|---|---|
| `alloc(n: i32) -> i32` | выделить не менее `n` байт |
| `dealloc(ptr: i32)` | освободить буфер |
| `oc_meta() -> i64` | **чистая** функция: JSON метаданных (вызывается на одноразовом экземпляре, `host_call` там недоступен) |
| `oc_init(ptr, len) -> i64` | `{"apiVersion":<версия API хоста>,"config":{…}}`; результат игнорируется |
| `oc_call(name_ptr, name_len, arg_ptr, arg_len) -> i64` | обработчик маршрута (по имени из `oc_meta`) или `on_event` |

Импорт (модуль `oc`): `host_call(op_ptr, op_len, arg_ptr, arg_len) -> i64` выполняет операцию хоста: на входе JSON-аргумент, на выходе JSON-результат (`{"error":"…"}` при ошибке). Если экспортирован `_initialize`, хост его вызывает. Go: `-buildmode=c-shared` с `//go:wasmexport` и `//go:wasmimport`; Rust: `cdylib` для `wasm32-wasip1`.

Результат `oc_meta`:

```json
{
  "id": "music", "name": "Music requests", "version": "0.1.0", "apiVersion": 1, // версия API, нужная плагину (2 для chat.read / chat.moderate / chat.sendAsStreamer / chat.automod / twitch.channel / chat.message)
  "permissions": ["storage", "timer", "net.http", "twitch.redemption", "events.publish", "chat.send", "chat.command.read"],
  "subscriptions": ["twitch.redemption", "chat.command"],
  "commands": ["np"],
  "routes": [{"method": "GET", "path": "/next", "handler": "next"}],
  "events": [{"id": "now", "name": "Now playing"}],
  "actions": [{"id": "toggle", "title": "Play / pause", "icon": "play", "path": "/control", "body": {"action": "toggle"}}],
  "widgets": [{"id": "queue", "name": "Queue", "entry": "queue.html", "width": 360, "height": 240}],
  "settings": "settings.html",
  "configSchema": {"rewardId": {"type": "string", "format": "twitch.reward", "title": "Reward"}}
}
```

Обработчик маршрута получает `{"method","path","query":{…},"body":<json|null>}` и возвращает `{"status":200,"body":<json>}`. События приходят в обработчик с именем `on_event` как `{"type","data"}`: `twitch.redemption`, `chat.command` (объект `ChatCommand` выше; нужны подписка, разрешение и `commands`), `chat.message` (объект `ChatEvent` из «Весь чат»; нужны подписка, `chat.read` и `apiVersion` 2), `timer` (`{"id"}`), `http.response` (`{"id","status","body","error"}`). `actions` и `commands` — те же объекты, что строят `Meta.Actions` и `Meta.Commands`.

Операции хоста (`host_call`): `log`, `storage.get/set/delete`, `timer.set/clear`, `http.fetch`, `twitch.redemption.update`, `events.publish`, `chat.send`, `chat.delete`, `chat.timeout`, `chat.ban`, `channel.get`, `channel.update`, `channel.categories`, `channel.topCategories`. Аргументы — JSON-объекты, которые строят функции Go SDK выше (например, `storage.set` принимает `{"key","value"}`, `timer.set` — `{"id","ms","repeat"}`, `chat.send` — `{"text","replyTo"?}`, `chat.delete` — `{"messageId"}`, `chat.timeout` — `{"userId","seconds","reason"?}`, `chat.ban` — `{"userId","reason"?}`, `channel.update` — `{"title"?,"gameId"?}`, `channel.categories` — `{"query","first"?}`, `channel.topCategories` — `{"first"?}`).

SDK для Rust (как `ocplugin` для Go) запланирован; см. [issue #136](https://github.com/compico/overlaycomposer/issues/136). Плагины на Rust на том же ABI весят около 100 КБ.

---

## Чек-лист для агента

1. Выбери вид плагина (часть 1 или 2). Если нужны награды Twitch, таймеры, сообщения бота или работа без открытого виджета, это автономный плагин.
2. Напиши `Meta`/`plugin.json` с **минимумом** разрешений.
3. Состояние держи в хранилище; не полагайся на переменные и фоновую работу; на маршруты отвечай сразу.
4. Любой текст зрителя (`Redemption.Input`, сообщения чата) считай недоверенным; не собирай из него HTML через `innerHTML`.
5. Поднимай версию при каждом изменении.
6. Команды чата — текст чужих людей: проверяй, кто может их вызывать (`IsMod`, `IsSub`) и как часто. Действиям для Deck ставь `Danger`, если их видят зрители или их нельзя отменить.
7. Пиши `changelog.json` к каждой версии; там, где меняются сохранённые данные или настройки, добавляй `migration`.
8. Собери (`GOOS=wasip1 GOARCH=wasm go build -buildmode=c-shared -o <id>.wasm .`), установи, выдай разрешения в **🧩 Plugins**, проверь лог (`plugin=<id>`).
