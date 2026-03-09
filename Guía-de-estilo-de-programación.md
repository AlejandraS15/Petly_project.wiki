# Guía de Estilo de Programación – Petly SPA

Esta guía define las reglas de formato, tipado y organización del código.  
Es obligatoria para todo el equipo.

---

## 1️. Herramientas Oficiales del Proyecto

El proyecto utiliza:

- Vue 3
- TypeScript
- ESLint
- Prettier

Estas herramientas garantizan:

- Código consistente
- Calidad técnica
- Buenas prácticas
- Trabajo colaborativo ordenado

---

## 2️. Prettier (Formato Automático)

**¿Qué hace?**

- Indentación automática
- Uso consistente de comillas
- Organización de líneas
- Espaciado uniforme

**¿Cuándo usarlo?**

Siempre antes de hacer commit.

**Ejecutar:**

```bash
npm run format
```


## 3️. ESLint (Calidad y Buenas Prácticas)

### ¿Qué valida?

- Variables sin usar  
- Errores comunes  
- Malas prácticas  
- Tipado incorrecto  
- Uso de `any`  

### Ejecutar:

```bash
npm run lint
```

## 4️. Convenciones de Nombres
Variables

camelCase
Ejemplo:

petName
lifeExpectancy
isAdopted


Componentes

PascalCase
Ejemplo:

PetCard.vue
PetTable.vue
StatisticsChart.vue


Views

PascalCase + View
Ejemplo:

HomeView.vue
LoginView.vue
AdminDashboardView.vue


Interfaces

PascalCase + Interface
Ubicación obligatoria:

src/interfaces/

Ejemplo:

UserInterface.ts
PetInterface.ts

## 5️. Tipado Obligatorio
   
Todas las funciones deben definir:

Tipo de parámetros

Tipo de retorno

No se permite any

No se permite tipado implícito

Ejemplo correcto:

function getPetById(id: number): PetInterface | undefined {

No es necesario tipar valores obvios:

const count = 5;

## 6️. Roles Tipados

Los roles deben definirse como type:

export type Role = "admin" | "user" | "guest";

No se permiten strings sueltos como "Admin" o "usuario".

## 7️. Organización de Imports

Reglas obligatorias:

Externos primero

Internos después (@/)

Orden alfabético

Separados por comentarios

Ejemplo:

// External
import { ref } from "vue";
import { defineStore } from "pinia";

// Internal
import type { UserInterface } from "@/interfaces/userInterface";
import { UserService } from "@/services/userService";

## 8️. Estructura del Proyecto
src/
 ├─ interfaces/
 ├─ services/
 ├─ stores/
 ├─ components/
 ├─ views/
 ├─ router/
 ├─ utils/

## 9️. Datos Dummy (Obligatorio)

Al cargar la aplicación por primera vez:

Se deben generar datos ficticios.

Deben almacenarse en LocalStorage.

Deben permitir probar CRUD inmediatamente.

## 10. Antes de hacer Push

Siempre ejecutar:

npm run format
npm run lint

Si el código no cumple esta guía, debe corregirse antes del push.