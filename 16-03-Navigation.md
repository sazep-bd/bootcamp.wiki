# 16.3 Navigation

Mobile apps are multi-screen experiences. React Navigation is the standard library for handling navigation in React Native — it gives you stack-based navigation (push/pop screens), tab bars, drawer menus, and more. In this lesson, we'll set up React Navigation and implement the most common navigation patterns.

## 📺 Recommended Videos

- [React Navigation 6 Tutorial — Net Ninja](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ixPU-QkScoRBVxtPPzVjrQ)

---

## Installation

```bash
# Core package
npm install @react-navigation/native

# Dependencies for Expo
npx expo install react-native-screens react-native-safe-area-context

# Stack navigator
npm install @react-navigation/native-stack

# Bottom tabs
npm install @react-navigation/bottom-tabs

# Drawer
npm install @react-navigation/drawer
npx expo install react-native-gesture-handler react-native-reanimated
```

---

## TypeScript Setup for Navigation

Define your navigation params upfront for full type safety:

```typescript
// types/navigation.ts
export type RootStackParamList = {
  Home: undefined;
  Profile: { userId: string };
  Settings: undefined;
  PostDetail: { postId: number; title: string };
};

export type RootTabParamList = {
  Feed: undefined;
  Search: undefined;
  Notifications: undefined;
  Account: undefined;
};

export type DrawerParamList = {
  MainTabs: undefined;
  Bookmarks: undefined;
  Settings: undefined;
};
```

---

## Stack Navigator

The most fundamental navigation pattern — screens stack on top of each other like a deck of cards.

```typescript
// navigation/StackNavigator.tsx
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { NavigationContainer } from '@react-navigation/native';
import { RootStackParamList } from '../types/navigation';
import HomeScreen from '../screens/HomeScreen';
import ProfileScreen from '../screens/ProfileScreen';
import PostDetailScreen from '../screens/PostDetailScreen';

const Stack = createNativeStackNavigator<RootStackParamList>();

export default function AppNavigator(): JSX.Element {
  return (
    <NavigationContainer>
      <Stack.Navigator
        initialRouteName="Home"
        screenOptions={{
          headerStyle: { backgroundColor: '#007AFF' },
          headerTintColor: '#fff',
          headerTitleStyle: { fontWeight: 'bold' },
        }}
      >
        <Stack.Screen
          name="Home"
          component={HomeScreen}
          options={{ title: 'Feed' }}
        />
        <Stack.Screen
          name="Profile"
          component={ProfileScreen}
          options={({ route }) => ({ title: `User ${route.params.userId}` })}
        />
        <Stack.Screen
          name="PostDetail"
          component={PostDetailScreen}
          options={{ headerBackTitle: 'Back' }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### Navigating and Passing Params

```typescript
// screens/HomeScreen.tsx
import { View, Text, Pressable, FlatList, StyleSheet } from 'react-native';
import { NativeStackScreenProps } from '@react-navigation/native-stack';
import { RootStackParamList } from '../types/navigation';
import { useState, useEffect } from 'react';

type Props = NativeStackScreenProps<RootStackParamList, 'Home'>;

interface Post {
  id: number;
  title: string;
  userId: number;
}

export default function HomeScreen({ navigation }: Props): JSX.Element {
  const [posts, setPosts] = useState<Post[]>([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts?_limit=10')
      .then((res) => res.json())
      .then(setPosts);
  }, []);

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id.toString()}
      renderItem={({ item }) => (
        <Pressable
          style={styles.item}
          onPress={() =>
            navigation.navigate('PostDetail', {
              postId: item.id,
              title: item.title,
            })
          }
        >
          <Text style={styles.title}>{item.title}</Text>
          <Pressable
            onPress={() =>
              navigation.navigate('Profile', { userId: item.userId.toString() })
            }
          >
            <Text style={styles.link}>View Author</Text>
          </Pressable>
        </Pressable>
      )}
    />
  );
}

const styles = StyleSheet.create({
  item: { padding: 16, borderBottomWidth: 1, borderBottomColor: '#eee' },
  title: { fontSize: 16, fontWeight: '500' },
  link: { color: '#007AFF', marginTop: 4 },
});
```

### Receiving Params

```typescript
// screens/PostDetailScreen.tsx
import { View, Text, StyleSheet } from 'react-native';
import { NativeStackScreenProps } from '@react-navigation/native-stack';
import { RootStackParamList } from '../types/navigation';
import { useState, useEffect } from 'react';

type Props = NativeStackScreenProps<RootStackParamList, 'PostDetail'>;

export default function PostDetailScreen({ route }: Props): JSX.Element {
  const { postId, title } = route.params;
  const [body, setBody] = useState('');

  useEffect(() => {
    fetch(`https://jsonplaceholder.typicode.com/posts/${postId}`)
      .then((res) => res.json())
      .then((data) => setBody(data.body));
  }, [postId]);

  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.body}>{body}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  title: { fontSize: 22, fontWeight: 'bold', marginBottom: 12 },
  body: { fontSize: 16, lineHeight: 24, color: '#444' },
});
```

---

## Bottom Tab Navigator

The most common navigation pattern in mobile apps.

```typescript
// navigation/TabNavigator.tsx
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';
import { RootTabParamList } from '../types/navigation';
import FeedScreen from '../screens/FeedScreen';
import SearchScreen from '../screens/SearchScreen';
import NotificationsScreen from '../screens/NotificationsScreen';
import AccountScreen from '../screens/AccountScreen';

const Tab = createBottomTabNavigator<RootTabParamList>();

export default function TabNavigator(): JSX.Element {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          let iconName: keyof typeof Ionicons.glyphMap;

          switch (route.name) {
            case 'Feed':
              iconName = focused ? 'home' : 'home-outline';
              break;
            case 'Search':
              iconName = focused ? 'search' : 'search-outline';
              break;
            case 'Notifications':
              iconName = focused ? 'notifications' : 'notifications-outline';
              break;
            case 'Account':
              iconName = focused ? 'person' : 'person-outline';
              break;
            default:
              iconName = 'home-outline';
          }

          return <Ionicons name={iconName} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#007AFF',
        tabBarInactiveTintColor: 'gray',
      })}
    >
      <Tab.Screen name="Feed" component={FeedScreen} />
      <Tab.Screen name="Search" component={SearchScreen} />
      <Tab.Screen
        name="Notifications"
        component={NotificationsScreen}
        options={{ tabBarBadge: 3 }}
      />
      <Tab.Screen name="Account" component={AccountScreen} />
    </Tab.Navigator>
  );
}
```

---

## Drawer Navigator

A side menu that slides in from the edge.

```typescript
// navigation/DrawerNavigator.tsx
import { createDrawerNavigator } from '@react-navigation/drawer';
import { DrawerParamList } from '../types/navigation';
import TabNavigator from './TabNavigator';
import BookmarksScreen from '../screens/BookmarksScreen';
import SettingsScreen from '../screens/SettingsScreen';

const Drawer = createDrawerNavigator<DrawerParamList>();

export default function DrawerNavigator(): JSX.Element {
  return (
    <Drawer.Navigator
      screenOptions={{
        drawerType: 'slide',
        headerShown: false,
      }}
    >
      <Drawer.Screen
        name="MainTabs"
        component={TabNavigator}
        options={{ drawerLabel: 'Home' }}
      />
      <Drawer.Screen name="Bookmarks" component={BookmarksScreen} />
      <Drawer.Screen name="Settings" component={SettingsScreen} />
    </Drawer.Navigator>
  );
}
```

---

## Nested Navigators

Real apps combine multiple navigator types. A common pattern is Drawer > Tabs > Stack.

```typescript
// App.tsx — Full nested navigation
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { createDrawerNavigator } from '@react-navigation/drawer';

// Stack inside a tab
const HomeStack = createNativeStackNavigator();
function HomeStackNavigator(): JSX.Element {
  return (
    <HomeStack.Navigator>
      <HomeStack.Screen name="Feed" component={FeedScreen} />
      <HomeStack.Screen name="PostDetail" component={PostDetailScreen} />
      <HomeStack.Screen name="Profile" component={ProfileScreen} />
    </HomeStack.Navigator>
  );
}

// Tabs
const Tab = createBottomTabNavigator();
function TabNavigator(): JSX.Element {
  return (
    <Tab.Navigator>
      <Tab.Screen
        name="HomeTab"
        component={HomeStackNavigator}
        options={{ headerShown: false }}
      />
      <Tab.Screen name="Search" component={SearchScreen} />
      <Tab.Screen name="Account" component={AccountScreen} />
    </Tab.Navigator>
  );
}

// Root: Auth flow + main app
const RootStack = createNativeStackNavigator();
export default function App(): JSX.Element {
  const isLoggedIn = true; // from your auth state

  return (
    <NavigationContainer>
      <RootStack.Navigator screenOptions={{ headerShown: false }}>
        {isLoggedIn ? (
          <RootStack.Screen name="Main" component={TabNavigator} />
        ) : (
          <RootStack.Screen name="Auth" component={AuthStackNavigator} />
        )}
      </RootStack.Navigator>
    </NavigationContainer>
  );
}
```

---

## Deep Linking

Allow URLs to open specific screens in your app.

```typescript
// navigation/linking.ts
import { LinkingOptions } from '@react-navigation/native';
import { RootStackParamList } from '../types/navigation';

export const linking: LinkingOptions<RootStackParamList> = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Home: '',
      Profile: 'user/:userId',
      PostDetail: 'post/:postId',
      Settings: 'settings',
    },
  },
};

// Usage in NavigationContainer:
// <NavigationContainer linking={linking}>...</NavigationContainer>

// Now these URLs work:
// myapp://user/123       → Profile screen with userId: "123"
// myapp://post/456       → PostDetail screen with postId: 456
// https://myapp.com/settings → Settings screen
```

---

## useNavigation Hook

Access navigation from any component without passing props.

```typescript
import { useNavigation } from '@react-navigation/native';
import { NativeStackNavigationProp } from '@react-navigation/native-stack';
import { RootStackParamList } from '../types/navigation';
import { Pressable, Text } from 'react-native';

type NavigationProp = NativeStackNavigationProp<RootStackParamList>;

export function BackButton(): JSX.Element {
  const navigation = useNavigation<NavigationProp>();

  return (
    <Pressable onPress={() => navigation.goBack()}>
      <Text>← Go Back</Text>
    </Pressable>
  );
}
```

---

## Summary

- **React Navigation** is the standard navigation library for React Native
- **Stack Navigator** — screens push/pop like a card stack (most common)
- **Bottom Tabs** — tab bar at the bottom for top-level sections
- **Drawer** — side menu that slides in
- **Nested navigators** — combine patterns (Drawer > Tabs > Stack) for complex apps
- **TypeScript params** — define `ParamList` types for full type safety
- **Deep linking** — map URLs to screens for notifications and external links
- Pass data between screens using `navigation.navigate('Screen', { params })`

---

**Next:** [16.4 Styling and Layout →](16-04-Styling-and-Layout)
