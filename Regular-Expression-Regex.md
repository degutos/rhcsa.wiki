### Regex is Text tool and not for file

- Regex is used to search pattern in a text. Not used for file name (globing)

### Good Website Tool for Regular expression

`https://www.debuggex.com/`


### Main use

```
$  - matches end of the line
^  - matches begining of the line
* - 0 or more times
? - 0 or 1 (? means optional, example -? means could be a dash or nothing) 
+ - 1 or more
{n} - exactly n times
{n,} - n or more 
{n,n} - between n and n 
. - any except new line
[abc] - a,b or c
[a-z] - a,b....z
[^abc] - anything except abc
\d - digit
\s - space
\w - word character
\n - new line
\t - tab
```

### Example

#### Telephone number

123-456-7890

[0-9]{3}-[0-9]{3}-[0-9]{4}
or
\d{3}-\d{3}-\3{4}



#### Email

bob.smith@example.org


[a-zA-Z0-9._]+@[a-zA-Z0-9]+\.[a-zA-Z]{2,3}
or
[\w\d._]+@[\w\d]\.[\w\d]+{2,3}



