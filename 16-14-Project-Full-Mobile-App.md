# 16.14 Project: Full Mobile App

This is your capstone project for the React Native Developer track. You'll build a complete task management app called **TaskFlow** — combining everything you've learned into a polished, production-ready mobile application. This project demonstrates your ability to ship a real app from concept to store listing.

---

## What You'll Build

**TaskFlow** — A collaborative task management app with:
- User authentication (email + biometrics)
- Task CRUD with real-time sync
- Push notifications for due tasks
- Offline support (works without internet)
- Smooth animations and gestures (swipe-to-delete, pull-to-refresh)
- Tab + Stack navigation
- Dark mode support
- Full test coverage (unit + E2E)
- CI/CD pipeline with EAS
- Published to TestFlight + Play Store internal track

---

## Architecture Decisions

| Concern | Choice | Why |
|---------|--------|-----|
| Framework | Expo (managed) | Zero native config, EAS builds |
| Language | TypeScript | Type safety, better DX |
| Navigation | React Navigation | Industry standard, type-safe |
| Data fetching | TanStack Query | Caching, offline, pagination |
| State management | Zustand + MMKV | Fast persistence, simple API |
| Forms | React Hook Form + Zod | Performant, type-safe validation |
| Styling | NativeWind | Rapid development, dark mode |
| Animations | Reanimated + Gesture Handler | 60fps, native gestures |
| Auth | Supabase | Free tier, good RN support |
| Notifications | expo-notifications | Push + local |
| Testing | Jest + RNTL + Maestro | Unit + Component + E2E |
| CI/CD | EAS + GitHub Actions | Cloud builds, OTA updates |

---

## Project Structure

```
taskflow/
├── app/                          # Expo Router (file-based navigation)
│   ├── _layout.tsx               # Root layout (providers, auth gate)
│   ├── (auth)/                   # Auth group (unauthenticated)
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── register.tsx
│   └── (tabs)/                   # Main app (authenticated)
│       ├── _layout.tsx           # Tab navigator
│       ├── index.tsx             # Tasks tab (home)
│       ├── calendar.tsx          # Calendar view
│       ├── notifications.tsx     # Notifications tab
│       └── profile.tsx           # Profile/settings tab
├── components/
│   ├── ui/                       # Generic UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Card.tsx
│   │   └── BottomSheet.tsx
│   ├── tasks/                    # Task-specific components
│   │   ├── TaskCard.tsx
│   │   ├── TaskList.tsx
│   │   ├── TaskForm.tsx
│   │   └── SwipeableTask.tsx
│   └── common/
│       ├── OfflineBanner.tsx
│       ├── ErrorBoundary.tsx
│       └── LoadingScreen.tsx
├── hooks/
│   ├── useTasks.ts               # TanStack Query hooks for tasks
│   ├── useAuth.ts                # Auth hook
│   ├── useNotifications.ts       # Push notification setup
│   ├── useNetworkStatus.ts       # Online/offline detection
│   └── useAppUpdate.ts           # OTA update check
├── stores/
│   ├── useAuthStore.ts           # Auth state (Zustand + MMKV)
│   ├── useSettingsStore.ts       # Theme, preferences
│   └── useOfflineStore.ts        # Offline queue
├── lib/
│   ├── supabase.ts               # Supabase client
│   ├── api.ts                    # Axios instance
│   ├── storage.ts                # MMKV setup
│   ├── notifications.ts          # Push notification helpers
│   └── haptics.ts                # Haptic feedback helpers
├── types/
│   ├── task.ts                   # Task types
│   ├── user.ts                   # User types
│   └── navigation.ts             # Navigation param types
├── constants/
│   └── Colors.ts                 # Theme colors
├── __tests__/                    # Test files
│   ├── components/
│   ├── hooks/
│   └── screens/
├── e2e/                          # Maestro E2E flows
│   ├── login.yaml
│   ├── create-task.yaml
│   └── complete-task.yaml
├── app.json
├── eas.json
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## Step 1: Project Setup

```bash
# Create the project
npx create-expo-app@latest taskflow --template blank-typescript

cd taskflow

# Install core dependencies
npx expo install expo-router react-native-safe-area-context react-native-screens expo-linking expo-constants expo-status-bar

# Navigation
npm install @react-navigation/native @react-navigation/bottom-tabs

# Data layer
npm install @tanstack/react-query axios zustand react-native-mmkv

# Forms
npm install react-hook-form @hookform/resolvers zod

# Styling
npm install nativewind tailwindcss
npx tailwindcss init

# Animations
npx expo install react-native-reanimated react-native-gesture-handler

# Device APIs
npx expo install expo-notifications expo-local-authentication expo-secure-store expo-haptics expo-image

# Auth
npm install @supabase/supabase-js

# Offline
npm install @react-native-community/netinfo

# Dev dependencies
npm install --save-dev @testing-library/react-native jest-expo @types/react
```

---

## Step 2: Authentication

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';
import { mmkvStorage } from './storage';

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseKey, {
  auth: {
    storage: {
      getItem: (key) => mmkvStorage.getString(key) ?? null,
      setItem: (key, value) => mmkvStorage.set(key, value),
      removeItem: (key) => mmkvStorage.delete(key),
    },
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

```typescript
// hooks/useAuth.ts
import { useState, useEffect } from 'react';
import { supabase } from '../lib/supabase';
import { useAuthStore } from '../stores/useAuthStore';
import { authenticateWithBiometrics } from '../lib/biometrics';

export function useAuth() {
  const { user, setUser, clearUser } = useAuthStore();
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Check existing session
    supabase.auth.getSession().then(({ data: { session } }) => {
      if (session?.user) {
        setUser({
          id: session.user.id,
          email: session.user.email!,
          name: session.user.user_metadata.name ?? '',
        });
      }
      setLoading(false);
    });

    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (event, session) => {
        if (session?.user) {
          setUser({
            id: session.user.id,
            email: session.user.email!,
            name: session.user.user_metadata.name ?? '',
          });
        } else {
          clearUser();
        }
      }
    );

    return () => subscription.unsubscribe();
  }, []);

  const login = async (email: string, password: string) => {
    const { error } = await supabase.auth.signInWithPassword({ email, password });
    if (error) throw error;
  };

  const register = async (email: string, password: string, name: string) => {
    const { error } = await supabase.auth.signUp({
      email,
      password,
      options: { data: { name } },
    });
    if (error) throw error;
  };

  const loginWithBiometrics = async () => {
    const success = await authenticateWithBiometrics();
    if (!success) throw new Error('Biometric authentication failed');
    // Refresh existing session
    const { error } = await supabase.auth.refreshSession();
    if (error) throw error;
  };

  const logout = async () => {
    await supabase.auth.signOut();
    clearUser();
  };

  return { user, loading, login, register, loginWithBiometrics, logout };
}
```

---

## Step 3: Task CRUD with API

```typescript
// types/task.ts
export interface Task {
  id: string;
  title: string;
  description?: string;
  completed: boolean;
  priority: 'low' | 'medium' | 'high';
  dueDate?: string;
  createdAt: string;
  userId: string;
}

export type CreateTaskInput = Pick<Task, 'title' | 'description' | 'priority' | 'dueDate'>;
export type UpdateTaskInput = Partial<CreateTaskInput> & { completed?: boolean };
```

```typescript
// hooks/useTasks.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { supabase } from '../lib/supabase';
import { Task, CreateTaskInput, UpdateTaskInput } from '../types/task';
import { useAuthStore } from '../stores/useAuthStore';
import { haptics } from '../lib/haptics';

export function useTasks() {
  const userId = useAuthStore((s) => s.user?.id);

  return useQuery<Task[]>({
    queryKey: ['tasks', userId],
    queryFn: async () => {
      const { data, error } = await supabase
        .from('tasks')
        .select('*')
        .eq('user_id', userId)
        .order('created_at', { ascending: false });

      if (error) throw error;
      return data;
    },
    enabled: !!userId,
  });
}

export function useCreateTask() {
  const queryClient = useQueryClient();
  const userId = useAuthStore((s) => s.user?.id);

  return useMutation({
    mutationFn: async (input: CreateTaskInput) => {
      const { data, error } = await supabase
        .from('tasks')
        .insert({ ...input, user_id: userId, completed: false })
        .select()
        .single();

      if (error) throw error;
      return data as Task;
    },
    onSuccess: () => {
      haptics.success();
      queryClient.invalidateQueries({ queryKey: ['tasks'] });
    },
  });
}

export function useUpdateTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ id, ...updates }: UpdateTaskInput & { id: string }) => {
      const { data, error } = await supabase
        .from('tasks')
        .update(updates)
        .eq('id', id)
        .select()
        .single();

      if (error) throw error;
      return data as Task;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['tasks'] });
    },
  });
}

export function useDeleteTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (taskId: string) => {
      const { error } = await supabase
        .from('tasks')
        .delete()
        .eq('id', taskId);

      if (error) throw error;
    },
    onSuccess: () => {
      haptics.medium();
      queryClient.invalidateQueries({ queryKey: ['tasks'] });
    },
  });
}
```

---

## Step 4: Offline Support

```typescript
// stores/useOfflineStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import { zustandMMKVStorage } from '../lib/storage';
import { CreateTaskInput, UpdateTaskInput } from '../types/task';

type OfflineAction =
  | { type: 'create'; payload: CreateTaskInput; tempId: string }
  | { type: 'update'; payload: UpdateTaskInput & { id: string } }
  | { type: 'delete'; payload: { id: string } };

interface OfflineState {
  queue: OfflineAction[];
  addToQueue: (action: OfflineAction) => void;
  removeFromQueue: (index: number) => void;
  clearQueue: () => void;
}

export const useOfflineStore = create<OfflineState>()(
  persist(
    (set) => ({
      queue: [],
      addToQueue: (action) =>
        set((state) => ({ queue: [...state.queue, action] })),
      removeFromQueue: (index) =>
        set((state) => ({ queue: state.queue.filter((_, i) => i !== index) })),
      clearQueue: () => set({ queue: [] }),
    }),
    {
      name: 'offline-queue',
      storage: createJSONStorage(() => zustandMMKVStorage),
    }
  )
);
```

```typescript
// hooks/useSyncOfflineQueue.ts
import { useEffect } from 'react';
import { useNetworkStatus } from './useNetworkStatus';
import { useOfflineStore } from '../stores/useOfflineStore';
import { supabase } from '../lib/supabase';
import { useQueryClient } from '@tanstack/react-query';

export function useSyncOfflineQueue() {
  const { isConnected } = useNetworkStatus();
  const { queue, removeFromQueue, clearQueue } = useOfflineStore();
  const queryClient = useQueryClient();

  useEffect(() => {
    if (!isConnected || queue.length === 0) return;

    const syncQueue = async () => {
      for (let i = 0; i < queue.length; i++) {
        const action = queue[i];
        try {
          switch (action.type) {
            case 'create':
              await supabase.from('tasks').insert(action.payload);
              break;
            case 'update':
              const { id, ...updates } = action.payload;
              await supabase.from('tasks').update(updates).eq('id', id);
              break;
            case 'delete':
              await supabase.from('tasks').delete().eq('id', action.payload.id);
              break;
          }
          removeFromQueue(i);
        } catch (error) {
          console.error('Failed to sync action:', error);
          break; // Stop on first failure, retry later
        }
      }
      queryClient.invalidateQueries({ queryKey: ['tasks'] });
    };

    syncQueue();
  }, [isConnected]);
}
```

---

## Step 5: Push Notifications for Due Tasks

```typescript
// hooks/useTaskNotifications.ts
import { useEffect } from 'react';
import * as Notifications from 'expo-notifications';
import { useTasks } from './useTasks';

export function useTaskNotifications() {
  const { data: tasks } = useTasks();

  useEffect(() => {
    if (!tasks) return;

    // Cancel existing scheduled notifications
    Notifications.cancelAllScheduledNotificationsAsync();

    // Schedule notifications for tasks due today
    const now = new Date();
    const todayTasks = tasks.filter((task) => {
      if (!task.dueDate || task.completed) return false;
      const dueDate = new Date(task.dueDate);
      return dueDate.toDateString() === now.toDateString() && dueDate > now;
    });

    todayTasks.forEach((task) => {
      const dueDate = new Date(task.dueDate!);
      const secondsUntilDue = Math.max(
        (dueDate.getTime() - now.getTime()) / 1000,
        60
      );

      Notifications.scheduleNotificationAsync({
        content: {
          title: 'Task Due Soon',
          body: task.title,
          data: { taskId: task.id },
          sound: true,
        },
        trigger: { seconds: secondsUntilDue },
      });
    });
  }, [tasks]);
}
```

---

## Step 6: Swipeable Task Component with Animations

```typescript
// components/tasks/SwipeableTask.tsx
import { View, Text, StyleSheet } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
  withTiming,
  runOnJS,
  FadeIn,
  Layout,
} from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import { Task } from '../../types/task';
import { haptics } from '../../lib/haptics';

interface Props {
  task: Task;
  onComplete: (id: string) => void;
  onDelete: (id: string) => void;
  onPress: (task: Task) => void;
}

export function SwipeableTask({ task, onComplete, onDelete, onPress }: Props): JSX.Element {
  const translateX = useSharedValue(0);
  const itemHeight = useSharedValue(72);

  const panGesture = Gesture.Pan()
    .activeOffsetX([-20, 20])
    .onUpdate((e) => {
      translateX.value = e.translationX;
    })
    .onEnd((e) => {
      if (e.translationX > 100) {
        // Swipe right → complete
        translateX.value = withTiming(400, {}, () => {
          itemHeight.value = withTiming(0);
          runOnJS(haptics.success)();
          runOnJS(onComplete)(task.id);
        });
      } else if (e.translationX < -100) {
        // Swipe left → delete
        translateX.value = withTiming(-400, {}, () => {
          itemHeight.value = withTiming(0);
          runOnJS(haptics.medium)();
          runOnJS(onDelete)(task.id);
        });
      } else {
        translateX.value = withSpring(0);
      }
    });

  const tapGesture = Gesture.Tap().onEnd(() => {
    runOnJS(onPress)(task);
  });

  const composed = Gesture.Race(panGesture, tapGesture);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
    height: itemHeight.value,
    opacity: itemHeight.value === 0 ? 0 : 1,
  }));

  const priorityColor = {
    high: '#FF3B30',
    medium: '#FF9500',
    low: '#34C759',
  }[task.priority];

  return (
    <Animated.View entering={FadeIn} layout={Layout.springify()}>
      {/* Background actions */}
      <View style={styles.actions}>
        <View style={[styles.action, styles.completeAction]}>
          <Text style={styles.actionText}>✓ Done</Text>
        </View>
        <View style={[styles.action, styles.deleteAction]}>
          <Text style={styles.actionText}>Delete</Text>
        </View>
      </View>

      {/* Task card */}
      <GestureDetector gesture={composed}>
        <Animated.View style={[styles.card, animatedStyle]}>
          <View style={[styles.priority, { backgroundColor: priorityColor }]} />
          <View style={styles.content}>
            <Text style={[styles.title, task.completed && styles.completed]}>
              {task.title}
            </Text>
            {task.dueDate && (
              <Text style={styles.dueDate}>
                Due: {new Date(task.dueDate).toLocaleDateString()}
              </Text>
            )}
          </View>
        </Animated.View>
      </GestureDetector>
    </Animated.View>
  );
}

const styles = StyleSheet.create({
  actions: { ...StyleSheet.absoluteFillObject, flexDirection: 'row', justifyContent: 'space-between' },
  action: { justifyContent: 'center', paddingHorizontal: 20 },
  completeAction: { backgroundColor: '#34C759', alignItems: 'flex-start' },
  deleteAction: { backgroundColor: '#FF3B30', alignItems: 'flex-end', flex: 1 },
  actionText: { color: '#fff', fontWeight: 'bold' },
  card: { backgroundColor: '#fff', flexDirection: 'row', alignItems: 'center', paddingVertical: 16, paddingHorizontal: 12, borderBottomWidth: 1, borderBottomColor: '#f0f0f0' },
  priority: { width: 4, height: 40, borderRadius: 2, marginRight: 12 },
  content: { flex: 1 },
  title: { fontSize: 16, fontWeight: '500' },
  completed: { textDecorationLine: 'line-through', color: '#999' },
  dueDate: { fontSize: 12, color: '#666', marginTop: 4 },
});
```

---

## Step 7: Testing

```typescript
// __tests__/components/TaskCard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react-native';
import { SwipeableTask } from '../../components/tasks/SwipeableTask';

const mockTask = {
  id: '1',
  title: 'Buy groceries',
  description: 'Milk, eggs, bread',
  completed: false,
  priority: 'high' as const,
  dueDate: '2024-12-25',
  createdAt: '2024-01-01',
  userId: 'user-1',
};

describe('SwipeableTask', () => {
  const mockOnComplete = jest.fn();
  const mockOnDelete = jest.fn();
  const mockOnPress = jest.fn();

  it('renders task title', () => {
    render(
      <SwipeableTask
        task={mockTask}
        onComplete={mockOnComplete}
        onDelete={mockOnDelete}
        onPress={mockOnPress}
      />
    );

    expect(screen.getByText('Buy groceries')).toBeOnTheScreen();
  });

  it('shows due date', () => {
    render(
      <SwipeableTask
        task={mockTask}
        onComplete={mockOnComplete}
        onDelete={mockOnDelete}
        onPress={mockOnPress}
      />
    );

    expect(screen.getByText(/Due:/)).toBeOnTheScreen();
  });

  it('shows strikethrough for completed tasks', () => {
    const completedTask = { ...mockTask, completed: true };
    render(
      <SwipeableTask
        task={completedTask}
        onComplete={mockOnComplete}
        onDelete={mockOnDelete}
        onPress={mockOnPress}
      />
    );

    // Verify completed styling is applied
    const title = screen.getByText('Buy groceries');
    expect(title).toHaveStyle({ textDecorationLine: 'line-through' });
  });
});
```

```yaml
# e2e/create-task.yaml (Maestro)
appId: com.yourname.taskflow
---
- launchApp:
    clearState: true
- tapOn: "Email"
- inputText: "test@example.com"
- tapOn: "Password"
- inputText: "password123"
- tapOn: "Sign In"
- assertVisible: "My Tasks"
- tapOn: "Add Task"  # FAB button
- tapOn: "Task Title"
- inputText: "Buy groceries"
- tapOn: "High"  # Priority
- tapOn: "Create Task"
- assertVisible: "Buy groceries"
```

---

## Step 8: CI/CD Pipeline

```json
// eas.json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "channel": "development"
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview"
    },
    "production": {
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "your@email.com",
        "ascAppId": "YOUR_APP_ID"
      },
      "android": {
        "track": "internal",
        "serviceAccountKeyPath": "./google-service-account.json"
      }
    }
  }
}
```

---

## What Makes This Portfolio-Worthy

1. **Real authentication** — Not just mock data, actual Supabase auth flow with biometrics
2. **Offline-first** — App works without internet, syncs when back online
3. **Production polish** — Push notifications, haptic feedback, dark mode, animations
4. **Tested** — Unit tests, component tests, and E2E flows
5. **CI/CD** — Automated builds and deployments via GitHub Actions + EAS
6. **Published** — Actually on TestFlight and Play Store internal track
7. **Clean architecture** — Separated concerns, typed throughout, reusable components

### When Showing to Employers

- Link to the TestFlight invite or Play Store listing
- Show the GitHub repo with clean commits and PR history
- Demonstrate the CI/CD pipeline (GitHub Actions tab)
- Show test coverage report
- Walk through architecture decisions and tradeoffs

---

## Track 4 Completion Checklist

```markdown
## React Native Developer — Track 4 ✓

### Core Skills
- [x] React Native + Expo setup and project structure
- [x] Core components (View, Text, FlatList, Pressable, etc.)
- [x] React Navigation (Stack, Tabs, Drawer, nested)
- [x] Styling with StyleSheet and NativeWind
- [x] Data fetching with TanStack Query
- [x] State management with Zustand + MMKV persistence
- [x] Forms with React Hook Form + Zod
- [x] Native device APIs (camera, location, notifications, biometrics)
- [x] Animations with Reanimated + Gesture Handler
- [x] Testing (Jest + RNTL + Maestro)
- [x] Performance optimization (FlatList, memo, images)
- [x] CI/CD with EAS (Build, Submit, Update)
- [x] App Store + Play Store publishing

### Capstone: TaskFlow App
- [x] Authentication (Supabase + biometrics)
- [x] Task CRUD with real database
- [x] Push notifications
- [x] Offline support with sync queue
- [x] Animations and gestures
- [x] Dark mode
- [x] Full test suite
- [x] CI/CD pipeline
- [x] Published to TestFlight + Play Store

### You're Now Ready For
- Junior/Mid React Native Developer roles
- Mobile-focused full-stack positions
- Freelance mobile app development
- Contributing to open-source RN projects
- Building and shipping your own apps
```

---

**Next:** [Home →](Home)
