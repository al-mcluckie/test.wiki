#gram_grep

gram_grep is a search tool that goes far beyond the capabilities of grep. Searches can span multiple lines and may be chained together in a variety of ways and can even utilise bison style grammars.

Maybe you want a search to ignore comments, or search only within strings. Maybe you have code that has SQL within strings and that SQL itself contains strings that you want to search in. The posibilities are endless and there is no limit to the sequence of sub-searches.

For example here is how you would search for _memory_file_ outside of C and C++ style comments:

    gram_grep -vE "[/][/].*|[/][*].{+}[\r\n]*?[*][/]" -E memory_file main.cpp

It quickly gets tedious trying to correctly escape characters in a command shell, so we switch to a configuration file to also exclude strings:

    gram_grep -f nosc.g main.cpp

The config file _nosc.g_ looks like this:
```
%%
%%
%%
'([^'\\]|\\.)*'                   skip()
["]([^"\\]|\\.)*["]               skip()
R["][(](?s:.)*?[)]["]             skip()
[/][/].*|[/][*].{+}[\r\n]*?[*][/] skip()
memory_file                       1
%%
```
Note how characters are also skipped just in case there is a character containing a double quote! Also note how we have moved our search for _memory_file_ directly into the config file as this part of the config lists regexes that are passed to a lexer generator. This means that we specify the things we want to match (use _1_ for the id in this case) or explicitly skip (use _skip()_ in this case) all within the same section. This mode alone has already given us far more searching power than with traditional techniques.

If we wanted to only search in strings or comments, we would use _1_ instead of _skip()_ for those regexes and omit the _memory_file_ line altogether. We would then pass _memory_file_ with _-E_ or _-P_ as a command line parameter.

