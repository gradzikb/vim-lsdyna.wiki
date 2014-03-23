Keyword library let you in easy way add a new Ls-Dyna keyword into your model.

Documentation: `:help lsdyna-keywordLibrary`

***

###Insert a new keyword

Start typing keyword name and use `Ctrl-Tab` to get list of available keywords.

Keyword name is not case sensitive, asterisk sign (*) is not mandatory.

![vimLsDynaKeyLib](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaKeyLib.gif)

***

###Keyword templates

Keyword library is not limited only to one standard keyword.

You can setup a template keyword, it can be:
- keyword with initial defined parameters
- group of keywords (default master deck with *CONTROL_, *DATABASE_)
- the same keyword for different system units (gravity)
- simple material database with frequently used material definitions

![vimLsDynaKeyLibTemplate](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaKeyLibTemplate.gif)

***

###Extending the library

Keyword library does not have all Ls-Dyna keywords but adding a new keyword is very easy and no script modification is required.

The library is just "keywords" folder with all files inside. Each file is a keyword or template. The name of the files are the names you can see in completion list when you use `Ctrl-Tab`. When you want to add a new keyword just create a new file with keyword definition inside and use keyword name as file name. Do not use any extension and use only lowercase letters.

![vimLsDynaKeyLibAdd](https://raw.github.com/wiki/gradzikb/vim-lsdyna/screenshots/vimLsDynaKeyLibAdd.gif)
