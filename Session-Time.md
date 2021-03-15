# Время доклада

Время начала (`StartTime`) и окончания (`EndTime`) каждого доклада хранятся в документе [Встречи](https://github.com/DotNetRu/Audit/tree/master/db/meetups) в [стандарте UTC](https://ru.wikipedia.org/wiki/Всемирное_координированное_время). Формат записи соответствует [ISO-8601](https://ru.wikipedia.org/wiki/ISO_8601) и для C#-програм может быть представлен [шаблоном](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings): `yyyy-MM-ddTHH:mm:ssZ`.

Для перевода времени выступления из UTC в локальное время необходимо воспользоваться информацией о часовом поясе (`TimeZone`). Она хранится в документе [Сообщества](https://github.com/DotNetRu/Audit/tree/master/db/communities) по [стандарту IANA](https://www.iana.org/time-zones).

На данный момент [не существует стандартного способа работать кросс-платформенно с часовыми поясами](https://github.com/dotnet/corefx/issues/2538) в .NET. Поддержка базы данных IANA отсутствует для Windows систем. Для преобразования можно воспользоваться [библиотекой NodaTime](https://nodatime.org/) или [другими](https://github.com/mattjohnsonpint/TimeZoneConverter) [решениями](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

| Город | [IANA Time Zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) | [Windows Time Zone](https://docs.microsoft.com/ru-ru/dotnet/api/system.timezoneinfo.getsystemtimezones) | UTC Offset |
| --- | --- | --- | ---: |
| Санкт-Петербург | Europe/Moscow | Russian Standard Time | +03:00 |
| Москва | Europe/Moscow | Russian Standard Time | +03:00 |
| Саратов | Europe/Saratov | Saratov Standard Time | +04:00 |
| Красноярск | Asia/Krasnoyarsk | North Asia Standard Time | +07:00 |
| Казань | Europe/Moscow | Russian Standard Time | +03:00 |
| Новосибирск | Asia/Novosibirsk | Novosibirsk Standard Time | +07:00 |
| Омск | Asia/Omsk | Omsk Standard Time | +06:00 |
| Нижний Новгород | Europe/Moscow | Russian Standard Time | +03:00 |
| Уфа | Asia/Yekaterinburg | Ekaterinburg Standard Time | +05:00 |
| Самара | Europe/Samara | Russia Time Zone 3 | +04:00 |
| Пенза | Europe/Moscow | Russian Standard Time | +03:00 |
| Краснодар | Europe/Moscow | Russian Standard Time | +03:00 |
| Екатеринбург | Asia/Yekaterinburg | Ekaterinburg Standard Time | +05:00 |

## Рекомендации

> :warning: Для отображения времени Встречи в пользовательском интерфейсе рекомендуется показывать его в локальном времени Сообщества в рамках которого произошла встреча.

Преобразование времени в формате UTC в заданный часовой пояс:

```cs
var talkTime = DateTime.ParseExact("2015-12-22T17:30:00Z", "yyyy-MM-ddTHH:mm:ssZ", CultureInfo.InvariantCulture, DateTimeStyles.AdjustToUniversal);
var timeZone = TimeZoneInfo.FindSystemTimeZoneById("Russian Standard Time");
var localTalkTime = TimeZoneInfo.ConvertTimeFromUtc(talkTime, timeZone);
```

> :warning: Для хранения всегда необходимо преобразовывать локальное время в котором произошла встреча в стандарт UTC.

Преобразование времени в заданном часовом поясе в формат UTC:

```cs
var localTalkTime = DateTime.ParseExact("2015-12-22T20:30:00", "yyyy-MM-ddTHH:mm:ss", CultureInfo.InvariantCulture);
var timeZone = TimeZoneInfo.FindSystemTimeZoneById("Russian Standard Time");
var talkTime = TimeZoneInfo.ConvertTimeToUtc(localTalkTime, timeZone);
```

## См. таже

- [How to save datetimes for future events - (when UTC is not the right answer)](http://www.creativedeletion.com/2015/03/19/persisting_future_datetimes.html)