# 16.2 Core Components

React Native provides a set of built-in components that map directly to native platform views. Unlike web development where you use `<div>`, `<span>`, and `<img>`, React Native has its own component library that renders to UIKit (iOS) and Android Views. In this lesson, we'll explore every essential core component you need to build real apps.

## 📺 Recommended Videos

- [React Native Core Components — Net Ninja](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ixPU-QkScoRBVxtPPzVjrQ)

---

## Important: Not HTML

React Native components are **not** web elements. They compile to native views:

| React Native | iOS | Android | Web Equivalent |
|-------------|-----|---------|---------------|
| `<View>` | UIView | android.view | `<div>` |
| `<Text>` | UITextView | TextView | `<p>` |
| `<Image>` | UIImageView | ImageView | `<img>` |
| `<TextInput>` | UITextField | EditText | `<input>` |
| `<ScrollView>` | UIScrollView | ScrollView | `<div>` with overflow |

---

## View

The fundamental building block — a container that supports layout with Flexbox, styling, and touch handling.

```typescript
import { View, StyleSheet } from 'react-native';

export function Card({ children }: { children: React.ReactNode }): JSX.Element {
  return <View style={styles.card}>{children}</View>;
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#fff',
    borderRadius: 12,
    padding: 16,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3, // Android shadow
  },
});
```

---

## Text

All text must be wrapped in a `<Text>` component. You cannot place raw text inside a `<View>`.

```typescript
import { Text, StyleSheet } from 'react-native';

export function Typography(): JSX.Element {
  return (
    <>
      <Text style={styles.heading}>Heading Text</Text>
      <Text style={styles.body}>
        Body text with <Text style={styles.bold}>nested bold</Text> styling.
      </Text>
      <Text numberOfLines={2} ellipsizeMode="tail">
        This text will be truncated after two lines if it's too long...
      </Text>
    </>
  );
}

const styles = StyleSheet.create({
  heading: { fontSize: 24, fontWeight: 'bold', color: '#1a1a1a' },
  body: { fontSize: 16, lineHeight: 24, color: '#444' },
  bold: { fontWeight: '700' },
});
```

---

## Image

Displays images from local assets or remote URLs.

```typescript
import { Image, StyleSheet } from 'react-native';

export function Avatar({ uri }: { uri: string }): JSX.Element {
  return (
    <>
      {/* Remote image */}
      <Image source={{ uri }} style={styles.avatar} />

      {/* Local image */}
      <Image source={require('../assets/images/logo.png')} style={styles.logo} />
    </>
  );
}

const styles = StyleSheet.create({
  avatar: {
    width: 64,
    height: 64,
    borderRadius: 32,
  },
  logo: {
    width: 200,
    height: 100,
    resizeMode: 'contain', // 'cover' | 'contain' | 'stretch' | 'center'
  },
});
```

---

## ScrollView

A scrollable container. Use for content that might exceed the screen height. **Not for long lists** — use FlatList instead.

```typescript
import { ScrollView, View, Text, StyleSheet, RefreshControl } from 'react-native';
import { useState } from 'react';

export function ScrollableContent(): JSX.Element {
  const [refreshing, setRefreshing] = useState(false);

  const onRefresh = async () => {
    setRefreshing(true);
    // Fetch new data...
    await new Promise((resolve) => setTimeout(resolve, 1000));
    setRefreshing(false);
  };

  return (
    <ScrollView
      style={styles.container}
      contentContainerStyle={styles.content}
      showsVerticalScrollIndicator={false}
      refreshControl={
        <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
      }
    >
      <Text style={styles.title}>Scrollable Content</Text>
      {Array.from({ length: 20 }).map((_, i) => (
        <View key={i} style={styles.item}>
          <Text>Item {i + 1}</Text>
        </View>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  content: { padding: 16 },
  title: { fontSize: 20, fontWeight: 'bold', marginBottom: 12 },
  item: { padding: 16, backgroundColor: '#f0f0f0', marginBottom: 8, borderRadius: 8 },
});
```

---

## FlatList

The go-to component for rendering long lists efficiently. It only renders items currently visible on screen (virtualization).

```typescript
import { FlatList, View, Text, StyleSheet, ActivityIndicator } from 'react-native';
import { useState, useEffect } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

export function UserList(): JSX.Element {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((res) => res.json())
      .then((data: User[]) => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <ActivityIndicator size="large" />;

  return (
    <FlatList
      data={users}
      keyExtractor={(item) => item.id.toString()}
      renderItem={({ item }) => (
        <View style={styles.userCard}>
          <Text style={styles.name}>{item.name}</Text>
          <Text style={styles.email}>{item.email}</Text>
        </View>
      )}
      ItemSeparatorComponent={() => <View style={styles.separator} />}
      ListEmptyComponent={<Text>No users found</Text>}
      ListHeaderComponent={<Text style={styles.header}>Users</Text>}
    />
  );
}

const styles = StyleSheet.create({
  userCard: { padding: 16, backgroundColor: '#fff' },
  name: { fontSize: 16, fontWeight: '600' },
  email: { fontSize: 14, color: '#666', marginTop: 4 },
  separator: { height: 1, backgroundColor: '#e0e0e0' },
  header: { fontSize: 22, fontWeight: 'bold', padding: 16 },
});
```

---

## SectionList

Like FlatList but for grouped/sectioned data.

```typescript
import { SectionList, Text, View, StyleSheet } from 'react-native';

interface SectionData {
  title: string;
  data: string[];
}

const SECTIONS: SectionData[] = [
  { title: 'Frontend', data: ['React', 'Vue', 'Angular'] },
  { title: 'Backend', data: ['Node.js', 'Python', 'Go'] },
  { title: 'Mobile', data: ['React Native', 'Flutter', 'Swift'] },
];

export function TechList(): JSX.Element {
  return (
    <SectionList
      sections={SECTIONS}
      keyExtractor={(item, index) => item + index}
      renderItem={({ item }) => (
        <View style={styles.item}>
          <Text>{item}</Text>
        </View>
      )}
      renderSectionHeader={({ section: { title } }) => (
        <View style={styles.sectionHeader}>
          <Text style={styles.sectionTitle}>{title}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  item: { padding: 12, paddingLeft: 24 },
  sectionHeader: { padding: 12, backgroundColor: '#f4f4f4' },
  sectionTitle: { fontSize: 16, fontWeight: 'bold' },
});
```

---

## Pressable and TouchableOpacity

Pressable is the modern way to handle touch interactions. TouchableOpacity is the classic approach with built-in opacity feedback.

```typescript
import { Pressable, TouchableOpacity, Text, StyleSheet } from 'react-native';

export function Buttons(): JSX.Element {
  return (
    <>
      {/* Modern: Pressable with style feedback */}
      <Pressable
        style={({ pressed }) => [styles.button, pressed && styles.pressed]}
        onPress={() => console.log('Pressed!')}
        onLongPress={() => console.log('Long pressed!')}
      >
        <Text style={styles.buttonText}>Pressable Button</Text>
      </Pressable>

      {/* Classic: TouchableOpacity */}
      <TouchableOpacity
        style={styles.button}
        activeOpacity={0.7}
        onPress={() => console.log('Tapped!')}
      >
        <Text style={styles.buttonText}>TouchableOpacity</Text>
      </TouchableOpacity>
    </>
  );
}

const styles = StyleSheet.create({
  button: {
    backgroundColor: '#007AFF',
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
    marginVertical: 8,
  },
  pressed: { opacity: 0.7, transform: [{ scale: 0.98 }] },
  buttonText: { color: '#fff', fontWeight: '600', textAlign: 'center' },
});
```

---

## TextInput

For user text input — equivalent to HTML `<input>` and `<textarea>`.

```typescript
import { TextInput, View, Text, StyleSheet } from 'react-native';
import { useState } from 'react';

export function LoginForm(): JSX.Element {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  return (
    <View style={styles.form}>
      <Text style={styles.label}>Email</Text>
      <TextInput
        style={styles.input}
        value={email}
        onChangeText={setEmail}
        placeholder="you@example.com"
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
      />

      <Text style={styles.label}>Password</Text>
      <TextInput
        style={styles.input}
        value={password}
        onChangeText={setPassword}
        placeholder="Enter password"
        secureTextEntry
      />
    </View>
  );
}

const styles = StyleSheet.create({
  form: { padding: 16 },
  label: { fontSize: 14, fontWeight: '600', marginBottom: 4, marginTop: 12 },
  input: {
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
});
```

---

## Switch

A toggle switch for boolean values.

```typescript
import { Switch, View, Text, StyleSheet } from 'react-native';
import { useState } from 'react';

export function Settings(): JSX.Element {
  const [notifications, setNotifications] = useState(true);
  const [darkMode, setDarkMode] = useState(false);

  return (
    <View style={styles.container}>
      <View style={styles.row}>
        <Text style={styles.label}>Notifications</Text>
        <Switch
          value={notifications}
          onValueChange={setNotifications}
          trackColor={{ false: '#ccc', true: '#81b0ff' }}
          thumbColor={notifications ? '#007AFF' : '#f4f3f4'}
        />
      </View>
      <View style={styles.row}>
        <Text style={styles.label}>Dark Mode</Text>
        <Switch value={darkMode} onValueChange={setDarkMode} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16 },
  row: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', paddingVertical: 12 },
  label: { fontSize: 16 },
});
```

---

## ActivityIndicator

A loading spinner.

```typescript
import { ActivityIndicator, View, StyleSheet } from 'react-native';

export function LoadingScreen(): JSX.Element {
  return (
    <View style={styles.container}>
      <ActivityIndicator size="large" color="#007AFF" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
});
```

---

## SafeAreaView and StatusBar

Handle the notch, status bar, and home indicator areas.

```typescript
import { SafeAreaView, StatusBar, View, Text, StyleSheet } from 'react-native';

export function SafeScreen(): JSX.Element {
  return (
    <SafeAreaView style={styles.safe}>
      <StatusBar barStyle="dark-content" backgroundColor="#fff" />
      <View style={styles.content}>
        <Text>Content is safe from notches and system bars!</Text>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safe: { flex: 1, backgroundColor: '#fff' },
  content: { flex: 1, padding: 16 },
});
```

> **Tip:** For more robust safe area handling, use `react-native-safe-area-context` which provides the `useSafeAreaInsets()` hook.

---

## Putting It All Together

```typescript
import { SafeAreaView, FlatList, View, Text, Image, Pressable, StyleSheet, StatusBar } from 'react-native';
import { useState, useEffect } from 'react';

interface Post {
  id: number;
  title: string;
  body: string;
}

export default function FeedScreen(): JSX.Element {
  const [posts, setPosts] = useState<Post[]>([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts?_limit=20')
      .then((res) => res.json())
      .then(setPosts);
  }, []);

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" />
      <FlatList
        data={posts}
        keyExtractor={(item) => item.id.toString()}
        renderItem={({ item }) => (
          <Pressable
            style={({ pressed }) => [styles.post, pressed && { opacity: 0.8 }]}
            onPress={() => console.log('Navigate to post', item.id)}
          >
            <Text style={styles.postTitle}>{item.title}</Text>
            <Text style={styles.postBody} numberOfLines={2}>
              {item.body}
            </Text>
          </Pressable>
        )}
        ListHeaderComponent={
          <Text style={styles.header}>Latest Posts</Text>
        }
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#f8f9fa' },
  header: { fontSize: 28, fontWeight: 'bold', padding: 16 },
  post: { backgroundColor: '#fff', marginHorizontal: 16, marginBottom: 12, padding: 16, borderRadius: 12 },
  postTitle: { fontSize: 16, fontWeight: '600', marginBottom: 4 },
  postBody: { fontSize: 14, color: '#666', lineHeight: 20 },
});
```

---

## Summary

- React Native core components map to **native platform views**, not HTML elements
- `View` is the container, `Text` wraps all text, `Image` displays images
- Use `FlatList` (not ScrollView) for long lists — it virtualizes for performance
- `SectionList` handles grouped data with section headers
- `Pressable` is the modern touchable with fine-grained press state control
- `TextInput` handles all text input scenarios (email, password, multiline)
- Always wrap your screen in `SafeAreaView` to avoid notch/status bar overlap

---

**Next:** [16.3 Navigation →](16-03-Navigation)
