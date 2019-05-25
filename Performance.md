## Rationale

If you're thinking "milliseconds? That's basically zero time" then you've come to the wrong place. The milliseconds add up, particularly in terms of CPU time: it only takes 25 lots of 40ms to reach 1s.

Most of the time, actual code runtime is in the microseconds for work that isn't massive. If you have a 1GHz CPU (discussion of clock/instruction time aside) you can do 1 billion things every second - the smallest operation gets done in 1ns (one nanosecond). By the time you're up to 1us (one microsecond) you've been able to do 1,000 things, and at 1ms you've done 1,000,000 things. Or you would have if not waiting for everything else - RAM, non-volatile storage, network, library code.

So a trivial network service should take trivial time. But it doesn't, usually. Your enormously bloated HTTP daemon takes 1ms to do all its work and then your code takes 500ms just to say "hello world". And this makes the difference between having a service that you can call for one or two things and having a service that you can call for thousands of things while still having it behave reasonably.

For PHP, the key factors are compilation time (turning script text into executable code in memory) and plain file load time. You can mitigate the former by caching the results - that's [OPcache](https://www.php.net/manual/en/book.opcache.php) (sic) in PHP-FPM - but it still, as a rule, has to load all the files from time to time to check if they need to be recached. You might think you're only doing a couple of things, but loaded files load other files and in common cases you might load hundreds of files per request without thinking you've really loaded anything (I'm looking at you, Wordpress). This avoids that for its own purposes. So a trivial Celery Handler loads 10 classes while Slim loads 32.

There are certain minimum costs which are needed: to be consistent with current PHP best practices (PSR-4), all classes must be in a separate file and must be loaded through an autoloader; for general programming best-practices shared code must be in its own file (superclass or trait); and to be usable as a PSR-7 implementation this needs to be compatible with all the expected PSR-7 interface classes. So those extra ten are:

    [154] => ComposerAutoloaderInit274b330cf70a666c5ed62af03576ac6a
    [155] => Composer\Autoload\ClassLoader
    [156] => Composer\Autoload\ComposerStaticInit274b330cf70a666c5ed62af03576ac6a
    [157] => Celery\App
    [158] => Celery\Body
    [159] => Celery\Message
    [160] => Celery\Request
    [161] => Celery\ServerRequest
    [162] => Celery\Uri
    [163] => Celery\Response

Future optimisations might include merging similar classes (Request, ServerRequest) or even quite dissimilar ones (Request, Response).

## Current Performance

For the provided test file, after PHP itself is loaded:

- Slim: 10.3ms (cold) / 9.8ms (warm)
- Celery: 3.7ms (cold) / 3.7ms (warm)

For the provided test file, all-in time in CPU:

- Slim: 82ms
- Celery: 77ms

That's about 2x-3x faster once PHP is up, although you may not notice a 6ms
difference outside of high-frequency requests.

## Caveats

If you're starting PHP from scratch each time, that in itself adds about 70ms.
In general that shouldn't apply to daemon-based environments like `php-fpm`.

This won't do anything to mitigate loading costs of any other files you may
have: you need to manage that yourself.

If your process isn't otherwise only costing a few tens of milliseconds, you're
not going to see much noticeable benefit.