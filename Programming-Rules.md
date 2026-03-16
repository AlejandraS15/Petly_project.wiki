# Programming Rules – Petly SPA

This document defines the essential programming rules that must be met in the development of the frontend project in Vue.

If someone pushes that does not follow these rules or the style guide, they must be immediately referred to this documentation.

The goal is to maintain consistency, strong typing, clear architecture and professional code.

---

# 1. Project Structure

All new functionality must respect the following structure:

```text

src/

├── assets/

├── components/

├── dtos/

├── interfaces/

├── router/

├── services/

├── stores/

├── useful/

└── views/

```


---

# 2. General Rules

- The entire project must use **TypeScript**.

- All functions must define parameter type and return type.

- Functions must be declared with `function`.

- Do not use `any` unless documented technical justification.

- All environment variables must be in `.env`.

- Do not hardcode URLs or configurations.

- Use imports with alias `@/`.

- The code must pass Prettier before making commit.

- All push must be done through Pull Request.

- Imports in alphabetical order.

- In the ViewModel layer must be separated:

- External Imports

- Internal Imports

- Variables

- Reactive Variables

- Selectors

- Objects must be defined with `const`.

---

# 3. Rules for Routes

- Every route must be associated with a view.

- Do not define logic inside the router.

- Each route must have `name`.

- Use `meta.title` on all routes.

- Use `createWebHistory`.

- Do not refer reusable components directly.

---

# 4. Rules for Views

- All views must be Single File Components (SFC).

- Use mandatory: <script setup lang="ts">

- Do not use Options API.

- All functions must be typed.

- Do not include heavy logic (tay it to services or stores).

- Views must use Tailwind.

- Do not directly access LocalStorage.

---

# 5. Rules for Components

- Use PascalCase in names (eg: PetCard.vue).

- Props must be typed.

- Emits must be typed.

- Do not include complex business logic.

- They must have sole responsibility.

---

# 6. Rules for Interfaces

- Each entity must have its own interface.

- All properties must be typed.

- Do not include logic within interfaces.

- Mandatory location: `src/interfaces/`

---

# 7. Rules for DTOs

- Define structure for creation or update.

- They must be strictly typed.

- Mandatory location: `src/dtos/`

- Do not include id if it is creation.

- Derive from the interface using Omit when possible.

---

# 8. Rules for Services

- Always typed methods.

- Explicit returns.

- Do not manipulate the DOM.

- Do not include dummy data directly.

- They must centralize the CRUD logic.

- Access to LocalStorage only from services.

---

# 9. Rules for Stores

- Each entity must have its Store.

- The store manages global status using Pinia.

- The store must consume the service.

- State always typed.

- No complex mutations from components.

---

# 10. Rules for Seeders

- Each entity must have a seeder.

- Correctly typed data.

- Do not mix seeder data within the service.

- Seeders must be executed when starting the application if there is no data in LocalStorage.

---

# 11. Appointment Standards

| Element     | Convention                 | Correct Example |
|-------------|----------------------------|-----------------|
| Classes     | PascalCase                 | PetService      |
| Interfaces  | PascalCase + Interface     | PetInterface    |
| DTOs        | PascalCase + DTO           | CreatePetDTO    |
| Variables   | camelCase                  | selectedPet     |
| Functions   | camelCase                  | getPets         |
| Components  | PascalCase                 | PetCard.vue     |
| Routes      | dot notation               | pets.create     |
| Folders     | lowercase                  | services        |
| Stores      | camelCase + store          | petStore.ts     |


---

# Quality Control

Before making merge a main:

- Run `npm run format`

- Run `npm run lint`

- Verify complete typing

- Confirm that you comply with this documentation

- Create Pull Request for review