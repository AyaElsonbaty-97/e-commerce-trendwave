# ESLint Error Fixes

## Critical Errors to Fix:

### 1. src/app/(pages)/allorders/page.tsx
- [x] Fix unescaped apostrophe in "haven't" → "haven&apos;t"

### 2. src/app/(pages)/cart/page.tsx
- [x] Fix non-null assertion on optional chain (line 94): `cartData?.numOfCartItems!` → `cartData?.numOfCartItems ?? 0`
- [x] Fix non-null assertion on optional chain (line 199): `cartData?.cartId!` → `cartData?.cartId ?? ''`
- [x] Replace `<img>` with Next.js `<Image>` component (line 106)

### 3. src/app/(pages)/forgot-password/_Component/ForgotPasswordForm.tsx
- [x] Fix explicit `any` types (line 45): Create proper type for response
- [x] Remove unused `err` variable (line 56)

### 4. src/app/(pages)/login/_Component/LoginForm/LoginForm.tsx
- [x] Remove unused imports: `FormDescription`, `Heading1`
- [x] Fix `let` to `const` (line 34)

### 5. src/app/(pages)/products/[id]/page.tsx
- [x] Fix `let` to `const` (line 30)

### 6. src/app/page.tsx
- [x] Fix explicit `any` type (line 14): `any[]` → proper category type
- [x] Fix unescaped apostrophe (line 121): "you're" → "you&apos;re"

### 7. src/components/CheckOut/CheckOut.tsx
- [x] Fix `let` to `const` for refs (lines 37-40)
- [x] Add missing dependency to useEffect (line 182)

### 8. src/interfaces/address.ts
- [x] Fix explicit `any` type (line 34): `any` → proper type

### 9. src/middleware.ts
- [x] Fix `let` to `const` (line 15)

### 10. src/types/next-auth.d.ts
- [x] Fix empty object type (line 23): Add proper interface or remove
