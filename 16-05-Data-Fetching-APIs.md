# 16.5 Data Fetching and APIs

Mobile apps need to communicate with backend APIs efficiently — handling loading states, caching, pagination, and offline scenarios. TanStack Query (React Query) is the best tool for this in React Native, just like on the web. In this lesson, we'll set up a robust data fetching layer with caching, infinite scroll, and offline support.

## 📺 Recommended Videos

- [React Query in React Native — Galaxies.dev](https://www.youtube.com/watch?v=raEIkGSzKHs)

---

## Setup: TanStack Query + Axios

```bash
npm install @tanstack/react-query axios
npm install @react-native-community/netinfo
```

### Query Client Provider

```typescript
// providers/QueryProvider.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 minutes
      gcTime: 1000 * 60 * 30, // 30 minutes (formerly cacheTime)
      retry: 2,
      refetchOnWindowFocus: false, // not useful in mobile
    },
  },
});

export function QueryProvider({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}
```

### Axios Instance

```typescript
// lib/api.ts
import axios from 'axios';

export const api = axios.create({
  baseURL: 'https://jsonplaceholder.typicode.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor — attach auth token
api.interceptors.request.use((config) => {
  // Get token from secure storage
  // const token = await SecureStore.getItemAsync('token');
  // if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Response interceptor — handle errors globally
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Handle token expiry — redirect to login
    }
    return Promise.reject(error);
  }
);
```

---

## useQuery — Fetching Data

```typescript
// hooks/usePosts.ts
import { useQuery } from '@tanstack/react-query';
import { api } from '../lib/api';

interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

export function usePosts() {
  return useQuery<Post[]>({
    queryKey: ['posts'],
    queryFn: async () => {
      const { data } = await api.get<Post[]>('/posts?_limit=20');
      return data;
    },
  });
}

export function usePost(postId: number) {
  return useQuery<Post>({
    queryKey: ['posts', postId],
    queryFn: async () => {
      const { data } = await api.get<Post>(`/posts/${postId}`);
      return data;
    },
    enabled: postId > 0, // Only fetch when we have an ID
  });
}
```

### Using in a Component

```typescript
// screens/PostsScreen.tsx
import { View, Text, FlatList, ActivityIndicator, StyleSheet, Pressable } from 'react-native';
import { usePosts } from '../hooks/usePosts';

export default function PostsScreen(): JSX.Element {
  const { data: posts, isLoading, isError, error, refetch, isRefetching } = usePosts();

  if (isLoading) {
    return (
      <View style={styles.center}>
        <ActivityIndicator size="large" color="#007AFF" />
        <Text style={styles.loadingText}>Loading posts...</Text>
      </View>
    );
  }

  if (isError) {
    return (
      <View style={styles.center}>
        <Text style={styles.errorText}>Error: {error.message}</Text>
        <Pressable style={styles.retryButton} onPress={() => refetch()}>
          <Text style={styles.retryText}>Retry</Text>
        </Pressable>
      </View>
    );
  }

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id.toString()}
      renderItem={({ item }) => (
        <View style={styles.postCard}>
          <Text style={styles.title}>{item.title}</Text>
          <Text style={styles.body} numberOfLines={2}>{item.body}</Text>
        </View>
      )}
      refreshing={isRefetching}
      onRefresh={refetch}
    />
  );
}

const styles = StyleSheet.create({
  center: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 16 },
  loadingText: { marginTop: 8, color: '#666' },
  errorText: { color: '#FF3B30', fontSize: 16, marginBottom: 12 },
  retryButton: { backgroundColor: '#007AFF', paddingHorizontal: 24, paddingVertical: 12, borderRadius: 8 },
  retryText: { color: '#fff', fontWeight: '600' },
  postCard: { padding: 16, borderBottomWidth: 1, borderBottomColor: '#eee' },
  title: { fontSize: 16, fontWeight: '600', marginBottom: 4 },
  body: { fontSize: 14, color: '#666' },
});
```

---

## useMutation — Creating/Updating Data

```typescript
// hooks/useCreatePost.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '../lib/api';

interface CreatePostInput {
  title: string;
  body: string;
  userId: number;
}

interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

export function useCreatePost() {
  const queryClient = useQueryClient();

  return useMutation<Post, Error, CreatePostInput>({
    mutationFn: async (newPost) => {
      const { data } = await api.post<Post>('/posts', newPost);
      return data;
    },
    onSuccess: (newPost) => {
      // Invalidate and refetch posts list
      queryClient.invalidateQueries({ queryKey: ['posts'] });

      // Or optimistically add to cache
      queryClient.setQueryData<Post[]>(['posts'], (old) => {
        return old ? [newPost, ...old] : [newPost];
      });
    },
    onError: (error) => {
      console.error('Failed to create post:', error.message);
    },
  });
}
```

### Using the Mutation

```typescript
// screens/CreatePostScreen.tsx
import { View, TextInput, Pressable, Text, StyleSheet, Alert } from 'react-native';
import { useState } from 'react';
import { useCreatePost } from '../hooks/useCreatePost';

export default function CreatePostScreen(): JSX.Element {
  const [title, setTitle] = useState('');
  const [body, setBody] = useState('');
  const { mutate, isPending } = useCreatePost();

  const handleSubmit = () => {
    if (!title.trim() || !body.trim()) {
      Alert.alert('Error', 'Please fill in all fields');
      return;
    }

    mutate(
      { title, body, userId: 1 },
      {
        onSuccess: () => {
          Alert.alert('Success', 'Post created!');
          setTitle('');
          setBody('');
        },
        onError: (error) => {
          Alert.alert('Error', error.message);
        },
      }
    );
  };

  return (
    <View style={styles.container}>
      <TextInput
        style={styles.input}
        value={title}
        onChangeText={setTitle}
        placeholder="Post title"
      />
      <TextInput
        style={[styles.input, styles.bodyInput]}
        value={body}
        onChangeText={setBody}
        placeholder="Post body"
        multiline
        numberOfLines={4}
      />
      <Pressable
        style={[styles.button, isPending && styles.buttonDisabled]}
        onPress={handleSubmit}
        disabled={isPending}
      >
        <Text style={styles.buttonText}>
          {isPending ? 'Creating...' : 'Create Post'}
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  input: { borderWidth: 1, borderColor: '#ddd', borderRadius: 8, padding: 12, marginBottom: 12, fontSize: 16 },
  bodyInput: { height: 120, textAlignVertical: 'top' },
  button: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8, alignItems: 'center' },
  buttonDisabled: { opacity: 0.6 },
  buttonText: { color: '#fff', fontSize: 16, fontWeight: '600' },
});
```

---

## Infinite Scroll with useInfiniteQuery

```typescript
// hooks/useInfinitePosts.ts
import { useInfiniteQuery } from '@tanstack/react-query';
import { api } from '../lib/api';

interface Post {
  id: number;
  title: string;
  body: string;
}

const PAGE_SIZE = 10;

export function useInfinitePosts() {
  return useInfiniteQuery<Post[]>({
    queryKey: ['posts', 'infinite'],
    queryFn: async ({ pageParam = 1 }) => {
      const { data } = await api.get<Post[]>(
        `/posts?_page=${pageParam}&_limit=${PAGE_SIZE}`
      );
      return data;
    },
    initialPageParam: 1,
    getNextPageParam: (lastPage, allPages) => {
      // If last page has fewer items than PAGE_SIZE, no more pages
      if (lastPage.length < PAGE_SIZE) return undefined;
      return allPages.length + 1;
    },
  });
}
```

### Infinite Scroll FlatList

```typescript
// screens/InfinitePostsScreen.tsx
import { FlatList, View, Text, ActivityIndicator, StyleSheet } from 'react-native';
import { useInfinitePosts } from '../hooks/useInfinitePosts';

export default function InfinitePostsScreen(): JSX.Element {
  const {
    data,
    isLoading,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfinitePosts();

  const posts = data?.pages.flatMap((page) => page) ?? [];

  const handleEndReached = () => {
    if (hasNextPage && !isFetchingNextPage) {
      fetchNextPage();
    }
  };

  if (isLoading) {
    return <ActivityIndicator size="large" style={styles.loader} />;
  }

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id.toString()}
      renderItem={({ item }) => (
        <View style={styles.post}>
          <Text style={styles.title}>{item.title}</Text>
          <Text style={styles.body} numberOfLines={2}>{item.body}</Text>
        </View>
      )}
      onEndReached={handleEndReached}
      onEndReachedThreshold={0.5}
      ListFooterComponent={
        isFetchingNextPage ? (
          <ActivityIndicator style={styles.footer} />
        ) : null
      }
    />
  );
}

const styles = StyleSheet.create({
  loader: { flex: 1, justifyContent: 'center' },
  post: { padding: 16, borderBottomWidth: 1, borderBottomColor: '#eee' },
  title: { fontSize: 16, fontWeight: '600' },
  body: { fontSize: 14, color: '#666', marginTop: 4 },
  footer: { padding: 16 },
});
```

---

## Offline Support with NetInfo

```typescript
// hooks/useNetworkStatus.ts
import { useEffect, useState } from 'react';
import NetInfo from '@react-native-community/netinfo';
import { onlineManager } from '@tanstack/react-query';

// Auto-pause queries when offline
export function useOnlineManager() {
  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      onlineManager.setOnline(state.isConnected ?? true);
    });
    return () => unsubscribe();
  }, []);
}

// Hook to check network status in components
export function useNetworkStatus() {
  const [isConnected, setIsConnected] = useState(true);

  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener((state) => {
      setIsConnected(state.isConnected ?? true);
    });
    return () => unsubscribe();
  }, []);

  return { isConnected };
}
```

### Offline Banner Component

```typescript
// components/OfflineBanner.tsx
import { View, Text, StyleSheet } from 'react-native';
import { useNetworkStatus } from '../hooks/useNetworkStatus';

export function OfflineBanner(): JSX.Element | null {
  const { isConnected } = useNetworkStatus();

  if (isConnected) return null;

  return (
    <View style={styles.banner}>
      <Text style={styles.text}>📡 No internet connection</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  banner: {
    backgroundColor: '#FF3B30',
    padding: 8,
    alignItems: 'center',
  },
  text: { color: '#fff', fontWeight: '600' },
});
```

---

## Error and Loading State Patterns

```typescript
// components/QueryWrapper.tsx
import { View, Text, ActivityIndicator, Pressable, StyleSheet } from 'react-native';

interface QueryWrapperProps {
  isLoading: boolean;
  isError: boolean;
  error: Error | null;
  refetch: () => void;
  children: React.ReactNode;
}

export function QueryWrapper({
  isLoading,
  isError,
  error,
  refetch,
  children,
}: QueryWrapperProps): JSX.Element {
  if (isLoading) {
    return (
      <View style={styles.center}>
        <ActivityIndicator size="large" color="#007AFF" />
      </View>
    );
  }

  if (isError) {
    return (
      <View style={styles.center}>
        <Text style={styles.errorIcon}>⚠️</Text>
        <Text style={styles.errorTitle}>Something went wrong</Text>
        <Text style={styles.errorMessage}>{error?.message}</Text>
        <Pressable style={styles.retryButton} onPress={refetch}>
          <Text style={styles.retryText}>Try Again</Text>
        </Pressable>
      </View>
    );
  }

  return <>{children}</>;
}

const styles = StyleSheet.create({
  center: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 24 },
  errorIcon: { fontSize: 48, marginBottom: 12 },
  errorTitle: { fontSize: 18, fontWeight: 'bold', marginBottom: 8 },
  errorMessage: { fontSize: 14, color: '#666', textAlign: 'center', marginBottom: 16 },
  retryButton: { backgroundColor: '#007AFF', paddingHorizontal: 24, paddingVertical: 12, borderRadius: 8 },
  retryText: { color: '#fff', fontWeight: '600' },
});
```

---

## Summary

- **TanStack Query** handles caching, refetching, and state management for server data
- **useQuery** fetches and caches data; **useMutation** handles creates/updates/deletes
- **useInfiniteQuery** powers infinite scroll with automatic page management
- Set up an **Axios instance** with interceptors for auth tokens and global error handling
- Use **NetInfo** + `onlineManager` to pause queries when offline
- Always handle loading, error, and empty states for good UX
- Pull-to-refresh integrates naturally with `refetch` from useQuery

---

**Next:** [16.6 State Management →](16-06-State-Management-RN)
