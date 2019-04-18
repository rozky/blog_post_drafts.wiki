### LocalDateTime vs OffsetDateTime

```
LocalDateTime.now()
> 2019-04-18T21:24:10.537

OffsetDateTime.now()
> 2019-04-18T21:24:10.538+01:00

OffsetDateTime.now(ZoneOffset.UTC)
> 2019-04-18T20:24:10.538Z
```
### Get start/end of the current day
```
LocalDateTime.now().`with`(LocalTime.MIN)
> 2019-04-18T00:00

LocalDateTime.now().`with`(LocalTime.MAX)
> 2019-04-18T23:59:59.999999999
```

### Get start of the current month
```
LocalDateTime.now()
  .`with`(LocalTime.MIN)
  .`with`(MonthDay.now().withDayOfMonth(1))
> 2019-04-01T00:00
```