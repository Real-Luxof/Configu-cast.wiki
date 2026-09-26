As of v1.1.1, Configu-cast adds new Advancement triggers!
## `pattern_casted`
### `pattern_id` (REQUIRED)
Ensures that this trigger only activates when this specific pattern is used!

## `pattern_casted_with_funny_meth_interpreter`
### `pattern_id` (OPTIONAL)
May be left blank, or not given at all! Ensures that this trigger only proceeds to the equation when this specific pattern is used!
### `funny_meth` (REQUIRED)
Specifies an equation that must return anything other than `0` for the trigger to succeed.  
A few notable modifications to the equation parser:  
- `originalAmount` still exists. If the cost was modified via a `configucast.json` it will be equal to the modified cost (or 0 if that modification had an error).
- `executedPattern` is a new String variable, equal to the pattern ID that this equation triggered on.
