### Самый простой способ скомпилировать RayLib под windows.

Скачайте [w64devkit](https://github.com/skeeto/w64devkit/releases) а также сам [raylib](https://github.com/raysan5/raylib/archive/refs/heads/master.zip).

Запустите w64devkit.exe и переходите в папку raylib/scr командой CD.

Например если у вас расположение C:\raylib-master\src то команда перехода будет

`cd C:/raylib-master/src` 
_не забывайте менять слеш как Unix системах._

У меня нет студии и всяких win sdk - зануляю файл ресурсов

`echo> raylib.dll.rc.data &&
 echo> raylib.rc.data`

Создаем пару файлов для включения модулей raygui и physac

`echo "#define RAYGUI_IMPLEMENTATION" > raygui.c &&
 echo "#include <extras/raygui.h>" >> raygui.c`

`echo "#define PHYSAC_IMPLEMENTATION" > physac.c &&
 echo "#include <extras/physac.h>" >> physac.c`

Динамическая компиляция 

`make PLATFORM=PLATFORM_DESKTOP RAYLIB_LIBTYPE=SHARED RAYLIB_MODULE_RAYGUI=TRUE RAYLIB_MODULE_PHYSAC=TRUE`




  

 
