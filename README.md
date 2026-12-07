# TFG

## Dependecias y requisistos

- Versión de godot 4.7.2  [https://godotengine.org/download/archive/4.7.2-stable/]
- En caso de usar Linux debes intalar joycond [https://github.com/DanielOgorchock/joycond] para que el sistema operativo reconazca correctamente los joycons. 

- Para hacer que los joycons se lean por separado ejecutar godot desde terminal de la siguiente manera

    - WINDOWS

        set SDL_JOYSTICK_HIDAPI_COMBINE_JOY_CONS=0 "C:\ruta\a\tu\Godot_v4.7.exe"

    -LINUX

        export SDL_JOYSTICK_HIDAPI_COMBINE_JOY_CONS=0 ./ruta/a/tu/Godot_v4.7
        
