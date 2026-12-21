# Mini Project 1 — Developer Profile Card App

> **Exam Metadata:** `Unit 1` | **Concepts Applied:** Core Components (`View`, `Text`, `Image`, `Pressable`, `ScrollView`), `SafeAreaView`, `StyleSheet` Flexbox, Responsive Alignment, `Expo Router` Tabs layout.

## 1. Goal & Screen Blueprint

Build a clean **Profile Card Screen** inside an Expo Router `(tabs)` layout that displays:
- Circular avatar image (`{ uri }`) + User Name, Role, Location, and Bio
- 3-column Flexbox Stats Bar (Posts, Followers, Following)
- Interactive Follow/Following toggle using `Pressable` (`android_ripple` + pressed visual feedback)
- Skill Tag chips wrapping nicely with `flexWrap: 'wrap'` + `gap`

---

## 2. Folder Structure (Expo Router)

```text
app/
├── _layout.tsx           # Root Stack wrapping (tabs)
└── (tabs)/
    ├── _layout.tsx       # Bottom Tabs navigator (Profile tab)
    └── profile.tsx       # Main Profile Card screen
```

---

## 3. Clean Implementation

### `app/(tabs)/profile.tsx`
```tsx
import React, { useState } from 'react';
import { Image, Platform, Pressable, ScrollView, StyleSheet, Text, View } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import { Ionicons } from '@expo/vector-icons';

const SKILLS = ['React Native', 'Expo', 'TypeScript', 'Flexbox', 'REST APIs'];

export default function ProfileScreen() {
  const [following, setFollowing] = useState(false);
  const followersCount = following ? 1285 : 1284;

  return (
    <SafeAreaView style={styles.safe}>
      <ScrollView contentContainerStyle={styles.container}>
        <View style={styles.card}>
          <Image
            source={{ uri: 'https://i.pravatar.cc/300?img=12' }}
            style={styles.avatar}
            resizeMode="cover"
          />
          <Text style={styles.name}>Aarav Patel</Text>
          <Text style={styles.role}>Mobile App Developer · React Native</Text>
          <View style={styles.locRow}>
            <Ionicons name="location-outline" size={15} color="#64748b" />
            <Text style={styles.locText}>Ahmedabad, India</Text>
          </View>

          {/* 3-Column Flexbox Stats */}
          <View style={styles.statsRow}>
            <View style={styles.statItem}>
              <Text style={styles.statVal}>42</Text>
              <Text style={styles.statLbl}>Projects</Text>
            </View>
            <View style={styles.statItem}>
              <Text style={styles.statVal}>{followersCount}</Text>
              <Text style={styles.statLbl}>Followers</Text>
            </View>
            <View style={styles.statItem}>
              <Text style={styles.statVal}>310</Text>
              <Text style={styles.statLbl}>Following</Text>
            </View>
          </View>

          {/* Interactive Pressable Button */}
          <Pressable
            onPress={() => setFollowing((prev) => !prev)}
            android_ripple={{ color: '#93c5fd' }}
            style={({ pressed }) => [
              styles.followBtn,
              following && styles.followingBtn,
              pressed && { opacity: 0.85 },
            ]}
          >
            <Text style={[styles.followText, following && styles.followingText]}>
              {following ? 'Following ✓' : 'Follow'}
            </Text>
          </Pressable>

          {/* Wrapping Skill Chips */}
          <Text style={styles.sectionTitle}>Core Skills</Text>
          <View style={styles.chipsWrap}>
            {SKILLS.map((skill) => (
              <View key={skill} style={styles.chip}>
                <Text style={styles.chipText}>{skill}</Text>
              </View>
            ))}
          </View>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safe: { flex: 1, backgroundColor: '#f1f5f9' },
  container: { flexGrow: 1, justifyContent: 'center', padding: 20 },
  card: {
    backgroundColor: '#ffffff',
    borderRadius: 20,
    padding: 24,
    alignItems: 'center',
    ...Platform.select({
      ios: { shadowColor: '#000', shadowOffset: { width: 0, height: 4 }, shadowOpacity: 0.1, shadowRadius: 10 },
      android: { elevation: 4 },
    }),
  },
  avatar: { width: 104, height: 104, borderRadius: 52, borderWidth: 3, borderColor: '#2563eb', marginBottom: 12 },
  name: { fontSize: 22, fontWeight: '700', color: '#0f172a' },
  role: { fontSize: 14, color: '#475569', marginTop: 4 },
  locRow: { flexDirection: 'row', alignItems: 'center', gap: 4, marginTop: 6 },
  locText: { fontSize: 13, color: '#64748b' },
  statsRow: { flexDirection: 'row', width: '100%', justifyContent: 'space-around', marginVertical: 20, paddingVertical: 12, borderTopWidth: 1, borderBottomWidth: 1, borderColor: '#e2e8f0' },
  statItem: { alignItems: 'center' },
  statVal: { fontSize: 18, fontWeight: '700', color: '#0f172a' },
  statLbl: { fontSize: 12, color: '#64748b', marginTop: 2 },
  followBtn: { width: '100%', backgroundColor: '#2563eb', paddingVertical: 12, borderRadius: 10, alignItems: 'center' },
  followingBtn: { backgroundColor: '#e2e8f0' },
  followText: { color: '#ffffff', fontWeight: '700', fontSize: 15 },
  followingText: { color: '#0f172a' },
  sectionTitle: { alignSelf: 'flex-start', fontSize: 15, fontWeight: '700', color: '#0f172a', marginTop: 20, marginBottom: 10 },
  chipsWrap: { flexDirection: 'row', flexWrap: 'wrap', gap: 8, width: '100%' },
  chip: { backgroundColor: '#eff6ff', paddingHorizontal: 12, paddingVertical: 6, borderRadius: 999 },
  chipText: { fontSize: 12, fontWeight: '600', color: '#1d4ed8' },
});
```

---

## 4. Key Architecture Takeaways for Exam

- Always pass `justifyContent: 'center'` to `ScrollView`'s **`contentContainerStyle`**, not `style`.
- Round avatars require `borderRadius === width / 2` with equal `width` and `height`.
- Combining `Platform.select` with `elevation` (Android) and `shadow*` (iOS) produces consistent cross-platform cards.
