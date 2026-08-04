# 16.8 Native Device APIs

One of the biggest advantages of React Native over web apps is direct access to device hardware — camera, GPS, biometrics, haptics, and more. Expo provides a unified API layer that works on both iOS and Android without native configuration. In this lesson, we'll explore the most commonly used device APIs.

## 📺 Recommended Videos

- [Expo APIs Full Guide — Simon Grimm](https://www.youtube.com/watch?v=Yv-K-OvBFCU)

---

## Expo Modules vs Bare React Native

| Approach | Setup | Use When |
|----------|-------|----------|
| Expo modules (`expo-*`) | `npx expo install` — zero config | You're using Expo (recommended) |
| Bare RN packages | Manual linking, podfile edits | You ejected or need unsupported native code |

> All examples below use Expo modules. They work in Expo Go and development builds.

---

## expo-camera

Access the device camera for photos and video.

```bash
npx expo install expo-camera
```

```typescript
// screens/CameraScreen.tsx
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { CameraView, useCameraPermissions } from 'expo-camera';
import { useRef, useState } from 'react';

export default function CameraScreen(): JSX.Element {
  const [permission, requestPermission] = useCameraPermissions();
  const [facing, setFacing] = useState<'front' | 'back'>('back');
  const cameraRef = useRef<CameraView>(null);

  if (!permission) return <View />;

  if (!permission.granted) {
    return (
      <View style={styles.container}>
        <Text style={styles.text}>Camera access is required</Text>
        <Pressable style={styles.button} onPress={requestPermission}>
          <Text style={styles.buttonText}>Grant Permission</Text>
        </Pressable>
      </View>
    );
  }

  const takePicture = async () => {
    if (cameraRef.current) {
      const photo = await cameraRef.current.takePictureAsync({
        quality: 0.8,
      });
      console.log('Photo URI:', photo?.uri);
      // Navigate to preview screen with photo.uri
    }
  };

  const toggleFacing = () => {
    setFacing((prev) => (prev === 'back' ? 'front' : 'back'));
  };

  return (
    <View style={styles.container}>
      <CameraView ref={cameraRef} style={styles.camera} facing={facing}>
        <View style={styles.controls}>
          <Pressable style={styles.flipButton} onPress={toggleFacing}>
            <Text style={styles.buttonText}>Flip</Text>
          </Pressable>
          <Pressable style={styles.captureButton} onPress={takePicture}>
            <View style={styles.captureInner} />
          </Pressable>
        </View>
      </CameraView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  camera: { flex: 1, width: '100%' },
  text: { fontSize: 16, marginBottom: 16 },
  button: { backgroundColor: '#007AFF', padding: 12, borderRadius: 8 },
  buttonText: { color: '#fff', fontWeight: '600' },
  controls: { flex: 1, justifyContent: 'flex-end', alignItems: 'center', paddingBottom: 40 },
  flipButton: { position: 'absolute', top: 40, right: 20, backgroundColor: 'rgba(0,0,0,0.5)', padding: 10, borderRadius: 8 },
  captureButton: { width: 70, height: 70, borderRadius: 35, backgroundColor: 'rgba(255,255,255,0.3)', justifyContent: 'center', alignItems: 'center' },
  captureInner: { width: 58, height: 58, borderRadius: 29, backgroundColor: '#fff' },
});
```

---

## expo-location

Get the device's GPS coordinates or watch position changes.

```bash
npx expo install expo-location
```

```typescript
// hooks/useLocation.ts
import { useState, useEffect } from 'react';
import * as Location from 'expo-location';

interface LocationData {
  latitude: number;
  longitude: number;
  address?: string;
}

export function useLocation() {
  const [location, setLocation] = useState<LocationData | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    (async () => {
      const { status } = await Location.requestForegroundPermissionsAsync();
      if (status !== 'granted') {
        setError('Location permission denied');
        setLoading(false);
        return;
      }

      const currentLocation = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.High,
      });

      const { latitude, longitude } = currentLocation.coords;

      // Reverse geocode to get address
      const [address] = await Location.reverseGeocodeAsync({ latitude, longitude });
      const formattedAddress = address
        ? `${address.street}, ${address.city}, ${address.country}`
        : undefined;

      setLocation({ latitude, longitude, address: formattedAddress });
      setLoading(false);
    })();
  }, []);

  return { location, loading, error };
}
```

```typescript
// screens/LocationScreen.tsx
import { View, Text, StyleSheet, ActivityIndicator } from 'react-native';
import { useLocation } from '../hooks/useLocation';

export default function LocationScreen(): JSX.Element {
  const { location, loading, error } = useLocation();

  if (loading) return <ActivityIndicator size="large" />;
  if (error) return <Text style={styles.error}>{error}</Text>;

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Your Location</Text>
      <Text style={styles.coords}>
        Lat: {location?.latitude.toFixed(6)}
      </Text>
      <Text style={styles.coords}>
        Lng: {location?.longitude.toFixed(6)}
      </Text>
      {location?.address && (
        <Text style={styles.address}>{location.address}</Text>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 24 },
  title: { fontSize: 24, fontWeight: 'bold', marginBottom: 16 },
  coords: { fontSize: 16, marginBottom: 4 },
  address: { fontSize: 14, color: '#666', marginTop: 12 },
  error: { color: '#FF3B30', fontSize: 16, padding: 24 },
});
```

---

## expo-notifications (Push Notifications)

```bash
npx expo install expo-notifications expo-device expo-constants
```

```typescript
// lib/notifications.ts
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import Constants from 'expo-constants';
import { Platform } from 'react-native';

// Configure how notifications appear when app is in foreground
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
  }),
});

export async function registerForPushNotifications(): Promise<string | null> {
  if (!Device.isDevice) {
    console.warn('Push notifications only work on physical devices');
    return null;
  }

  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') {
    console.warn('Push notification permission denied');
    return null;
  }

  // Get the Expo push token
  const token = await Notifications.getExpoPushTokenAsync({
    projectId: Constants.expoConfig?.extra?.eas?.projectId,
  });

  // Android needs a notification channel
  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('default', {
      name: 'Default',
      importance: Notifications.AndroidImportance.MAX,
      vibrationPattern: [0, 250, 250, 250],
    });
  }

  return token.data;
}

// Schedule a local notification
export async function scheduleLocalNotification(
  title: string,
  body: string,
  seconds: number = 1
) {
  await Notifications.scheduleNotificationAsync({
    content: { title, body, sound: true },
    trigger: { seconds },
  });
}
```

```typescript
// hooks/useNotifications.ts
import { useEffect, useRef } from 'react';
import * as Notifications from 'expo-notifications';
import { registerForPushNotifications } from '../lib/notifications';

export function useNotifications() {
  const notificationListener = useRef<Notifications.Subscription>();
  const responseListener = useRef<Notifications.Subscription>();

  useEffect(() => {
    // Register and get push token
    registerForPushNotifications().then((token) => {
      if (token) {
        // Send token to your backend
        console.log('Push token:', token);
      }
    });

    // Listen for incoming notifications (app in foreground)
    notificationListener.current =
      Notifications.addNotificationReceivedListener((notification) => {
        console.log('Notification received:', notification);
      });

    // Listen for user tapping a notification
    responseListener.current =
      Notifications.addNotificationResponseReceivedListener((response) => {
        const data = response.notification.request.content.data;
        console.log('User tapped notification:', data);
        // Navigate to relevant screen based on data
      });

    return () => {
      notificationListener.current?.remove();
      responseListener.current?.remove();
    };
  }, []);
}
```

---

## expo-image-picker

Pick images from the gallery or take new photos.

```bash
npx expo install expo-image-picker
```

```typescript
// components/AvatarPicker.tsx
import { View, Image, Pressable, Text, StyleSheet, Alert } from 'react-native';
import * as ImagePicker from 'expo-image-picker';
import { useState } from 'react';

export function AvatarPicker(): JSX.Element {
  const [image, setImage] = useState<string | null>(null);

  const pickImage = async () => {
    Alert.alert('Choose Source', 'Where would you like to get your photo?', [
      {
        text: 'Camera',
        onPress: async () => {
          const result = await ImagePicker.launchCameraAsync({
            allowsEditing: true,
            aspect: [1, 1],
            quality: 0.8,
          });
          if (!result.canceled) setImage(result.assets[0].uri);
        },
      },
      {
        text: 'Gallery',
        onPress: async () => {
          const result = await ImagePicker.launchImageLibraryAsync({
            mediaTypes: ImagePicker.MediaTypeOptions.Images,
            allowsEditing: true,
            aspect: [1, 1],
            quality: 0.8,
          });
          if (!result.canceled) setImage(result.assets[0].uri);
        },
      },
      { text: 'Cancel', style: 'cancel' },
    ]);
  };

  return (
    <Pressable onPress={pickImage} style={styles.container}>
      {image ? (
        <Image source={{ uri: image }} style={styles.avatar} />
      ) : (
        <View style={styles.placeholder}>
          <Text style={styles.placeholderText}>+</Text>
        </View>
      )}
      <Text style={styles.label}>Tap to change photo</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  container: { alignItems: 'center', marginVertical: 16 },
  avatar: { width: 120, height: 120, borderRadius: 60 },
  placeholder: { width: 120, height: 120, borderRadius: 60, backgroundColor: '#e0e0e0', justifyContent: 'center', alignItems: 'center' },
  placeholderText: { fontSize: 40, color: '#999' },
  label: { marginTop: 8, color: '#007AFF', fontSize: 14 },
});
```

---

## expo-file-system

Read, write, and manage files on the device.

```bash
npx expo install expo-file-system
```

```typescript
// lib/fileManager.ts
import * as FileSystem from 'expo-file-system';

// Download and cache an image
export async function downloadAndCacheImage(url: string, filename: string): Promise<string> {
  const cacheDir = FileSystem.cacheDirectory + filename;

  const fileInfo = await FileSystem.getInfoAsync(cacheDir);
  if (fileInfo.exists) {
    return cacheDir; // Already cached
  }

  const download = await FileSystem.downloadAsync(url, cacheDir);
  return download.uri;
}

// Save JSON data to file
export async function saveData<T>(filename: string, data: T): Promise<void> {
  const path = FileSystem.documentDirectory + filename;
  await FileSystem.writeAsStringAsync(path, JSON.stringify(data));
}

// Read JSON data from file
export async function loadData<T>(filename: string): Promise<T | null> {
  const path = FileSystem.documentDirectory + filename;
  const fileInfo = await FileSystem.getInfoAsync(path);

  if (!fileInfo.exists) return null;

  const content = await FileSystem.readAsStringAsync(path);
  return JSON.parse(content) as T;
}
```

---

## expo-local-authentication (Biometrics)

Authenticate users with Face ID, Touch ID, or fingerprint.

```bash
npx expo install expo-local-authentication
```

```typescript
// lib/biometrics.ts
import * as LocalAuthentication from 'expo-local-authentication';

export async function checkBiometricSupport(): Promise<{
  available: boolean;
  type: string;
}> {
  const compatible = await LocalAuthentication.hasHardwareAsync();
  const enrolled = await LocalAuthentication.isEnrolledAsync();
  const types = await LocalAuthentication.supportedAuthenticationTypesAsync();

  const typeNames = types.map((t) => {
    switch (t) {
      case LocalAuthentication.AuthenticationType.FACIAL_RECOGNITION:
        return 'Face ID';
      case LocalAuthentication.AuthenticationType.FINGERPRINT:
        return 'Fingerprint';
      case LocalAuthentication.AuthenticationType.IRIS:
        return 'Iris';
      default:
        return 'Unknown';
    }
  });

  return {
    available: compatible && enrolled,
    type: typeNames.join(', '),
  };
}

export async function authenticateWithBiometrics(): Promise<boolean> {
  const result = await LocalAuthentication.authenticateAsync({
    promptMessage: 'Authenticate to continue',
    cancelLabel: 'Use Password',
    fallbackLabel: 'Use Passcode',
    disableDeviceFallback: false,
  });

  return result.success;
}
```

---

## expo-haptics

Provide tactile feedback to users.

```bash
npx expo install expo-haptics
```

```typescript
// lib/haptics.ts
import * as Haptics from 'expo-haptics';

export const haptics = {
  // Light tap (button press)
  light: () => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light),

  // Medium tap (toggle switch)
  medium: () => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium),

  // Heavy tap (drop/place item)
  heavy: () => Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy),

  // Success (task completed)
  success: () => Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success),

  // Error (validation failed)
  error: () => Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error),

  // Warning
  warning: () => Haptics.notificationAsync(Haptics.NotificationFeedbackType.Warning),

  // Selection change (picker, slider)
  selection: () => Haptics.selectionAsync(),
};
```

---

## expo-secure-store (Token Storage)

Store sensitive data like auth tokens securely (Keychain on iOS, EncryptedSharedPreferences on Android).

```bash
npx expo install expo-secure-store
```

```typescript
// lib/secureStorage.ts
import * as SecureStore from 'expo-secure-store';

const KEYS = {
  AUTH_TOKEN: 'auth_token',
  REFRESH_TOKEN: 'refresh_token',
  USER_ID: 'user_id',
} as const;

export const secureStorage = {
  async setToken(token: string): Promise<void> {
    await SecureStore.setItemAsync(KEYS.AUTH_TOKEN, token);
  },

  async getToken(): Promise<string | null> {
    return await SecureStore.getItemAsync(KEYS.AUTH_TOKEN);
  },

  async setRefreshToken(token: string): Promise<void> {
    await SecureStore.setItemAsync(KEYS.REFRESH_TOKEN, token);
  },

  async getRefreshToken(): Promise<string | null> {
    return await SecureStore.getItemAsync(KEYS.REFRESH_TOKEN);
  },

  async clearAll(): Promise<void> {
    await SecureStore.deleteItemAsync(KEYS.AUTH_TOKEN);
    await SecureStore.deleteItemAsync(KEYS.REFRESH_TOKEN);
    await SecureStore.deleteItemAsync(KEYS.USER_ID);
  },
};
```

---

## Summary

- **Expo modules** provide zero-config access to native APIs on both platforms
- Use `expo-camera` for camera access and `expo-image-picker` for gallery/camera selection
- `expo-location` provides GPS coordinates and reverse geocoding
- `expo-notifications` handles both local and push notifications
- `expo-local-authentication` enables Face ID/Touch ID/fingerprint auth
- `expo-haptics` gives tactile feedback for touch interactions
- **Always use `expo-secure-store`** for tokens and sensitive data (not AsyncStorage)
- All modules handle permissions gracefully — always request before accessing

---

**Next:** [16.9 Animations and Gestures →](16-09-Animations-and-Gestures)
