# 16.4 Styling and Layout

React Native doesn't use CSS — it uses a JavaScript-based styling system that closely mirrors CSS Flexbox. The default flex direction is **column** (not row like web), and there's no cascading. In this lesson, we'll master RN styling, responsive design, platform-specific styles, and set up NativeWind (Tailwind CSS for React Native).

## 📺 Recommended Videos

- [NativeWind — Tailwind for React Native — Simon Grimm](https://www.youtube.com/watch?v=VKmMqOsRuns)

---

## StyleSheet.create

The standard way to define styles in React Native. It validates styles at creation time and optimizes performance.

```typescript
import { View, Text, StyleSheet } from 'react-native';

export function StyledCard(): JSX.Element {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Card Title</Text>
      <Text style={styles.description}>Card description goes here</Text>
    </View>
  );
}

// Multiple styles can be combined with arrays
export function HighlightedCard(): JSX.Element {
  return (
    <View style={[styles.card, styles.highlighted]}>
      <Text style={[styles.title, { color: '#fff' }]}>Featured</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#fff',
    borderRadius: 12,
    padding: 16,
    marginVertical: 8,
    marginHorizontal: 16,
    // Shadow for iOS
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 8,
    // Shadow for Android
    elevation: 4,
  },
  highlighted: {
    backgroundColor: '#007AFF',
  },
  title: {
    fontSize: 18,
    fontWeight: '700',
    color: '#1a1a1a',
    marginBottom: 4,
  },
  description: {
    fontSize: 14,
    color: '#666',
    lineHeight: 20,
  },
});
```

---

## Flexbox (Default: Column)

React Native uses Flexbox for layout, but with different defaults than the web:

| Property | Web Default | React Native Default |
|----------|------------|---------------------|
| flexDirection | row | **column** |
| alignItems | stretch | stretch |
| flexShrink | 1 | 0 |
| position | static | relative |

```typescript
import { View, Text, StyleSheet } from 'react-native';

export function FlexExamples(): JSX.Element {
  return (
    <View style={styles.container}>
      {/* Row layout */}
      <View style={styles.row}>
        <View style={[styles.box, { backgroundColor: '#FF6B6B' }]} />
        <View style={[styles.box, { backgroundColor: '#4ECDC4' }]} />
        <View style={[styles.box, { backgroundColor: '#45B7D1' }]} />
      </View>

      {/* Space between */}
      <View style={styles.spaceBetween}>
        <Text>Left</Text>
        <Text>Right</Text>
      </View>

      {/* Centering */}
      <View style={styles.centered}>
        <Text>I'm centered!</Text>
      </View>

      {/* Flex grow */}
      <View style={styles.row}>
        <View style={[styles.box, { flex: 1, backgroundColor: '#FF6B6B' }]} />
        <View style={[styles.box, { flex: 2, backgroundColor: '#4ECDC4' }]} />
        <View style={[styles.box, { flex: 1, backgroundColor: '#45B7D1' }]} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, gap: 16 },
  row: { flexDirection: 'row', gap: 8 },
  box: { width: 60, height: 60, borderRadius: 8 },
  spaceBetween: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingHorizontal: 16,
  },
  centered: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```

---

## Platform-Specific Styles

Handle iOS and Android differences with `Platform`:

```typescript
import { View, Text, StyleSheet, Platform } from 'react-native';

export function PlatformStyles(): JSX.Element {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Cross-Platform Component</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16,
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.1,
        shadowRadius: 8,
      },
      android: {
        elevation: 4,
      },
    }),
  },
  title: {
    fontSize: 18,
    fontWeight: Platform.OS === 'ios' ? '600' : '700',
    // Android doesn't support all font weights
  },
});

// Platform-specific files:
// Button.ios.tsx — used on iOS
// Button.android.tsx — used on Android
// React Native auto-resolves the correct file
```

---

## Dimensions and Responsive Design

```typescript
import { View, Text, StyleSheet, Dimensions, useWindowDimensions } from 'react-native';

// Static dimensions (don't update on rotation)
const { width: SCREEN_WIDTH, height: SCREEN_HEIGHT } = Dimensions.get('window');

export function ResponsiveLayout(): JSX.Element {
  // Dynamic dimensions (updates on rotation/resize)
  const { width, height } = useWindowDimensions();
  const isLandscape = width > height;
  const numColumns = width > 600 ? 3 : 2;

  return (
    <View style={styles.container}>
      <View
        style={[
          styles.hero,
          { height: height * 0.3 }, // 30% of screen height
        ]}
      >
        <Text style={styles.heroText}>
          {isLandscape ? 'Landscape' : 'Portrait'}
        </Text>
      </View>

      <View style={[styles.grid, { flexDirection: isLandscape ? 'row' : 'column' }]}>
        <View style={[styles.gridItem, { width: width / numColumns - 24 }]} />
        <View style={[styles.gridItem, { width: width / numColumns - 24 }]} />
        <View style={[styles.gridItem, { width: width / numColumns - 24 }]} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  hero: { backgroundColor: '#007AFF', justifyContent: 'center', alignItems: 'center' },
  heroText: { color: '#fff', fontSize: 24, fontWeight: 'bold' },
  grid: { flexWrap: 'wrap', padding: 16, gap: 8 },
  gridItem: { height: 100, backgroundColor: '#f0f0f0', borderRadius: 8 },
});
```

---

## NativeWind (Tailwind for React Native)

NativeWind brings Tailwind CSS utility classes to React Native. It compiles to StyleSheet objects at build time.

### Setup

```bash
# Install NativeWind v4
npm install nativewind tailwindcss react-native-reanimated react-native-safe-area-context

# Create tailwind config
npx tailwindcss init
```

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './app/**/*.{js,jsx,ts,tsx}',
    './components/**/*.{js,jsx,ts,tsx}',
  ],
  presets: [require('nativewind/preset')],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

```javascript
// babel.config.js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ['babel-preset-expo', { jsxImportSource: 'nativewind' }],
      'nativewind/babel',
    ],
  };
};
```

```css
/* global.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Usage

```typescript
import { View, Text, Pressable, Image } from 'react-native';

export function NativeWindCard(): JSX.Element {
  return (
    <View className="bg-white rounded-xl p-4 mx-4 my-2 shadow-md">
      <Image
        source={{ uri: 'https://via.placeholder.com/400x200' }}
        className="w-full h-48 rounded-lg"
      />
      <Text className="text-xl font-bold text-gray-900 mt-3">
        Card Title
      </Text>
      <Text className="text-sm text-gray-500 mt-1">
        Card description with Tailwind styling
      </Text>
      <Pressable className="bg-blue-500 rounded-lg py-3 mt-4 active:bg-blue-600">
        <Text className="text-white text-center font-semibold">
          Read More
        </Text>
      </Pressable>
    </View>
  );
}

// Responsive + platform-specific with NativeWind
export function ResponsiveNativeWind(): JSX.Element {
  return (
    <View className="flex-1 p-4 md:p-8">
      <View className="flex-col md:flex-row gap-4">
        <View className="flex-1 bg-red-100 p-4 rounded-lg ios:shadow-md android:elevation-4">
          <Text className="text-lg font-bold">Box 1</Text>
        </View>
        <View className="flex-1 bg-blue-100 p-4 rounded-lg">
          <Text className="text-lg font-bold">Box 2</Text>
        </View>
      </View>
    </View>
  );
}
```

---

## Dark Mode with useColorScheme

```typescript
import { View, Text, useColorScheme, StyleSheet } from 'react-native';

// With StyleSheet
export function ThemedScreen(): JSX.Element {
  const colorScheme = useColorScheme(); // 'light' | 'dark' | null
  const isDark = colorScheme === 'dark';

  return (
    <View style={[styles.container, isDark && styles.containerDark]}>
      <Text style={[styles.text, isDark && styles.textDark]}>
        Current theme: {colorScheme}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, backgroundColor: '#fff' },
  containerDark: { backgroundColor: '#1a1a1a' },
  text: { fontSize: 16, color: '#333' },
  textDark: { color: '#e0e0e0' },
});

// With NativeWind (much simpler)
export function NativeWindDarkMode(): JSX.Element {
  return (
    <View className="flex-1 p-4 bg-white dark:bg-gray-900">
      <Text className="text-lg text-gray-900 dark:text-gray-100">
        Automatically adapts to system theme!
      </Text>
      <View className="mt-4 p-4 bg-gray-100 dark:bg-gray-800 rounded-lg">
        <Text className="text-gray-700 dark:text-gray-300">
          Card content
        </Text>
      </View>
    </View>
  );
}
```

### Theme Context for Manual Control

```typescript
// contexts/ThemeContext.tsx
import { createContext, useContext, useState } from 'react';
import { useColorScheme } from 'react-native';

type Theme = 'light' | 'dark' | 'system';

interface ThemeContextType {
  theme: Theme;
  isDark: boolean;
  setTheme: (theme: Theme) => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const systemScheme = useColorScheme();
  const [theme, setTheme] = useState<Theme>('system');

  const isDark = theme === 'system' ? systemScheme === 'dark' : theme === 'dark';

  return (
    <ThemeContext.Provider value={{ theme, isDark, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme(): ThemeContextType {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}
```

---

## Common Layout Patterns

```typescript
import { View, Text, StyleSheet } from 'react-native';

// Header - Content - Footer pattern
export function ScreenLayout(): JSX.Element {
  return (
    <View style={layoutStyles.screen}>
      <View style={layoutStyles.header}>
        <Text style={layoutStyles.headerTitle}>Header</Text>
      </View>
      <View style={layoutStyles.content}>
        <Text>Main content area (flex: 1 takes remaining space)</Text>
      </View>
      <View style={layoutStyles.footer}>
        <Text>Footer</Text>
      </View>
    </View>
  );
}

const layoutStyles = StyleSheet.create({
  screen: { flex: 1 },
  header: { height: 60, backgroundColor: '#007AFF', justifyContent: 'center', paddingHorizontal: 16 },
  headerTitle: { color: '#fff', fontSize: 18, fontWeight: 'bold' },
  content: { flex: 1, padding: 16 },
  footer: { height: 50, backgroundColor: '#f8f8f8', justifyContent: 'center', alignItems: 'center', borderTopWidth: 1, borderTopColor: '#eee' },
});
```

---

## Summary

- React Native uses `StyleSheet.create` for styles — no CSS files
- Flexbox is the layout system, with **column** as the default direction
- Use `Platform.OS` and `Platform.select` for platform-specific styles
- `useWindowDimensions()` gives reactive screen dimensions for responsive layouts
- **NativeWind** brings Tailwind utility classes to RN — great for rapid styling
- `useColorScheme()` detects system dark/light mode
- Combine styles with arrays: `style={[baseStyle, conditionalStyle]}`

---

**Next:** [16.5 Data Fetching and APIs →](16-05-Data-Fetching-APIs)
