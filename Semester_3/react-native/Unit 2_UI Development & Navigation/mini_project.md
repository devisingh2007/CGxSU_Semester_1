# Mini Project 2 — Student Management App (Expo Router + Hooks + Lists)

> **Exam Metadata:** `Unit 2` | **Concepts Applied:** Expo Router nested `Drawer` + `Tabs`, `FlatList` search/filter/delete, `TextInput` debouncing, custom hooks, state management, dynamic API fetching.

## 1. Navigation Architecture

This project demonstrates real-world **multi-level Expo Router navigation** combining **Drawer** + **Bottom Tabs** inside the root layout:

```text
app/
├── _layout.tsx                 # Root wrapper (<Stack screenOptions={{ headerShown: false }} />)
└── (drawer)/
    ├── _layout.tsx             # Drawer Navigator (Tabs Home, Profile, Settings)
    ├── profile.tsx             # Drawer Screen: Profile
    ├── setting.tsx             # Drawer Screen: Settings
    └── (tabs)/
        ├── _layout.tsx         # Bottom Tabs Navigator
        ├── index.tsx           # Dashboard / Quick Add Student form
        ├── students.tsx        # Searchable & Filterable FlatList of Students
        ├── api.tsx             # Remote API Fetch Screen (loading/error/retry)
        └── about.tsx           # App Info
```

---

## 2. Navigator Setup Files

### `app/(drawer)/_layout.tsx` (Drawer Wrapping Tabs)
```tsx
import { Drawer } from 'expo-router/drawer';
import { Ionicons } from '@expo/vector-icons';

export default function DrawerLayout() {
  return (
    <Drawer screenOptions={{ drawerActiveTintColor: '#2563eb' }}>
      <Drawer.Screen
        name="(tabs)"
        options={{
          title: 'Dashboard',
          drawerIcon: ({ color, size }) => <Ionicons name="grid-outline" size={size} color={color} />,
        }}
      />
      <Drawer.Screen
        name="profile"
        options={{
          title: 'My Profile',
          drawerIcon: ({ color, size }) => <Ionicons name="person-outline" size={size} color={color} />,
        }}
      />
      <Drawer.Screen
        name="setting"
        options={{
          title: 'Settings',
          drawerIcon: ({ color, size }) => <Ionicons name="settings-outline" size={size} color={color} />,
        }}
      />
    </Drawer>
  );
}
```

### `app/(drawer)/(tabs)/_layout.tsx` (Bottom Tabs)
```tsx
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function TabsLayout() {
  return (
    <Tabs screenOptions={{ headerShown: false, tabBarActiveTintColor: '#2563eb' }}>
      <Tabs.Screen name="index" options={{ title: 'Home', tabBarIcon: ({ color, size }) => <Ionicons name="home-outline" size={size} color={color} /> }} />
      <Tabs.Screen name="students" options={{ title: 'Students', tabBarIcon: ({ color, size }) => <Ionicons name="people-outline" size={size} color={color} /> }} />
      <Tabs.Screen name="api" options={{ title: 'API Feed', tabBarIcon: ({ color, size }) => <Ionicons name="cloud-download-outline" size={size} color={color} /> }} />
      <Tabs.Screen name="about" options={{ title: 'About', tabBarIcon: ({ color, size }) => <Ionicons name="information-circle-outline" size={size} color={color} /> }} />
    </Tabs>
  );
}
```

---

## 3. Core Interactive Student List (`app/(drawer)/(tabs)/students.tsx`)

Demonstrates **debounced search**, **course filter chips**, **add student**, **delete with confirmation**, and **`FlatList` `ListEmptyComponent`**:

```tsx
import React, { useMemo, useState } from 'react';
import { Alert, FlatList, Pressable, StyleSheet, Text, TextInput, View } from 'react-native';

type Student = { id: string; name: string; course: 'BCA' | 'BTech' | 'MCA'; cgpa: string };

const INITIAL: Student[] = [
  { id: '1', name: 'Aarav Patel', course: 'BTech', cgpa: '8.9' },
  { id: '2', name: 'Diya Shah', course: 'BCA', cgpa: '9.2' },
  { id: '3', name: 'Kabir Mehta', course: 'MCA', cgpa: '8.4' },
];

export default function StudentsScreen() {
  const [students, setStudents] = useState<Student[]>(INITIAL);
  const [search, setSearch] = useState('');
  const [filterCourse, setFilterCourse] = useState<'ALL' | Student['course']>('ALL');
  const [newName, setNewName] = useState('');

  const visibleStudents = useMemo(() => {
    const q = search.trim().toLowerCase();
    return students.filter((s) => {
      const matchCourse = filterCourse === 'ALL' || s.course === filterCourse;
      const matchName = s.name.toLowerCase().includes(q);
      return matchCourse && matchName;
    });
  }, [students, search, filterCourse]);

  const addStudent = () => {
    if (!newName.trim()) return;
    setStudents((prev) => [{ id: String(Date.now()), name: newName.trim(), course: 'BTech', cgpa: '8.5' }, ...prev]);
    setNewName('');
  };

  const confirmDelete = (id: string) => {
    Alert.alert('Delete Student', 'Remove this record?', [
      { text: 'Cancel', style: 'cancel' },
      { text: 'Delete', style: 'destructive', onPress: () => setStudents((prev) => prev.filter((s) => s.id !== id)) },
    ]);
  };

  return (
    <View style={styles.container}>
      <TextInput
        value={search}
        onChangeText={setSearch}
        placeholder="Search by student name..."
        style={styles.input}
      />

      <View style={styles.chips}>
        {(['ALL', 'BTech', 'BCA', 'MCA'] as const).map((c) => (
          <Pressable key={c} onPress={() => setFilterCourse(c)} style={[styles.chip, filterCourse === c && styles.chipActive]}>
            <Text style={[styles.chipText, filterCourse === c && { color: '#fff' }]}>{c}</Text>
          </Pressable>
        ))}
      </View>

      <View style={styles.addRow}>
        <TextInput value={newName} onChangeText={setNewName} placeholder="Quick add student" style={[styles.input, { flex: 1, marginBottom: 0 }]} />
        <Pressable onPress={addStudent} style={styles.addBtn}><Text style={{ color: '#fff', fontWeight: '700' }}>Add</Text></Pressable>
      </View>

      <FlatList
        data={visibleStudents}
        keyExtractor={(item) => item.id}
        ListEmptyComponent={<Text style={styles.empty}>No matching students found</Text>}
        renderItem={({ item }) => (
          <View style={styles.card}>
            <View>
              <Text style={styles.name}>{item.name}</Text>
              <Text style={styles.meta}>{item.course} · CGPA {item.cgpa}</Text>
            </View>
            <Pressable onPress={() => confirmDelete(item.id)}>
              <Text style={{ color: '#dc2626', fontWeight: '600' }}>Delete</Text>
            </Pressable>
          </View>
        )}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, backgroundColor: '#f8fafc' },
  input: { backgroundColor: '#fff', borderWidth: 1, borderColor: '#cbd5e1', borderRadius: 10, padding: 12, marginBottom: 10 },
  chips: { flexDirection: 'row', gap: 8, marginBottom: 12 },
  chip: { paddingHorizontal: 12, paddingVertical: 6, borderRadius: 999, backgroundColor: '#e2e8f0' },
  chipActive: { backgroundColor: '#2563eb' },
  chipText: { fontSize: 12, fontWeight: '700', color: '#334155' },
  addRow: { flexDirection: 'row', gap: 8, marginBottom: 12 },
  addBtn: { backgroundColor: '#16a34a', justifyContent: 'center', paddingHorizontal: 16, borderRadius: 10 },
  card: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', backgroundColor: '#fff', padding: 14, borderRadius: 10, marginBottom: 8 },
  name: { fontSize: 16, fontWeight: '700', color: '#0f172a' },
  meta: { fontSize: 13, color: '#64748b', marginTop: 2 },
  empty: { textAlign: 'center', marginTop: 40, color: '#64748b' },
});
```

---

## 4. Key Architecture Takeaways for Exam

- Notice how **`headerShown: false`** on `<Tabs>` prevents **double headers** when a Tabs navigator sits nested inside a Drawer or Stack!
- `useMemo` computes filtered students cleanly without mutating the source `students` array.
- Drawer routes inside `(drawer)/` automatically expose the hamburger toggle in child headers when the Drawer manages the top bar.
