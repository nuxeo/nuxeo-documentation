---
"ft:title": "Writing tests working with dates"
"ft:originId": "nuxeo_corg_writing-tests-working-with-dates_index"
---
<!-- source: corg\writing-tests-working-with-dates\index.html -->

## java.util.Date methods are almost all deprecated

Consider [`java.util.Date`](http://docs.oracle.com/javase/7/docs/api/java/util/Date.html) as a time container with only basic methods:

- 

        public Date()

- 

        public long getTime()

- 

        public void setTime(long time)

- 

        public boolean before([Date](http://docs.oracle.com/javase/7/docs/api/java/util/Date.html "class in java.util") when)

- 

        public boolean after([Date](http://docs.oracle.com/javase/7/docs/api/java/util/Date.html "class in java.util") when)

- 

        public boolean equals([Object](http://docs.oracle.com/javase/7/docs/api/java/lang/Object.html "class in java.lang") obj)

- 

        public int compareTo([Date](http://docs.oracle.com/javase/7/docs/api/java/util/Date.html "class in java.util") anotherDate)

- 

        public int hashCode()

- 

        public [String](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html "class in java.lang") toString()


Although all other methods were very useful (especially the `parse()` one), they are deprecated as of JDK 1.1 and **must not be used**. Instead, it is recommended to use [Calendar](http://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html) and [DateFormat](http://docs.oracle.com/javase/7/docs/api/java/text/DateFormat.html).

## Date parsing

There is no equivalent to the [`public static long parse(String s)`](http://docs.oracle.com/javase/7/docs/api/java/util/Date.html#parse%28java.lang.String%29) method. All other methods (either from [`DateFormat`](http://docs.oracle.com/javase/7/docs/api/java/text/DateFormat.html) or other frameworks) require to explicitly set the format before parsing.

Recommended classes are [`SimpleDateFormat`](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html) and [`DateTimeFormatter` (from Joda Time)](http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormatter.html).

Sample recommended usages

```
new java.text.SimpleDateFormat("EEE MMM d HH:mm:ss zzz yyyy", Locale.ENGLISH);
org.joda.time.format.DateTimeFormat.forPattern("EEE MMM d HH:mm:ss zzz yyyy").withLocale(Locale.ENGLISH);
new java.util.GregorianCalendar(TimeZone.getTimeZone("+0100"), Locale.FRENCH);
```

!!! Note
    The `SimpleDateFormat` class is not thread-safe.

    Recommendations (from the worst to the best, in terms of performance) are:

    - use `SimpleDateFormat.getDateInstance`(),
    - externally synchronize the `DateFormat` instances usage,
    - use a `ThreadLocal<DateFormat>`.

    See [http://www.javacodegeeks.com/2010/07/java-best-practices-dateformat-in.html](http://www.javacodegeeks.com/2010/07/java-best-practices-dateformat-in.html).

    Here's an implementation allowing to use the `ThreadLocal` approach with various formats: [SafeSimpleDateFormat.java](https://code.google.com/p/safe-simple-date-format/source/browse/trunk/java/com/cedarsoftware/util/SafeSimpleDateFormat.java).


## Tests must not depend on the timezone

Be warned that [`Calendar`](http://docs.oracle.com/javase/7/docs/api/java/util/Calendar.html) and [`GregorianCalendar`](http://docs.oracle.com/javase/7/docs/api/java/util/GregorianCalendar.html) are locale-sensitive classes.

When writing a test, focus on effectively testing the code, not the data setup: construct **fixed locale** parsers and calendars, put asserts and comparisons on reliant values such as `**getTime()**` (the millisecond offset from the Epoch) instead of `toString()`.
