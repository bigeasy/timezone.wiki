My secret developers journal, where I scribble down all my deepest, darkest
Timezone secrets.

### Thu Jul 28 01:30:58 UTC 2011

If day to day math lands on an hour missing due to summer time spring forward,
the last day is travels as 24 hours in UTC, then converted. This gives the same
output as Java's Calandar, where going forward will land an hour before, and
going backward will land an hour afterward.

It would be interesting to see how Java treats a landing on fall back.

### Mon Jul 25 08:26:15 UTC 2011

Leap seconds:

 * [Leap Seconds and how they are handled by Meinberg Devices and NTP](http://www.meinberg.de/english/info/leap-second.htm)
 * [Unix Time and Leap Seconds](http://fixunix.com/unix/84464-unix-time-leap-seconds.html).
 * [Unix time](http://en.wikipedia.org/wiki/Unix_time) &mdash; "Unix time, or
   POSIX time, is a system for describing points in time, defined as the number
   of seconds elapsed since midnight Coordinated Universal Time (UTC) of January
   1, 1970, **not counting leap seconds**."

### Wed Jul 20 20:24:27 UTC 2011

Stopping now because we have a zone problem. The user can specify a zone for the
input date, when the date is parsed. The date string can specify an offset, or a
zone, and then that becomes the zone.

The request tracks the from zone, but then the to zone, that is only used when
we're ready to write the zone out. So we can track the zone of the input. Treat
date math as occuring in that zone, then convert. No further flipping between
timezones, just a timezone after parse, to create a date record.

If someone gives us epoch seconds, we need to convert to the from timezone
before performing date math.

### Wed Jul 20 08:10:20 UTC 2011

Date math requires creating a date as a record, repesented as an array of
fields, from year at the zero index to milliseconds, or vice versa.

Millis, seconds and minutes roll up into hours. This is simply division with the
remainder kept in the field, the dividend put into the larger field.

Hours are going to have to account for DST. Days don't.

    [alan@celje:~$] TZ=America/Detroit date -d '2011/07/20 -'$((24 * 128))' hour'
    Mon Mar 14 00:00:00 EDT 2011
    [alan@celje:~$] TZ=America/Detroit date -d '2011/07/20 -'$((24 * 129))' hour'
    Sat Mar 12 23:00:00 EST 2011
    [alan@celje:~$] TZ=America/Detroit date -d '2011/07/20 -'$((24 * 130))' hour'
    Fri Mar 11 23:00:00 EST 2011
    [alan@celje:~$] TZ=America/Detroit date -d '2011/07/20 -130 day'
    Sat Mar 12 00:00:00 EST 2011
    [alan@celje:~$] TZ=America/Detroit date -d '2011/07/20 -131 day'
    Fri Mar 11 00:00:00 EST 2011
    [alan@celje:~$] TZ=America/Detroit date -d '2011/07/20 -120 day'
    Tue Mar 22 00:00:00 EDT 2011

Note that, date does not seem to do math in the same zone when it uses now. My
Linux machine uses UTC, and with now, day math will shift an hour from EDT to
EST, indicating that the math is being done from now in UTC then converted to
EST. When I use a specified date, there is no hour shift for day math. There is
an hour shift for hours math.

This is going to be the behavior we'll emulate. So, millis, seconds and minutes
are rolled up into hours, where adjustments are taken according to DST, as well
as Feburary in leap years.

Then we have days, which will account for leap years and days of the month.

Then it gets simple again, as we move form month to month and year to year.

When a use give a pattern like `"-1 days +7 hours -3000 minutes -23 days +14
minutes"`, an
offset array is built with the offsets summed, so that in the above would be
reduced to "-24 days +7 hours -2986 minutes". This would be applied from
milliseconds up to years. If you really want to do these in an order, then split
them up, like

    tz("1980/01/01", "-1 days", "+7 hours", "-3000 minutes", "-23 days",
        "+14 minutes");

Each offset will be applied in turn. I could probably concoct an example where
we would cross a DST boundary, cross back, and then add days, oh, heck...

    tz("2007/3/10", "America/Detroit", "-48 hours +30 days +48 hours")
    tz("2007/3/10", "America/Detroit", "-48 hours", "+30 days", "+48 hours")

Different outcomes. In the first, the hours cancel each other out. In the second
we cross DST backwards, move foward 30 days, which will not account for DST,
then move forward 48 hours.

Not sure what to do if day, month or year math lands on an hour that does not
exist due to DST. My incliation is to treat the landing as having gone forward
in time, so an hour is added, as if the clock was rolled ahead. A flag could
turn this into an exception.

I might be able to learn something from Java's Calendar.

In any case, the day math is simple compared to the hour math, which is going to
have to keep tabs on the Olson database, either hour by hour, which would be a
great way to make sure the logic is correct, or by calcuating differences, and
seeing if we we cross a boundary. If we do, then we move the date to the
boundary, adjust the clock, then calcuate a new differnce. Boundaries are both
DST and changes in the DST rules. Hmm... No, actually, from what I recall, rules
only apply from year to year, so it is checking for DST during the year, so we
can move to the new year, move into DST, move out of DST, move to the next new
year, so a year by year calculation.

Or else a difference, and we work backwards? If we cross three years, from
standard time, to standard time, then the offsets are not applied, (except for
Banglidesh, which went into DST and never came back.)

Oh, and leap seconds are in there somehow.

### Sat Apr 16 20:51:31 CDT 2011

Using date as a structure is potentially very confusing. It might be better to
create a pseudo date structure, but that is a lot of extra code.

You would have to make a section about the cheat. If you do make a section about
the cheat.

Or you could break down and create a date replacment that has API parity. This
would be an object containing two date objects, one with UTC time and one with
the offset time, but as UTC, of course, used solely for the fields.

This undoes the decision to not create a special type, but how are you supposed
to use the severely limited Date type?

Or maybe better still is to eliminate the date type and always treat dates as
UTC dates, or milliseconds since the epoch, and then you only convert to
presentation values, so you convert and parse.

I seem to prefer string only. Confusing date API can come later. All those
getters and setters are unpleasant. They defeat the idea that time should be UTC
until the last possible moment. That timezone attached to the date is the wrong
paradigm. Really, the application has a timezone, or user has a timezone, but
not each individual date.

### Wed Apr 13 12:15:39 CDT 2011

Dearest diary,

Today I learned all about [wall clock
time](http://en.wikipedia.org/wiki/Wall_clock_time). Wall clock time is the opposite of
standard time, and it means the time according to the clock on the wall, with
daylight savings applied of applicable. "standard time" is the local time
without daylight savings time.

There will be a "standard" field in the JSON timzeone file.
