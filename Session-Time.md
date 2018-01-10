# Время доклада

Время начала (`StartTime`) и окончания (`EndTime`) каждого доклада хранится в документе [Встречи](https://github.com/DotNetRu/Audit/tree/master/db/meetups) в [стандарте UTC](https://ru.wikipedia.org/wiki/Всемирное_координированное_время). Формат записи соответствует [ISO-8601](https://ru.wikipedia.org/wiki/ISO_8601) и для C#-програм может быть представлен [шаблоном](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings): `yyyy-MM-ddTHH:mm:00Z`.

Для перевода времени выступления из UTC в локальное время необходимо воспользоваться информацией о часовом поясе (`TimeZone`). Она хранится в документе [Сообщества](https://github.com/DotNetRu/Audit/tree/master/db/communities) по [стандарту IANA](https://www.iana.org/time-zones).

На данный момент [не существует стандартного способа работать кросс-платформенно с часовыми поясами](https://github.com/dotnet/corefx/issues/2538) в .NET. Поддержка базы данных IANA отсутствует для Windows систем. Для преобразования можно воспользоваться [библиотекой NodaTime](https://nodatime.org/) или [другими](https://github.com/mj1856/TimeZoneConverter) [решениями](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

Пример соответствия часовых поясов для разных сообществ

Пример перевода на языке C#:

```cs

```