# Guía de Entrega — Proyecto «Riwi Asistencia» (`turing-Andres-Rojas`)

Archivos generados en esta carpeta:
- [`Riwi_Asistencia_BD_turing-Andres-Rojas.xlsx`](./Riwi_Asistencia_BD_turing-Andres-Rojas.xlsx) — Libro completo con 7 hojas (`Coders`, `Clanes`, `Sesiones`, `Asistencias`, `Catalogos`, `KPIs`, `Documentacion`), 360 registros fijos, validaciones, formato condicional, gráficos y diccionario de datos.
- `csv_respaldo/` — Copias CSV (`Coders.csv`, `Sesiones.csv`, `Asistencias.csv`) delimitadas por `;` (UTF-8 con BOM) listas para la práctica de Excel/Power Query (Semana 3) y Power BI (Semana 4).

> **Recordatorio:** En Moodle solo se entregan **2 productos** (Entregable 1 y Entregable 2). Excel y Power BI son solo práctica.

---

## Entregable 1 — Base de datos en Google Sheets
**Moodle:** `https://moodle.riwi.io/mod/assign/view.php?id=7914`

### Pasos para subir y dejarlo listo
1. Sube `Riwi_Asistencia_BD_turing-Andres-Rojas.xlsx` a tu Google Drive.
2. Ábrelo con **Google Sheets** y ve a **Archivo › Guardar como hoja de cálculo de Google** (nómbrala `Riwi_Asistencia_BD_turing-Andres-Rojas`).
3. Ve a **Archivo › Configuración** y confirma que la configuración regional sea **Colombia** (Google Sheets traduce automáticamente las fórmulas en inglés a español con `;`).
4. Verifica en la hoja **`KPIs`** que los valores coincidan con estos resultados (0 errores):
   - `% Asistencia`: **81,1 %** (`292 / 360`)
   - `% Puntualidad`: **60,6 %** (`218 / 360`)
   - `Promedio Minutos Tarde`: **20,6 min** (`74` tardanzas, `1.528` min acumulados)
   - `Total Ausencias`: **46**
   - **KPI Propio 1 (`Tasa de Excusa`)**: **6,1 %** (`22 / 360`)
   - **KPI Propio 2 (`Coders en Seguimiento`)**: **4** (`C008` con 6, `C006` con 4, `C018` con 3, `C022` con 3)
5. Protege la hoja **`Catalogos`**: clic derecho en la pestaña **`Catalogos`** › **Proteger hoja**.
6. **Crea y vincula el Google Form «Registro de asistencia»** (requisito obligatorio):
   - En Google Sheets, ve a **Herramientas › Crear un formulario nuevo**.
   - Agrega las preguntas: `Fecha` (fecha), `SesionID` (lista: `S001`–`S012`), `CoderID` (lista: `C001`–`C030`), `Estado` (opción múltiple: `Presente`, `Tarde`, `Ausente`, `Excusa`), `HoraLlegada` (hora, opcional), `MinutosTarde` (número, opcional), `Justificacion` (respuesta corta, opcional).
   - Registra **5 respuestas de prueba** (las respuestas llegan a la pestaña vinculada `Respuestas de formulario 1` sin romper tus 360 registros base).
7. Comparte el archivo con tu TL: **Compartir › Cualquier persona con el enlace › Lector** (o agrega el correo del TL como Lector).
8. Pega el enlace en Moodle en el **Entregable 1 (`id=7914`)**.

---

## Entregable 2 — Dashboard en Looker Studio
**Moodle:** `https://moodle.riwi.io/mod/assign/view.php?id=7915`

### 1. Conectar datos
1. Entra a [Looker Studio](https://lookerstudio.google.com/) › **Crear › Informe**.
2. Elige el conector **Hojas de cálculo de Google** y selecciona `Riwi_Asistencia_BD_turing-Andres-Rojas`:
   - Conecta primero la hoja **`Asistencias`**.
   - Luego agrega como segunda fuente la hoja **`Coders`** (para combinar por `CoderID` si necesitas mostrar `Nombre ficticio` o `Ruta`).
3. En **Credenciales de datos**, deja **Credenciales del propietario** (así el TL puede ver el tablero sin necesitar permiso extra sobre la hoja).
4. Verifica los **tipos de campo** en `Asistencias`:
   - `Fecha` → **Fecha** (`YYYY-MM-DD`)
   - `MinutosTarde` → **Número**
   - `EsAsistencia`, `EsPuntual` → **Número**

### 2. Campos calculados (copiar y pegar)
En la fuente `Asistencias`, crea estos 4 campos calculados (**Añadir un campo**):

```sql
-- 1. Asistio
CASE WHEN Estado IN ("Presente", "Tarde") THEN 1 ELSE 0 END

-- 2. Puntual
CASE WHEN Estado = "Presente" THEN 1 ELSE 0 END

-- 3. % Asistencia (formato: Porcentaje)
SUM(Asistio) / COUNT(RegistroID)

-- 4. % Puntualidad (formato: Porcentaje)
SUM(Puntual) / COUNT(RegistroID)
```

*(Opcional para filtros rápidos: `# Ausencias` = `SUM(CASE WHEN Estado = "Ausente" THEN 1 ELSE 0 END)`.)*

### 3. Estructura del informe (2 páginas)

#### **Página 1 — Panorama de asistencia**
- **Fila superior (4 tarjetas de KPI):**
  1. `% Asistencia` (`81,1 %`)
  2. `% Puntualidad` (`60,6 %`)
  3. `MinutosTarde` (agregación: **Promedio** solo para tardanzas o usa campo filtrado; `20,6 min`)
  4. `# Ausencias` (`46`)
- **Tendencia semanal:** gráfico de líneas / serie temporal con eje `Fecha` (agrupado por **Semana ISO**) y métrica `% Asistencia`. Título sugerido: *«¿Cómo evoluciona la asistencia semana a semana?»*
- **Comparación por clan:** barras horizontales o columnas (`Clan` vs `% Asistencia` y `% Puntualidad`). Título: *«¿Qué clan mantiene mejor asistencia y puntualidad?»*
- **Comparación por día:** barras (`DiaSemana` vs `% Asistencia` y `% Puntualidad`). Título: *«¿Qué día concentra menos asistencia y más tardanzas?»*
- **Gráfico propio (responde Pregunta 3 de Semana 1):** barras apiladas o tabla de calor de `Jornada` × `Estado` (o `Clan` vs `# Ausencias`). Título: *«¿En qué jornada y clan se concentran las ausencias sin justificar?»*
- **Filtros (controles):**
  - Control de **rango de fechas** (`Fecha`)
  - Lista desplegable **`Clan`**
  - Lista desplegable **`Jornada`**
  - Lista desplegable **`Ruta`** (si combinas con `Coders` por `CoderID`)
  - Activa **Filtrado cruzado** (*Cross-filtering*) en cada gráfico.

#### **Página 2 — `«Coders en seguimiento»`**
- **Tabla combinada** (`Asistencias` + `Coders` por `CoderID`, *left outer*):
  - Dimensiones: `CoderID`, `Nombre ficticio`, `Clan`, `Jornada`
  - Métricas: `# Ausencias`, `SUM(MinutosTarde)`, `% Asistencia`
  - Ordenada por `# Ausencias` descendente, con **filtro del gráfico** `# Ausencias >= 3` (mostrará los **4 coders en alerta**: `C008`, `C006`, `C018`, `C022`) y **mapa de calor** en `# Ausencias`.
- **Cuadro de texto con Hallazgo + Recomendación (listo para adaptar si cambias algo):**
  > **Hallazgo:** La asistencia general del periodo es del **81,1 %** (puntualidad **60,6 %**), pero los **viernes** caen a **72,5 %** y duplican las ausencias frente a los lunes (**24** vs. **12**). Además, los **4 coders en seguimiento** (3 o más ausencias: `C008` con 6, `C006` con 4, `C018` con 3 y `C022` con 3) pertenecen todos a la **jornada Tarde** (asistencia global **77,8 %** vs. **84,4 %** en Mañana).
  >
  > **Recomendación:** Priorizar llamadas 1:1 de los TL en jornada Tarde esta semana empezando por `C008` y `C006`, e implementar un recordatorio/check-in breve antes de la sesión de los viernes (especialmente en `Hopper`, que acumula **18** ausencias).

### 4. Compartir y entregar
1. En Looker Studio: **Compartir › Cualquier usuario con el enlace puede ver**.
2. Pega el enlace en Moodle en el **Entregable 2 (`id=7915`)**.
3. Opcional: descarga copia PDF (**Archivo › Descargar › PDF**) como respaldo.

---

## Checklist final de Moodle
- [ ] Entregable 1 (`id=7914`): enlace abierto de Google Sheets (con Form vinculado, `KPIs`, 2 KPIs propios y `Documentacion`).
- [ ] Entregable 2 (`id=7915`): enlace abierto de Looker Studio (2 páginas, gráfico propio, filtros activos, hallazgo y recomendación).
- [ ] Cuestionarios de repaso: Sesión 1 (`id=7919`), Sesión 2 (`id=7920`), Sesión 3 (`id=7921`) y Final (`id=7922`).
- [ ] Encuesta del módulo (`id=7923`).
