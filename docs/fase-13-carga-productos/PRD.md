# PRD — Carga Masiva de Productos

## Visión General

Permitir al usuario admin importar múltiples productos desde un archivo CSV, validando datos antes de persistir. El sistema muestra una previsualización con errores por fila y solo inserta las filas válidas (o ninguna si el usuario elige "todo o nada").

---

## Contexto

- **Producto actual**: CRUD unitario (`POST /product`) con campos: code, name, description, price, idProvider, idCategory, idPresentacion
- **Pain point**: Cargar 50+ productos uno por uno es lento y propenso a errores
- **Usuarios**: Admin del negocio (~10 personas)
- **Volumen esperado**: 50-500 productos por archivo

---

## Requerimientos Funcionales

### Backend

**Endpoint nuevo:**
- `POST /api/product/bulk` — recibe JSON array de productos

**Request body:**
```json
{
  "items": [
    {
      "code": "PROD-001",
      "name": "Filtro de aceite",
      "description": "Filtro para motor 1.6",
      "price": 15.50,
      "idProvider": "uuid-proveedor",
      "idCategory": "uuid-categoria",
      "idPresentacion": "uuid-presentacion"
    }
  ]
}
```

**Lógica de validación por item:**
1. Campos requeridos: code, name, price, idProvider, idCategory, idPresentacion
2. `code` no debe existir ya en la DB
3. `code` no debe estar duplicado dentro del mismo batch
4. `price` debe ser numérico y positivo
5. `idProvider` debe existir y estar activo
6. `idCategory` debe existir y estar activo
7. `idPresentacion` debe existir y estar activo

**Respuesta exitosa (201):**
```json
{
  "created": 45,
  "errors": [
    { "row": 3, "code": "PROD-003", "errors": ["El código ya existe en la base de datos"] },
    { "row": 7, "code": "PROD-007", "errors": ["Proveedor no encontrado", "Precio inválido"] }
  ]
}
```

**Estrategia de inserción:**
- Insertar SOLO las filas válidas dentro de una transacción
- Reportar filas con errores sin detener la operación
- Si TODAS las filas tienen errores → 400 con detalle

### Frontend

**Ubicación:** Botón "Importar CSV" en la página de productos (`/dashboard/productos`)

**Flujo del usuario:**
1. Click en "Importar CSV" → Abre modal
2. Sube archivo CSV (drag & drop o file picker)
3. El frontend parsea el CSV en el browser (papaparse)
4. Muestra tabla de previsualización con las filas parseadas
5. El usuario mapea columnas del CSV a campos del producto (si los headers no coinciden)
6. Click "Importar" → Envía JSON al backend
7. Muestra resultado: X creados, Y errores con detalle por fila
8. Cierra modal → Recarga lista de productos

**Plantilla CSV descargable:**
- Botón "Descargar plantilla" que genera un CSV vacío con headers correctos
- Headers: `code,name,description,price,providerCode,categoryName,presentacionName`
- Nota: El frontend traduce providerCode/categoryName/presentacionName a UUIDs antes de enviar

**Mapeo de nombres a IDs (frontend):**
- Antes de enviar, el frontend consulta los combos existentes (providers, categories, presentaciones)
- Traduce nombres/códigos legibles a UUIDs
- Si no encuentra match → marca la fila como error ANTES de enviar

**UI del modal:**
1. **Paso 1 — Upload**: Zona de drop + file picker, solo `.csv`
2. **Paso 2 — Preview**: Tabla con filas parseadas, errores resaltados en rojo, checkbox por fila para excluir
3. **Paso 3 — Resultado**: Resumen de creados vs errores

---

## Requerimientos No Funcionales

- **Límite de archivo**: 500 filas máximo (validar en frontend)
- **Encoding**: UTF-8
- **Separador**: Coma (`,`) por defecto
- **Performance**: La inserción de 500 productos debe completarse en <5 segundos

---

## Manejo del campo `publicId` (imágenes)

**Decisión**: El bulk import NO maneja imágenes. Todos los productos creados vía bulk tendrán `publicId: null`.

**Justificación**:
- Mezclar carga de datos + upload de binarios es un quilombo de UX y manejo de errores
- El entity ya soporta `publicId` nullable, no requiere cambios
- Permite separar limpiamente dos problemas distintos

**Flujo posterior planeado (feature separada, NO parte de este PRD)**:
1. El usuario sube manualmente las imágenes a Cloudinary, usando como `public_id` el **código del producto** (ej: la imagen del producto `PROD-001` se sube a Cloudinary con `public_id: "PROD-001"`)
2. Una feature futura de "Sincronización de imágenes" recorre productos con `publicId: null`, consulta Cloudinary por su `code`, y si encuentra match → actualiza el `publicId` del producto
3. Esto permite cargar el catálogo masivamente y completar imágenes en batch después, sin acoplar las dos operaciones

**Ayuda visual sugerida (no parte del bulk pero útil)**:
- Filtro "Productos sin imagen" en la lista de productos para ver fácilmente cuáles faltan después del import

---

## Fuera de Alcance

- Importación desde Excel (.xlsx)
- Bulk update (solo create)
- Upload de imágenes en bulk
- Sincronización Cloudinary ↔ productos (feature futura, ver sección anterior)
- Exportación de productos a CSV (feature separada)

---

## Dependencias

- **Backend**: Ninguna librería nueva (recibe JSON, no CSV)
- **Frontend**: `papaparse` para parsear CSV en el browser
