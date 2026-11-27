---
name: golang-iterators
description: >
  Итераторы стандартной библиотеки Go (iter.Seq, Go 1.23+/1.24+) вместо промежуточных срезов:
  strings/bytes SplitSeq, SplitAfterSeq, FieldsSeq, FieldsFuncSeq, Lines; slices.Values/All/
  Collect/Sorted/Chunk; maps.Keys/Values/All/Collect. Когда перебор идёт в `for … range` и сам
  срез дальше не нужен — брать Seq-вариант, он не выделяет память под все части и позволяет
  выйти из цикла раньше. Используй этот скилл ВСЕГДА когда в go-коде пишешь или правишь
  `for _, x := range strings.Split(...)`, `strings.Fields(...)`, `bytes.Split(...)`, перебор
  строк текста, перебор ключей/значений map, сортированный перебор ключей, или когда IDE/линтер
  предлагает «Ranging over SplitSeq is more efficient».
  Триггеры: strings.Split, strings.Fields, bytes.Split, SplitSeq, FieldsSeq, Lines, iter.Seq,
  slices.Values, slices.Collect, slices.Sorted, maps.Keys, maps.Values, range over func, итератор.
---

# Итераторы стандартной библиотеки вместо срезов

## Правило

Если результат разбиения/перечисления нужен только для перебора в `for … range` и сам срез
дальше никуда не передаётся — используй вариант, возвращающий `iter.Seq`, а не срез.

```go
// было: выделяется []string на все части, даже если выйдем на первой
for _, pair := range strings.Split(line, ";") { … }

// стало: части отдаются по одной, без промежуточного среза
for pair := range strings.SplitSeq(line, ";") { … }
```

Почему это эффективнее:

- `Split`/`Fields` сначала строят весь `[]string` (одно выделение памяти на срез плюс проход
  по строке), и только потом начинается цикл. `SplitSeq` отдаёт следующий кусок прямо во время
  перебора — выделения под срез нет вовсе.
- Из `for … range` по Seq можно выйти `break`/`return` — остаток строки не разбирается.
- Сами куски в обоих случаях — подстроки исходной строки (ссылки на ту же память), копий нет,
  так что разница именно в срезе и в ранней остановке. На коротких строках выигрыш копеечный,
  на горячем пути (разбор заголовков на каждый запрос, построчный разбор больших текстов)
  заметный, и в Go 1.24+ это просто идиоматичная форма.

Обрати внимание: у Seq-варианта в `range` **одна** переменная (`for pair := range …`), а не
пара «индекс, значение».

## Что на что менять

| Было (срез) | Стало (итератор) | С версии |
|---|---|---|
| `for _, s := range strings.Split(x, sep)` | `for s := range strings.SplitSeq(x, sep)` | 1.24 |
| `for _, s := range strings.SplitAfter(x, sep)` | `for s := range strings.SplitAfterSeq(x, sep)` | 1.24 |
| `for _, s := range strings.Fields(x)` | `for s := range strings.FieldsSeq(x)` | 1.24 |
| `for _, s := range strings.FieldsFunc(x, f)` | `for s := range strings.FieldsFuncSeq(x, f)` | 1.24 |
| `for _, l := range strings.Split(x, "\n")` | `for l := range strings.Lines(x)` (строка остаётся с `\n`, обрезать `strings.TrimSuffix`) | 1.24 |
| то же для `bytes.*` | `bytes.SplitSeq`, `bytes.FieldsSeq`, `bytes.Lines`, … | 1.24 |
| `keys := maps.Keys(m)` (golang.org/x/exp) | `for k := range maps.Keys(m)` — стандартный `maps.Keys` возвращает Seq | 1.23 |
| сортированные ключи через `append` + `sort` | `for _, k := range slices.Sorted(maps.Keys(m))` | 1.23 |
| `for i, v := range s` где нужен только `v` | как было — `slices.Values(s)` для среза лишний | — |

Собрать итератор обратно в срез, когда срез всё-таки нужен: `slices.Collect(seq)`,
`slices.Sorted(seq)`, `maps.Collect(seq2)`.

## Когда срез по-прежнему правильнее

- Нужны `len`, индекс части или доступ к произвольной части (`parts[1]`, «ровно два куска»).
  Для «ровно два куска» часто лучше `strings.Cut`.
- Срез сохраняется (в поле структуры, в кэш) или передаётся дальше в функцию/API, которые
  ждут `[]string` — в том числе `lo.Map`/`lo.Filter` (у `samber/lo` для ленивых
  последовательностей есть отдельный пакет `lo/it`, см. скилл `golang-samber-lo`).
- Перебор идёт несколько раз: Seq от `SplitSeq` одноразовый по смыслу использования —
  второй `range` разберёт строку заново.
- Нужен `strings.SplitN` с лимитом — Seq-варианта с `n` нет.

## Пример из практики

Разбор заголовка `Cookie` на горячем пути шлюза (ruto,
`internal/service/gw/service/auth/model/model.go`): каждый запрос с кукой разбирается на пары
`name=value`; цикл только перебирает пары и складывает в map, срез частей никому не нужен —
значит `strings.SplitSeq(line, ";")`, а не `strings.Split`. На это же указывает подсказка IDE
«Ranging over SplitSeq is more efficient» — её стоит принимать.

## Проверка

`go vet ./...` и `gofmt -l` как обычно; `golangci-lint` не запускать. На Go ниже 1.24
`strings.SplitSeq` нет — смотри `go` в `go.mod`.
