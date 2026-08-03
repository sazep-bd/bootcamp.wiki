# 7.6 Authentication with NextAuth

## What is NextAuth.js?

**NextAuth.js** (now called Auth.js) is the standard authentication library for Next.js. It handles:
- OAuth (Google, GitHub, etc.)
- Credential-based login (email/password)
- Session management
- CSRF protection
- JWT or database sessions

---

## Setup

```bash
npm install next-auth @auth/prisma-adapter
```

Generate a secret:
```bash
npx auth secret
```

Add to `.env`:
```env
AUTH_SECRET=your-generated-secret
AUTH_URL=http://localhost:3000

# GitHub OAuth (optional — get from github.com/settings/developers)
GITHUB_ID=your-github-client-id
GITHUB_SECRET=your-github-client-secret
```

---

## Configuration

**src/lib/auth.js:**

```javascript
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";
import Credentials from "next-auth/providers/credentials";
import { PrismaAdapter } from "@auth/prisma-adapter";
import bcrypt from "bcrypt";
import prisma from "./prisma";

export const { handlers, signIn, signOut, auth } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    GitHub({
      clientId: process.env.GITHUB_ID,
      clientSecret: process.env.GITHUB_SECRET,
    }),
    Credentials({
      name: "Email & Password",
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        const user = await prisma.user.findUnique({
          where: { email: credentials.email },
        });

        if (!user) return null;

        const isValid = await bcrypt.compare(credentials.password, user.password);
        if (!isValid) return null;

        return { id: user.id, name: user.name, email: user.email };
      },
    }),
  ],
  session: { strategy: "jwt" },
  pages: {
    signIn: "/login",
  },
  callbacks: {
    async session({ session, token }) {
      if (token?.sub) {
        session.user.id = token.sub;
      }
      return session;
    },
  },
});
```

**src/app/api/auth/[...nextauth]/route.js:**

```javascript
import { handlers } from "@/lib/auth";
export const { GET, POST } = handlers;
```

---

## Getting the Session

### In Server Components

```jsx
import { auth } from "@/lib/auth";

export default async function DashboardPage() {
  const session = await auth();

  if (!session) {
    redirect("/login");
  }

  return (
    <div>
      <h1>Dashboard</h1>
      <p>Welcome, {session.user.name}!</p>
      <p>Email: {session.user.email}</p>
    </div>
  );
}
```

### In Client Components

```jsx
"use client";

import { useSession } from "next-auth/react";

export default function UserMenu() {
  const { data: session, status } = useSession();

  if (status === "loading") return <p>Loading...</p>;
  if (!session) return <a href="/login">Login</a>;

  return (
    <div>
      <span>{session.user.name}</span>
      <SignOutButton />
    </div>
  );
}
```

Wrap your app with the SessionProvider:

**src/app/providers.js:**

```jsx
"use client";
import { SessionProvider } from "next-auth/react";

export default function Providers({ children }) {
  return <SessionProvider>{children}</SessionProvider>;
}
```

Add to layout:
```jsx
import Providers from "./providers";

export default function RootLayout({ children }) {
  return (
    <html><body><Providers>{children}</Providers></body></html>
  );
}
```

---

## Sign In / Sign Out

```jsx
import { signIn, signOut } from "@/lib/auth";

// Server Component — sign in form
export default function LoginPage() {
  return (
    <div className="max-w-md mx-auto py-16">
      <h1 className="text-2xl font-bold mb-6">Login</h1>

      {/* OAuth */}
      <form action={async () => { "use server"; await signIn("github"); }}>
        <button className="w-full bg-gray-900 text-white py-2 rounded mb-4">
          Sign in with GitHub
        </button>
      </form>

      {/* Credentials */}
      <form action={async (formData) => {
        "use server";
        await signIn("credentials", {
          email: formData.get("email"),
          password: formData.get("password"),
          redirectTo: "/dashboard",
        });
      }}>
        <input name="email" type="email" placeholder="Email" required className="w-full mb-3 px-3 py-2 border rounded" />
        <input name="password" type="password" placeholder="Password" required className="w-full mb-3 px-3 py-2 border rounded" />
        <button className="w-full bg-blue-600 text-white py-2 rounded">Sign In</button>
      </form>
    </div>
  );
}
```

---

## Protecting Routes

Use middleware for route protection:

**src/middleware.js:**

```javascript
export { auth as middleware } from "@/lib/auth";

export const config = {
  matcher: ["/dashboard/:path*", "/posts/new"],
};
```

---

## Summary

- NextAuth handles OAuth, credentials, sessions, and security
- Configure providers in `src/lib/auth.js`
- `auth()` gets the session in Server Components
- `useSession()` gets it in Client Components
- Use middleware to protect entire route groups
- Server Actions with `signIn()`/`signOut()` for auth flows

---

**Next:** [7.7 Project: Full Stack App →](07-07-Project-Full-Stack-App)
