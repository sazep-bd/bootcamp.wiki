# 16.10 Testing React Native

Testing mobile apps is critical — you can't easily push a hotfix once an app is on the App Store. React Native testing follows similar patterns to React web, with some mobile-specific considerations like mocking native modules and running E2E tests on device simulators. In this lesson, we'll cover unit testing, component testing, and end-to-end testing.

## 📺 Recommended Videos

- [Testing React Native Apps — Callstack](https://www.youtube.com/watch?v=CpTQb0bUos8)

---

## Setup: Jest + React Native Testing Library

```bash
npm install --save-dev @testing-library/react-native @testing-library/jest-native
npm install --save-dev jest-expo
```

```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "jest": {
    "preset": "jest-expo",
    "transformIgnorePatterns": [
      "node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)"
    ],
    "setupFilesAfterFramework": ["@testing-library/jest-native/extend-expect"]
  }
}
```

```typescript
// jest.setup.ts
import '@testing-library/jest-native/extend-expect';

// Mock AsyncStorage
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);

// Mock Reanimated
jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock')
);
```

---

## Component Testing with RNTL

```typescript
// components/__tests__/UserCard.test.tsx
import { render, screen } from '@testing-library/react-native';
import { UserCard } from '../UserCard';

describe('UserCard', () => {
  const mockUser = {
    id: '1',
    name: 'John Doe',
    email: 'john@example.com',
    avatar: 'https://via.placeholder.com/50',
  };

  it('renders user name and email', () => {
    render(<UserCard user={mockUser} />);

    expect(screen.getByText('John Doe')).toBeOnTheScreen();
    expect(screen.getByText('john@example.com')).toBeOnTheScreen();
  });

  it('renders avatar image', () => {
    render(<UserCard user={mockUser} />);

    const avatar = screen.getByRole('image');
    expect(avatar).toHaveProp('source', { uri: mockUser.avatar });
  });

  it('shows placeholder when no avatar', () => {
    const userNoAvatar = { ...mockUser, avatar: undefined };
    render(<UserCard user={userNoAvatar} />);

    expect(screen.getByText('JD')).toBeOnTheScreen(); // Initials fallback
  });
});
```

---

## Testing User Interactions

```typescript
// screens/__tests__/LoginScreen.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react-native';
import LoginScreen from '../LoginScreen';

// Mock navigation
const mockNavigate = jest.fn();
jest.mock('@react-navigation/native', () => ({
  useNavigation: () => ({ navigate: mockNavigate }),
}));

// Mock fetch
global.fetch = jest.fn();

describe('LoginScreen', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('renders login form', () => {
    render(<LoginScreen />);

    expect(screen.getByPlaceholderText('Email')).toBeOnTheScreen();
    expect(screen.getByPlaceholderText('Password')).toBeOnTheScreen();
    expect(screen.getByText('Sign In')).toBeOnTheScreen();
  });

  it('shows validation errors for empty fields', async () => {
    render(<LoginScreen />);

    fireEvent.press(screen.getByText('Sign In'));

    await waitFor(() => {
      expect(screen.getByText('Please enter a valid email')).toBeOnTheScreen();
    });
  });

  it('submits form with valid data', async () => {
    (fetch as jest.Mock).mockResolvedValueOnce({
      json: () => Promise.resolve({ token: 'mock-token' }),
    });

    render(<LoginScreen />);

    fireEvent.changeText(
      screen.getByPlaceholderText('Email'),
      'eve.holt@reqres.in'
    );
    fireEvent.changeText(
      screen.getByPlaceholderText('Password'),
      'cityslicka'
    );
    fireEvent.press(screen.getByText('Sign In'));

    await waitFor(() => {
      expect(fetch).toHaveBeenCalledWith(
        'https://reqres.in/api/login',
        expect.objectContaining({
          method: 'POST',
          body: JSON.stringify({
            email: 'eve.holt@reqres.in',
            password: 'cityslicka',
          }),
        })
      );
    });
  });

  it('shows error message on failed login', async () => {
    (fetch as jest.Mock).mockResolvedValueOnce({
      json: () => Promise.resolve({ error: 'user not found' }),
    });

    render(<LoginScreen />);

    fireEvent.changeText(screen.getByPlaceholderText('Email'), 'bad@email.com');
    fireEvent.changeText(screen.getByPlaceholderText('Password'), 'wrong');
    fireEvent.press(screen.getByText('Sign In'));

    await waitFor(() => {
      expect(screen.getByText(/Login failed/i)).toBeOnTheScreen();
    });
  });

  it('disables button while submitting', async () => {
    (fetch as jest.Mock).mockImplementation(
      () => new Promise((resolve) => setTimeout(resolve, 1000))
    );

    render(<LoginScreen />);

    fireEvent.changeText(screen.getByPlaceholderText('Email'), 'test@test.com');
    fireEvent.changeText(screen.getByPlaceholderText('Password'), '12345678');
    fireEvent.press(screen.getByText('Sign In'));

    await waitFor(() => {
      expect(screen.getByText('Signing In...')).toBeOnTheScreen();
    });
  });
});
```

---

## Testing with TanStack Query

```typescript
// hooks/__tests__/usePosts.test.tsx
import { renderHook, waitFor } from '@testing-library/react-native';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { usePosts } from '../usePosts';

function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );
  };
}

describe('usePosts', () => {
  beforeEach(() => {
    (fetch as jest.Mock).mockResolvedValue({
      json: () =>
        Promise.resolve([
          { id: 1, title: 'Post 1', body: 'Body 1', userId: 1 },
          { id: 2, title: 'Post 2', body: 'Body 2', userId: 1 },
        ]),
    });
  });

  it('fetches and returns posts', async () => {
    const { result } = renderHook(() => usePosts(), {
      wrapper: createWrapper(),
    });

    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true);
    });

    expect(result.current.data).toHaveLength(2);
    expect(result.current.data?.[0].title).toBe('Post 1');
  });

  it('handles fetch error', async () => {
    (fetch as jest.Mock).mockRejectedValueOnce(new Error('Network error'));

    const { result } = renderHook(() => usePosts(), {
      wrapper: createWrapper(),
    });

    await waitFor(() => {
      expect(result.current.isError).toBe(true);
    });

    expect(result.current.error?.message).toBe('Network error');
  });
});
```

---

## Mocking Native Modules

```typescript
// __mocks__/expo-location.ts
export const requestForegroundPermissionsAsync = jest.fn().mockResolvedValue({
  status: 'granted',
});

export const getCurrentPositionAsync = jest.fn().mockResolvedValue({
  coords: { latitude: 37.7749, longitude: -122.4194 },
});

export const reverseGeocodeAsync = jest.fn().mockResolvedValue([
  { street: 'Market St', city: 'San Francisco', country: 'US' },
]);

export const Accuracy = { High: 6 };
```

```typescript
// __mocks__/expo-secure-store.ts
const store: Record<string, string> = {};

export const setItemAsync = jest.fn(async (key: string, value: string) => {
  store[key] = value;
});

export const getItemAsync = jest.fn(async (key: string) => {
  return store[key] ?? null;
});

export const deleteItemAsync = jest.fn(async (key: string) => {
  delete store[key];
});
```

---

## Snapshot Testing

Useful for catching unintended UI changes, but use sparingly.

```typescript
// components/__tests__/Button.test.tsx
import { render } from '@testing-library/react-native';
import { Button } from '../Button';

describe('Button', () => {
  it('matches snapshot - primary', () => {
    const tree = render(<Button title="Click me" variant="primary" />);
    expect(tree.toJSON()).toMatchSnapshot();
  });

  it('matches snapshot - disabled', () => {
    const tree = render(<Button title="Disabled" disabled />);
    expect(tree.toJSON()).toMatchSnapshot();
  });
});
```

---

## E2E Testing with Maestro

Maestro is a simpler alternative to Detox for E2E testing. It uses YAML flow files and works on real devices/simulators.

```bash
# Install Maestro CLI
curl -Ls "https://get.maestro.mobile.dev" | bash
```

```yaml
# e2e/login-flow.yaml
appId: com.yourapp.mobile
---
- launchApp
- tapOn: "Email"
- inputText: "eve.holt@reqres.in"
- tapOn: "Password"
- inputText: "cityslicka"
- tapOn: "Sign In"
- assertVisible: "Welcome"
```

```yaml
# e2e/create-post.yaml
appId: com.yourapp.mobile
---
- launchApp
- tapOn: "Feed"
- tapOn: "Create Post"
- tapOn: "Post title"
- inputText: "My New Post"
- tapOn: "Post body"
- inputText: "This is the body of my post"
- tapOn: "Create Post"
- assertVisible: "My New Post"
```

```bash
# Run Maestro tests
maestro test e2e/login-flow.yaml
maestro test e2e/  # Run all flows in directory
```

---

## E2E with Detox (Advanced)

Detox is a more powerful E2E framework from Wix, built specifically for React Native.

```bash
npm install --save-dev detox @types/detox
```

```typescript
// e2e/login.test.ts
import { device, element, by, expect } from 'detox';

describe('Login Flow', () => {
  beforeAll(async () => {
    await device.launchApp({ newInstance: true });
  });

  beforeEach(async () => {
    await device.reloadReactNative();
  });

  it('should login successfully with valid credentials', async () => {
    await element(by.id('email-input')).typeText('eve.holt@reqres.in');
    await element(by.id('password-input')).typeText('cityslicka');
    await element(by.id('login-button')).tap();

    await expect(element(by.text('Welcome'))).toBeVisible();
  });

  it('should show error with invalid credentials', async () => {
    await element(by.id('email-input')).typeText('bad@email.com');
    await element(by.id('password-input')).typeText('wrong');
    await element(by.id('login-button')).tap();

    await expect(element(by.text('Login failed'))).toBeVisible();
  });
});
```

> **Tip:** Add `testID` props to your components for E2E selectors:
> ```tsx
> <TextInput testID="email-input" ... />
> ```

---

## Summary

- **Jest** + **React Native Testing Library** for unit and component tests
- Use `render`, `screen`, `fireEvent`, and `waitFor` for testing components
- Mock native modules with manual mocks in `__mocks__/` directory
- Wrap hooks that use providers (QueryClient, Navigation) with custom wrappers
- **Maestro** is the simplest E2E testing tool — YAML-based, no code needed
- **Detox** is more powerful but complex — best for large apps with CI pipelines
- Use **snapshot testing** sparingly — only for stable, leaf components
- Add `testID` props to components for reliable E2E selectors

---

**Next:** [16.11 Debugging and Performance →](16-11-Debugging-and-Performance)
