### T9 is a bot that lets you write your own functions.

> *Warning: Much of the specific information in this document, such as channel names, etc., can change based on the specific configuration of T9. Information here represents the example and default configs.*

T9 logs all output to the `#t9-console` channel so that you can see any errors your functions generate. Typically you will not need to be joined to the console channel unless you are debugging a problem with a function.

`#t9-playground` allows the use of commands but does not receive all log traffic. In a few exceptional cases this means if you run a command, the error will only be in the console channel, and you may not get output in the playground channel. (Technically any channel starting with `#t9-` works as a playground channel, but everything will always be shown in the console channel too)

## Invites

T9 will join any channel for which a standard IRC invite is received. If it starts with `#t9-` it will behave as another playground channel.

This can be restricted by configuration.

## Defining Functions

The definition of a new function follows the format:

```
[T9: ][!/]function name[$?/] [is] <parent function> function data
```

In playground channels, addressing T9 with `T9:` is optional. In other channels it is required.

The `<` and `>` around the parent function are required, text in square brackets is optional.

Only one of the characters in square brackets before and after the `function name` may be used. These affect how the function is triggered (see below for behavior). Slashes (`/`) at the start and end take precedence and may not be combined with others. `!` may optionally be combined with `$` or `?`. Combining slashes with others will likely lead to unexpected behavior.

The `is` before the parent function is completely non-functional and is included for legacy compatibility.

Functions always have exactly one definition.

## Triggering Functions

If the `!` is included at the start of the function name, then any configured `user_leaders` character will work to trigger the function. Besides this, it behaves like a function without modifiers (see below).

If the `$` is included at the end of the function name, then only a line matching the entire function name exactly (without the `$`) will trigger the function.

If a `?` is included, then only a line matching the entire function name including the `?` will trigger the function.

Without any modifiers, the function will be triggered if a line matches the entire function name exactly, or if a line begins with the function name followed by a space.

If the function name is surrounded by slashes (`/function name/`) then all of the text between the slashes is used as a regular expression on an incoming line. If the expression matches, the function is triggered. Match groups are made available to `$exec` functions, see below.

## Primitive Built-In Functions

T9 provides the following primitive built-in functions which can be used as parent functions, and must lie at the end of a stack.

You may also execute a primitive without placing it in a function definition by simply treating the primitive as a normal IRC bot command with `$` as a leader character. This only works in channels starting with `#t9-`.

| Primitive | Description                      |
| --------- | -------------------------------- |
| `<$echo>` | Respond with the `function data` |
| `<$exec>` | <p>Splits the `function data` into arguments (allowing for quoted strings) and execs them on a docker container. The first argument must be an executable installed on the container.</p><p>Many environment variables are made available, see below.</p><p>T9 will respond with the first line of stdout in IRC.</p><p>Any stderr output will be sent to a pastebin and linked in a log message (if configured)</p><p>The exit code will always be logged. |

## `$exec` Environment Variables

The following environment variables are made available to `$exec` calls.

| Variable | Description |
| --- | --- |
| `T9_INPUT` | For functions defined without `$` or `?` suffixes, **any text following the function name on the triggering line**. For functions defined as a regular expression, this will contain the entire triggering line text. |
| `T9_MATCH_$i` | If the function is defined to be triggered by a regular expression, then one variable will be set for each match group, with `T9_MATCH_0` containing the entire match, and `T9_MATCH_1..T9_MATCH_$n` for each match group, including any named groups. |
| `T9_MATCH_$name` | If the function is defined to be triggered by a regular expression, then one variable will be set for each *named* match group, defined in the expression as: `(?P<a_name>subpattern.+)` |
| &lt;secrets&gt; | One variable will be set corresponding to each secret that you have defined (See below). |
| `T9_NICK` | The nickname of the user that triggered the function. |
| `T9_CHANNEL` | The channel where the line was sent that triggered the function. |
| `T9_USER` | The username of the user that triggered the function. |
| `T9_VHOST` | The virtual host part of the triggering users' protocol handle. |
| `T9_FUNC` | The name of the function that was triggered. |
| `T9_STACK_$i_FUNC` | For `$i = 1`, the name of the function that called this one. There will be no stack variables when using `$exec` as a command. |
| `T9_STACK_$i_DATA` | For `$i = 1`, the `function data` for the function that called this one |
| `T9_PROTO_LINE` | The complete IRC protocol line, unparsed, that triggered the function. |
| `T9_PROTO_COMMAND` | The IRC protocol command, in theory will always be `PRIVMSG`. |
| `T9_PROTO_ARGS` | Space-delimited list of IRC protocol arguments. In theory this will always correspond to the triggering channel. |
|  | *If a `user_db` is configured:* |
| `T9_DB_DSN` | Complete postgres DSN string for `user_db` |
| `T9_DB_USER` | User db username |
| `T9_DB_HOST` | User db hostname |
| `T9_DB_PORT` | User db port |

## Large Functions

Many functions will be too large to fit their entire definition into one IRC message, so T9 will put any files sent in over DCC into /home/user on the Docker container. You can then use these files as needed.

File size may be constrained by configuration and defaults to 10MB.

## Stacking Functions

Most functions are defined using `<$exec>` or `<$echo>` primitives, however its possible to put any function inside `<` and `>` when defining your function. If the parent function was not written with stack-awareness, then this will only make an alias, and any function data you defined with your function will be ignored.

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

# this always comes from the triggering line regardless of stack position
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

| Command | Description |
| --- | --- |
| `$secret set <ENV_VAR> <value>` | <p>*Only available in private message*</p><p>Define or update a secret.</p> |
| `$secret [delete/del/rm] <ENV_VAR>` | <p>*Only available in private message*</p><p>Delete a secret value. This cannot be undone.</p> |
| `$secret [list/ls]` | <p>*Only available in private message*</p><p>List the environment variable names you have defined as secrets. |
| `$ro <relative path>` | <p>*Only available in playground channels*</p><p>Make a file in the secure/ directory read-only. Only you will be able to make it read-write again. This helps ensure an attacker cannot hijack files referenced in functions that you define in order to gain access to your secrets.</p><p>Outputs the md5sum of the file after it is locked. You should compare this with the md5sum of your local copy to ensure the file was not tampered with before you locked it.</p><p>Note that you will not be able to write to the file by any means. The file will still be readable by anyone.</p> |
| `$rw <relative path>` | <p>*Only available in playground channels*</p><p>Make a file writable again after using `$ro`.</p><p>This will release your control of the file. Anyone will have the ability to use `$ro` on it again.</p> |

## Other Commands

| Command | Description |
| --- | ---
| `$help` | <p>*Available in all channels*</p><p>Output the configured help text, usually a docs link.</p> |
| `$rm function name` | <p>*Available in all channels*</p><p>Delete the named function, must include original `!/$/?`</p> |
| `$apt-get` | <p>*Only available in playground channels*</p><p>Run apt-get on the container. The -y flag is always passed.</p> |
| `$inspect function name` | <p>*Only available in playground channels*</p><p>Output the definition of the named function, must include original `!/$/?`</p> |
| `$restart` | <p>*Only available in playground channels*</p><p>Restart the docker container.</p> |