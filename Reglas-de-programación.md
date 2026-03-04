# Reglas de Programación – Petly SPA

Este documento define las reglas esenciales de programación que deben cumplirse en el desarrollo del proyecto frontend en Vue.

Si alguien realiza un push que no siga estas reglas o la guía de estilo, deberá ser remitido inmediatamente a esta documentación.

El objetivo es mantener consistencia, tipado fuerte, arquitectura clara y código profesional.

---

# 1. Estructura del Proyecto

Toda nueva funcionalidad debe respetar la siguiente estructura:

```text
src/
├── assets/
├── components/
├── dtos/
├── interfaces/
├── router/
├── services/
├── stores/
├── utils/
└── views/
```

Cada entidad (por ejemplo: Pet, User, Species, etc.) debe tener obligatoriamente:

- Interface  
- DTO (si aplica)  
- Service  
- Store  
- Seeder  

---

# 2. Reglas Generales

- Todo el proyecto debe usar **TypeScript**.
- Todas las funciones deben definir tipo de parámetros y tipo de retorno.
- Las funciones deben declararse con `function`.
- No usar `any` salvo justificación técnica documentada.
- Toda variable de entorno debe estar en `.env`.
- No hardcodear URLs ni configuraciones.
- Usar imports con alias `@/`.
- El código debe pasar Prettier antes de hacer commit.
- Todo push debe hacerse mediante Pull Request.
- Importaciones en orden alfabético.
- En la capa ViewModel se deben separar:
  - External Imports
  - Internal Imports
  - Variables
  - Reactive Variables
  - Selectors
- Los objetos deben definirse con `const`.

---

# 3. Reglas para Rutas

- Toda ruta debe estar asociada a una vista.
- No definir lógica dentro del router.
- Cada ruta debe tener `name`.
- Usar `meta.title` en todas las rutas.
- Usar `createWebHistory`.
- No referenciar componentes reutilizables directamente.

---

#  3. Reglas para Vistas

- Todas las vistas deben ser Single File Components (SFC).
- Usar obligatoriamente: <script setup lang="ts">
- No usar Options API.
- Toda función debe estar tipada.
- No incluir lógica pesada (llevarla a services o stores).
- Las vistas deben usar Tailwind.
- No acceder directamente a LocalStorage.

---

# 4. Reglas para Componentes

- Usar PascalCase en nombres (ej: PetCard.vue).
- Props deben estar tipadas.
- Emits deben estar tipados.
- No incluir lógica de negocio compleja.
- Deben tener responsabilidad única.

---

# 5. Reglas para Interfaces

- Cada entidad debe tener su propia interface.
- Todas las propiedades deben estar tipadas.
- No incluir lógica dentro de interfaces.
- Ubicación obligatoria: `src/interfaces/`

---

# 6. Reglas para DTOs

- Definir estructura para creación o actualización.
- Deben ser estrictamente tipados.
- Ubicación obligatoria: `src/dtos/`
- No incluir id si es creación.
- Derivar desde la interface usando Omit cuando sea posible.

---

# 7. Reglas para Services

- Métodos siempre tipados.
- Retornos explícitos.
- No manipular el DOM.
- No incluir datos dummy directamente.
- Deben centralizar la lógica CRUD.
- Acceso a LocalStorage solo desde services.

---

# 8. Reglas para Stores

- Cada entidad debe tener su Store.
- El store maneja estado global usando Pinia.
- El store debe consumir el service.
- Estado siempre tipado.
- No mutaciones complejas desde componentes.

---

# 9. Reglas para Seeders

- Cada entidad debe tener un seeder.
- Datos correctamente tipados.
- No mezclar datos del seeder dentro del service.
- Los seeders deben ejecutarse al iniciar la aplicación si no existen datos en LocalStorage.

---

# 10. Estándares de Nombramiento

| Elemento       | Convención                     | Ejemplo Correcto        |
|---------------|--------------------------------|--------------------------|
| Clases        | PascalCase                     | PetService               |
| Interfaces    | PascalCase + Interface         | PetInterface             |
| DTOs          | PascalCase + DTO               | CreatePetDTO             |
| Variables     | camelCase                      | selectedPet              |
| Funciones     | camelCase                      | getPets                  |
| Componentes   | PascalCase                     | PetCard.vue              |
| Rutas         | dot notation                   | pets.create              |
| Carpetas      | lowercase                      | services                 |
| Stores        | camelCase + store              | petStore.ts              |

---

#  Control de Calidad

Antes de hacer merge a main:

- Ejecutar `npm run format`
- Ejecutar `npm run lint`
- Verificar tipado completo
- Confirmar que cumple esta documentación
- Crear Pull Request para revisión
