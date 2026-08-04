# 16.7 Forms and Validation

Forms in React Native are trickier than on the web — there's no native `<form>` element, keyboards cover inputs, and you need explicit control over focus management. React Hook Form combined with Zod gives us type-safe validation with great performance. In this lesson, we'll build production-quality forms with proper mobile UX.

## 📺 Recommended Videos

- [React Hook Form in React Native — Galaxies.dev](https://www.youtube.com/watch?v=qdB2SxulL9Q)

---

## Setup

```bash
npm install react-hook-form @hookform/resolvers zod
npm install react-native-keyboard-aware-scroll-view
```

---

## React Hook Form + Controller

In React Native, we use the `Controller` component because RN inputs aren't standard HTML inputs.

```typescript
// screens/RegisterScreen.tsx
import { View, Text, TextInput, Pressable, StyleSheet, Alert } from 'react-native';
import { useForm, Controller } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const registerSchema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Invalid email address'),
  password: z
    .string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Must contain an uppercase letter')
    .regex(/[0-9]/, 'Must contain a number'),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: 'Passwords do not match',
  path: ['confirmPassword'],
});

type RegisterForm = z.infer<typeof registerSchema>;

export default function RegisterScreen(): JSX.Element {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<RegisterForm>({
    resolver: zodResolver(registerSchema),
    defaultValues: {
      name: '',
      email: '',
      password: '',
      confirmPassword: '',
    },
  });

  const onSubmit = async (data: RegisterForm) => {
    try {
      const response = await fetch('https://reqres.in/api/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email: data.email, password: data.password }),
      });
      const result = await response.json();
      Alert.alert('Success', `Registered! Token: ${result.token}`);
    } catch (error) {
      Alert.alert('Error', 'Registration failed');
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Create Account</Text>

      <Controller
        control={control}
        name="name"
        render={({ field: { onChange, onBlur, value } }) => (
          <View style={styles.fieldContainer}>
            <Text style={styles.label}>Full Name</Text>
            <TextInput
              style={[styles.input, errors.name && styles.inputError]}
              value={value}
              onChangeText={onChange}
              onBlur={onBlur}
              placeholder="John Doe"
              autoCapitalize="words"
            />
            {errors.name && (
              <Text style={styles.error}>{errors.name.message}</Text>
            )}
          </View>
        )}
      />

      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, onBlur, value } }) => (
          <View style={styles.fieldContainer}>
            <Text style={styles.label}>Email</Text>
            <TextInput
              style={[styles.input, errors.email && styles.inputError]}
              value={value}
              onChangeText={onChange}
              onBlur={onBlur}
              placeholder="you@example.com"
              keyboardType="email-address"
              autoCapitalize="none"
              autoCorrect={false}
            />
            {errors.email && (
              <Text style={styles.error}>{errors.email.message}</Text>
            )}
          </View>
        )}
      />

      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, onBlur, value } }) => (
          <View style={styles.fieldContainer}>
            <Text style={styles.label}>Password</Text>
            <TextInput
              style={[styles.input, errors.password && styles.inputError]}
              value={value}
              onChangeText={onChange}
              onBlur={onBlur}
              placeholder="••••••••"
              secureTextEntry
            />
            {errors.password && (
              <Text style={styles.error}>{errors.password.message}</Text>
            )}
          </View>
        )}
      />

      <Controller
        control={control}
        name="confirmPassword"
        render={({ field: { onChange, onBlur, value } }) => (
          <View style={styles.fieldContainer}>
            <Text style={styles.label}>Confirm Password</Text>
            <TextInput
              style={[styles.input, errors.confirmPassword && styles.inputError]}
              value={value}
              onChangeText={onChange}
              onBlur={onBlur}
              placeholder="••••••••"
              secureTextEntry
            />
            {errors.confirmPassword && (
              <Text style={styles.error}>{errors.confirmPassword.message}</Text>
            )}
          </View>
        )}
      />

      <Pressable
        style={[styles.button, isSubmitting && styles.buttonDisabled]}
        onPress={handleSubmit(onSubmit)}
        disabled={isSubmitting}
      >
        <Text style={styles.buttonText}>
          {isSubmitting ? 'Creating Account...' : 'Register'}
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24, backgroundColor: '#fff' },
  title: { fontSize: 28, fontWeight: 'bold', marginBottom: 24 },
  fieldContainer: { marginBottom: 16 },
  label: { fontSize: 14, fontWeight: '600', color: '#333', marginBottom: 6 },
  input: {
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 14,
    fontSize: 16,
    backgroundColor: '#f9f9f9',
  },
  inputError: { borderColor: '#FF3B30' },
  error: { color: '#FF3B30', fontSize: 12, marginTop: 4 },
  button: {
    backgroundColor: '#007AFF',
    padding: 16,
    borderRadius: 8,
    alignItems: 'center',
    marginTop: 8,
  },
  buttonDisabled: { opacity: 0.6 },
  buttonText: { color: '#fff', fontSize: 16, fontWeight: '600' },
});
```

---

## Reusable Form Input Component

```typescript
// components/FormInput.tsx
import { View, Text, TextInput, TextInputProps, StyleSheet } from 'react-native';
import { Control, Controller, FieldValues, Path } from 'react-hook-form';

interface FormInputProps<T extends FieldValues> extends Omit<TextInputProps, 'value'> {
  control: Control<T>;
  name: Path<T>;
  label: string;
  error?: string;
}

export function FormInput<T extends FieldValues>({
  control,
  name,
  label,
  error,
  ...inputProps
}: FormInputProps<T>): JSX.Element {
  return (
    <Controller
      control={control}
      name={name}
      render={({ field: { onChange, onBlur, value } }) => (
        <View style={styles.container}>
          <Text style={styles.label}>{label}</Text>
          <TextInput
            style={[styles.input, error && styles.inputError]}
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            placeholderTextColor="#999"
            {...inputProps}
          />
          {error && <Text style={styles.error}>{error}</Text>}
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  container: { marginBottom: 16 },
  label: { fontSize: 14, fontWeight: '600', color: '#333', marginBottom: 6 },
  input: {
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 14,
    fontSize: 16,
    backgroundColor: '#f9f9f9',
  },
  inputError: { borderColor: '#FF3B30' },
  error: { color: '#FF3B30', fontSize: 12, marginTop: 4 },
});
```

### Using the Reusable Input

```typescript
// Much cleaner form usage
export function LoginForm(): JSX.Element {
  const { control, handleSubmit, formState: { errors } } = useForm<LoginData>({
    resolver: zodResolver(loginSchema),
  });

  return (
    <View>
      <FormInput
        control={control}
        name="email"
        label="Email"
        error={errors.email?.message}
        keyboardType="email-address"
        autoCapitalize="none"
      />
      <FormInput
        control={control}
        name="password"
        label="Password"
        error={errors.password?.message}
        secureTextEntry
      />
    </View>
  );
}
```

---

## Keyboard Avoiding View

The keyboard covers inputs at the bottom of the screen. Use `KeyboardAvoidingView` or the better third-party `KeyboardAwareScrollView`.

```typescript
// Built-in KeyboardAvoidingView
import { KeyboardAvoidingView, Platform, StyleSheet } from 'react-native';

export function FormScreen(): JSX.Element {
  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      keyboardVerticalOffset={Platform.OS === 'ios' ? 64 : 0}
    >
      {/* Form content */}
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
});
```

### KeyboardAwareScrollView (Better)

```typescript
import { View, Text, StyleSheet } from 'react-native';
import { KeyboardAwareScrollView } from 'react-native-keyboard-aware-scroll-view';

export function BetterFormScreen(): JSX.Element {
  return (
    <KeyboardAwareScrollView
      style={styles.container}
      contentContainerStyle={styles.content}
      enableOnAndroid
      extraScrollHeight={20}
      keyboardShouldPersistTaps="handled"
    >
      {/* Form inputs here — automatically scrolls to focused input */}
      <Text style={styles.title}>Login</Text>
      {/* ... form fields ... */}
    </KeyboardAwareScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff' },
  content: { padding: 24 },
  title: { fontSize: 28, fontWeight: 'bold', marginBottom: 24 },
});
```

---

## Form UX Patterns

### Inline Errors with Disabled Submit

```typescript
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { FormInput } from '../components/FormInput';

const schema = z.object({
  title: z.string().min(3, 'Title must be at least 3 characters'),
  description: z.string().min(10, 'Description must be at least 10 characters'),
});

type FormData = z.infer<typeof schema>;

export function CreateTaskForm(): JSX.Element {
  const {
    control,
    handleSubmit,
    formState: { errors, isValid, isDirty, isSubmitting },
    watch,
  } = useForm<FormData>({
    resolver: zodResolver(schema),
    mode: 'onChange', // Validate on every change for real-time feedback
    defaultValues: { title: '', description: '' },
  });

  const titleLength = watch('title')?.length ?? 0;

  const onSubmit = async (data: FormData) => {
    // Submit logic
    console.log(data);
  };

  return (
    <View style={styles.container}>
      <FormInput
        control={control}
        name="title"
        label="Task Title"
        error={errors.title?.message}
        placeholder="Enter task title"
        maxLength={100}
      />
      <Text style={styles.charCount}>{titleLength}/100</Text>

      <FormInput
        control={control}
        name="description"
        label="Description"
        error={errors.description?.message}
        placeholder="Describe the task..."
        multiline
        numberOfLines={4}
        style={{ height: 100, textAlignVertical: 'top' }}
      />

      <Pressable
        style={[
          styles.submitButton,
          (!isValid || !isDirty) && styles.submitDisabled,
        ]}
        onPress={handleSubmit(onSubmit)}
        disabled={!isValid || !isDirty || isSubmitting}
      >
        <Text style={styles.submitText}>
          {isSubmitting ? 'Saving...' : 'Create Task'}
        </Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 24 },
  charCount: { fontSize: 12, color: '#999', textAlign: 'right', marginTop: -12, marginBottom: 16 },
  submitButton: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8, alignItems: 'center', marginTop: 16 },
  submitDisabled: { backgroundColor: '#ccc' },
  submitText: { color: '#fff', fontSize: 16, fontWeight: '600' },
});
```

### Focus Management (Next Field)

```typescript
import { TextInput, View } from 'react-native';
import { useRef } from 'react';

export function FocusManagement(): JSX.Element {
  const emailRef = useRef<TextInput>(null);
  const passwordRef = useRef<TextInput>(null);

  return (
    <View>
      <TextInput
        placeholder="Name"
        returnKeyType="next"
        onSubmitEditing={() => emailRef.current?.focus()}
        blurOnSubmit={false}
      />
      <TextInput
        ref={emailRef}
        placeholder="Email"
        returnKeyType="next"
        onSubmitEditing={() => passwordRef.current?.focus()}
        blurOnSubmit={false}
      />
      <TextInput
        ref={passwordRef}
        placeholder="Password"
        returnKeyType="done"
        secureTextEntry
        onSubmitEditing={() => {
          // Submit form
        }}
      />
    </View>
  );
}
```

---

## Complete Login Form Example

```typescript
// screens/LoginScreen.tsx
import { View, Text, Pressable, StyleSheet, Alert } from 'react-native';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { KeyboardAwareScrollView } from 'react-native-keyboard-aware-scroll-view';
import { FormInput } from '../components/FormInput';

const loginSchema = z.object({
  email: z.string().email('Please enter a valid email'),
  password: z.string().min(1, 'Password is required'),
});

type LoginForm = z.infer<typeof loginSchema>;

export default function LoginScreen(): JSX.Element {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginForm>({
    resolver: zodResolver(loginSchema),
    defaultValues: { email: '', password: '' },
  });

  const onSubmit = async (data: LoginForm) => {
    try {
      const response = await fetch('https://reqres.in/api/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      });
      const result = await response.json();

      if (result.token) {
        Alert.alert('Success', `Logged in! Token: ${result.token}`);
      } else {
        Alert.alert('Error', result.error || 'Login failed');
      }
    } catch {
      Alert.alert('Error', 'Network error. Please try again.');
    }
  };

  return (
    <KeyboardAwareScrollView
      style={styles.container}
      contentContainerStyle={styles.content}
      keyboardShouldPersistTaps="handled"
    >
      <Text style={styles.title}>Welcome Back</Text>
      <Text style={styles.subtitle}>Sign in to your account</Text>

      <FormInput
        control={control}
        name="email"
        label="Email"
        error={errors.email?.message}
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
        placeholder="eve.holt@reqres.in"
      />

      <FormInput
        control={control}
        name="password"
        label="Password"
        error={errors.password?.message}
        secureTextEntry
        placeholder="Enter your password"
        returnKeyType="done"
      />

      <Pressable
        style={[styles.button, isSubmitting && styles.buttonDisabled]}
        onPress={handleSubmit(onSubmit)}
        disabled={isSubmitting}
      >
        <Text style={styles.buttonText}>
          {isSubmitting ? 'Signing In...' : 'Sign In'}
        </Text>
      </Pressable>

      <Pressable style={styles.linkButton}>
        <Text style={styles.linkText}>Forgot password?</Text>
      </Pressable>
    </KeyboardAwareScrollView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff' },
  content: { padding: 24, justifyContent: 'center', minHeight: '100%' },
  title: { fontSize: 32, fontWeight: 'bold', marginBottom: 4 },
  subtitle: { fontSize: 16, color: '#666', marginBottom: 32 },
  button: { backgroundColor: '#007AFF', padding: 16, borderRadius: 8, alignItems: 'center', marginTop: 8 },
  buttonDisabled: { opacity: 0.6 },
  buttonText: { color: '#fff', fontSize: 16, fontWeight: '600' },
  linkButton: { alignItems: 'center', marginTop: 16, padding: 8 },
  linkText: { color: '#007AFF', fontSize: 14 },
});
```

---

## Summary

- Use **React Hook Form** with the `Controller` component for React Native inputs
- **Zod** provides runtime validation with TypeScript type inference
- `KeyboardAwareScrollView` automatically scrolls to focused inputs above the keyboard
- Use `mode: 'onChange'` for real-time validation feedback
- Disable submit buttons when the form is invalid or unchanged (`isValid && isDirty`)
- Manage focus with `ref` and `returnKeyType` for seamless keyboard navigation
- Build reusable `FormInput` components to reduce boilerplate across screens

---

**Next:** [16.8 Native Device APIs →](16-08-Native-Device-APIs)
