# Mini Project 3 — Persistent Authentication App

> **Exam Metadata:** `Unit 3` | **Concepts Applied:** `react-hook-form` + `yup`, Axios + Bearer Interceptors, `expo-secure-store` (JWT token) + `AsyncStorage` (User metadata), Redux Toolkit / Auth Context + Auto-Login Hydration.

## 1. Architecture Blueprint

```text
App Boot (_layout.tsx)
  └── Read JWT from SecureStore + User from AsyncStorage
        ├── Found     ──▶ Dispatch hydrateSession() ──▶ Redirect /(tabs)/dashboard
        └── Not Found ──▶ Redirect /login
```

### Folder Layout
```text
app/
├── _layout.tsx        # Redux Provider + Auth Bootstrap guard
├── login.tsx          # RHF + Yup validated login form
├── signup.tsx         # RHF + Yup registration form
└── (tabs)/
    └── dashboard.tsx  # Protected profile screen + Logout
services/api.ts        # Axios instance with Authorization interceptor
storage/authStorage.ts # SecureStore + AsyncStorage wrapper
```

---

## 2. Clean Implementation Core

### `storage/authStorage.ts`
```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';
import * as SecureStore from 'expo-secure-store';

export type UserProfile = { id: string; name: string; email: string };

export const AuthStorage = {
  async save(token: string, user: UserProfile) {
    await SecureStore.setItemAsync('jwt_token', token);
    await AsyncStorage.setItem('user_profile', JSON.stringify(user));
  },
  async load(): Promise<{ token: string | null; user: UserProfile | null }> {
    const [token, rawUser] = await Promise.all([
      SecureStore.getItemAsync('jwt_token'),
      AsyncStorage.getItem('user_profile'),
    ]);
    return { token, user: rawUser ? JSON.parse(rawUser) : null };
  },
  async clear() {
    await Promise.all([
      SecureStore.deleteItemAsync('jwt_token'),
      AsyncStorage.removeItem('user_profile'),
    ]);
  },
};
```

### `app/login.tsx` (RHF + Yup + API Submit)
```tsx
import React, { useState } from 'react';
import { Controller, useForm } from 'react-hook-form';
import { yupResolver } from '@hookform/resolvers/yup';
import * as yup from 'yup';
import { Alert, Pressable, StyleSheet, Text, TextInput, View } from 'react-native';
import { router } from 'expo-router';
import { AuthStorage } from '../storage/authStorage';

const loginSchema = yup.object({
  email: yup.string().email('Invalid email').required('Email required'),
  password: yup.string().min(6, 'Min 6 chars').required('Password required'),
});

export default function LoginScreen() {
  const [loading, setLoading] = useState(false);
  const { control, handleSubmit, formState: { errors } } = useForm({
    defaultValues: { email: '', password: '' },
    resolver: yupResolver(loginSchema),
  });

  const onLogin = async (values: { email: string; password: string }) => {
    try {
      setLoading(true);
      // Simulated API call (replace with api.post('/auth/login', values))
      const fakeToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.demo';
      const user = { id: '1', name: 'Student', email: values.email };
      await AuthStorage.save(fakeToken, user);
      router.replace('/(tabs)/dashboard');
    } catch {
      Alert.alert('Login Failed', 'Check credentials and try again.');
    } finally {
      setLoading(false);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Welcome Back</Text>

      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Email" autoCapitalize="none" keyboardType="email-address" style={styles.input} />
        )}
      />
      {errors.email && <Text style={styles.err}>{errors.email.message}</Text>}

      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Password" secureTextEntry style={styles.input} />
        )}
      />
      {errors.password && <Text style={styles.err}>{errors.password.message}</Text>}

      <Pressable disabled={loading} onPress={handleSubmit(onLogin)} style={styles.btn}>
        <Text style={styles.btnText}>{loading ? 'Signing in...' : 'Login'}</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 24, gap: 10, backgroundColor: '#f8fafc' },
  title: { fontSize: 26, fontWeight: '700', marginBottom: 12, color: '#0f172a' },
  input: { backgroundColor: '#fff', borderWidth: 1, borderColor: '#cbd5e1', borderRadius: 10, padding: 14 },
  err: { color: '#dc2626', fontSize: 12 },
  btn: { backgroundColor: '#2563eb', padding: 15, borderRadius: 10, alignItems: 'center', marginTop: 8 },
  btnText: { color: '#fff', fontWeight: '700', fontSize: 16 },
});
```

---

## 3. Exam Checklist

- JWT tokens stored encrypted via **`expo-secure-store`**; user display object cached in **`AsyncStorage`**.
- Navigate after login via **`router.replace()`** so Back button never returns to Login.
- Clear both storages on Logout (`AuthStorage.clear()`) and reset auth slice/navigation state.
