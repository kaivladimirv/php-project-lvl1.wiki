1. Установите composer, так чтобы он был доступен [глобально](https://getcomposer.org/doc/00-intro.md#globally) по команде composer;
2. Что такое [Makefile](https://guides.hexlet.io/ru/makefile-as-task-runner/?roistat_visit=3375762&_gl=1*1da7w92*_ga*NzQwMzcyNTMxLjE2MzkwNTYwNjg.*_ga_PM3R85EKHN*MTY2MTIyOTk0My42MC4xLjE2NjEyMzE1MDEuNjAuMC4w) и как начать его использовать;
3. Что такое [Шебанг](https://goo.gl/p7IdS8)?   
4. Как работать с [bin](https://getcomposer.org/doc/articles/vendor-binaries.md) в Composer;
5. [Семантическое версионирование](https://semver.org/lang/ru/);
6. [CodeClimate](https://codeclimate.com/). Онлайн-сервис отслеживает качество кода (базовое) в автоматическом режиме;
7. PHP_CodeSniffer. Линтер. Программа, отвечающая за проверку кода на соответствие стандартам, называются линтерами. 
   * Добавьте в require-dev зависимость squizlabs/php_codesniffer
      ```
      composer require --dev squizlabs/php_codesniffer 
      ``` 
   * Добавить в Makefile команду lint, которая будет запускать линтер: 
      ```
      lint: 
          composer exec --verbose phpcs -- --standard=PSR12 src bin
      ``` 
8. [Double Dash (--)](https://unix.stackexchange.com/questions/11376/what-does-double-dash-mean-also-known-as-bare-double-dash);
9. [Скрипты, модули и библиотеки](https://ru.hexlet.io/blog/posts/skripty-moduli-i-biblioteki);
10. [Don’t repeat yourself](https://ru.wikipedia.org/wiki/Don%E2%80%99t_repeat_yourself);
11. [YAGNI](https://ru.wikipedia.org/wiki/YAGNI);
11. [KISS](https://ru.wikipedia.org/wiki/KISS_(%D0%BF%D1%80%D0%B8%D0%BD%D1%86%D0%B8%D0%BF));
12. [Магические числа](https://ru.wikipedia.org/wiki/%D0%9C%D0%B0%D0%B3%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5_%D1%87%D0%B8%D1%81%D0%BB%D0%BE_(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)#%D0%9F%D0%BB%D0%BE%D1%85%D0%B0%D1%8F_%D0%BF%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%BA%D0%B0_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F);
13. [Что такое аскинема?](https://asciinema.org/);
14. [Принцип открытости закрытости](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%B8%D0%BD%D1%86%D0%B8%D0%BF_%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%BE%D1%81%D1%82%D0%B8/%D0%B7%D0%B0%D0%BA%D1%80%D1%8B%D1%82%D0%BE%D1%81%D1%82%D0%B8);
15. [Интерфейс](https://ru.wikipedia.org/wiki/API);
16. [Побочные эффекты](https://ru.wikipedia.org/wiki/%D0%9F%D0%BE%D0%B1%D0%BE%D1%87%D0%BD%D1%8B%D0%B9_%D1%8D%D1%84%D1%84%D0%B5%D0%BA%D1%82_(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5));
17. [Именование в программировании](https://ru.hexlet.io/blog/posts/naming-in-programming);
18. [Ошибки именования в программировании](https://ru.hexlet.io/blog/posts/naming-errors-1);
19. [Нисходящее и восходящее проектирование](https://ru.hexlet.io/blog/posts/sovershennyy-kod-nishodyaschee-i-voshodyaschee-proektirovanie);
20. [Предикаты](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D0%B8%D0%BA%D0%B0%D1%82) (https://ru.code-basics.com/languages/javascript/lessons/predicates);
21. [Нормализация данных](https://ru.hexlet.io/blog/posts/sovershennyy-kod-normalizatsiya-dannyh);
22. [Как писать README.md](https://bulldogjob.com/readme/how-to-write-a-good-readme-for-your-github-project);
23. [Пример README.md #1](https://github.com/elsewhencode/project-guidelines/blob/master/README.sample.md);
24. [Пример README.md #2](https://gist.github.com/glnds/c4e96429b5f138ced8fbe05e37a22807);