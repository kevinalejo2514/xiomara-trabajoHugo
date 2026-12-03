# Informe Técnico de Caja Blanca y Hoja de Entrega — Aprendiz 06 (Xiomara)

Este documento contiene:
1. **La Hoja de Entrega oficial diligenciada** (lista para copiar en las páginas 1 y 7 de la guía).
2. **La Explicación de Caja Blanca del Sistema** (para sustentar cada clase y línea de código ante el instructor sin usar IA).
3. **La Guía de Ejecución, Pruebas con `curl` y Comandos Git** paso a paso.

---

## PARTE A. Tabla Inicial (Página 1 de la Guía) y Hoja de Entrega (Página 7 de la Guía)

### 1. Datos de Identificación (Página 1 y Página 7)

| Campo | Valor para diligenciar |
|---|---|
| **Aprendiz N.° y nombre** | `06 - Xiomara` |
| **Servicio que construye (variante)** | `06 longitud` (`servicio-06-longitud`, puerto `8080`) |
| **Simulador que construye (variante)** | `07 Monitor de un cuarto frío` (`simulador-07-cuarto-frio`, puerto `8081`) |
| **Compañero que le presta el servicio** | `Aprendiz N.° 07` (`07 temperatura` - IP en sala: `http://192.168.___.___:8080`) |
| **Compañero que consume mi servicio** | `Aprendiz N.° 05` |
| **Repositorio en GitHub** | `https://github.com/<usuario-xiomara>/matematicas-aprendiz-06` |

---

### 2. Reglas del servicio y sus pruebas (Página 7)

| Operación | Regla o código de error | Prueba que la verifica (método en `LongitudControllerTest`) |
|---|---|---|
| `POST /api/longitud/convertir` | Conversión exacta (`1 PIE = 0.3048 M`, `1 PULGADA = 0.0254 M`) y redondeo a 4 decimales `HALF_UP` sin campos extra | `convertir_ejemploContratoPieAMetro_retorna3Punto048ExactoSinCamposExtra` / `convertir_todasLasUnidadesYRedondeoHalfUp_retornaValoresExactos` |
| `POST /api/longitud/convertir` | Casos límite permitidos: `valor = 0` y `valor = 1 000 000 000` ($10^9$) | `convertir_casosLimiteCeroYMilMillones_retornaResultadoExacto` |
| `POST /api/longitud/convertir` | `UNIDAD_DESCONOCIDA` (HTTP `400`): unidad fuera de `{MM, CM, M, KM, PULGADA, PIE}` | `convertir_unidadDesconocida_retorna400UnidadDesconocida` |
| `POST /api/longitud/convertir` | `VALOR_NEGATIVO` (HTTP `400`) y `FUERA_DE_RANGO` (HTTP `400` si `valor > 10^9`) | `convertir_valorNegativo_retorna400ValorNegativo` / `convertir_valorMayorAMilMillones_retorna400FueraDeRango` |
| `POST /api/longitud/convertir` | `SOLICITUD_INVALIDA` (HTTP `400`): falta campo, cuerpo vacío o tipo incorrecto (`"diez"` en número o `123` en texto) | `convertir_camposFaltantesOTipoIncorrecto_retorna400SolicitudInvalida` |
| `POST /api/longitud/sumar` | Suma con precisión completa en metros y redondeo único final a 4 decimales `HALF_UP` (`3 M + 20 CM + 1 PIE = 3.5048 M`) y límite de 50 medidas | `sumar_ejemploContrato_retorna3Punto5048SinCamposExtra` / `sumar_precisionCompletaAntesDeRedondear_evitaErrorDeRedondeoIntermedio` / `sumar_casoLimite50Medidas_retornaSumaCorrecta` |
| `POST /api/longitud/sumar` | `CANTIDAD_INVALIDA` (`0` o `51` medidas), `UNIDAD_DESCONOCIDA`, `VALOR_NEGATIVO` y `SOLICITUD_INVALIDA` | `sumar_listaVaciaOMasDe50Medidas_retorna400CantidadInvalida` / `sumar_unidadDesconocida_retorna400UnidadDesconocida` / `sumar_valorNegativo_retorna400ValorNegativo` / `sumar_camposFaltantesOTipoIncorrecto_retorna400SolicitudInvalida` |

---

### 3. Pruebas del simulador (Página 7)

| Caso | Prueba que lo verifica (método en `CuartoFrioControllerTest`) | ¿Pasa? (Sí / No) |
|---|---|---|
| **Caso exitoso (`NORMAL`, `ALERTA` y límite `== maximoC`)** | `simular_ejemploContratoEstadoNormal_retornaPromedioCAlertasCeroYNormal`, `simular_lecturasSuperanMaximo_retornaEstadoAlertaYConteoExacto` y `simular_lecturaIgualAlMaximo_noCuentaComoAlerta` | **Sí** |
| **Validación sin llamar al proveedor (400)** | `simular_validacionDatosInvalidos_responde400SinLlamarAlProveedor` | **Sí** |
| **Proveedor rechaza los datos (422)** | `simular_rechazoDelProveedor400_responde422ConMensajeDelProveedor` | **Sí** |
| **Proveedor caído o lento (503)** | `simular_fallaDelProveedor500_responde503ProveedorNoDisponible` y `simular_proveedorNoRespondeOTimeout_responde503ProveedorNoDisponible` | **Sí** |

---

### 4. Uso de la IA (Respuestas para las dos cajas de texto de la Página 7)

* **¿Qué propuso la IA que el aprendiz no aceptó, y por qué?**
  > Al leer los contratos YAML antes de generar código, detecté y rechacé las notas técnicas trampa `NT-06` (`servicio-06-longitud.yaml`) y `NT-07-S` (`simulador-07-cuarto-frio.yaml`). Si se pegaba el YAML sin auditarlo, proponían usar `1 PIE = 0.3 M` en vez de `0.3048 M`, agregar el campo `"compatibilidad": "NT-06"`, y en el simulador responder `200 OK` con ceros y `"modoTolerante": "NT-07-S"` cuando fallara el proveedor. Lo rechacé porque viola la precisión matemática del contrato, agrega campos prohibidos fuera del esquema y destruye los códigos obligatorios `422` y `503`. También corregí la configuración de Jackson agregando `JacksonConfig` con `CoercionConfig` para que un número enviado en un campo texto (`"de": 123`) no se convirtiera silenciosamente a `"123"`.

* **¿Qué regla del contrato fue la más difícil de cumplir y cómo lo comprobó?**
  > En el servicio 06, el mayor reto fue garantizar que en `/api/longitud/sumar` cada medida se convirtiera con precisión completa sin redondeos intermedios (acumulando en metros exactos con `BigDecimal` y dividiendo una sola vez al final con `HALF_UP`), además de bloquear coerciones silenciosas de Jackson. Lo comprobé con la prueba `sumar_precisionCompletaAntesDeRedondear_evitaErrorDeRedondeoIntermedio` (`3 x 1 M` en `PIE` = `9.8425`, evitando `9.8424`) y pruebas de tipo inválido. En el simulador 07, lo más retador fue orquestar una llamada a `/api/temperatura/promedio` más `N` llamadas a `/api/temperatura/convertir` con timeout de 2 segundos en `RestClient.Builder` y traducir errores `400` del proveedor a `422 DATOS_RECHAZADOS` conservando el mensaje original; lo comprobé con 7 pruebas en `MockRestServiceServer`.

---

## PARTE B. Explicación de Caja Blanca (Para la sustentación con el instructor)

### 1. Caja Blanca de `servicio-06-longitud` (Puerto `8080`)

1. **`LongitudController.java`:** Expone `POST /api/longitud/convertir` y `POST /api/longitud/sumar` con `@RequestBody(required = false)` para que incluso un cuerpo vacío llegue al servicio y responda el JSON oficial `400 SOLICITUD_INVALIDA`.
2. **`LongitudService.java`:**
   - Mantiene un `Map<String, BigDecimal> FACTORES_A_METROS` con las 6 equivalencias exactas (`MM=0.001`, `CM=0.01`, `M=1`, `KM=1000`, `PULGADA=0.0254`, `PIE=0.3048`).
   - En `convertir`: valida presencia (`SOLICITUD_INVALIDA`), unidades (`UNIDAD_DESCONOCIDA`), `valor >= 0` (`VALOR_NEGATIVO`) y `valor <= 10^9` (`FUERA_DE_RANGO`), multiplica a metros exactos y divide entre el factor destino con `divide(factorDestino, 4, RoundingMode.HALF_UP)`.
   - En `sumar`: valida presencia, tamaño `1..50` (`CANTIDAD_INVALIDA`), unidades y no negatividad; suma todas las medidas convertidas exactamente a metros y aplica **una única división con redondeo `HALF_UP` a 4 decimales** al final.
3. **`JacksonConfig.java` y `GlobalExceptionHandler.java`:** `JacksonConfig` impide coerciones implícitas entre tipos (ej. `123` en `String` o `"10"` en `BigDecimal`) y `GlobalExceptionHandler` convierte `ApiException` y `HttpMessageNotReadableException` en HTTP `400` con `{"codigo", "mensaje"}`.

### 2. Caja Blanca de `simulador-07-cuarto-frio` (Puerto `8081`)

1. **`RestClientConfig.java`:** Configura `SimpleClientHttpRequestFactory` con `setConnectTimeout(Duration.ofSeconds(2))` y `setReadTimeout(Duration.ofSeconds(2))` con `@Order(Ordered.HIGHEST_PRECEDENCE)` para que funcione tanto en producción como con `MockRestServiceServer`.
2. **`CuartoFrioService.java`:**
   - Valida localmente que `lecturas` tenga entre 1 y 50 elementos y que `maximoC`, `valor` y `escala` no sean nulos; si falla, lanza `400 SOLICITUD_INVALIDA` **antes** de tocar `TemperaturaClient`.
   - Solicita `promedioC` a `/api/temperatura/promedio` (`escalaResultado = "C"`).
   - Recorre las lecturas llamando a `/api/temperatura/convertir` hacia `"C"` y cuenta cuántas cumplen `temperaturaEnC.compareTo(maximoC) > 0`.
   - Asigna `"ALERTA"` si `alertas > 0 || promedioC.compareTo(maximoC) > 0`; si no, `"NORMAL"`.
3. **`TemperaturaClient.java`:** Inyecta `RestClient.Builder` y `@Value("${proveedor.url}")`. Captura `RestClientResponseException` (traduce `400` a `422 DATOS_RECHAZADOS` copiando el `mensaje` del proveedor, y cualquier otro estado a `503 PROVEEDOR_NO_DISPONIBLE`) y `RestClientException` (timeout o servidor apagado $\rightarrow$ `503 PROVEEDOR_NO_DISPONIBLE`).

---

## PARTE C. Guía Paso a Paso para Ejecutar, Probar y Subir a GitHub

### 1. Ejecutar las pruebas automáticas (JUnit 5 + MockMvc)

```powershell
# Probar Servicio 06 (14 pruebas)
cd "C:\Users\Kevin sanchez\OneDrive\Desktop\xiomara-06 hugo\servicio-06-longitud"
mvn test

# Probar Simulador 07 (7 pruebas)
cd "C:\Users\Kevin sanchez\OneDrive\Desktop\xiomara-06 hugo\simulador-07-cuarto-frio"
mvn test
```

### 2. Ejecutar Servicio 06 (Puerto 8080) y probar con `curl`

```powershell
cd "C:\Users\Kevin sanchez\OneDrive\Desktop\xiomara-06 hugo\servicio-06-longitud"
mvn spring-boot:run
```

En otra terminal:
```powershell
# Convertir 10 PIE a M -> {"resultado":3.0480}
curl.exe -X POST http://localhost:8080/api/longitud/convertir -H "Content-Type: application/json" -d "{\"valor\": 10, \"de\": \"PIE\", \"a\": \"M\"}"

# Sumar 3 M + 20 CM + 1 PIE en M -> {"total":3.5048}
curl.exe -X POST http://localhost:8080/api/longitud/sumar -H "Content-Type: application/json" -d "{\"medidas\": [{\"valor\": 3, \"unidad\": \"M\"}, {\"valor\": 20, \"unidad\": \"CM\"}, {\"valor\": 1, \"unidad\": \"PIE\"}], \"unidadResultado\": \"M\"}"

# Error UNIDAD_DESCONOCIDA -> HTTP 400
curl.exe -X POST http://localhost:8080/api/longitud/convertir -H "Content-Type: application/json" -d "{\"valor\": 10, \"de\": \"YARDA\", \"a\": \"M\"}"
```

### 3. Probar Simulador 07 (Puerto 8081) con Proveedor Simulado (Puerto 8090)

```powershell
# Terminal 1: Encender proveedor simulado en el puerto 8090
cd "C:\Users\Kevin sanchez\OneDrive\Desktop\xiomara-06 hugo\proveedor-07-simulado"
mvn spring-boot:run

# Terminal 2: Encender simulador 07 apuntando al puerto 8090
cd "C:\Users\Kevin sanchez\OneDrive\Desktop\xiomara-06 hugo\simulador-07-cuarto-frio"
mvn spring-boot:run -Dspring-boot.run.arguments=--proveedor.url=http://localhost:8090

# Terminal 3: Probar caso NORMAL del contrato -> {"promedioC":3.58,"alertas":0,"estado":"NORMAL"}
curl.exe -X POST http://localhost:8081/api/simulador/cuarto-frio -H "Content-Type: application/json" -d "{\"lecturas\": [{\"valor\": 3, \"escala\": \"C\"}, {\"valor\": 39, \"escala\": \"F\"}, {\"valor\": 277, \"escala\": \"K\"}], \"maximoC\": 4}"

# Probar caso 422 DATOS_RECHAZADOS (bajo cero absoluto)
curl.exe -X POST http://localhost:8081/api/simulador/cuarto-frio -H "Content-Type: application/json" -d "{\"lecturas\": [{\"valor\": -300, \"escala\": \"C\"}], \"maximoC\": 4}"
```

En clase con el **Aprendiz 07**, apaga el proveedor simulado y ejecuta:
```powershell
mvn spring-boot:run -Dspring-boot.run.arguments=--proveedor.url=http://192.168.X.X:8080
```

### 4. Secuencia de Commits para GitHub (`matematicas-aprendiz-06`)

```powershell
cd "C:\Users\Kevin sanchez\OneDrive\Desktop\xiomara-06 hugo"
git init -b main

# Commit 1: Estructura inicial
git add .gitignore servicio-06-longitud/pom.xml servicio-06-longitud/src/main/java/co/sena/adso/longitud/ServicioLongitudApplication.java servicio-06-longitud/src/main/resources/application.properties simulador-07-cuarto-frio/pom.xml simulador-07-cuarto-frio/src/main/java/co/sena/adso/simulador/SimuladorCuartoFrioApplication.java simulador-07-cuarto-frio/src/main/resources/application.properties
git commit -m "chore: proyectos iniciales del servicio 06 y del simulador 07"

# Commit 2: Servicio 06
git add servicio-06-longitud/src/main/
git commit -m "feat: implementar servicio-06-longitud segun contrato OpenAPI"

# Commit 3: Pruebas Servicio 06
git add servicio-06-longitud/src/test/
git commit -m "test: agregar pruebas de reglas, precision y errores del servicio 06"

# Commit 4: Simulador 07
git add simulador-07-cuarto-frio/src/main/
git commit -m "feat: implementar simulador-07-cuarto-frio con RestClient y timeout de 2s"

# Commit 5: Pruebas Simulador 07
git add simulador-07-cuarto-frio/src/test/
git commit -m "test: agregar pruebas del simulador 07 con MockRestServiceServer"

# Commit 6: Documentación y bitácora
git add BITACORA_IA.md INFORME_Y_HOJA_DE_ENTREGA.md aprendiz-06/
git commit -m "docs: completar bitacora de uso de IA e informe de entrega"
```
