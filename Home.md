# Welcome to the phpPGN wiki!

By following J'adoube Initiative's philosophy, this project aims to aggregate several functionalities and documentations related to PGN manipulation in one place. In addition to the following information, check out [[PGN Standard]] and [[Related Projects]].

### Importing phpPGN
In order to use phpPGN in your project, proceed with one of the following steps:
* Place the code into your project by git-pulling it; or
* Download the PHAR (not possible yet) file and include it into your project (see the available [samples](https://github.com/Jadoube-Initiative/phpPGN/tree/master/samples)).

### Building phpPGN.phar
Because the project is still in an alpha stage, a PHAR file is not available. However, it's still possible to create it. In order to do that, the ini `phar.readonly` directive must be set to **Off**; so, use `php --ini` to check
where is your cli's ini file (let's say `/etc/php5/cli/php.ini` for example), and edit it:
```
$ php --ini
$ sudo nano /etc/php5/cli/php.ini
```
Finally, go to phpPGN's build (say `/home/user/projects/phpPGN/build`) directory and run `createPhar.php`:
```
$ cd /home/user/projects/phpPGN/build
$ ./createPhar.php
```
### Getting help
phpPGN is part of J'adoube Initiative. Please contact us via: jadoube@googlegroups.com
