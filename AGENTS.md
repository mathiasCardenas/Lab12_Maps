# Laboratorio 12 - Google Maps SDK - Contexto completo para IA

Estoy trabajando en el Laboratorio 12 de Programación en Móviles de Tecsup.

Alumno:
Mathias Cardenas Concha

Tema:
Uso de Google Maps SDK en Android con Kotlin y Jetpack Compose.

Laboratorio:
Laboratorio 12 - Uso de Google Maps SDK

## Objetivo del laboratorio

Implementar una aplicación Android que haga uso de los mapas de Google y de la API de Google Maps.

La app debe mostrar un mapa de Google usando Jetpack Compose, configurar una API Key, mostrar un marcador en Arequipa, personalizar marcadores, agregar varios marcadores, controlar la cámara, dibujar formas como polígonos y desarrollar ejercicios adicionales como cambiar el tipo de mapa y obtener la ubicación actual del usuario.

## Entorno actual recomendado

* Mac M1
* Android Studio Panda 4 | 2025.3.4 Patch 1
* Java/JDK: Java 21
* Kotlin
* Jetpack Compose
* Proyecto Android nuevo con Empty Activity

## Advertencias importantes para la IA

No rehacer el proyecto si ya existe.
No borrar archivos completos sin revisar primero.
No inventar estructura innecesaria.
No cambiar el package name sin permiso.
No hardcodear la API Key directamente en archivos Kotlin.
No subir ni mostrar públicamente la API Key.
Aplicar cambios pequeños, claros y explicables.
Antes de modificar archivos, primero diagnosticar.
Después de cada avance importante, sugerir un commit.

La prioridad es que el proyecto quede igual a lo que pide el PDF del Laboratorio 12.

## Criterios de evaluación del laboratorio

El PDF indica que se evalúa:

1. Subir commits por cada avance del laboratorio.
2. Configurar el proyecto en Google Cloud.
3. Desarrollar la parte guiada del laboratorio y los ejercicios.
4. Realizar la pregunta de observación.
5. Ser puntual y redactar el informe adecuadamente sin copias de otros autores.

Por eso, cada cambio importante debe poder convertirse en un commit separado.

## Desarrollo general pedido por el PDF

El laboratorio pide:

1. Configurar el proyecto en Google Cloud.
2. Obtener una API Key de Google Maps.
3. Habilitar Maps SDK for Android.
4. Configurar el proyecto en Android Studio.
5. Guardar la API Key de forma segura.
6. Agregar dependencias de Google Maps Compose.
7. Crear un archivo MapScreen.kt.
8. Mostrar un mapa centrado en Arequipa, Perú.
9. Agregar un marcador en Arequipa.
10. Verificar integración desde MainActivity.
11. Personalizar el marcador.
12. Agregar varios marcadores.
13. Controlar la cámara programáticamente.
14. Dibujar formas como polígonos.
15. Investigar y crear ejemplo para cambiar tipo de mapa.
16. Investigar cómo obtener ubicación actual del usuario.
17. Compartir video corto del funcionamiento.
18. Responder pregunta de observación.

## Parte 1 - Configuración en Google Cloud

El PDF indica estos pasos manuales:

1. Abrir:
   https://developers.google.com/maps/documentation/android-sdk/get-api-key

2. Iniciar sesión con una cuenta de Google.

3. Hacer clic en Comenzar / Get Started.

4. Si pide agregar facturación, volver a recargar la página y hacer clic rápidamente en Google Cloud, usando el logo de la parte superior izquierda.

5. Hacer clic en My Project.

6. En la ventana mostrada, hacer clic en Proyecto Nuevo.

7. Crear un nuevo proyecto llamado:
   Uso de Mapas

8. Hacer clic en Crear.

9. En el lado derecho, hacer clic en Seleccionar proyecto.

10. En la barra de búsqueda escribir:
    Maps

11. Hacer clic en:
    Maps SDK for Android

12. Hacer clic en:
    Habilitar

13. En el lado izquierdo ir a:
    APIs y Servicios > Credenciales

14. Hacer clic en:
    Crear credenciales > Clave de API

15. Copiar la clave generada y hacer clic en cerrar.

## Parte 2 - Configuración del proyecto en Android Studio

El PDF indica:

1. Abrir Android Studio.
2. Crear un nuevo proyecto con Empty Activity.
3. Realizar las configuraciones recomendadas para guardar la API Key de forma segura.
4. Compilar la aplicación y asegurarse de que la compilación sea correcta.
5. En el archivo build.gradle del módulo, agregar las dependencias de Maps Compose.

## Seguridad de la API Key

La API Key NO debe colocarse directamente en código Kotlin.

La IA debe revisar cómo está configurado el proyecto y sugerir una forma segura.

Opción recomendada:

* Guardar la clave en local.properties o secrets.properties.
* Leerla desde Gradle.
* Exponerla al AndroidManifest.xml usando manifestPlaceholders o resValue.
* Usarla en el manifest con meta-data.

Ejemplo conceptual de AndroidManifest.xml:

```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="${MAPS_API_KEY}" />
```

Si el proyecto ya tiene otro sistema para manejar API Keys, respetarlo.

No inventar una API Key.
No escribir una API Key falsa.
No pedir que se suba la API Key al repositorio.

## Dependencias exactas del PDF para Maps Compose

En el archivo build.gradle.kts del módulo app se deben agregar las dependencias de Google Maps Compose.

El PDF muestra este bloque:

```kotlin
dependencies {
    val mapsComposeVersion = "4.4.1"

    // Google Maps Compose
    implementation("com.google.maps.android:maps-compose:$mapsComposeVersion")

    // Utilidades de Google Maps para Jetpack Compose
    implementation("com.google.maps.android:maps-compose-utils:$mapsComposeVersion")

    // Widgets de Google Maps Compose
    implementation("com.google.maps.android:maps-compose-widgets:$mapsComposeVersion")
}
```

La IA debe adaptar este bloque al build.gradle.kts real del proyecto.

No duplicar el bloque dependencies si ya existe.
No borrar dependencias existentes.
Agregar solo las dependencias necesarias.

## Parte 3 - Crear componente de mapa en Compose

Crear archivo:

MapScreen.kt

Ruta sugerida:
app/src/main/java/<package_del_proyecto>/MapScreen.kt

El PDF usa como ejemplo un package de laboratorio, pero este proyecto real usa:

```kotlin
package com.tecsup.lab12_maps
```

La IA debe usar siempre `com.tecsup.lab12_maps` en los archivos Kotlin de este proyecto y no romper la estructura.

## Código base exacto del PDF para MapScreen.kt

El PDF indica crear este componente:

```kotlin
package com.tecsup.lab12_maps

import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.runtime.Composable
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import com.google.maps.android.compose.GoogleMap
import com.google.maps.android.compose.rememberCameraPositionState
import com.google.maps.android.compose.rememberMarkerState
import com.google.android.gms.maps.model.LatLng
import com.google.maps.android.compose.Marker

@Composable
fun MapScreen() {
    val ArequipaLocation = LatLng(-16.4040102, -71.559611) // Arequipa, Perú

    val cameraPositionState = rememberCameraPositionState {
        position =
            com.google.android.gms.maps.model.CameraPosition.fromLatLngZoom(
                ArequipaLocation,
                12f
            )
    }

    Box(modifier = Modifier.fillMaxSize()) {
        // Añadir GoogleMap al layout
        GoogleMap(
            modifier = Modifier.fillMaxSize(),
            cameraPositionState = cameraPositionState
        ) {
            // Añadir marcador en Denver, Colorado
            Marker(
                state = rememberMarkerState(position = ArequipaLocation),
                title = "Arequipa, Perú"
            )
        }
    }
}
```

Nota:
El comentario del PDF dice Denver, Colorado, pero el código realmente usa Arequipa, Perú. Mantener la ubicación de Arequipa.

## Parte 4 - Verificar integración en MainActivity.kt

El PDF pide modificar MainActivity.kt para llamar a MapScreen.

Código mostrado en el PDF:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MapScreen()
        }
    }
}
```

La IA debe adaptar este código al MainActivity.kt real del proyecto.

Si el proyecto tiene tema Compose, puede conservarlo.

Ejemplo aceptable si existe un tema:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MapScreen()
        }
    }
}
```

o si ya existe un tema:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            NombreDelTema {
                MapScreen()
            }
        }
    }
}
```

No crear navegación innecesaria si el PDF no lo pide.

## Resultado esperado de la parte básica

Al ejecutar la app en emulador o dispositivo físico, debe verse:

* Un mapa de Google.
* La cámara centrada en Arequipa, Perú.
* Un marcador con título:
  Arequipa, Perú

## Parte 5 - Personalización de marcadores

El PDF indica que se puede personalizar el marcador con imágenes o colores.

Primero menciona:

1. Añadir una imagen en la carpeta res/drawable, por ejemplo un icono de montaña.
2. Modificar MapScreen.kt para personalizar el marcador.

## Código del PDF para marcador azul

El PDF muestra este código para personalizar el marcador con color azul:

```kotlin
// Añadir marcador en Arequipa Perú
Marker(
    state = rememberMarkerState(position = ArequipaLocation),
    icon =
        BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_BLUE), // Icono azul
    title = "Arequipa, Perú"
)
```

Para usar esto, se necesita importar:

```kotlin
import com.google.android.gms.maps.model.BitmapDescriptorFactory
```

La IA debe agregar este import si no existe.

No cambiar la ubicación del marcador principal.

## Parte 6 - Añadir varios marcadores

El PDF pide agregar varios puntos de interés iterando una lista de ubicaciones.

Código exacto del PDF:

```kotlin
val locations = listOf(
    LatLng(-16.433415, -71.5442652), // JLByR
    LatLng(-16.4205151, -71.4945209), // Paucarpata
    LatLng(-16.3524187, -71.5675994) // Zamacola
)

locations.forEach { location ->
    Marker(
        state = rememberMarkerState(position = location),
        title = "Ubicación",
        snippet = "Punto de interés"
    )
}
```

La IA debe insertar este código dentro del bloque de GoogleMap.

No reemplazar el marcador principal de Arequipa salvo que sea necesario.

## Parte 7 - Controlar la cámara programáticamente

El PDF pide usar LaunchedEffect para mover la cámara a una nueva ubicación y hacer zoom automáticamente.

Código exacto del PDF:

```kotlin
LaunchedEffect(Unit) {
    cameraPositionState.animate(
        update =
            CameraUpdateFactory.newLatLngZoom(
                LatLng(-16.2520984, -71.6836503),
                12f
            ), // Mover a Yura
        durationMs = 3000
    )
}
```

Imports necesarios:

```kotlin
import androidx.compose.runtime.LaunchedEffect
import com.google.android.gms.maps.CameraUpdateFactory
```

La IA debe colocar el LaunchedEffect dentro de MapScreen, después de crear cameraPositionState y antes o junto al Box.

No crear múltiples cameraPositionState.

## Parte 8 - Dibujar formas en el mapa

El PDF pide dibujar polígonos usando coordenadas.

## Código exacto del PDF para polígonos

```kotlin
val mallAventuraPolygon = listOf(
    LatLng(-16.432292, -71.509145),
    LatLng(-16.432757, -71.509626),
    LatLng(-16.433013, -71.509310),
    LatLng(-16.432566, -71.508853)
)

val parqueLambramaniPolygon = listOf(
    LatLng(-16.422704, -71.530830),
    LatLng(-16.422920, -71.531340),
    LatLng(-16.423264, -71.531110),
    LatLng(-16.423050, -71.530600)
)

val plazaDeArmasPolygon = listOf(
    LatLng(-16.398866, -71.536961),
    LatLng(-16.398744, -71.536529),
    LatLng(-16.399178, -71.536289),
    LatLng(-16.399299, -71.536721)
)

Polygon(
    points = plazaDeArmasPolygon,
    strokeColor = Color.Red,
    fillColor = Color.Blue,
    strokeWidth = 5f
)

Polygon(
    points = parqueLambramaniPolygon,
    strokeColor = Color.Red,
    fillColor = Color.Blue,
    strokeWidth = 5f
)

Polygon(
    points = mallAventuraPolygon,
    strokeColor = Color.Red,
    fillColor = Color.Blue,
    strokeWidth = 5f
)
```

Imports necesarios:

```kotlin
import androidx.compose.ui.graphics.Color
import com.google.maps.android.compose.Polygon
```

La IA debe colocar las listas de polígonos dentro de MapScreen, antes del Box o antes del bloque GoogleMap, y debe colocar los Polygon dentro del bloque GoogleMap.

## Parte 9 - Polilíneas

El PDF indica:
"Busca la documentación para dibujar polilíneas, crea algunos ejemplos."

La IA debe crear un ejemplo simple de Polyline con puntos de Arequipa.

Ejemplo recomendado:

```kotlin
val routePolyline = listOf(
    LatLng(-16.398866, -71.536961), // Plaza de Armas
    LatLng(-16.422704, -71.530830), // Parque Lambramani
    LatLng(-16.432292, -71.509145)  // Mall Aventura
)

Polyline(
    points = routePolyline,
    color = Color.Magenta,
    width = 8f
)
```

Imports necesarios:

```kotlin
import com.google.maps.android.compose.Polyline
```

Este código no está escrito completo en el PDF, pero el PDF sí pide investigar y crear ejemplos de polilíneas. La IA debe mantenerlo simple.

## Parte 10 - Ejercicio de desarrollo 1: cambiar tipo de mapa

El PDF pide:
"Investiga y crea un ejemplo que te permita cambiar el tipo de mapa (Hibrid, Terrain, etc)."

La IA debe implementar una forma sencilla de cambiar el tipo de mapa.

Recomendación:
Usar MapProperties y MapType.

Ejemplo recomendado:

```kotlin
var selectedMapType by remember { mutableStateOf(MapType.NORMAL) }

val mapProperties = MapProperties(
    mapType = selectedMapType
)
```

En GoogleMap:

```kotlin
GoogleMap(
    modifier = Modifier.fillMaxSize(),
    cameraPositionState = cameraPositionState,
    properties = mapProperties
) {
    // marcadores, polígonos y polilíneas aquí
}
```

Para cambiar entre tipos de mapa, se puede usar una fila de botones:

```kotlin
Button(onClick = { selectedMapType = MapType.NORMAL }) {
    Text("Normal")
}

Button(onClick = { selectedMapType = MapType.HYBRID }) {
    Text("Hybrid")
}

Button(onClick = { selectedMapType = MapType.TERRAIN }) {
    Text("Terrain")
}

Button(onClick = { selectedMapType = MapType.SATELLITE }) {
    Text("Satellite")
}
```

Imports necesarios:

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import com.google.maps.android.compose.MapProperties
import com.google.maps.android.compose.MapType
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.padding
import androidx.compose.ui.unit.dp
```

Si el proyecto usa Material 2 y no Material 3, adaptar imports a los componentes disponibles.

No romper la visualización del mapa.

## Parte 11 - Ejercicio de desarrollo 2: ubicación actual del usuario

El PDF pide:
"Investiga y determina cómo obtener la ubicación actual del usuario."

Para obtener ubicación actual se necesita:

1. Permiso en AndroidManifest.xml.
2. Solicitar permiso en tiempo de ejecución si es necesario.
3. Usar FusedLocationProviderClient o activar myLocation en Google Maps si se tiene permiso.

## Permisos recomendados en AndroidManifest.xml

Agregar fuera de application:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

Dentro de GoogleMap, si ya se tiene permiso, se puede usar:

```kotlin
val mapProperties = MapProperties(
    mapType = selectedMapType,
    isMyLocationEnabled = locationPermissionGranted
)
```

La IA debe revisar el proyecto y elegir una implementación sencilla.

Si el laboratorio no exige una ubicación real perfecta, implementar:

* solicitud de permiso
* botón o texto que muestre si el permiso está concedido
* activar isMyLocationEnabled cuando haya permiso

No hacer una implementación gigante.
No meter librerías innecesarias salvo que sean necesarias.

## Dependencia opcional para ubicación actual

Si se usa FusedLocationProviderClient, puede requerirse:

```kotlin
implementation("com.google.android.gms:play-services-location:21.0.1")
```

La IA debe revisar si ya existe esa dependencia antes de agregarla.

## Parte 12 - Puntos adicionales

El PDF indica:
"Implementa adicionalmente algunos de los API’s o SDK’s de Google."

Página de referencia:
https://developers.google.com/maps

Si se quiere hacer adicional, opciones simples:

1. Agregar Polyline.
2. Agregar controles de tipo de mapa.
3. Agregar botón de mi ubicación.
4. Agregar varios marcadores con snippets.
5. Agregar polígonos de zonas importantes.

No implementar APIs complejas si no son necesarias.

## MapScreen.kt final sugerido para cumplir gran parte del laboratorio

La IA debe adaptar el package al package real del proyecto.

Este ejemplo combina:

* Mapa centrado en Arequipa.
* Marcador principal azul.
* Varios marcadores.
* Movimiento de cámara a Yura.
* Polígonos.
* Polyline.
* Cambio de tipo de mapa.

```kotlin
package com.tecsup.lab12_maps

import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import com.google.android.gms.maps.CameraUpdateFactory
import com.google.android.gms.maps.model.BitmapDescriptorFactory
import com.google.android.gms.maps.model.CameraPosition
import com.google.android.gms.maps.model.LatLng
import com.google.maps.android.compose.GoogleMap
import com.google.maps.android.compose.MapProperties
import com.google.maps.android.compose.MapType
import com.google.maps.android.compose.Marker
import com.google.maps.android.compose.Polygon
import com.google.maps.android.compose.Polyline
import com.google.maps.android.compose.rememberCameraPositionState
import com.google.maps.android.compose.rememberMarkerState

@Composable
fun MapScreen() {
    val arequipaLocation = LatLng(-16.4040102, -71.559611) // Arequipa, Perú

    var selectedMapType by remember { mutableStateOf(MapType.NORMAL) }

    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(arequipaLocation, 12f)
    }

    val locations = listOf(
        LatLng(-16.433415, -71.5442652), // JLByR
        LatLng(-16.4205151, -71.4945209), // Paucarpata
        LatLng(-16.3524187, -71.5675994) // Zamacola
    )

    val mallAventuraPolygon = listOf(
        LatLng(-16.432292, -71.509145),
        LatLng(-16.432757, -71.509626),
        LatLng(-16.433013, -71.509310),
        LatLng(-16.432566, -71.508853)
    )

    val parqueLambramaniPolygon = listOf(
        LatLng(-16.422704, -71.530830),
        LatLng(-16.422920, -71.531340),
        LatLng(-16.423264, -71.531110),
        LatLng(-16.423050, -71.530600)
    )

    val plazaDeArmasPolygon = listOf(
        LatLng(-16.398866, -71.536961),
        LatLng(-16.398744, -71.536529),
        LatLng(-16.399178, -71.536289),
        LatLng(-16.399299, -71.536721)
    )

    val routePolyline = listOf(
        LatLng(-16.398866, -71.536961), // Plaza de Armas
        LatLng(-16.422704, -71.530830), // Parque Lambramani
        LatLng(-16.432292, -71.509145)  // Mall Aventura
    )

    LaunchedEffect(Unit) {
        cameraPositionState.animate(
            update = CameraUpdateFactory.newLatLngZoom(
                LatLng(-16.2520984, -71.6836503),
                12f
            ), // Mover a Yura
            durationMs = 3000
        )
    }

    Box(modifier = Modifier.fillMaxSize()) {
        GoogleMap(
            modifier = Modifier.fillMaxSize(),
            cameraPositionState = cameraPositionState,
            properties = MapProperties(
                mapType = selectedMapType
            )
        ) {
            Marker(
                state = rememberMarkerState(position = arequipaLocation),
                icon = BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_BLUE),
                title = "Arequipa, Perú"
            )

            locations.forEach { location ->
                Marker(
                    state = rememberMarkerState(position = location),
                    title = "Ubicación",
                    snippet = "Punto de interés"
                )
            }

            Polygon(
                points = plazaDeArmasPolygon,
                strokeColor = Color.Red,
                fillColor = Color.Blue,
                strokeWidth = 5f
            )

            Polygon(
                points = parqueLambramaniPolygon,
                strokeColor = Color.Red,
                fillColor = Color.Blue,
                strokeWidth = 5f
            )

            Polygon(
                points = mallAventuraPolygon,
                strokeColor = Color.Red,
                fillColor = Color.Blue,
                strokeWidth = 5f
            )

            Polyline(
                points = routePolyline,
                color = Color.Magenta,
                width = 8f
            )
        }

        Row(modifier = Modifier.padding(16.dp)) {
            Button(onClick = { selectedMapType = MapType.NORMAL }) {
                Text("Normal")
            }

            Button(onClick = { selectedMapType = MapType.HYBRID }) {
                Text("Hybrid")
            }

            Button(onClick = { selectedMapType = MapType.TERRAIN }) {
                Text("Terrain")
            }

            Button(onClick = { selectedMapType = MapType.SATELLITE }) {
                Text("Satellite")
            }
        }
    }
}
```

## Nota sobre este MapScreen.kt final

El PDF da fragmentos separados, no un único archivo final completo. Este archivo final es una integración ordenada de los fragmentos del PDF más el ejercicio de tipo de mapa y polilínea.

La IA debe revisar el proyecto antes de pegarlo completo.

Este proyecto ya usa el package real:

```kotlin
package com.tecsup.lab12_maps
```

No cambiarlo por otro package.

Si faltan dependencias de Material 3 para Button/Text, usar los componentes disponibles en el proyecto o agregar Material 3 si corresponde.

## Prompt recomendado para Gemini antes de modificar

Usar este prompt:

"Lee AGENTS.md completo antes de hacer cualquier cambio. Primero no modifiques nada. Revisa el proyecto actual y dime: package name real, archivo MainActivity.kt, archivo build.gradle.kts del módulo app, AndroidManifest.xml y si ya existe MapScreen.kt. Luego dime qué cambios mínimos aplicarías para cumplir la parte básica del PDF: dependencias, API Key segura, AndroidManifest, MapScreen y MainActivity. No inventes API Key y no pegues una clave falsa."

## Fase 1 - Diagnóstico

La IA debe revisar:

* build.gradle.kts raíz
* app/build.gradle.kts
* AndroidManifest.xml
* MainActivity.kt
* local.properties
* package real del proyecto
* si existe MapScreen.kt
* versión de Compose / Material

No modificar nada todavía.

## Fase 2 - Dependencias

Agregar en app/build.gradle.kts:

```kotlin
val mapsComposeVersion = "4.4.1"

implementation("com.google.maps.android:maps-compose:$mapsComposeVersion")
implementation("com.google.maps.android:maps-compose-utils:$mapsComposeVersion")
implementation("com.google.maps.android:maps-compose-widgets:$mapsComposeVersion")
```

Si se implementa ubicación actual con FusedLocationProviderClient, agregar:

```kotlin
implementation("com.google.android.gms:play-services-location:21.0.1")
```

No duplicar dependencias.

Commit sugerido:

```bash
git add app/build.gradle.kts
git commit -m "Agrega dependencias de Google Maps Compose"
```

## Fase 3 - API Key y Manifest

Agregar la API Key de forma segura.

No subir la API Key al repositorio.

AndroidManifest.xml debe incluir:

```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="${MAPS_API_KEY}" />
```

También puede requerir permisos de ubicación si se hace el ejercicio 2:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

Commit sugerido:

```bash
git add app/src/main/AndroidManifest.xml
git commit -m "Configura API Key de Google Maps"
```

## Fase 4 - Mapa básico

Crear MapScreen.kt con:

* GoogleMap
* Cámara centrada en Arequipa
* Marcador en Arequipa

Modificar MainActivity.kt para llamar a MapScreen().

Commit sugerido:

```bash
git add app/src/main/java
git commit -m "Muestra mapa de Google centrado en Arequipa"
```

## Fase 5 - Marcadores, cámara y formas

Actualizar MapScreen.kt para incluir:

* marcador azul
* varios marcadores
* cámara animada a Yura
* polígonos
* polyline

Commit sugerido:

```bash
git add app/src/main/java
git commit -m "Agrega marcadores camara y formas al mapa"
```

## Fase 6 - Ejercicio 1: tipos de mapa

Implementar cambio de tipo de mapa:

* Normal
* Hybrid
* Terrain
* Satellite

Commit sugerido:

```bash
git add app/src/main/java
git commit -m "Agrega cambio de tipo de mapa"
```

## Fase 7 - Ejercicio 2: ubicación actual

Implementar ubicación actual del usuario:

* permisos en manifest
* solicitud de permiso
* activar isMyLocationEnabled si se concedió permiso
* mostrar ubicación actual o botón de ubicación si corresponde

Commit sugerido:

```bash
git add app/src/main/java app/src/main/AndroidManifest.xml app/build.gradle.kts
git commit -m "Agrega ubicacion actual del usuario"
```

## Resultado esperado final

La aplicación debe:

1. Ejecutar sin errores.
2. Mostrar un mapa de Google.
3. Centrar el mapa en Arequipa.
4. Mostrar marcador principal en Arequipa.
5. Mostrar varios marcadores adicionales.
6. Permitir cambiar tipo de mapa.
7. Dibujar polígonos y una polilínea.
8. Mover la cámara programáticamente.
9. Obtener o solicitar ubicación actual del usuario.
10. Poder grabar video corto del funcionamiento.

## Pregunta de observación

El PDF pide responder:

1. Selecciona una parte del laboratorio que te haya resultado más desafiante. Explica por qué fue difícil y qué hiciste para resolverlo.
2. Explica cómo usaste la IA para el desarrollo de este laboratorio.

Respuesta sugerida en primera persona:

"La parte más desafiante del laboratorio fue configurar correctamente Google Maps dentro del proyecto Android, especialmente porque fue necesario crear el proyecto en Google Cloud, habilitar Maps SDK for Android, obtener una API Key y conectarla de forma segura con la aplicación. También fue necesario agregar las dependencias correctas de Maps Compose y verificar que el mapa se mostrara correctamente en el emulador.

Para resolverlo, avancé paso a paso. Primero configuré el proyecto en Google Cloud y obtuve la API Key. Luego configuré Android Studio, agregué las dependencias necesarias, registré la API Key en el Manifest y creé el componente MapScreen para mostrar el mapa. Después fui agregando funciones como marcadores, cambio de tipo de mapa, movimiento de cámara y figuras en el mapa.

Usé la IA como apoyo para interpretar las instrucciones del laboratorio, ordenar los pasos, revisar qué archivos debía modificar y generar el código base de Compose para Google Maps. También me ayudó a detectar qué imports y dependencias eran necesarios. Sin embargo, cada cambio fue revisado y probado en Android Studio para confirmar que funcionara correctamente."

```
```