# 16.6 State Management

State management in React Native follows the same patterns as React web apps. Zustand remains our go-to for global client state, but mobile adds a unique challenge: **persistence**. Unlike the web where localStorage is always available, mobile needs AsyncStorage or the faster MMKV for persisting state across app restarts. In this lesson, we'll set up Zustand with mobile persistence.

## 📺 Recommended Videos

- [Zustand in React Native — Simon Grimm](https://www.youtube.com/watch?v=AYLbFQ5gAzA)

---

## When to Use What

| State Type | Solution | Example |
|-----------|----------|---------|
| Server data | TanStack Query | Posts, users, API data |
| Local component | useState/useReducer | Form inputs, toggles |
| Global client | Zustand | Auth state, theme, cart |
| Persisted | Zustand + MMKV | User preferences, tokens |
| Navigation | React Navigation | Current screen, params |

---

## Zustand Setup (Same as Web)

```bash
npm install zustand
```

```typescript
// stores/useCounterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

### Using in Components

```typescript
// screens/CounterScreen.tsx
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { useCounterStore } from '../stores/useCounterStore';

export default function CounterScreen(): JSX.Element {
  const { count, increment, decrement, reset } = useCounterStore();

  return (
    <View style={styles.container}>
      <Text style={styles.count}>{count}</Text>
      <View style={styles.buttons}>
        <Pressable style={styles.button} onPress={decrement}>
          <Text style={styles.buttonText}>−</Text>
        </Pressable>
        <Pressable style={styles.button} onPress={increment}>
          <Text style={styles.buttonText}>+</Text>
        </Pressable>
      </View>
      <Pressable style={styles.resetButton} onPress={reset}>
        <Text style={styles.resetText}>Reset</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  count: { fontSize: 72, fontWeight: 'bold' },
  buttons: { flexDirection: 'row', gap: 16, marginTop: 24 },
  button: { width: 60, height: 60, backgroundColor: '#007AFF', borderRadius: 30, justifyContent: 'center', alignItems: 'center' },
  buttonText: { color: '#fff', fontSize: 28, fontWeight: 'bold' },
  resetButton: { marginTop: 16, padding: 12 },
  resetText: { color: '#007AFF', fontSize: 16 },
});
```

---

## AsyncStorage (Basic Persistence)

AsyncStorage is the simplest persistence solution — similar to localStorage but async.

```bash
npm install @react-native-async-storage/async-storage
```

```typescript
// stores/useSettingsStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface SettingsState {
  theme: 'light' | 'dark' | 'system';
  language: string;
  notificationsEnabled: boolean;
  setTheme: (theme: 'light' | 'dark' | 'system') => void;
  setLanguage: (language: string) => void;
  toggleNotifications: () => void;
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      theme: 'system',
      language: 'en',
      notificationsEnabled: true,
      setTheme: (theme) => set({ theme }),
      setLanguage: (language) => set({ language }),
      toggleNotifications: () =>
        set((state) => ({ notificationsEnabled: !state.notificationsEnabled })),
    }),
    {
      name: 'settings-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

---

## MMKV (Faster Alternative)

MMKV is a key-value storage developed by WeChat. It's **30x faster** than AsyncStorage because it uses memory mapping instead of SQLite.

```bash
npm install react-native-mmkv
```

```typescript
// lib/storage.ts
import { MMKV } from 'react-native-mmkv';
import { StateStorage } from 'zustand/middleware';

export const mmkvStorage = new MMKV();

// Zustand-compatible storage adapter
export const zustandMMKVStorage: StateStorage = {
  setItem: (name, value) => {
    mmkvStorage.set(name, value);
  },
  getItem: (name) => {
    return mmkvStorage.getString(name) ?? null;
  },
  removeItem: (name) => {
    mmkvStorage.delete(name);
  },
};
```

### Zustand + MMKV Persist

```typescript
// stores/useAuthStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { zustandMMKVStorage } from '../lib/storage';

interface User {
  id: string;
  email: string;
  name: string;
  avatar?: string;
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (user: User, token: string) => void;
  logout: () => void;
  updateProfile: (updates: Partial<User>) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isAuthenticated: false,

      login: (user, token) =>
        set({ user, token, isAuthenticated: true }),

      logout: () =>
        set({ user: null, token: null, isAuthenticated: false }),

      updateProfile: (updates) =>
        set((state) => ({
          user: state.user ? { ...state.user, ...updates } : null,
        })),
    }),
    {
      name: 'auth-storage',
      storage: createJSONStorage(() => zustandMMKVStorage),
      // Only persist certain fields (not functions)
      partialize: (state) => ({
        user: state.user,
        token: state.token,
        isAuthenticated: state.isAuthenticated,
      }),
    }
  )
);
```

---

## Real-World Store: Shopping Cart

```typescript
// stores/useCartStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { zustandMMKVStorage } from '../lib/storage';

interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
  image: string;
}

interface CartState {
  items: CartItem[];
  addItem: (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, quantity: number) => void;
  clearCart: () => void;
  totalItems: () => number;
  totalPrice: () => number;
}

export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({
      items: [],

      addItem: (item) =>
        set((state) => {
          const existing = state.items.find((i) => i.id === item.id);
          if (existing) {
            return {
              items: state.items.map((i) =>
                i.id === item.id ? { ...i, quantity: i.quantity + 1 } : i
              ),
            };
          }
          return { items: [...state.items, { ...item, quantity: 1 }] };
        }),

      removeItem: (id) =>
        set((state) => ({
          items: state.items.filter((i) => i.id !== id),
        })),

      updateQuantity: (id, quantity) =>
        set((state) => ({
          items: quantity <= 0
            ? state.items.filter((i) => i.id !== id)
            : state.items.map((i) => (i.id === id ? { ...i, quantity } : i)),
        })),

      clearCart: () => set({ items: [] }),

      totalItems: () =>
        get().items.reduce((sum, item) => sum + item.quantity, 0),

      totalPrice: () =>
        get().items.reduce((sum, item) => sum + item.price * item.quantity, 0),
    }),
    {
      name: 'cart-storage',
      storage: createJSONStorage(() => zustandMMKVStorage),
      partialize: (state) => ({ items: state.items }),
    }
  )
);
```

### Using the Cart Store

```typescript
// components/CartBadge.tsx
import { View, Text, StyleSheet } from 'react-native';
import { useCartStore } from '../stores/useCartStore';

export function CartBadge(): JSX.Element | null {
  const totalItems = useCartStore((state) => state.totalItems());

  if (totalItems === 0) return null;

  return (
    <View style={styles.badge}>
      <Text style={styles.badgeText}>{totalItems}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  badge: {
    position: 'absolute',
    top: -4,
    right: -4,
    backgroundColor: '#FF3B30',
    borderRadius: 10,
    width: 20,
    height: 20,
    justifyContent: 'center',
    alignItems: 'center',
  },
  badgeText: { color: '#fff', fontSize: 12, fontWeight: 'bold' },
});
```

---

## Hydration Handling

When using persist middleware, the store hydrates asynchronously. Handle this to avoid flash of default state:

```typescript
// app/_layout.tsx
import { useEffect, useState } from 'react';
import { View, ActivityIndicator } from 'react-native';
import { useAuthStore } from '../stores/useAuthStore';

export default function RootLayout(): JSX.Element {
  const [isHydrated, setIsHydrated] = useState(false);

  useEffect(() => {
    // Zustand persist fires this when hydration is complete
    const unsubscribe = useAuthStore.persist.onFinishHydration(() => {
      setIsHydrated(true);
    });

    // Check if already hydrated
    if (useAuthStore.persist.hasHydrated()) {
      setIsHydrated(true);
    }

    return () => unsubscribe();
  }, []);

  if (!isHydrated) {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <ActivityIndicator size="large" />
      </View>
    );
  }

  // Render app...
  return <>{/* navigation, providers, etc. */}</>;
}
```

---

## Local vs Global State Decision

```typescript
// ❌ Don't put in global store — this is local component state
const [searchQuery, setSearchQuery] = useState('');
const [isModalVisible, setIsModalVisible] = useState(false);
const [formData, setFormData] = useState({ name: '', email: '' });

// ✅ Do put in global store — shared across screens/components
// - Auth state (user, token)
// - Theme preference
// - Shopping cart
// - Onboarding completion status
// - Feature flags
// - Notification count

// ❌ Don't put in Zustand — this is server state
// - User profile from API → use TanStack Query
// - List of products → use TanStack Query
// - Comments on a post → use TanStack Query
```

---

## Summary

- **Zustand** works identically in React Native as on the web — same API, same patterns
- **AsyncStorage** is simple persistence but slow for frequent reads/writes
- **MMKV** is 30x faster than AsyncStorage — use it for production apps
- Use Zustand's **persist middleware** with a custom storage adapter for MMKV
- Handle **hydration** state to avoid flashing default values on app launch
- Keep server data in TanStack Query, local UI state in useState, and shared client state in Zustand
- Use `partialize` to only persist the fields you need (not functions)

---

**Next:** [16.7 Forms and Validation →](16-07-Forms-and-Validation-RN)
