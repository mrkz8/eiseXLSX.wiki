Welcome to the eiseXLSX wiki!

Celda Vacia:
Cuando estas trabajando con datos en celdas que no tengan informacion se alteraba los indices del array 

`$eise->getDataByRange("$columnaInicio$i:$columnaFin$i");`


Line 170:

        #Se modifica para que cuando la celda este vacia devuelva null como string
        #Inicialmente -> $retVal = null;
        #Nuevo : $retVal = 'null';