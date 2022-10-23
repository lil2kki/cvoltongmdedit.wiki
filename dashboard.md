# how to add new translation on dashboard?

translations are located at dashboard/incl/lang<br>
![image](https://user-images.githubusercontent.com/90561697/197395068-0944b84d-e16a-4b20-a72f-9d421b68aacd.png)

* Copy original/main lang (EN) and raname it
* locale"LANGCODE".php
* translate the values in it

## It works as follows:
1. scan lang foolder
2. cuts out ".php" and "locale" from file names<br>
 result is $Lang
4. create link  "$Lang" to lang/switchLang.php?lang='.$Lang.'<br>
`<a class="dropdown-item" href="lang/switchLang.php?lang='.$Lang.'">'.$Lang.'</a>`
5. print list <br>
![image](https://user-images.githubusercontent.com/90561697/197396349-5f00511b-6b4a-4c96-8ac6-e2013ea0e40d.png)

