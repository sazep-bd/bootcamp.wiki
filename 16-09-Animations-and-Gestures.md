# 16.9 Animations and Gestures

Smooth animations and natural gestures are what separate a good mobile app from a great one. React Native Reanimated runs animations on the UI thread (not the JS thread), giving you 60fps performance. Combined with Gesture Handler, you can build swipe-to-delete, drag-and-drop, pinch-to-zoom, and complex shared transitions. In this lesson, we'll master both libraries.

## 📺 Recommended Videos

- [Reanimated 3 — Full Course — William Candillon](https://www.youtube.com/playlist?list=PLkOyNuxGl9jxB_ARphU1VdkEGIFRDLFAZ)

---

## Setup

```bash
npx expo install react-native-reanimated react-native-gesture-handler
```

```javascript
// babel.config.js — add the reanimated plugin (MUST be last)
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['react-native-reanimated/plugin'], // Must be last!
  };
};
```

```typescript
// app/_layout.tsx — wrap with GestureHandlerRootView
import { GestureHandlerRootView } from 'react-native-gesture-handler';

export default function RootLayout(): JSX.Element {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      {/* Rest of your app */}
    </GestureHandlerRootView>
  );
}
```

---

## Reanimated Basics: Shared Values

Shared values live on the UI thread — updating them doesn't trigger a React re-render.

```typescript
import { View, Pressable, Text, StyleSheet } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
  withTiming,
  withRepeat,
  withSequence,
  Easing,
} from 'react-native-reanimated';

export function SpringAnimation(): JSX.Element {
  const scale = useSharedValue(1);
  const rotation = useSharedValue(0);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { scale: scale.value },
      { rotateZ: `${rotation.value}deg` },
    ],
  }));

  const handlePress = () => {
    // Spring animation — bouncy, natural feel
    scale.value = withSpring(1.2, { damping: 4 }, () => {
      scale.value = withSpring(1);
    });

    // Timing animation — precise control
    rotation.value = withTiming(rotation.value + 360, {
      duration: 600,
      easing: Easing.bezier(0.25, 0.1, 0.25, 1),
    });
  };

  return (
    <View style={styles.container}>
      <Animated.View style={[styles.box, animatedStyle]} />
      <Pressable style={styles.button} onPress={handlePress}>
        <Text style={styles.buttonText}>Animate!</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  box: { width: 100, height: 100, backgroundColor: '#007AFF', borderRadius: 16 },
  button: { marginTop: 24, backgroundColor: '#333', paddingHorizontal: 24, paddingVertical: 12, borderRadius: 8 },
  buttonText: { color: '#fff', fontWeight: '600' },
});
```

---

## withSpring vs withTiming

```typescript
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
  withTiming,
} from 'react-native-reanimated';

export function AnimationTypes(): JSX.Element {
  const translateY = useSharedValue(0);

  const springStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: withSpring(translateY.value) }],
  }));

  const timingStyle = useAnimatedStyle(() => ({
    transform: [{
      translateY: withTiming(translateY.value, { duration: 300 }),
    }],
  }));

  // withSpring config
  const springConfig = {
    damping: 10,       // How bouncy (lower = bouncier)
    stiffness: 100,    // Speed of spring
    mass: 1,           // Weight of the element
    overshootClamping: false,  // Allow bouncing past target
  };

  // Or use withTiming for linear/eased animations
  // withTiming(targetValue, { duration: 300, easing: Easing.bezier(...) })

  return <></>;
}
```

---

## Gesture Handler: Tap, Pan, Pinch

```typescript
import { View, StyleSheet } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
} from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

export function DraggableBox(): JSX.Element {
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);
  const scale = useSharedValue(1);
  const savedTranslateX = useSharedValue(0);
  const savedTranslateY = useSharedValue(0);

  // Pan gesture (drag)
  const panGesture = Gesture.Pan()
    .onStart(() => {
      savedTranslateX.value = translateX.value;
      savedTranslateY.value = translateY.value;
    })
    .onUpdate((event) => {
      translateX.value = savedTranslateX.value + event.translationX;
      translateY.value = savedTranslateY.value + event.translationY;
    })
    .onEnd(() => {
      // Snap back to center
      translateX.value = withSpring(0);
      translateY.value = withSpring(0);
    });

  // Tap gesture (scale feedback)
  const tapGesture = Gesture.Tap()
    .onStart(() => {
      scale.value = withSpring(0.9);
    })
    .onEnd(() => {
      scale.value = withSpring(1);
    });

  // Combine gestures
  const composedGesture = Gesture.Simultaneous(panGesture, tapGesture);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.value },
      { translateY: translateY.value },
      { scale: scale.value },
    ],
  }));

  return (
    <View style={styles.container}>
      <GestureDetector gesture={composedGesture}>
        <Animated.View style={[styles.draggable, animatedStyle]} />
      </GestureDetector>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  draggable: { width: 120, height: 120, backgroundColor: '#4ECDC4', borderRadius: 16 },
});
```

---

## Pinch to Zoom

```typescript
import { View, Image, StyleSheet } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
} from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

export function PinchToZoom(): JSX.Element {
  const scale = useSharedValue(1);
  const savedScale = useSharedValue(1);

  const pinchGesture = Gesture.Pinch()
    .onStart(() => {
      savedScale.value = scale.value;
    })
    .onUpdate((event) => {
      scale.value = savedScale.value * event.scale;
    })
    .onEnd(() => {
      if (scale.value < 1) {
        scale.value = withSpring(1);
      }
      if (scale.value > 4) {
        scale.value = withSpring(4);
      }
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <View style={styles.container}>
      <GestureDetector gesture={pinchGesture}>
        <Animated.Image
          source={{ uri: 'https://picsum.photos/400/400' }}
          style={[styles.image, animatedStyle]}
        />
      </GestureDetector>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center', overflow: 'hidden' },
  image: { width: 300, height: 300, borderRadius: 12 },
});
```

---

## Swipe to Delete

```typescript
import { View, Text, FlatList, StyleSheet } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withTiming,
  runOnJS,
} from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import { useState } from 'react';

interface Item {
  id: string;
  text: string;
}

function SwipeableRow({ item, onDelete }: { item: Item; onDelete: (id: string) => void }) {
  const translateX = useSharedValue(0);
  const itemHeight = useSharedValue(60);
  const opacity = useSharedValue(1);

  const panGesture = Gesture.Pan()
    .activeOffsetX([-10, 10])
    .onUpdate((event) => {
      if (event.translationX < 0) {
        translateX.value = event.translationX;
      }
    })
    .onEnd((event) => {
      if (event.translationX < -100) {
        // Delete threshold reached
        translateX.value = withTiming(-400);
        itemHeight.value = withTiming(0);
        opacity.value = withTiming(0, {}, () => {
          runOnJS(onDelete)(item.id);
        });
      } else {
        translateX.value = withTiming(0);
      }
    });

  const animatedRow = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
    height: itemHeight.value,
    opacity: opacity.value,
  }));

  return (
    <View style={rowStyles.wrapper}>
      <View style={rowStyles.deleteBackground}>
        <Text style={rowStyles.deleteText}>Delete</Text>
      </View>
      <GestureDetector gesture={panGesture}>
        <Animated.View style={[rowStyles.item, animatedRow]}>
          <Text style={rowStyles.text}>{item.text}</Text>
        </Animated.View>
      </GestureDetector>
    </View>
  );
}

export function SwipeList(): JSX.Element {
  const [items, setItems] = useState<Item[]>([
    { id: '1', text: 'Buy groceries' },
    { id: '2', text: 'Walk the dog' },
    { id: '3', text: 'Read a book' },
    { id: '4', text: 'Write code' },
  ]);

  const deleteItem = (id: string) => {
    setItems((prev) => prev.filter((item) => item.id !== id));
  };

  return (
    <FlatList
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <SwipeableRow item={item} onDelete={deleteItem} />
      )}
    />
  );
}

const rowStyles = StyleSheet.create({
  wrapper: { position: 'relative' },
  deleteBackground: { position: 'absolute', right: 0, top: 0, bottom: 0, width: '100%', backgroundColor: '#FF3B30', justifyContent: 'center', alignItems: 'flex-end', paddingRight: 20 },
  deleteText: { color: '#fff', fontWeight: 'bold' },
  item: { backgroundColor: '#fff', padding: 16, borderBottomWidth: 1, borderBottomColor: '#eee' },
  text: { fontSize: 16 },
});
```

---

## Layout Animations (Entering/Exiting)

```typescript
import { View, Text, Pressable, StyleSheet } from 'react-native';
import Animated, {
  FadeIn,
  FadeOut,
  SlideInRight,
  SlideOutLeft,
  BounceIn,
  Layout,
} from 'react-native-reanimated';
import { useState } from 'react';

export function LayoutAnimations(): JSX.Element {
  const [items, setItems] = useState([1, 2, 3, 4, 5]);

  const addItem = () => {
    setItems((prev) => [...prev, Date.now()]);
  };

  const removeItem = (id: number) => {
    setItems((prev) => prev.filter((item) => item !== id));
  };

  return (
    <View style={styles.container}>
      <Pressable style={styles.addButton} onPress={addItem}>
        <Text style={styles.addText}>+ Add Item</Text>
      </Pressable>

      {items.map((item) => (
        <Animated.View
          key={item}
          entering={SlideInRight.springify().damping(15)}
          exiting={SlideOutLeft.duration(300)}
          layout={Layout.springify()} // Smooth reordering
          style={styles.item}
        >
          <Text>Item {item}</Text>
          <Pressable onPress={() => removeItem(item)}>
            <Text style={styles.removeText}>✕</Text>
          </Pressable>
        </Animated.View>
      ))}
    </View>
  );
}

// Available entering animations:
// FadeIn, FadeInUp, FadeInDown, FadeInLeft, FadeInRight
// SlideInUp, SlideInDown, SlideInLeft, SlideInRight
// BounceIn, BounceInUp, BounceInDown
// ZoomIn, ZoomInUp, ZoomInDown
// FlipInXUp, FlipInYLeft
// StretchInX, StretchInY

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  addButton: { backgroundColor: '#007AFF', padding: 12, borderRadius: 8, marginBottom: 16, alignItems: 'center' },
  addText: { color: '#fff', fontWeight: '600' },
  item: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', backgroundColor: '#f0f0f0', padding: 16, borderRadius: 8, marginBottom: 8 },
  removeText: { fontSize: 18, color: '#FF3B30', padding: 4 },
});
```

---

## Lottie Animations

For complex animations (loading, success, onboarding), use Lottie — it renders After Effects animations.

```bash
npx expo install lottie-react-native
```

```typescript
import { View, StyleSheet } from 'react-native';
import LottieView from 'lottie-react-native';
import { useRef } from 'react';

export function SuccessAnimation(): JSX.Element {
  const animationRef = useRef<LottieView>(null);

  return (
    <View style={styles.container}>
      <LottieView
        ref={animationRef}
        source={require('../assets/animations/success.json')}
        autoPlay
        loop={false}
        style={styles.animation}
        onAnimationFinish={() => {
          console.log('Animation complete!');
        }}
      />
    </View>
  );
}

// Loading spinner with Lottie
export function LottieLoader(): JSX.Element {
  return (
    <View style={styles.container}>
      <LottieView
        source={require('../assets/animations/loading.json')}
        autoPlay
        loop
        style={{ width: 150, height: 150 }}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  animation: { width: 200, height: 200 },
});

// Get free Lottie animations from: https://lottiefiles.com
```

---

## Summary

- **Reanimated** runs animations on the UI thread — 60fps without blocking JS
- Use `useSharedValue` + `useAnimatedStyle` for performant animated components
- **withSpring** gives natural, bouncy animations; **withTiming** gives precise control
- **Gesture Handler** provides native-quality gesture recognition (pan, pinch, tap)
- Combine gestures with `Gesture.Simultaneous()` or `Gesture.Race()`
- **Layout animations** (entering/exiting) animate list changes automatically
- Use **Lottie** for complex pre-designed animations (loading, success, onboarding)
- Always wrap your app in `GestureHandlerRootView`

---

**Next:** [16.10 Testing React Native →](16-10-Testing-React-Native)
