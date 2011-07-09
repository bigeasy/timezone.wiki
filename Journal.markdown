My secret developers journal, where I scribble down all my deepest, darkest
Timezone secrets.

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
