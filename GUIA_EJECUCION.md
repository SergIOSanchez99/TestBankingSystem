# Guía de Ejecución - Banking System (Versión Sergio)

## Descripción del Proyecto

Sistema bancario desarrollado en Java con interfaz gráfica Swing que permite gestionar cuentas bancarias, depósitos, retiros y consultas de saldo.

## Requisitos del Sistema

- Java 21 o superior
- Sistema operativo: Windows, Linux, macOS

## Instalación y Configuración

### 1. Verificar Java

```bash
java -version
javac -version
```

### 2. Compilar el Proyecto

```bash
cd src
javac Exceptions/*.java
javac Bank/*.java
javac Data/*.java
javac GUI/*.java
javac Application.java
```

### 3. Ejecutar la Aplicación

```bash
java Application
```

## Funcionalidades del Sistema

### Login

- **Usuario**: admin
- **Contraseña**: admin

### Tipos de Cuenta Soportados

1. **Cuenta de Ahorros** (SavingsAccount)

   - Balance mínimo: $2,000
   - Tasa de interés: 5%
   - Límite de retiro personalizable

2. **Cuenta Corriente** (CurrentAccount)

   - Requiere licencia comercial
   - Sin balance mínimo

3. **Cuenta Estudiantil** (StudentAccount)
   - Balance mínimo: $100
   - Requiere nombre de institución
   - Balance inicial máximo: $20,000

### Operaciones Disponibles

- Crear nuevas cuentas
- Realizar depósitos
- Realizar retiros
- Consultar saldo
- Ver historial de cuentas

## Estructura del Proyecto

```
src/
├── Application.java          # Punto de entrada principal
├── Bank/                     # Clases de cuentas bancarias
│   ├── BankAccount.java
│   ├── SavingsAccount.java
│   ├── CurrentAccount.java
│   └── StudentAccount.java
├── GUI/                      # Interfaz gráfica
│   ├── Login.java
│   ├── Menu.java
│   ├── AddAccount.java
│   └── ...
├── Data/                     # Gestión de datos
│   └── FileIO.java
└── Exceptions/               # Excepciones personalizadas
    ├── InvalidAmount.java
    ├── AccNotFound.java
    ├── MaxBalance.java
    └── MaxWithdraw.java
```

## Correcciones Implementadas

### 1. Errores de Compilación

- Agregadas importaciones faltantes para `InvalidAmount`
- Corregidos modificadores de acceso (`public` para `acc_num` y `min_balance`)
- Agregadas declaraciones `throws Exception` en constructores
- Implementado manejo de excepciones en GUI

### 2. Mejoras de Código

- Formateo consistente del código
- Manejo adecuado de excepciones
- Estructura de paquetes mejorada

## Solución de Problemas

### Error: "ClassNotFoundException"

```bash
# Limpiar archivos .class antiguos
Remove-Item -Recurse -Force *.class, GUI\*.class, Data\*.class, Bank\*.class, Exceptions\*.class -ErrorAction SilentlyContinue

# Recompilar desde cero
javac Exceptions/*.java
javac Bank/*.java
javac Data/*.java
javac GUI/*.java
javac Application.java
```

### Error: "NoClassDefFoundError"

- Asegúrate de estar en el directorio `src` al ejecutar
- Verifica que todas las clases estén compiladas correctamente

## Notas Importantes

- Los datos se almacenan en memoria (no hay persistencia en base de datos)
- El sistema genera números de cuenta aleatorios automáticamente
- Las validaciones de saldo mínimo se aplican según el tipo de cuenta

## Autor

Versión modificada por Sergio - Correcciones de compilación y mejoras de código.

