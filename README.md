# prototipo-gestor-de-pedidos
Es un sistema básico en Python para la gestión de un restaurante que permite el registro e inicio de sesión de usuarios con límite de intentos, la administración de ventas mediante una lista de diccionarios, permite crear, mostrar, buscar, eliminar pedidos y ventas 
# 🍽️ Sistema de Gestión de Restaurante (Python)

## 📌 Descripción

Este proyecto es un sistema básico desarrollado en Python que permite gestionar usuarios y ventas de un restaurante.

Incluye funcionalidades de registro, inicio de sesión con intentos limitados y administración de pedidos mediante estructuras de datos como listas y diccionarios.

---

## 🎯 Objetivos de aprendizaje

* Uso de funciones (`def`)
* Manejo de listas y diccionarios
* Aplicación de métodos como:

  * `append`
  * `remove`
  * `sort`
* Implementación de login con control de intentos
* Organización del código en módulos

---

## 📁 Estructura del proyecto

```
mi_restaurante/
│
├── main.py        # Archivo principal
├── usuarios.py    # Registro y login
└── ventas.py      # Gestión de ventas
```

---

## 🔐 Funcionalidades

### 👤 Usuarios

* Registro de usuario (correo y contraseña)
* Inicio de sesión con máximo 4 intentos
* Bloqueo temporal tras intentos fallidos

---

### 🍽️ Ventas

* Crear ventas iniciales (10 registros)
* Mostrar ventas
* Ordenar por valor de consumo
* Buscar venta por ID
* Eliminar venta
* Agregar nueva venta

---

## ▶️ Ejecución del programa

1. Clonar el repositorio:

```
git clone https://github.com/tu-usuario/tu-repo.git
```

2. Entrar a la carpeta:

```
cd mi_restaurante
```

3. Ejecutar:

```
python main.py
```

---

## 🧠 Tecnologías utilizadas

* Python 3

---

## 📊 Ejemplo de estructura de venta

```python
{
    "idVenta": 1,
    "nombreCliente": "Juan",
    "numeroMesa": 5,
    "platoPrincipal": "Pizza",
    "valorConsumo": 25000,
    "metodoPago": "EFECTIVO",
    "estadoPedido": "ENTREGADO"
}
```

---

## 📌 Mejoras futuras

* Validación de datos de entrada
* Persistencia de datos (archivos o base de datos)
* Interfaz gráfica
* Encriptación de contraseñas

---

## 👨‍💻 Autor

Proyecto desarrollado como ejercicio académico para práctica de Python.
