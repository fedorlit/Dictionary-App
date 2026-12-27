<h1 align="center">Dictionary App</h1>

<p align="center">Diccionario de inglés para Android: escribe una palabra y consulta su definición, fonética, sinónimos y ejemplos.</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Material 3" src="https://img.shields.io/badge/Material%203-757575?style=for-the-badge&logo=materialdesign&logoColor=white">
  <img alt="Retrofit" src="https://img.shields.io/badge/Retrofit-48B983?style=for-the-badge&logo=square&logoColor=white">
  <img alt="MVVM" src="https://img.shields.io/badge/MVVM-FF6F00?style=for-the-badge&logoColor=white">
</p>

## Demo

<div align="center">

https://github.com/user-attachments/assets/7bdbaf5a-3178-4e2d-b5c5-3286fd1db858

</div>

## Funciones

- Búsqueda desde el teclado o con el botón de la barra.
- Fonética, categoría gramatical y definición principal.
- Sinónimos, antónimos y frase de ejemplo, cuando la API los ofrece.

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Interfaz | Jetpack Compose, Material 3 |
| Arquitectura | MVVM con `ViewModel` |
| Red | Retrofit y Gson |
| Asincronía | Corrutinas de Kotlin |
| Datos | [Free Dictionary API](https://dictionaryapi.dev/), sin clave |

## Estructura

```
model/      API de Retrofit y modelos de datos
viewmodel/  DictionaryViewModel, con el estado de la búsqueda
view/       DictionaryScreen, la pantalla en Compose
```

## Cómo ejecutarlo

```bash
git clone https://github.com/fedorlit/Dictionary-App.git
```

Ábrelo en Android Studio, espera a la sincronización de Gradle y ejecuta `app`. Requiere Android 7.0 (API 24) o superior.

## Autor

**Fedor Litvinov** · [GitHub](https://github.com/fedorlit) · [Portfolio](https://fedorlitvinov.com)
