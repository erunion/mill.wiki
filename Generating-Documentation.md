Mill includes a `mill` command line application for doing various tasks on your API, including compiling it down into versioned API Blueprint files.

```
$ ./vendor/bin/mill generate --help
Usage:
  generate [options] [--] <output>

Arguments:
  output                         Directory to output your generated `.apib` files in.

Options:
      --config[=CONFIG]          Path to your `mill.xml` config file. [default: "mill.xml"]
      --constraint[=CONSTRAINT]  Version constraint to compile documentation for. eg. "3.*", "3.1 - 3.2"
      --default[=DEFAULT]        Generate just the configured default API version documentation. `defaultApiVersion` in your `mill.xml` file. [default: false]
      --dry-run[=DRY-RUN]        Execute a dry run (do not save any files). [default: false]
  -h, --help                     Display this help message
  -q, --quiet                    Do not output any message
  -V, --version                  Display this application version
      --ansi                     Force ANSI output
      --no-ansi                  Disable ANSI output
  -n, --no-interaction           Do not ask any interactive question
  -v|vv|vvv, --verbose           Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

Help:
  Generate API Blueprint documentation.
```

Example usage:

```
$ ./vendor/bin/mill generate blueprints/
Compiling controllers and representations…
Generating API Blueprint files…
 - API version: 1.0
 7/7 [============================] 
 - API version: 1.1
 7/7 [============================] 
 - API version: 1.1.1
 7/7 [============================] 

Done!
```

This will compile the configured documentation for my API (versions 1.0 thru 1.1) into the `blueprints/` directory.

If we look at one of the versioned directories that it created, `blueprints/1.1`, we can see that we've got API Blueprint files!

```
$ ls blueprints/1.1
Movies.apib   Theaters.apib
$ cat blueprints/1.1/Movies.apib 
FORMAT: 1A

# Movies
## Movies [/movies/{id}]

### Get a single movie. [GET]
This action requires a bearer token with `public` scope.

+ Parameters
    + `id` (integer, required) - Movie ID
+ Response 200 (application/json)
    + Attributes
        - `cast` (array) - Cast
        - `content_rating` (enum[string]) - MPAA rating
            + Members
                + `G`
...
```