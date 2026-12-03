# Restaurante — instalador y actualizaciones

Este repositorio contiene **solo** los instaladores de Windows de la app de escritorio del restaurante
y el archivo `latest.json` que la app consulta para actualizarse. No contiene código fuente ni datos.

## Instalar

1. Abre la [última versión](https://github.com/vrlls/restaurante-app-releases/releases/latest) y descarga
   `Restaurante-Setup-X.Y.Z.exe`.
2. Ábrelo. Si Windows muestra **"Windows protegió tu PC"**, pulsa **Más información → Ejecutar de todas formas**.
   Esto pasa porque el instalador no tiene un certificado comercial de Microsoft; solo ocurre la primera vez.
3. La app queda en el menú Inicio como **Restaurante**. Los datos se guardan en `%USERPROFILE%\RestauranteDatos`.

## Actualizaciones

La app revisa este repositorio al abrir y en **Configuración → Actualizaciones**. Antes de instalar:

- verifica la **firma digital** del instalador con la llave pública que lleva dentro: si el archivo fue
  modificado o firmado por otra persona, lo rechaza;
- guarda una copia de seguridad de los datos en `RestauranteDatos\archivo\`.

Cada versión incluye el archivo `.sha256` por si quieres comprobar la descarga a mano:

```powershell
Get-FileHash .\Restaurante-Setup-X.Y.Z.exe -Algorithm SHA256
```
