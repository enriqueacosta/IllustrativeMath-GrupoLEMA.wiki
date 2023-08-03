1. Click derecho en la imagen y `save image as`.
    
    <img width="399" alt="Screenshot 2023-08-03 at 5 52 21 PM" src="https://github.com/enriqueacosta/IllustrativeMath-GrupoLEMA/assets/6795758/d18a6218-ec7d-4a4b-bc96-3ce6e93a6ab3">


2. Dependiendo del formato, se guarda en carpetas distintas: 

    | Formato imagen | se guarda en la carpeta  |
    | ------------- | ------------- |
    | .svg  | assets/svg-source  |
    | .png  | assets/png-source  |
    | .jpg  | assets/jpg-source  |

3. Cómo se guarda (en un vscode codespace):
   *   se va a la carpeta que debe ser, click derecho y `upload`:

        <img width="419" alt="Screenshot 2023-08-03 at 6 08 43 PM" src="https://github.com/enriqueacosta/IllustrativeMath-GrupoLEMA/assets/6795758/94049dd2-ebaa-495c-961e-b9b25e117dfd">

   * Se selecciona el archivo que se quiere subir.


3. Se incluye la imágen en el código fuente `.ptx`. OJO: en el `source` no se incluye la extensión (.svg, .png, o .jpg).
    ```xml
    <image source="path (no extension)" width="%">
    <description>(for accessibility)</description>
    </image>
    ```
    ejemplo: para la imagen `.svg` con nombre `tikz-file-147472.svg`, el código es:
    ```xml
    <image source="svg-source/tikz-file-147472" width="50%">
       <description>30 objetos en grupos de 5</description>
    </image>
    ```

4. El porcentaje en `width="_____%"` hay que ajustarlo revisando la página web generada (build).