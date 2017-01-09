# Modo "Debug"
## > index
___Parámetros:___ dbg (Ej: [http://wiki-adictos.subadictos.net/subenhancer/test/?dbg](http://wiki-adictos.subadictos.net/subenhancer/test/?dbg))

___Funcionamiento:___ Ingreso a la URL con el parámetro "dbg" e ingreso un archivo de subtítulo para optimizar (ya sea por archivo o URL).	En vez de hacer la optimización a través de AJAX se dirige a enhance.php y muestra el resultado en pantalla (así como cualquier otra variable que se haya agregado para mostrarse en pantalla durante el proceso).

## > ocr
___Parámetros:___
* dbg&filename= (Ej: [http://wiki-adictos.subadictos.net/subenhancer/test/ocr.php?dbg&filename=ocr_debug](http://wiki-adictos.subadictos.net/subenhancer/test/ocr.php?dbg&filename=ocr_debug))
* dbg&string= (Ej: [http://wiki-adictos.subadictos.net/subenhancer/test/ocr.php?dbg&string=Vale, habeis optimizado una linea por debug, ¿verdad?](http://wiki-adictos.subadictos.net/subenhancer/test/ocr.php?dbg&string=Vale,%20habeis%20optimizado%20una%20linea%20por%20debug,%20%C2%BFverdad?))

___Funcionamiento:___ Muestra la frase analizada, el resultado, y el array retornado (con resaltado de cambios) por la función de OCR. Tiene dos modos de uso:

  1. Por archivo: Busca un archivo con extensión "srt" en la carpeta "srt/original". No es necesario que tenga el formato de subtítulo srt con líneas de secuencia y de tiempo´, puede ser una lista de sentencias (analiza línea por línea).

  2. Por línea: Permite ver la respuesta del OCR ante una línea específica.