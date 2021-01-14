In poso, you can store numbers, booleans, strings, lists, records, and some other stuff.
### Numbers
Numbers are, well, numbers. For example:
```ruby
12
14
10928371232
10_000_000

19.3
19283.1887828
12.000001
```

## Booleans
They represent a truth value: `true` or `false`.

## Strings
Strings represent text. They are written in quotes:
```ruby
"Hello!"
"How are you?  I'm ok."
```
But what if you want quotes in your text?
You can us escape sequences. These are written
using a backslash (`\`) and a character after it.
For example:
```ruby
"He said: \"Hello!\"" # -> He said: "Hello!"
"First line\nSecond line" # -> First line
                          #    Second line
"this is a\ttab" # -> this is a    tab
```

### Lists:
Lists store multiple values (themselves included) in a sequence:
```
[["Hello, World!", 69.420, [[false, "Another one?!", 90]], "hmm"]]
```

### Records
Records are similar to lists but store data that is
accessible with keys:
```ruby
["Hello" = "bye", :x = 12, 0 = 3]
```
Actually, lists are just records with numbers as keys.
So `[[a, b, c]]` is just `[0 = a, 1 = b, 2 = c]`

### Keywords
Keywords are "special" strings. Only one keyword with the
same name can exit in a particular scope. Keywords are
denoted with a colon and a name:
```ruby
:my_keyword
:age
:a+b
```

