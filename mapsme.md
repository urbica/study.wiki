## Ссылки к мастер-классу 21 ноября

Спецификация MapCSS: http://wiki.openstreetmap.org/wiki/MapCSS/0.2

Шаблон стиля (почти пустой): https://dl.dropboxusercontent.com/u/26463539/template.zip  
Текущая версия стиля для примера: https://dl.dropboxusercontent.com/u/26463539/clear.zip  

Настройка стилей может быть двумя способами: 

1. MAPS.ME.Designer
https://github.com/mapsme/omim/tree/map-style-editor-new — можно собрать самостоятельно  
https://www.dropbox.com/s/7daoct8x3w2efs8/MAPS.ME.Designer.1.8.6.dmg — бинарник для OSX  

2. Запуск скрипта: https://github.com/mapsme/kothic  
`python src/libkomwm.py -s ~/kothic-master/clear/style-clear/style.mapcss -o ~/kothic-master/clear/style-clear/out/drules_proto`

Чтобы запустить скрипт нужно: Google Protobuf  
https://pypi.python.org/packages/2.7/p/protobuf/protobuf-2.6.1-py2.7.egg#md5=0702abd72d4e0111672fed21726e79fe

И два файла в папке со стилями: 
mapcss-dynamic.txt  
mapcss-mapping.csv  

Взять их можно отсюда: https://github.com/mapsme/omim/blob/map-style-editor-new/data/  

Генератор символов:  
https://github.com/mapsme/omim/blob/master/tools/unix/generate_symbols.sh  

Все-все все типы объектов:  
https://github.com/mapsme/omim/blob/map-style-editor-new/data/mapcss-mapping.csv  

Стили в мастере:  
https://github.com/mapsme/omim/tree/master/data/styles/clear  


###Отладка на устройстве

Версии MAPS.ME:  
Android: http://maps.me/debug  
iOS: работает на версии из AppStore 

Как заливать стили:
Android: через Android File Manager копируем всё содержимое папки `/out` в папку `/MapsWithMe` на устройстве.  

iOS: через iTunes заливаем в файлы drules_proto.bin + drules_proto.txt + папку /xhdpi 

