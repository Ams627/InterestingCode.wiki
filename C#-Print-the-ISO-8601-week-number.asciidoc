This is one liner:

[source,c#]
----
public static int ToIso8601Weeknumber1(this DateTime date)
{
    var wednesday = date.AddDays(2 - date.Ticks / 86400 / 10_000_000 % 7);
    return wednesday.DayOfYear / 7 + 1;
}
----
