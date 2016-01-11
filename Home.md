# Welcome to the phpPGN wiki!

### Importing phpPGN
In order to use phpPGN in your project, proceed with one of the following steps:
* Place the code into your project.
* Download the PHAR file and include it into your project (see the available [samples](https://github.com/Jadoube-Initiative/phpPGN/tree/master/samples)).

### Building phpPGN.phar
In order to build it, first the ini `phar.readonly` directive must be set to **Off**. Use `php --ini` to check
where is your cli's ini file (let's say `/etc/php5/cli/php.ini` for example), and edit it:
```
$ php --ini
$ sudo nano /etc/php5/cli/php.ini
```
Than go to build directory and run `createPhar.php`:
```
$ cd /home/user/projects/phpPGN/build
$ ./createPhar.php
```
### Getting help
phpPGN is part of J'adoube Initiative which is a relatively new project and it does not have a well-estabilished documentation yet. Please contact us via:
* jadoube@googlegroups.com
