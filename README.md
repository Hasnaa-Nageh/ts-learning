# TypeScript Study Notes

Personal recap notes — Stages 1 to 9. For use with Node.js/Express/Mongoose/Zod projects, written using ESM (`import`/`export`, `"module": "NodeNext"`).

---

## Stage 1 — Why TypeScript / Setup

- TypeScript checks types **while writing code**, not just at runtime. Compiles down to plain JS in the end.
- `tsc` is the compiler. `tsx` (preferred here over `ts-node` because we use ESM) runs `.ts` files directly during development.
- `"strict": true` in `tsconfig.json` turns on all the important safety checks — always use it.

**Install (ESM setup):**
```
npm install -D typescript tsx @types/node
npx tsc --init
```

**package.json:**
```json
{ "type": "module" }
```

**tsconfig.json (key options):**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "dist",
    "rootDir": "src",
    "esModuleInterop": true
  }
}
```

**ESM gotcha:** relative imports need `.js` extension even in `.ts` files:
```ts
import { greet } from "./greet.js"; // source file is greet.ts
```

**Run a file:**
```
npx tsx src/index.ts
```

---

## Stage 2 — Core Types

```ts
let name: string = "Ahmed";
let age: number = 25;
let isActive: boolean = true;
let tags: string[] = ["admin", "editor"];
```

- **Inference:** `let city = "Cairo"` — TS infers `string` automatically; usually skip explicit typing when a value is assigned.
- **`any` vs `unknown`:** `any` disables type checking entirely (avoid it). `unknown` accepts anything but forces you to check the type before using it.
- **Union types:** `let id: string | number;`
- **Literal types:** `let status: "active" | "inactive" | "banned";` — restricts to exact allowed values.

---

## Stage 3 — Functions

```ts
function add(a: number, b: number): number {
  return a + b;
}

function greet(name: string, title?: string) { ... }        // optional param
function createUser(name: string, role: string = "customer") { ... } // default param

function logMessage(message: string): void { ... } // no return value

let multiply: (a: number, b: number) => number; // function type for a variable
```

- `?` = param may be omitted (becomes `T | undefined`).
- `= value` = param gets a fallback if omitted.
- Overloads exist (different signatures per input type) — rarely needed, just recognize them.

---

## Stage 4 — Interfaces & Type Aliases

```ts
interface User {
  readonly _id: string;
  name: string;
  phone?: string; // optional
}

interface Employee extends User {
  salary: number;
}

type ID = string | number;          // type alias for a union
type Status = "active" | "banned";  // type alias for literal union
```

- Use `interface` for object shapes (maps to Mongoose-style models/DTOs).
- Use `type` for unions, primitive aliases, or combining types.
- Index signature for flexible keys: `interface Settings { [key: string]: boolean }`

---

## Stage 5 — Classes & OOP

```ts
class Product {
  constructor(
    public name: string,
    private price: number,
    protected stock: number
  ) {}

  getPrice(): number {
    return this.price;
  }
}

interface Payable {
  getPrice(): number;
}

class DigitalProduct extends Product implements Payable {
  constructor(name: string, price: number, public downloadUrl: string) {
    super(name, price);
  }
}

abstract class Vehicle {
  abstract getFuelType(): string; // subclasses must implement
}
```

- `public` (default) / `private` (class only) / `protected` (class + subclasses).
- Parameter properties = shorthand to declare + assign in the constructor.
- `implements` = class must satisfy an interface's shape.
- `extends` = inheritance; must call `super(...)` first in subclass constructor.
- `abstract class` can't be instantiated directly.

---

## Stage 6 — Generics

```ts
function wrapInArray<T>(value: T): T[] {
  return [value];
}

interface ApiResponse<T = unknown> {
  success: boolean;
  data: T;
}

class Repository<T> {
  private items: T[] = [];
  add(item: T): void { this.items.push(item); }
  getAll(): T[] { return this.items; }
}

interface HasId {
  id: string;
}

function printId<T extends HasId>(item: T): void {
  console.log(item.id);
}
```

- `T` is a placeholder for a type, filled in based on what's passed/used.
- Constraints (`T extends HasId`) limit what `T` can be, so you can safely use properties on it.
- Default generics (`T = unknown`) apply when the caller doesn't specify one.

---

## Stage 7 — Advanced Types

```ts
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
}

type UserUpdate  = Partial<User>;             // all props optional
type UserPreview = Pick<User, "id" | "name">; // only listed props
type SafeUser    = Omit<User, "password">;    // everything except listed props
type RolePerms   = Record<"admin" | "editor", boolean>; // fixed keys, same value type

// Mapped type (how Partial etc. work under the hood)
type Flags = { [K in "darkMode" | "notifications"]: boolean };

// Conditional type
type IsString<T> = T extends string ? "yes" : "no";

// Template literal type
type Role = "admin" | "editor";
type Permission = `${Role}:read` | `${Role}:write`;
```

- Daily-use ones: `Partial`, `Pick`, `Omit`, `Record`.
- Conditional/template literal types: mostly for recognizing them in library code.

---

## Stage 8 — Modules & Declaration Files

```ts
// named exports (preferred over default exports)
export interface User { id: string; name: string; }
export function createUser(name: string): User { ... }

import { User, createUser } from "./user.js";
```

- `.d.ts` files hold only type info, no logic — used for typing plain-JS libraries.
- Library types: check `node_modules/<package>` first, else `npm install -D @types/<package>`.
- `declare module` — extend an existing module's types (e.g. adding `req.user` to Express's `Request`):

```ts
// types/express.d.ts
declare module "express-serve-static-core" {
  interface Request {
    user?: { id: string; role: string };
  }
}
```

---

## Stage 9 — TypeScript with Express, Mongoose, Zod

**Express:**
```
npm install -D @types/express
```
```ts
import { Request, Response, NextFunction } from "express";

interface ProductParams { id: string; }
interface CreateProductBody { name: string; price: number; }

app.get("/products/:id", (req: Request<ProductParams>, res: Response) => {
  const productId = req.params.id; // typed as string
});

app.post("/products", (req: Request<{}, {}, CreateProductBody>, res: Response) => {
  const { name, price } = req.body; // fully typed
});

function logRequest(req: Request, res: Response, next: NextFunction) {
  console.log(`${req.method} ${req.path}`);
  next();
}
```

**Mongoose:**
```ts
import { Schema, model, Document } from "mongoose";

interface IProduct extends Document {
  name: string;
  price: number;
  stock: number;
}

const productSchema = new Schema<IProduct>({
  name: { type: String, required: true },
  price: { type: Number, required: true },
  stock: { type: Number, default: 0 },
});

const Product = model<IProduct>("Product", productSchema);
```

**Zod (schema-first typing):**
```ts
import { z } from "zod";

const createProductSchema = z.object({
  name: z.string().min(1),
  price: z.number().positive(),
});

type CreateProductInput = z.infer<typeof createProductSchema>;

app.post("/products", (req: Request, res: Response) => {
  const result = createProductSchema.safeParse(req.body);
  if (!result.success) return res.status(400).json(result.error);
  const data: CreateProductInput = result.data; // validated + typed
});
```

---

## Stage 10 — Final Project (in progress)

Plan: convert the **clinic-system** project (Node/Express/Mongoose/Zod) to TypeScript module by module, starting with the smallest module, rather than all at once.

Steps:
1. Set up TS inside clinic-system (tsconfig, package.json, ESM) alongside existing JS.
2. Convert one module fully (model → types, routes → typed Request/Response, Zod schemas → `z.infer`).
3. Confirm it runs correctly before moving to the next module.
4. Repeat for remaining modules.
