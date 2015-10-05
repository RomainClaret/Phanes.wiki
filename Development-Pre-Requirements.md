#Tools

## [Composer](https://getcomposer.org/doc/00-intro.md)
### Installation UNIX
- `curl -sS https://getcomposer.org/installer | php`
- `mv composer.phar /usr/local/bin/composer`
- You have to export it in your path to use it in a funky way in the terminal like
`#username composer [command]` instead of `#username php composer.phar [command]`
- Help for MacOS: ~/.bash_profile then source it

### Installation Windows
- Be okay with having a windows on your machine...
- Download and Install [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)
- In your command line do: `composer [command]`


## [Laravel](http://laravel.com/docs/5.1/installation)
### Universal install
- `composer global require "laravel/installer=~1.1"`
- To create a projet do: `laravel new someProjectName`
- You can also use the project creator with: `composer create-project laravel/laravel --prefer-dist`

## [Nitrous](http://nitrous.io)
