# Secrets Manager

Since it is common practice for T9 to post user code on pastebins that may or may not be authenticated, it is strongly recommended to keep API keys, credentials, and operational configuration in the T9 Secrets Manager.

> _The Secrets Manager requires that a database be configured. See the example config for more info._

T9 accepts secrets over IRC private message. There is no mechanism for T9 to recall the value of a secret over IRC.

The secrets will be injected as additional environment variables into `$exec` runs for functions that you define, regardless of who triggers the function.

At present T9 does not encrypt secrets at rest by any means. They are stored in the clear in the backend database. Therefore, T9 operators are able to view all secrets if they so choose.

The following commands allow for secrets management:

| Command | Description |
| --- | --- |
| `$secret set <ENV_VAR> <value>` | <p>*Only available in private message*</p><p>Define or update a secret.</p> |
| `$secret [delete/del/rm] <ENV_VAR>` | <p>*Only available in private message*</p><p>Delete a secret value. This cannot be undone.</p> |
| `$secret [list/ls]` | <p>*Only available in private message*</p><p>List the environment variable names you have defined as secrets. |

This level of security is **strongly recommended for all use cases**. An extra level of protection is available, though:

## Paranoia Mode

Since all T9 files are globally writable by default, it is conceivable that another T9 user could replace a file that a function executes in order to expose or exfiltrate secret values, as the actual user that set the T9 function would remain unchanged.

In order to mitigate this threat, the following commands are made available:

> _These commands have additional required configuration_

> _The file `write_lock.sh` must be deployed to `/home/user` on your Docker container for these commands to work. Permissions must also be configured as described in the comment in the script._

| Command | Description |
| --- | --- |
| `$ro <relative path>` | <p>*Only available in playground channels*</p><p>Make a file in the secure/ directory read-only. Only you will be able to make it read-write again. This helps ensure an attacker cannot hijack files referenced in functions that you define in order to gain access to your secrets.</p><p>Outputs the md5sum of the file after it is locked. You should compare this with the md5sum of your local copy to ensure the file was not tampered with before you locked it.</p><p>Note that you will not be able to write to the file by any means. The file will still be readable by anyone.</p> |
| `$rw <relative path>` | <p>*Only available in playground channels*</p><p>Make a file writable again after using `$ro`.</p><p>This will release your control of the file. Anyone will have the ability to use `$ro` on it again.</p> |

The full-paranoia workflow to define a function that uses secrets and executes a file is as follows:

1. Create the file to be executed, e.g. `my_func.py` which references one or more secrets via environment variables (for Python, e.g. `os.environ['my_api_key']`)
2. Test the function works as expected by running it on your local command line. Define your API keys for testing like `export my_api_key=abcde4353435`. This will not be persisted after you close the terminal where you run the command.
3. Once the file is working, get its MD5 hash. On Linux: `md5sum my_func.py`
4. Create the secret by sending a private message to T9: `$secret set my_api_key abcde4353435`
5. Copy the file to `/home/user/secure` by some means such as DCC (assuming example configuration)
6. Run the readonly command in IRC: `$ro secure/my_func.py`. This will output the md5sum of the file after it is locked. Ensure this matches the md5sum you obtained in step 3. If it does not, someone has tampered with the file between when you copied it and when you ran the readonly command (or perhaps there was an error during copying).
7. Finally, define a trigger for the function in IRC: `T9: !myfunc <$exec> python3 my_func.py`

Its very important that defining the trigger is the final step.