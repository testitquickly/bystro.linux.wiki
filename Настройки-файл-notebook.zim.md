Это основной файл в каждом блокноте в Zim. Его содержимое по-умолчанию:

    `[Notebook]`
    `version=0.4`
    `name=Быстрая настройка Linux (bystro.linux)`
    `interwiki=`
    `home=Home`
    `icon=./icon/project_icon.jpg`
    `document_root=`
    `short_links=False`
    `shared=True`
    `endofline=unix`
    `disable_trash=False`
    `default_file_format=zim-wiki`
    `default_file_extension=.txt`
    `notebook_layout=files`

Сам файл 'notebook.zim' можно переименовать по своему усмотрению, например, в 'main.zim'.

Осторожно с параметром 'document_root='. Если в нём прописать путь к каталогу с файлом .zim, а потом этот каталог куда-то перенести или переименовать, то содержимое блокнота откроется **только для чтения**. Надо будет обнулить переменную 'document_root=' или же отредактировать её содержимое.

Параметр 'icon' задаёт иконку каждого блокнота по-отдельности. Удобно, когда их много.

Википедийная настройка 'Automatically turn ”CamelCase” words into links' меня раздражает и отключена в настройках Zim. В здешних файлах она может использоваться разве что случайно.