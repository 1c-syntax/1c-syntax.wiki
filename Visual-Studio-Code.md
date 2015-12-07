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
