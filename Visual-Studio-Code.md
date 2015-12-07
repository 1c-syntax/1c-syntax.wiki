Текст с подсветкой синтаксиса выглядит примерно так:

![image](https://cloud.githubusercontent.com/assets/12156293/11623913/25cecf54-9ce1-11e5-9c99-697cc6416373.png)

Для получения такого эффекта, достаточно скопировать файлы из репозитория в свой каталог **%userprofile%\.vscode\extensions\1c-bsl**. т.е. структура каталога должна быть такая:

    Структура папок
    Серийный номер тома: 0000000
    C:..1C-bsl
    │   package.json
    │
    └───syntaxes
        bsl.tmLanguage



***

Кроме подсветки синтаксиса, репозиторий содержит файл описания задач - `tasks.json` для запуска редактируемого скрипта на `onescript.exe`.  
Файл `tasks.json` должен лежать в каталоге `.vscode` текущего проекта.

Для ускорения установки задач, можно в процессе редактирования `*.os` скрипта нажать комбинацию `Ctrl-Shift-B`, появится сообщение: `No task runner configured`
![image](https://cloud.githubusercontent.com/assets/12156293/11625166/c9901320-9ce9-11e5-89cb-d1c4a888b902.png)
выбрать команду `Configure Task Runner` и появившийся текст заменить содержимым файла [tasks.json](https://raw.githubusercontent.com/xDrivenDevelopment/1c-syntax/master/VSCode/%5BPROJECT_DIR%5D/.vscode/tasks.json)

В результате в списке задач появится две задачи `ONESCRIPT: compile` и `ONESCRIPT: run`. Вызвать их можно комбинацией `F1` `Tasks: run task` или назначить комбинацию клавиш командой `File` -> `Preferences` -> `Keyboard Shortcuts` на команду `workbench.action.tasks.runTask`.

Кстати, выражение `"isBuildCommand"`: true в задаче `OSCRIPT: compile` обозначает, что ее можно запустить комбинацией Ctrl-Shift-B


Теперь, комбинация `Ctrl-Shift-B` будет выполнять задачу `ONESCRIPT: run`

Запустить задачу можно и через командную панель. Наберите на клавиатуре `F1`, `task` выберите команду `Tasks: Run Task` и выберите задачу из списка `ONESCRIPT: run`

![image](https://cloud.githubusercontent.com/assets/12156293/11625738/45f13030-9cee-11e5-9fe6-953d25c219c3.png)

![image](https://cloud.githubusercontent.com/assets/12156293/11625763/78e3197c-9cee-11e5-801e-5b2be77fd2c5.png)
