# Programming Style Guide – Petly SPA

This guide defines the rules for formatting, typing and organizing the code.

It is mandatory for the entire team.

---

## 1️. Official Project Tools

The project uses:

- Vue 3

- TypeScript

- ESLint

- Prettier

These tools guarantee:

- Consistent code

- Technical quality

- Good practices

- Orderly collaborative work

---

## 2️. Prettier (Automatic Format)

**What does he do? **

- Automatic indentation

- Consistent use of quotation marks

- Organization of lines

- Uniform spacing

**When to use it? **

Always before making a commit.

**Execute:**

```bash

npm run format

```

## 3️. ESLint (Quality and Good Practices)

### What does it valid?

- Unused variables

- Common mistakes

- Bad practices

- Incorrect typing

- Use of `any`

### Execute:

```bash

npm run lint

```

## 5️. Mandatory typing

All functions must define:

Type of parameters

Return type

No implicit typing allowed

Correct example:

Function getPetById(id: number): PetInterface | undefined {

It is not necessary to type obvious values

## 6️. Typed Roles

Roles should be defined as type:

Export type Role = "admin" | "user" | "guest";

Loose strings such as "Admin" or "user" are not allowed.

## 7️. Organization of Imports

Mandatory rules:

Externals first

Interns after (@/)

Alphabetical order

Separated by comments
// External

// Internal


## 8️. Project Structure

Src/

├─ interfaces/

├─ services/

├─ stores/

├─ components/

├─ views/

├─ router/

├─ useful/

## 9️. Dummy Data (Required)

When loading the application for the first time:

Fictitious data must be generated.

They must be stored in LocalStorage.

They must allow CRUD to be tested immediately.

## 10. Before doing Push

Always run:

npm run format

npm run lint

If the code does not comply with this guide, it must be corrected before the push.