# PRD — Carga Masiva de Imágenes de Productos

## Visión General

Permitir al admin subir múltiples imágenes de productos en una sola operación, asociando automáticamente cada imagen al producto correspondiente mediante el nombre del archivo (que debe coincidir con el `code` del producto).

---

## Contexto

- **Producto actual**: Las imágenes se cargan una por una, editando cada producto en el formulario de edición
- **Pain point**: Después de un bulk import de 50-500 productos, agregar las imágenes una por una es inmanejable
- **Estado del entity**: `publicId` en `Product` es nullable y soporta una imagen por producto
- **Cloudinary**: Ya está integrado en el backend, solo el backend tiene credenciales (los usuarios finales no necesitan cuenta en Cloudinary)

---

## Flujo del Usuario

### Preparación local
1. El usuario tiene una carpeta con las imágenes de los productos
2. **Renombra los archivos localmente** para que el nombre coincida con el código del producto:
   - `PROD-001.jpg`
   - `PROD-002.png`
   - `PROD-003.webp`
3. La extensión es libre (jpg/jpeg/png/webp), el sistema la respeta

### Carga en el sistema
1. Admin entra a `/dashboard/productos`
2. Click en botón **"Subir imágenes en bulk"** (junto a "Nuevo producto" e "Importar CSV")
3. Se abre modal con drag & drop
4. Arrastra TODOS los archivos a la vez (o usa file picker múltiple)
5. **Paso de previsualización**: el sistema muestra una tabla con cada archivo:
   - Nombre del archivo
   - Code detectado (filename sin extensión)
   - Estado: ✓ producto encontrado / ⚠ ya tiene imagen / ✗ producto no existe
   - Checkbox para excluir filas individualmente
6. Opción visible: ☐ "Reemplazar imágenes existentes" (default OFF)
7. Click "Subir N imágenes" → barra de progreso "Subiendo X de Y..."
8. Resultado final:
   ```
   ✓ 45 imágenes subidas
   ⚠ 3 productos ya tenían imagen (omitidos)
   ✗ 2 archivos sin producto: PROD-999.jpg, PROD-XXX.png
   
   [Cerrar]
   ```
9. Cierra modal → recarga lista de productos

---

## Requerimientos Funcionales

### Backend

**Endpoint nuevo:**
- `POST /api/product/upload-image-by-code`
- Auth: admin only
- Body: `multipart/form-data`
  - `file`: el archivo de imagen
  - `code`: el código del producto (string)
  - `replace`: boolean (default false) — si reemplazar imagen existente

**Lógica:**
1. Validar archivo: tipo (image/*), tamaño (max 10MB)
2. Buscar producto por `code` (debe estar activo)
3. Si no existe → 404 con mensaje claro: "Producto con código X no encontrado"
4. Si existe y ya tiene `publicId`:
   - Si `replace=false` → 409 Conflict: "El producto ya tiene imagen"
   - Si `replace=true` → eliminar imagen anterior de Cloudinary, luego continuar
5. Subir imagen a Cloudinary usando el `code` como `public_id`
   - Si hay `CLOUDINARY_PRODUCTS_FOLDER` configurado → usar `${folder}/${code}`
6. Actualizar `product.publicId` en la DB
7. Retornar: `{ success: true, code, publicId }`

**Por qué un endpoint por archivo y no un batch:**
- Cada upload es independiente (no requiere transacción cross-files)
- El frontend puede paralelizar (concurrencia controlada)
- Errores granulares por archivo
- Progreso real en el frontend (X de Y subidas)
- Backend más simple

### Frontend

**Botón en página de productos:**
- Posición: junto a "Importar CSV" y "Nuevo producto"
- Label: "Subir imágenes"
- Icono: image / upload-cloud

**Modal con 3 pasos:**

**Paso 1 — Selección de archivos:**
- Zona drag & drop grande, acepta múltiples archivos
- Tipos aceptados: .jpg, .jpeg, .png, .webp
- Botón alternativo "Seleccionar archivos" con file picker múltiple
- Texto explicativo: "Los archivos deben llamarse igual que el código del producto. Ejemplo: PROD-001.jpg"

**Paso 2 — Validación y previsualización:**
- Tabla con columnas: archivo, code detectado, producto, estado, acción
- Estados visuales:
  - ✓ Verde: producto encontrado, sin imagen previa → listo para subir
  - ⚠ Amarillo: producto encontrado, ya tiene imagen → requiere checkbox "Reemplazar"
  - ✗ Rojo: producto no encontrado → no se puede subir, fila excluida automáticamente
- Footer: contador "X listos para subir, Y advertencias, Z errores"
- Checkbox global: ☐ "Reemplazar imágenes existentes"
- Botón "Volver" | Botón "Subir N imágenes"

**Paso 3 — Progreso y resultado:**
- Barra de progreso global: "Subiendo X de Y..."
- Lista en tiempo real con estado por archivo (✓ subido / ⏳ subiendo / ✗ error)
- Al terminar: resumen final con counts
- Botón "Cerrar" → recarga la lista de productos

---

## Requerimientos No Funcionales

- **Tipos aceptados**: jpg, jpeg, png, webp
- **Tamaño máximo por archivo**: 10 MB (validación frontend + backend)
- **Cantidad máxima por batch**: 200 archivos (validación en frontend)
- **Concurrencia frontend**: 5 uploads en paralelo máximo (no saturar el backend ni Cloudinary)
- **Performance esperado**: 200 imágenes en ~2 minutos (depende del tamaño y la red)
- **Encoding de nombres**: UTF-8, sin caracteres especiales (Cloudinary public_id solo permite alphanumeric, `-`, `_`, `.`)

---

## Validación del nombre del archivo (= code del producto)

El nombre del archivo (sin extensión) debe respetar las reglas de Cloudinary `public_id`:
- Letras a-z, A-Z
- Números 0-9
- Guiones (`-`)
- Guiones bajos (`_`)
- Punto (`.`)

**Validación frontend (preview)**:
- Si el nombre tiene caracteres inválidos → marcarlo como error con mensaje "Nombre de archivo inválido: contiene caracteres no permitidos"
- Si el nombre tiene espacios → ofrecer normalización automática (reemplazar por `-`)

---

## Manejo de "ya tiene imagen"

Tres opciones de comportamiento al subir una imagen para un producto que ya tiene una:

| Opción | Comportamiento | UX |
|--------|---------------|-----|
| **Skip por defecto (elegida)** | No se sube, se reporta como skipped | Conservador, no destruye nada sin confirmación |
| Replace por defecto | Se elimina la anterior y se sube la nueva | Destructivo |
| Preguntar por cada uno | Modal por cada conflicto | Insufrible para 50 archivos |

**Decisión**: Skip por defecto, con un checkbox global "Reemplazar imágenes existentes" que el usuario puede activar antes de subir si esa es su intención.

---

## Fuera de Alcance

- **Múltiples imágenes por producto**: El entity solo soporta `publicId` único. Para galerías habría que cambiar el modelo.
- **Edición/recorte de imágenes en el sistema**: Las imágenes se suben tal cual están
- **Optimización automática**: Cloudinary ya optimiza por defecto, no hacemos nada extra
- **Auto-matcheo por nombre similar**: Si el archivo se llama `producto-001.jpg` y el code es `PROD-001`, NO intentamos adivinar. Match exacto siempre.
- **Bulk update de productos** (cambiar otros campos en bulk): Es otra feature
- **ZIP con archivos**: El usuario debe descomprimirlo localmente antes

---

## Criterios de Aceptación

1. ✅ Admin puede arrastrar 100 imágenes de una vez al modal
2. ✅ El sistema valida cada archivo y muestra qué productos existen y cuáles no antes de subir
3. ✅ El sistema NO sube imágenes de archivos cuyo nombre no matchea con un producto existente
4. ✅ Por defecto, productos que ya tienen imagen son saltados (no se sobrescriben)
5. ✅ El admin puede activar "reemplazar existentes" si quiere actualizar imágenes ya cargadas
6. ✅ La barra de progreso muestra cuántas imágenes se subieron y cuántas faltan
7. ✅ El resumen final indica claramente: subidas, omitidas (con razón), errores (con razón)
8. ✅ Si un upload individual falla, no afecta el resto de los uploads
9. ✅ Cerrar el modal recarga la lista de productos para ver las imágenes nuevas
