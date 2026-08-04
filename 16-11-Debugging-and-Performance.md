# 16.11 Debugging and Performance

Mobile performance issues are more noticeable than on web — dropped frames, slow scrolling, and memory leaks directly affect user experience and app store ratings. In this lesson, we'll cover debugging tools, performance profiling, and optimization techniques specific to React Native.

## 📺 Recommended Videos

- [React Native Performance — Expo](https://www.youtube.com/watch?v=LsmwJwDGDmY)

---

## Debugging Tools

### React DevTools

Inspect the component tree, props, state, and hooks — just like web React.

```bash
# Install globally
npm install -g react-devtools

# Run it (connects to your running app)
react-devtools
```

Then shake your device or press `m` in Expo CLI to open the dev menu and connect.

### Flipper (Meta's Debugger)

Flipper provides network inspection, layout inspection, and plugin support. Works with React Native out of the box.

```bash
# Download from https://fbflipper.com
# Then install the RN plugin:
npm install --save-dev react-native-flipper
```

Flipper features:
- **Network inspector** — see all API calls, headers, and response bodies
- **Layout inspector** — visual component hierarchy
- **React DevTools** — built-in
- **Hermes debugger** — step-through debugging
- **Crash reporter** — native crash logs

### Reactotron

Alternative to Flipper with a simpler setup. Great for logging, API inspection, and state management debugging.

```bash
npm install --save-dev reactotron-react-native
```

```typescript
// lib/reactotron.ts (only in __DEV__)
import Reactotron from 'reactotron-react-native';

if (__DEV__) {
  Reactotron.configure({ name: 'My App' })
    .useReactNative({
      networking: { ignoreUrls: /symbolicate/ },
      errors: { veto: () => false },
    })
    .connect();

  // Patch console.log to show in Reactotron
  console.tron = Reactotron;
}
```

---

## Console Logging and LogBox

```typescript
// React Native shows yellow/red boxes for warnings/errors
import { LogBox } from 'react-native';

// Ignore specific warnings (use sparingly!)
LogBox.ignoreLogs([
  'Non-serializable values were found in the navigation state',
  'VirtualizedLists should never be nested',
]);

// Ignore all logs (NEVER in production)
// LogBox.ignoreAllLogs();

// Structured logging
if (__DEV__) {
  console.log('🔵 Info:', data);
  console.warn('🟡 Warning:', message);
  console.error('🔴 Error:', error);

  // Group related logs
  console.group('API Request');
  console.log('URL:', url);
  console.log('Method:', method);
  console.log('Body:', body);
  console.groupEnd();
}
```

---

## Hermes Engine

Hermes is Meta's JavaScript engine optimized for React Native. It's enabled by default in Expo SDK 50+ and new bare RN projects.

Benefits:
- **Faster startup** — bytecode precompilation
- **Lower memory** — optimized garbage collector
- **Smaller bundle** — bytecode is smaller than minified JS

```json
// app.json — Hermes is enabled by default in Expo
{
  "expo": {
    "jsEngine": "hermes"
  }
}
```

```typescript
// Check if Hermes is running
const isHermes = () => !!(global as any).HermesInternal;
console.log('Hermes enabled:', isHermes());
```

---

## Performance Profiling

### React Native Performance Monitor

```bash
# In Expo CLI, press Shift+M for dev menu
# Or shake device → "Show Perf Monitor"
```

This shows:
- **JS FPS** — JavaScript thread frame rate (should be 60)
- **UI FPS** — Native UI thread frame rate (should be 60)
- **RAM** — Memory usage

### Why Frames Drop

| Problem | Cause | Solution |
|---------|-------|----------|
| JS frame drops | Heavy computation on JS thread | Move to worklets (Reanimated) or use `InteractionManager` |
| UI frame drops | Complex layouts, too many views | Simplify view hierarchy, use `removeClippedSubviews` |
| Both drop | Too many re-renders | Memoize with `React.memo`, `useMemo`, `useCallback` |

---

## FlatList Optimization

FlatList is the most performance-critical component. Here's how to optimize it:

```typescript
import { FlatList, View, Text, StyleSheet } from 'react-native';
import { memo, useCallback, useMemo } from 'react';

interface Post {
  id: number;
  title: string;
  body: string;
}

// 1. Memoize render items
const PostItem = memo(function PostItem({ item }: { item: Post }) {
  return (
    <View style={styles.post}>
      <Text style={styles.title}>{item.title}</Text>
      <Text style={styles.body}>{item.body}</Text>
    </View>
  );
});

export function OptimizedFlatList({ posts }: { posts: Post[] }): JSX.Element {
  // 2. Memoize renderItem function
  const renderItem = useCallback(
    ({ item }: { item: Post }) => <PostItem item={item} />,
    []
  );

  // 3. Memoize keyExtractor
  const keyExtractor = useCallback((item: Post) => item.id.toString(), []);

  // 4. Use getItemLayout if items have fixed height (skips measurement)
  const getItemLayout = useCallback(
    (_: any, index: number) => ({
      length: 100, // Fixed item height
      offset: 100 * index,
      index,
    }),
    []
  );

  return (
    <FlatList
      data={posts}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      getItemLayout={getItemLayout}
      // 5. Reduce window size for memory optimization
      windowSize={5} // Default is 21, renders 5 screens worth
      // 6. Max items to render in initial batch
      initialNumToRender={10}
      // 7. Max items to render per batch (after initial)
      maxToRenderPerBatch={5}
      // 8. Time between batch renders
      updateCellsBatchingPeriod={50}
      // 9. Remove items far from viewport
      removeClippedSubviews={true}
    />
  );
}

const styles = StyleSheet.create({
  post: { height: 100, padding: 16, borderBottomWidth: 1, borderBottomColor: '#eee' },
  title: { fontSize: 16, fontWeight: '600' },
  body: { fontSize: 14, color: '#666', marginTop: 4 },
});
```

---

## memo, useMemo, useCallback

```typescript
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { memo, useMemo, useCallback, useState } from 'react';

// memo: Skip re-render if props haven't changed
const ExpensiveChild = memo(function ExpensiveChild({
  items,
  onPress,
}: {
  items: string[];
  onPress: (item: string) => void;
}) {
  console.log('ExpensiveChild rendered'); // Only when items/onPress change

  return (
    <View>
      {items.map((item) => (
        <Pressable key={item} onPress={() => onPress(item)}>
          <Text>{item}</Text>
        </Pressable>
      ))}
    </View>
  );
});

export function ParentComponent(): JSX.Element {
  const [count, setCount] = useState(0);
  const [items] = useState(['Apple', 'Banana', 'Cherry']);

  // useMemo: Cache expensive computed values
  const sortedItems = useMemo(() => {
    console.log('Sorting items...');
    return [...items].sort();
  }, [items]); // Only recompute when items change

  // useCallback: Cache function references
  const handlePress = useCallback((item: string) => {
    console.log('Pressed:', item);
  }, []); // Stable reference — won't cause child re-render

  return (
    <View style={styles.container}>
      <Text>Count: {count}</Text>
      <Pressable onPress={() => setCount((c) => c + 1)}>
        <Text>Increment (won't re-render child)</Text>
      </Pressable>

      {/* Child won't re-render when count changes */}
      <ExpensiveChild items={sortedItems} onPress={handlePress} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
});
```

---

## Image Optimization

```typescript
import { Image } from 'react-native';

// 1. Use expo-image for better performance (caching, blurhash)
import { Image as ExpoImage } from 'expo-image';

export function OptimizedImage({ uri }: { uri: string }): JSX.Element {
  return (
    <ExpoImage
      source={{ uri }}
      style={{ width: 200, height: 200 }}
      // Placeholder while loading
      placeholder={{ blurhash: 'LGF5]+Yk^6#M@-5c,1J5@[or[Q6.' }}
      // Caching strategy
      cachePolicy="memory-disk"
      // Content fit
      contentFit="cover"
      // Transition animation
      transition={200}
    />
  );
}

// 2. Use appropriate image sizes
// Don't load a 4000x4000 image for a 100x100 thumbnail
// Use image CDN parameters: ?w=200&h=200&fit=crop

// 3. Prefer WebP format (smaller than PNG/JPEG)

// 4. Install expo-image for the best performance
// npx expo install expo-image
```

---

## InteractionManager for Heavy Tasks

Defer expensive operations until after animations/transitions complete:

```typescript
import { InteractionManager } from 'react-native';
import { useEffect, useState } from 'react';

export function HeavyScreen(): JSX.Element {
  const [data, setData] = useState<any[]>([]);
  const [ready, setReady] = useState(false);

  useEffect(() => {
    // Wait for navigation transition to complete
    const task = InteractionManager.runAfterInteractions(() => {
      // Now do heavy work (large data processing, complex queries)
      const processed = processLargeDataset();
      setData(processed);
      setReady(true);
    });

    return () => task.cancel();
  }, []);

  if (!ready) {
    return <ActivityIndicator />;
  }

  return <FlatList data={data} /* ... */ />;
}
```

---

## Common Performance Pitfalls

```typescript
// ❌ BAD: Creating new objects/arrays in render
function BadList({ items }) {
  return (
    <FlatList
      data={items}
      // New object every render — causes re-render of all items
      contentContainerStyle={{ padding: 16 }}
      // New function every render
      renderItem={({ item }) => <Item item={item} />}
      // Inline object in style — new reference every render
      ListHeaderComponent={<View style={{ height: 20 }} />}
    />
  );
}

// ✅ GOOD: Stable references
const contentStyle = { padding: 16 };
const headerStyle = { height: 20 };

function GoodList({ items }) {
  const renderItem = useCallback(({ item }) => <Item item={item} />, []);

  return (
    <FlatList
      data={items}
      contentContainerStyle={contentStyle}
      renderItem={renderItem}
      ListHeaderComponent={<View style={headerStyle} />}
    />
  );
}
```

---

## Summary

- Use **React DevTools**, **Flipper**, or **Reactotron** for debugging
- **Hermes** engine is enabled by default — gives faster startup and lower memory
- Watch both **JS FPS** and **UI FPS** with the performance monitor
- Optimize FlatList with `memo`, `getItemLayout`, `windowSize`, and `removeClippedSubviews`
- Use `useCallback` and `useMemo` to prevent unnecessary re-renders in child components
- Use **expo-image** instead of `<Image>` for automatic caching and blur placeholders
- Defer heavy operations with `InteractionManager.runAfterInteractions`
- Avoid creating new objects/functions inside render — use stable references

---

**Next:** [16.12 CI/CD with EAS →](16-12-CICD-with-EAS)
