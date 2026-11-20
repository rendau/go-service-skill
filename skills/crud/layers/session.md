# Session — кто запросил и что ему можно

Заводи, только если сервис работает с пользователями и ролями (запросы с токеном).
Нет пользователей — нет session и проверок доступа в usecase.

Доменная сущность без repo и без таблицы:

```
internal/domain/session/
├── model/model.go     ← Session: поля = payload токена + nil-safe предикаты
└── service/service.go ← FromToken, WithContext/FromContext, Ctx*-хелперы
```

## Правила
- `model.Session` — только поля из payload токена (Id, Roles, доступные объекты…).
  Предикаты (`IsAuthed()`, `HasRole(r)`) работают и на nil-ресивере; `Id == 0` — аноним.
- Признак `Service bool` + конструктор `model.NewService()` — сессия фоновой задачи.
  `IsService()` — фоновая задача, `Id > 0` — пользователь, иначе — аноним.
  `Service` не проходит `IsAuthed()`.
- `service` — единственное место, знающее формат токена: `FromToken(token) (*Session, error)`
  (подпись, exp, разбор claims); свои токены выдаёт `CreateToken`. Секрет/ключи — в `New(...)`.
- Ключ контекста — приватный тип пакета service. `WithContext(ctx, s)` (nil → пустая сессия);
  `FromContext(ctx)` никогда не возвращает nil.
- Ctx-хелперы для usecase — тонкие обёртки над `FromContext(ctx).<предикат>`:
  `CtxIsAuthed`, `CtxHasRole(ctx, roles...)`, `CtxGetId`, `CtxGetRoles`…
- Transport (gRPC interceptor, HTTP middleware, MCP…) только достаёт токен → `FromToken` →
  `WithContext`. Токена нет или он невалиден — кладёт пустую сессию и НЕ отказывает:
  решает usecase. В handler доступ не проверяем.
- Проверка доступа — только в usecase, первыми строками метода:
  не вошёл → `errs.NotAuthorized`; вошёл, но нельзя → `errs.NoPermission`.
  Проверка по конкретному объекту — приватный метод usecase (`canManage(ctx, id)`).
- usecase объявляет в своём `interfaces.go` `SessionServiceI` только с нужными Ctx-методами.
- Фоновые задачи (`internal/service/*`) зовут доменные сервисы напрямую, без usecase.
  Если код ниже ожидает сессию (например, журнал пишет автора действия) — крепят
  `WithContext(ctx, model.NewService())`; не ожидает — ничего не крепят.
- Wiring: `sessionService` создаётся до usecase, передаётся в usecase и в gRPC-сервер (interceptor).
- Перехватчик ошибок: `NotAuthorized` → `codes.Unauthenticated` (401),
  `NoPermission` → `codes.PermissionDenied` (403). В gotemplate этого маппинга нет — добавить.

## Пример

```go
func (u *Usecase) Delete(ctx context.Context, id int64) error {
	if !u.sessionSvc.CtxIsAuthed(ctx) {
		return errs.NotAuthorized
	}
	if !u.sessionSvc.CtxHasRole(ctx, constant.RoleAdmin) {
		return errs.NoPermission
	}
	...
}
```
