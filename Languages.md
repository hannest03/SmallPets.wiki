## How to change the language?
You can set the language you want in the config and then reload the languages on the server with /smallpets admin reload language.
```yml
language: en
```
## How to create a new language
To create a new language just simply copy a language file, rename it and then translate it to the language you want.
To do this go into `plugins/SmallPets/languages` and apply your changes there.
## Which languages are there?
To see all available languages go into `plugins/SmallPets/languages`. Every file in there is a language you can choose. The code you have to enter in the config is the filename of the language you want to use. For example for `en.yml` it would be `en`