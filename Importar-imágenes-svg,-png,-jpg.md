1. Click derecho en la imagen y `save image as`.
    
    <img width="399" alt="Screenshot 2023-08-03 at 5 52 21 PM" src="https://github.com/enriqueacosta/IllustrativeMath-GrupoLEMA/assets/6795758/d18a6218-ec7d-4a4b-bc96-3ce6e93a6ab3">


1. Se guarda en cualquier carpeta en su propio computador.

3. Cómo se sube al la nube (en un vscode codespace):
   *   se va a la carpeta que debe ser en el codespace. Dependiendo del formato, son carpetas distintas: 

       | Formato imagen | se sube a la carpeta  |
       | ------------- | ------------- |
       | .svg  | source/assets/svg-source  |
       | .png  | source/assets/png-source  |
       | .jpg  | source/assets/jpg-source  |

   *  click derecho en la carpeta y `upload`:

        <img width="419" alt="Screenshot 2023-08-03 at 6 08 43 PM" src="https://github.com/enriqueacosta/IllustrativeMath-GrupoLEMA/assets/6795758/94049dd2-ebaa-495c-961e-b9b25e117dfd">

   * Se selecciona el archivo que se quiere subir.


3. Se incluye la imágen en el código fuente `.ptx`. OJO: en el `source` no se incluye la extensión (.svg, .png, o .jpg).
    ```xml
    <image source="path (no extension)" width="% del ancho del párrafo en el que está la imagen">
        <shortdescription>(alt-text for accessibility)</shortdescription>
    </image>
    ```
   Si es una imagen de `svg_source`, nos se incluye el width:
   
   ejemplo: para la imagen `.svg` con nombre `tikz-file-147472.svg`, el código es:
    ```xml
    <image source="svg-source/tikz-file-147472">
       <shortdescription>30 objetos en grupos de 5</shortdescription>
    </image>
    ```

4. Si las imagenes son de `png-source` o `jpg-source`, hay que agregar el `width="_____%"` y hay que ajustar el porcentaje revisando la página web generada (build).