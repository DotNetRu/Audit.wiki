# Порядок Сообществ

В тех случаях, когда сообщества должны быть представлены все вместе плоским списком, необходимо придерживаться определённого порядка перечисления. Сообщества сортируются по времени создания. Временем создания сообщества считается дата проведения первой Встречи. Т.е. чем раньше сообщество начало проводить Встречи, тем старше оно считается.

## Пример
```posh
$firstStartTime = @{
    Expression = { $_.Group.Sessions.StartTime | Sort-Object | Select-Object -First 1 }
    Descending = $false
}

$Meetups |
    Group-Object -Property CommunityId |
    Sort-Object -Property $firstStartTime |
    Select-Object -ExpandProperty Name
```