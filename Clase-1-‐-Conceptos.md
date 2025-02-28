## 1. Creación de un Proyecto en C++

### Paso 1: Abrir Visual Studio Community

1. Ejecutar Visual Studio Community.
2. En la pantalla de inicio, seleccionar **"Crear un nuevo proyecto"**.

### Paso 2: Crear un Proyecto de C++

1. Buscar "Consola de C++" en la barra de búsqueda.
2. Seleccionar **"Aplicación de consola (C++)"**.
3. Hacer clic en **Siguiente**.
4. Asignar un nombre al proyecto y elegir una ubicación para guardarlo.
5. Hacer clic en **Crear**.

## 2. Escribir y Ejecutar el Primer Programa en C++

### Paso 1: Modificar el Archivo `main.cpp`

1. En la solución del proyecto, abrir el archivo `main.cpp`.
2. Reemplazar el contenido con el siguiente código:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hola, mundo!" << endl;
    return 0;
}
```

### Paso 2: Compilar y Ejecutar el Programa

1. Hacer clic en **Compilar y Ejecutar** o presionar `Ctrl + F5`.
2. Se abrirá una ventana de consola mostrando el mensaje: `Hola, mundo!`.

---

Con estos pasos, el entorno de desarrollo estará listo para programar en C++.

Si hay algún error en la configuración, revisar las herramientas instaladas o reinstalar Visual Studio Community asegurando que la carga de trabajo de C++ esté seleccionada.

## 3. Explicación básica de std

En C++, `std` es un **namespace** (espacio de nombres) que contiene funciones y objetos estándar de la biblioteca de C++.

Para evitar escribir `std::` antes de cada función (como `std::cout`), usamos `using namespace std;`.

Ejemplo sin `using namespace std;`:

```cpp
#include <iostream>

int main() {
    std::cout << "Hola, mundo!" << std::endl;
    return 0;
}
```

## 4. Variables y Tipos de Datos en C++

### 4.1. Introducción a las Variables

-   Una **variable** es un espacio en la memoria que almacena un valor.
-   Cada variable tiene un **tipo de dato**, un **nombre** y un **valor** asignado.
-   En C++, las variables deben ser declaradas antes de su uso.

### 4.2. Tipos de Datos en C++

#### **Tipos de Datos Primitivos:**

| Tipo de Dato | Descripción                           | Ejemplo                |
| ------------ | ------------------------------------- | ---------------------- |
| `int`        | Números enteros                       | `int edad = 25;`       |
| `float`      | Números decimales de precisión simple | `float altura = 1.75;` |
| `double`     | Números decimales de mayor precisión  | `double peso = 70.5;`  |
| `char`       | Carácter único                        | `char letra = 'A';`    |
| `bool`       | Valor booleano (true/false)           | `bool esMayor = true;` |

#### **Tipo de Dato String:**

-   Se utiliza la librería `<string>` para manejar cadenas de texto.
-   Ejemplo:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string nombre = "Juan";
    cout << "Nombre: " << nombre << endl;
    return 0;
}
```

### 4.3. Declaración e Inicialización de Variables

-   **Declaración:** Indica el tipo de la variable.
-   **Inicialización:** Asigna un valor a la variable.
-   Ejemplo:

```cpp
int edad; // Declaración
edad = 30; // Inicialización
int numero = 100; // Declaración e inicialización
```

### 4.4. Entrada y Salida de Datos con `cin` y `cout`

-   `cout` se usa para mostrar datos en pantalla.
-   `cin` se usa para ingresar datos desde el usuario.

Ejemplo:

```cpp
#include <iostream>
using namespace std;

int main() {
    int edad;
    cout << "Introduce tu edad: ";
    cin >> edad;
    cout << "Tienes " << edad << " años." << endl;
    return 0;
}
```

## 5. Estructuras en C++

### 5.1. Definición de una `struct`

```cpp
#include <iostream>
using namespace std;

struct Persona {
    string nombre;
    int edad;
    float altura;
};

int main() {
    Persona persona1 = {"Juan", 25, 1.75};
    cout << "Nombre: " << persona1.nombre << endl;
    cout << "Edad: " << persona1.edad << " años" << endl;
    cout << "Altura: " << persona1.altura << " metros" << endl;
    return 0;
}
```

## 6. Funciones en C++

Las funciones son bloques de código que realizan una tarea específica. Ayudan a organizar y reutilizar el código.

-   **Declaración de una Función:** Se especifica el tipo de dato que devuelve y los parámetros que recibe.
-   **Definición de una Función:** Se implementa el código de la función.

### 6.1. Declaración y Definición de una Función

```cpp
#include <iostream>
using namespace std;

// Declaración de la función
int suma(int a, int b);

int main() {
    int num1 = 5, num2 = 3;
    cout << "La suma de " << num1 << " y " << num2 << " es: " << suma(num1, num2) << endl;
    return 0;
}

// Definición de la función
int suma(int a, int b) {
    return a + b;
}
```

### 6.2. Funciones con Parámetros por Referencia

```cpp
#include <iostream>
using namespace std;

void duplicar(int &num) {
    num *= 2;
}

int main() {
    int numero = 10;
    duplicar(numero);
    cout << "El doble de 10 es: " << numero << endl;
    return 0;
}
```

## 7. If y Else en C++

Las estructuras de control `if`, `if-else` y `if-else if-else` permiten tomar decisiones en un programa.

-   **`if`:** Ejecuta un bloque de código si la condición es verdadera.
-   **`if-else`:** Ejecuta un bloque de código si la condición es verdadera y otro bloque si es falsa.
-   **`if-else if-else`:** Permite evaluar múltiples condiciones.

### 7.1. Estructura de Control `if`

```cpp
#include <iostream>
using namespace std;

int main() {
    int edad;
    cout << "Introduce tu edad: ";
    cin >> edad;

    if (edad >= 18) {
        cout << "Eres mayor de edad." << endl;
    }

    return 0;
}
```

### 7.2. Estructura de Control `if-else`

```cpp
#include <iostream>
using namespace std;

int main() {
    int edad;
    cout << "Introduce tu edad: ";
    cin >> edad;

    if (edad >= 18) {
        cout << "Eres mayor de edad." << endl;
    } else {
        cout << "Eres menor de edad." << endl;
    }

    return 0;
}
```

### 7.3. Estructura de Control `if-else if-else`

```cpp
#include <iostream>
using namespace std;

int main() {
    int edad;
    cout << "Introduce tu edad: ";
    cin >> edad;

    if (edad >= 18) {
        cout << "Eres mayor de edad." << endl;
    } else if (edad >= 13) {
        cout << "Eres un adolescente." << endl;
    } else {
        cout << "Eres un niño." << endl;
    }

    return 0;
}
```