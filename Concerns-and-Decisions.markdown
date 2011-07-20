Generally I design my software by listing my concerns and then making decisions.
These usually form a journal, but lately, I've simply taken to creating a
concerns and decisions document such as this one. Feel free email me at
[alan@prettyrobots.com](mailto:alan@prettyrobots.com) to discuss your concerns and
decisions regarding Timezone.

## Concerns

I lie awake at night in mortal fear of the following.

 * I worry that I'm not going to have the right test coverage.
 * I wonder if I can read through Olson file data and generate tests based on
   determining which days have zone shifts, which days repersent a daylight
   savings time chance, or else a change in law.

## Strategy

The order of implementation is:

 * Implement an Olson file parser that emits JSON.
 * Implement UNIX date.
 * Implement an offset using Olson file data.
 * Implement an offset that accounts for daylight savings time.
 * Test against a time that is missing due to daylight savings time.
 * Implement date parsing.
 * Implement date parsing with timezone.
 * Implement date math using a date object offset to the correct timezone.
 * Implement time math.

My guess for time and date math would be that `1 day ago` is going to be at the
same time, regardless of changes for daylight savings time, unless the time
lands on a missing hour. Does UNIX date do date math? `2 days and 3 minutes ago`
is going to do the same thing, but then adjust for minutes. `2 days ago at 4:00`
would be two days ago at four in the morning. Not sure what to do if the time
does not exist.

## Olson File Format

I'm implementing time zone conversion based on what is apparent about the file
format in North America. It appears that the daylight savings time rules apply
only to a range of years, that if there was something strange happening within a
year, it will be expressed in the zone itself.

A set of tests can be created that simply assert my assuptions. I can generate
all of the Olson zone files, then run through them testing that my expectations
hold true. For example, test that the range for a DST rule is always years.

Better still, I can put these assmptions in the parser, then it is simply a
matter of genrating the JSON files.

Clear illustration of the [conditions to
test](http://www.timeanddate.com/worldclock/clockchange.html?n=77).

## Conversion Algorithm

Elsewhere I've seen lookup tables generated from the time zone tables, so that
looking up a timezone is a binary search. That is too fidly for me, so I'll
simply be looping through the zones and rules gathering up those that match.

## Calendar Changes

The Olson files set a higher standard of accuracy for timezones after 1970 than
before. No effort will be made to represent time zones prior to the advent of
timezones. No effort will be made to represent the missing days of the calendar
changes of the 18th century. No effort will be made to reprensent time before
the common era. In fact, there's a good chance that you're not going to be able
to represent time before 1912 with any accuracy.

## Timezones

Timezones are policial, localized and arbitrary. The Olson zonefiles are not
authorative. They are a best effort to record the constant, capricous changes to
the calendar by a fickle polity.  

This library aims to provide time manipulation that JavaScript lacks, so that
you can build localized, timezone aware applications in JavaScript, so long as
your application deals with times now and in the future.

http://www.alanflavell.org.uk/www/jdate.html

This library aims to:

 * Support all of the timezones in the Olson zonefiles for dates after 1970.
 * Make writing timezone aware web applications easy.

This library aims to be an international library. Please help this American make
sure your locale is just so.

We'll get there eventually, but I'm in no hurry to:

 * Support timezones before 1970.
 * Support sundials (pre 19th century).

The Olson zone files are accurate after 1970 and have historical timezone
information prior to 1970, but you can only do so much.

JavaScript and databases like MySQL who have minimal timezone support. The idea
is to make it easy to write your new web application and support timezones
correctly. You can store your timestamps as seconds since the epoch, and then
use `timezone` to do things the right way.

Time is a political construct. It is subject to the whims of the polity. The
Olsen files are a record of these whims, and timezone seeks to provide your
JavaScript application with the wisdom of the Olsen files. It's a wager that
they contain hte knowledge necessary for your contemporary application, dealing
with dates now or in the future, to do the right thing.

## API

Timezone does not:

 * Extend the Date prototype, nor
 * use a special structure.

Timezone has a single method that it exports. It is a magic method that formats
if a date is the first parameter, and parsers if a string is the first
parameter. There are methods attached to the one function that will get and set
global properties. The properties are global.

Timezone will only ever be one function. If you want to wrap this in an object,
or use it to create a `Date` prototype extension, feel free, but it won't get
rolled back into Timezone.

It does not extend the `Date` prototype. You can tuck the timezone into a `zone`
property on the date, or you can pass in the `zone` as an option.

## Parsing

Timezone will supply a full blown date parser so you don't have to search
elsewhere for date parsing.

Parsing like Perl's
[ParseDate](http://search.cpan.org/~muir/Time-modules-2003.0211/lib/Time/ParseDate.pm).

Since we're implementing UNIX date, it would make sense to parse dates according
to UNIX date, but back in the day, when I was Perl programmer, I would forgo
JavaScript date pickers and simply feed the psychotic ramblings of the user to
`ParseDate`, and it would almost always do the right thing.

I believe that we can specify to time zones in the parameters, the first most is
the one used in parsing, the last most is the one used in formatting.

## Formatting

Timezone implements UNIX date formats and accounts for timezones.

## Locales

Locale information is stored in a JSON file. Until I find a source of locale
information to use, I'll create some handwritten locales for Germanic and
Romance languages.

## Anticipated Troll Questions

This is how I deal with my inner troll. That voice in the back of my head
anticipating all the faults that the teeming hordes on the Internet will find.

This is kind of an angry section. It reflects my experience as a Java
programmer with the Java community. These people have a great many shibbleths to
argue. When you program Java there's a voice in the back of your head,
anticipating the feedback about checked exceptions, Law of Demeter,
encapsulation, black boxes, white boxes, etc.

As Node.js and CoffeeScript programmer, I find people unfailingly encouraging
and cooperative, but I've still got a voice in my head, and here's how I deal
with it.

You, sir, are a bad programmer who doesn't know what he's doing, and I am a
better programmer than you, because I am able to see that:

**You have global state** ~ Yes, because there is only one set of timezones and
locales. You have a different notion of `Eurupe/Berlin` or `cs_CZ`? You think
your users are going to want tweek their very `zh_CN`? Fine, pass it in as
parameter.

**You use synchronous I/O** ~ In examples and IRL I'll use sync to slurp up JSON
zone files and parse them, because it's a one time hit and it keeps the API from
getting callbacky, for this little one time hit. 

**You didn't create an object hierarcy** ~ There are alternatives if you really
want an extended `Date` object. This exists because I found that disquieting.

**One function is wierd** ~ I don't want to pollute the namespace. Also, UNIX date
is one function that does it all. This library aspires to be as cool as all that.

If you want to take up one of these issues start from my response here. Please
don't think that I'm defending my thesis. If you like the code, use it.
