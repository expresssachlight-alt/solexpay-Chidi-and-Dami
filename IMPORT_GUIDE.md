# Angular Import Path Quick Reference Guide

## Project Directory Structure

```
src/app/
├── core/                    # Centralized services, models, guards, interceptors
├── features/               # Reusable feature components
├── pages/                  # Page-level components (routed pages)
├── shared/                 # Shared utilities, constants, helpers
├── app.ts                  # Root component
├── app.routes.ts          # Route definitions
├── app.config.ts          # App configuration
└── app.scss               # Global styles
```

## Import Rules by Folder

### ✅ Correct Import Patterns

#### 1. **From Pages → Core (Services/Models)**
```typescript
// In: src/app/pages/dashboard.component.ts
import { AuthService } from '../core/auth.service';
import { User } from '../core/auth.model';
```

#### 2. **From Pages → Features (Reusable Components)**
```typescript
// In: src/app/pages/landing.component.ts
import { Scene3DComponent } from '../features/3d-scene.component';
import { HeaderComponent } from '../features/header.component';
```

#### 3. **From Features → Core (Services/Models)**
```typescript
// In: src/app/features/header.component.ts
import { AuthService } from '../core/auth.service';
import { User } from '../core/auth.model';
```

#### 4. **Within Core (Same Folder)**
```typescript
// In: src/app/core/auth.service.ts
import { User, AuthResponse } from './auth.model';
```

#### 5. **From Pages/Features → Shared**
```typescript
// In: src/app/pages/landing.component.ts
import { CONSTANTS } from '../shared/constants';
import { HelperFunctions } from '../shared/helpers';
```

---

### ❌ INCORRECT Import Patterns (AVOID)

#### ❌ Pages trying to import from `../components/` directory (doesn't exist)
```typescript
// WRONG! - Directory is called 'features', not 'components'
import { Scene3DComponent } from '../components/3d-scene.component';
```

#### ❌ Pages trying to import from `../services/` directory (doesn't exist)
```typescript
// WRONG! - Services are in 'core', not 'services'
import { AuthService } from '../services/auth.service';
```

#### ❌ Pages trying to import from `../models/` directory (doesn't exist)
```typescript
// WRONG! - Models are in 'core', not 'models'
import { User } from '../models/auth.model';
```

#### ❌ Features using wrong paths to core
```typescript
// WRONG! - Use '../core/', not '../services/'
import { AuthService } from '../services/auth.service';  // ❌

// CORRECT
import { AuthService } from '../core/auth.service';  // ✅
```

#### ❌ Services importing with wrong path
```typescript
// WRONG! - auth.service.ts and auth.model.ts are in the same 'core' folder
import { User } from '../models/auth.model';  // ❌

// CORRECT
import { User } from './auth.model';  // ✅
```

---

## Fixed Files (April 18, 2026)

| File | Wrong → Correct |
|------|-----------------|
| `src/app/pages/landing.component.ts` | `../components/` → `../features/` |
| `src/app/pages/merchant-dashboard.component.ts` | `../services/` & `../models/` → `../core/` |
| `src/app/pages/admin-dashboard.component.ts` | `../services/` & `../models/` → `../core/` |
| `src/app/pages/dashboard.component.ts` | `../services/` & `../models/` → `../core/` |
| `src/app/features/header.component.ts` | `../services/` & `../models/` → `../core/` |
| `src/app/core/auth.service.ts` | `../models/` → `./` |

---

## Folder Responsibilities

### 📁 **core/**
- Authentication services (`auth.service.ts`)
- Core models/interfaces (`auth.model.ts`)
- HTTP interceptors (if needed)
- Route guards (if needed)
- **Rule**: Only services and models that multiple folders need

### 📁 **features/**
- Reusable UI components (Header, Footer, ChatBot, 3D Scene)
- Feature-specific components used across multiple pages
- **Rule**: Self-contained, can use services from `core/`

### 📁 **pages/**
- Page-level components (Landing, Dashboard, Admin Dashboard, etc.)
- Components used only in routing
- **Rule**: Can use features and core, but other pages shouldn't import from here

### 📁 **shared/**
- Constants, enums, utilities
- Helper functions
- Pipes, directives (if any)
- **Rule**: Non-visual, reusable code

---

## Common Mistakes to Avoid

| ❌ Mistake | ✅ Solution |
|-----------|-----------|
| `from '../components/header'` | Use `from '../features/header'` |
| `from '../services/auth'` | Use `from '../core/auth'` |
| `from '../models/user'` | Use `from '../core/auth.model'` (exports User) |
| `from '../models/auth.model'` (in core/) | Use `from './auth.model'` |
| Page importing another page | Move shared logic to core/ or features/ |
| Feature importing from pages/ | Move code to core/ or features/ |

---

## IDE Tips for Avoiding Import Errors

### VS Code Auto-Import
- When using Ctrl+Space for auto-completion, ensure the suggested path matches the rules above
- If path looks wrong, manually correct it before accepting

### TypeScript Error Messages
- **NG1010**: Unknown component reference → Check import path
- **TS2307**: Cannot find module → Check if directory/file exists in correct location

### Verification Commands
```bash
# Build to catch import errors
npm run build

# Check for unresolved imports (if using tslint)
npm run lint
```

---

## Before Committing Changes

1. ✅ Verify all import paths follow the rules above
2. ✅ Run `npm run build` to catch NG1010 errors
3. ✅ Check for any `TS2307` (Cannot find module) errors
4. ✅ Test the application: `npm start`
5. ✅ Verify no console errors in browser DevTools

---

## Testing Your Changes

```bash
# Development build (faster, more verbose)
npm start

# Production build (optimization, catches more errors)
npm run build

# Run tests
npm test
```

---

## Need Help?

If you encounter an import error:
1. Check the file you're importing FROM - what folder is it in?
2. Check the file you're importing TO - what folder is it in?
3. Verify the folder relationship in the rules above
4. Check that the file actually exists in that location

**Example debugging**:
```
Error: Cannot find module '../services/auth.service'
└─ You're in: src/app/features/header.component.ts
└─ Looking for: ../services/auth.service (doesn't exist!)
└─ Correct path: ../core/auth.service ✅
```

---

**Last Updated**: April 18, 2026  
**Status**: All import paths verified and fixed ✅
