### T9 is a bot that lets you write your own functions.

> *Warning: Much of the specific information in this document, such as channel names, etc., can change based on the specific configuration of T9. Information here represents the example and default configs.*

T9 logs all output to the `#t9-console` channel so that you can see any errors your functions generate. Typically you will not need to be joined to the console channel unless you are debugging a problem with a function.

`#t9-playground` allows the use of commands but does not receive all log traffic. In a few exceptional cases this means if you run a command, the error will only be in the console channel, and you may not get output in the playground channel.

## Invites

T9 will join any channel for which a standard IRC invite is received. If it starts with `#t9-` it will behave as another playground channel.

This can be restricted by configuration.

## Defining Functions

All T9 function definitions consist of 3 key components: a "trigger" or "name", a "parent function", and "function data".

The trigger is used to match against incoming lines in all IRC channels where T9 is joined. If the trigger matches, the parent function is ran. The function data is essentially a static parameter to the parent function, and the semantics of this parameter varies between parent functions.

Only one definition may exist for a given trigger pattern. If multiple functions could be triggered for a line, the one with the longest trigger pattern string will match, and the others will be ignored.

The definition of a new function follows the format:

```
[T9:] {trigger pattern} [is] <{parent function}> {function data}
```

* In playground channels, addressing T9 with `T9:` is optional. In other channels it is required.
* The `is` before the parent function is completely non-functional and is included for legacy compatibility (it is thus impossible to end a trigger pattern with "is")
* The `<` and `>` around the parent function are required.
* The `{}` denote required fields to be replaced by the user, and the braces are not needed (however with square brackets removed, the pattern above could be valid as-is -- it is legal to have a trigger using `{}` and thus also a parent function; and it is conceivable that braces are a valid part of some function data).
* All whitespace is optional, and whitespace is allowed within all fields.
* Angle brackets are not permitted in the trigger pattern

### Primitive Functions

T9 provides the following primitive built-in functions which can be used as parent functions, and must lie at the end of a stack. 

| Primitive | Description                      |
| --------- | -------------------------------- |
| `$echo` | Respond with the `function data` after formatting (see below). |
| `$exec` | <p>Splits the `function data` into arguments (allowing for quoted strings) and execs them on a docker container. The first argument must be an executable installed on the container.</p><p>Many environment variables are made available, see below.</p><p>T9 will respond with the first line of stdout in IRC.</p><p>Any stderr output will be sent to a pastebin and linked in a log message (if configured)</p><p>The exit code will always be logged. |

### Trigger patterns and `$exec` environment variables

By default, a trigger will match a line if the line matches the entire trigger exactly, or if the line begins with the trigger followed by a space. For example, the trigger pattern `hello world` would match on all of the following lines:

```
hello world
hello world good morning
hello world foo
hello world etc.
```

The text after the space following the trigger pattern would get set to the `T9_INPUT` environment variable for an `$exec` call. So for an actual example definition:

```
hello world <$exec> bash -c 'env >&2'
```

Then the following triggers would produce the following variables for the given lines:

```
hello world
T9_INPUT=""

hello world good morning
T9_INPUT="good morning"

hello world foo
T9_INPUT="foo"

hello world etc.
T9_INPUT="etc."
```

There are a few special characters that are recognized at the start and end of the trigger to modify the behavior.

### Trigger Suffixes

If the trigger **ends with** `$` or `?`, then `T9_INPUT` will always be an empty string.

* `$` will require the entire line match the trigger other than the `$`. For the trigger `hello world$`, only a message with the exact text `hello world` will match.
* `?` is for creating factoid-style triggers; the trigger will only match if the entire line matches the trigger, including the `?`. For the trigger `hello world?` only a message with the exact text `hello world?` will match.

### Trigger Prefixes

If the trigger **begins with** `!`, then any configured user leader character will work in its place. Otherwise it does not alter the default trigger matching behavior and can be combined with `$` or `?` at the end. No other user leader or symbol will have this effect. For the trigger `!hello world`, the following lines would match (with the example configuration):

```
!hello world
T9_INPUT=""

.hello world
T9_INPUT=""

!hello world good morning
T9_INPUT="good morning"

;hello world foo
T9_INPUT="foo"

.hello world etc.
T9_INPUT="etc."
```

### Regex Trigger

If the trigger pattern is surrounded by slashes (`/trigger pattern/`) then the text between the slashes is used as a regular expression to match against the line. This need not be anchored and can match anywhere in the incoming line text.

`T9_INPUT` will be set to the entire text of the message that triggered the function in this case. The `T9_MATCH_` environment variables are much more useful here. There will be a variable defined for each parenthesized match group that you use in the trigger regex, including any named groups.

For example, the trigger `/hello ([^ ]+)/` would match on all of the following lines and produce the variables below the match:

```
hello world
T9_INPUT="hello world"
T9_MATCH_0="hello world"
T9_MATCH_1="world"

and then she said hello to anna
T9_INPUT="and then she said hello to anna"
T9_MATCH_0="hello to"
T9_MATCH_1="to"

oh hello there
T9_INPUT="oh hello there"
T9_MATCH_0="hello there"
T9_MATCH_1="there"
```

An arbitrary number of parenthesized subpatterns are supported. They will all be given environment variables corresponding to the count of the opening parenthesis. `(a(b(c(d))))` would have `1=abcd` `2=bcd` `3=cd` `4=d`. Named patterns are supported as well and `T9_MATCH_$name` variables will be defined.

## `$exec` Environment Variable Reference

The following environment variables are made available to `$exec` calls.

#### Input variables

These contain some or all of the text from the triggering line and can change based on what type of trigger pattern was used.

| Variable | Description |
| --- | --- |
| `T9_INPUT` | The user input to the function from the triggering line, see above. |
| `T9_MATCH_$i` | If the function is defined to be triggered by a regular expression, then one variable will be set for each match group, with `T9_MATCH_0` containing the entire match, and `T9_MATCH_1..T9_MATCH_$n` for each match group, including any named groups. |
| `T9_MATCH_$name` | If the function is defined to be triggered by a regular expression, then one variable will be set for each *named* match group, defined in the expression as: `(?P<a_name>subpattern.+)` |
| `T9_MATCH_CAPTURE_$i_$j` | If capture group `$i` was repeating, (e.g. `foo(bar)+`) then a variable with `$j` will be set for each instance of the capture |
| `T9_MATCH_CAPTURE_$name_$j` | Equivalent of the above for repeating named capture groups |

#### Message info

These provide IRC metadata about the message that triggered the function.

| Variable | Description |
| --- | --- |
| `T9_NICK` | The nickname of the user that triggered the function. |
| `T9_CHANNEL` | The channel where the line was sent that triggered the function. |
| `T9_USER` | The username of the user that triggered the function. |
| `T9_VHOST` | The virtual host part of the triggering users' protocol handle. |

#### Protocol-level message info

These lesser-used variables provide IRC protocol-level information

| Variable | Description |
| --- | --- |
| `T9_PROTO_LINE` | The complete IRC protocol line, unparsed, that triggered the function. |
| `T9_PROTO_COMMAND` | The IRC protocol command, in theory will always be `PRIVMSG`. |
| `T9_PROTO_ARGS` | Space-delimited list of IRC protocol arguments. In theory this will always correspond to the triggering channel. |

#### T9 State

These provide information about the state of T9 and the context in which the function is executing.

| Variable | Description |
| --- | --- |
| &lt;secrets&gt; | One variable will be set corresponding to each secret that you have defined (See below). |
| `T9_FUNC` | The running function's trigger string. |
| `T9_STACK_$i_FUNC` | For `$i = 1`, the name of the function that called this one. There will be no stack variables when using `$exec` as a command. |
| `T9_STACK_$i_DATA` | For `$i = 1`, the `function data` for the function that called this one |

#### User Database variables

These relay connection information to the user database from the config into functions.

| Variable | Description |
| --- | --- |
| `T9_DB_DSN` | Complete postgres DSN string for `user_db` |
| `T9_DB_USER` | User db username |
| `T9_DB_HOST` | User db hostname |
| `T9_DB_PORT` | User db port |

## `$echo` Format Key Reference

As of version 0.3.0, `$echo` uses a modified Python string formatter to expose some of the same information that is available in an `$exec` call. This is intentionally a pared-down subset of `$exec` functionality.

The format keys in the table below should be put inside `{}` in your `$echo` function data. Additionally you may put a default value after an `=` sign which will get used if the field is empty. Finally, the full Python [string format specification](https://docs.python.org/3/library/string.html#format-specification-mini-language) is exposed. Put this after a `:` following the field name and optional default value. (The `!r`/`!s` flags are silently ignored)

| Key | Description |
| --- | --- |
| `input` | The user input to the function, equivalent to `T9_INPUT` in `$exec` |
| `match.$i` | Equivalent to `T9_MATCH_$i` -- capture groups in a regex trigger pattern |
| `match.$name` | Equivalent to `T9_MATCH_$name` -- named capture groups in a regex trigger pattern |
| `nick` | The nickname of the user that triggered the function, equivalent to `T9_NICK` |
| `channel` | The channel where the function was triggered, equivalent to `T9_CHANNEL` |
| `stack.$i` | Equivalent to `T9_STACK_$i_DATA` |

Example:

```
user: !testing <$echo> Hello, {nick}! {input=Good day.}
user: !testing
  T9: Hello, user! Good day.
user: !testing is this thing on?
  T9: Hello, user! is this thing on?
```

## Large Functions

Many functions will be too large to fit their entire definition into one IRC message, so T9 will put any files sent in over DCC into /home/user on the Docker container. You can then use these files as needed.

File size may be constrained by configuration and defaults to 10MB.

## Aliases and Stacking

Most functions are defined using `<$exec>` or `<$echo>` primitives, however its possible to put any function inside `<` and `>` when defining your function.

You can make an *alias* for any function by putting a trigger inside `<` and `>`. This can be any valid trigger for a function and doesn't need to match the definition exactly. You can also *pass in new function input* within `<` and `>` which will cause any user input to be overridden and thrown away as the stack is processed. Any function data that you include after the closing `>` will be ignored by default. Function definitions must know how to make use of that.

Functions can be made stack-aware by making use of the `T9_STACK_$i_FUNC` and `T9_STACK_$i_DATA` environment variables in an $exec function.

The best way to explain this functionality is with an example.

```
user: !env <$exec> bash -c 'env >&2'
user: test function <!env> test function data
user: test function 2 <test function> second stack test data
user: test function 2 ~~~input~~~
```

T9 would respond with a pastebin link containing the `env` output on stderr. The salient features are hilighted here:

```
# this always represents the running $exec function
T9_FUNC=!env

# this comes from the triggering line regardless of stack position
T9_INPUT=~~~input~~~

# this shows us the function stack that got us here
T9_STACK_1_DATA=test function data
T9_STACK_1_FUNC=test function
T9_STACK_2_DATA=second stack test data
T9_STACK_2_FUNC=test function 2
```

For a contrived "practical" example:

```
user: upper <$exec> bash -c 'echo "${T9_INPUT:-$T9_STACK_1_DATA}" | tr [:lower:] [:upper:]'
user: hello <upper> world
user: hello
  T9: WORLD
user: hello sunshine
  T9: SUNSHINE
user: upper foo
  T9: FOO
```

For the record, "stack zero" is not directly made available. The existing `T9_FUNC` variable would always be equivalent to `T9_STACK_0_FUNC`, and `T9_STACK_0_DATA` would just be the `$exec` argument string - not very useful. 

## Secrets

If you want to use an API key or another secret value or credential in your function, you can PM it to T9 and it will be passed into functions defined by you (regardless of who triggers the function), or when you use `$exec` as a command.

All of your defined secrets will be passed into all functions that you have defined as environment variables. The variable name will match exactly the name you specify, no prefix or other alteration.

Check the [Secrets Manager doc](Secrets-Manager) for more info!

## Other Commands

| Command | Description |
| --- | ---
| `$help` | <p>*Available in all channels*</p><p>Output the configured help text, usually a docs link.</p> |
| `$rm <trigger>` | <p>*Available in all channels*</p><p>Delete the function that matches the trigger</p> |
| `$exec [-t timelimit] args...` | <p>*Only available in playground channels*</p><p>Exec without defining a function. If you have secrets defined they will be passed in, message info variables will be about the line containing your command, and `T9_INPUT` will be empty.</p><p>The run time limit for the exec may optionally be increased within configured bounds, for e.g. a 5 minute time limit, `$exec -t 5m ls /worlds-largest-direcrory`.</p> |
| `$echo some string` | <p>*Only available in playground channels*</p><p>Echo the string back.</p> |
| `$apk` | <p>*Only available in playground channels*</p><p>Run `apk` on the exec container (Alpine package manager).</p> |
| `$inspect <trigger>` | <p>*Only available in playground channels*</p><p>Output the definition of the function matching the trigger.`</p> |
| `$restart` | <p>*Only available in playground channels*</p><p>Restart the exec container.</p> |