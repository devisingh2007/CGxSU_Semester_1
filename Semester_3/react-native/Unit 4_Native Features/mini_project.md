# Mini Project 4 — Social Media Post Composer App

> **Exam Metadata:** `Unit 4` | **Concepts Applied:** `expo-image-picker` (camera/gallery), `expo-location` (reverse geocoding tag), `expo-haptics` (tactile feedback), `expo-network` (online guard), `Share` (native share sheet).

## 1. Goal & Feature Breakdown

Build a single-screen **Social Media Post Composer & Feed Card** demonstrating core Unit 4 device integrations:
1. Attach an image from **Gallery** or **Camera** (`expo-image-picker`).
2. Tag current **City / Country** (`expo-location` `reverseGeocodeAsync`).
3. Verify network connectivity (`expo-network`) before publishing; show offline warning banner if disconnected.
4. Trigger tactile **`Haptics.notificationAsync(Success)`** on publish or double-tap Like.
5. Share published post externally using **`Share.share()`**.

---

## 2. Clean Implementation (`app/index.tsx`)

```tsx
import React, { useState } from 'react';
import { Alert, Image, Pressable, ScrollView, Share, StyleSheet, Text, TextInput, View } from 'react-native';
import * as ImagePicker from 'expo-image-picker';
import * as Location from 'expo-location';
import * as Haptics from 'expo-haptics';
import { useNetworkState } from 'expo-network';

export default function SocialPostApp() {
  const network = useNetworkState();
  const isOnline = Boolean(network.isConnected && network.isInternetReachable !== false);

  const [caption, setCaption] = useState('');
  const [imageUri, setImageUri] = useState<string | null>(null);
  const [locationLabel, setLocationLabel] = useState<string | null>(null);
  const [posts, setPosts] = useState<Array<{ id: string; caption: string; imageUri?: string | null; location?: string | null; likes: number }>>([]);

  const pickImage = async (useCamera: boolean) => {
    const perm = useCamera
      ? await ImagePicker.requestCameraPermissionsAsync()
      : await ImagePicker.requestMediaLibraryPermissionsAsync();

    if (!perm.granted) return Alert.alert('Permission needed', 'Allow camera/gallery access.');

    const res = useCamera
      ? await ImagePicker.launchCameraAsync({ allowsEditing: true, quality: 0.8 })
      : await ImagePicker.launchImageLibraryAsync({ mediaTypes: ['images'], allowsEditing: true, quality: 0.8 });

    if (!res.canceled) {
      await Haptics.selectionAsync();
      setImageUri(res.assets[0].uri);
    }
  };

  const attachLocation = async () => {
    const { granted } = await Location.requestForegroundPermissionsAsync();
    if (!granted) return Alert.alert('Permission needed', 'Enable location access.');

    const pos = await Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.Balanced });
    const [place] = await Location.reverseGeocodeAsync(pos.coords);
    setLocationLabel(place ? `${place.city || place.region}, ${place.country}` : `${pos.coords.latitude.toFixed(2)}, ${pos.coords.longitude.toFixed(2)}`);
    await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
  };

  const publishPost = async () => {
    if (!isOnline) return Alert.alert('Offline', 'Reconnect to publish your post.');
    if (!caption.trim() && !imageUri) return Alert.alert('Empty Post', 'Write text or pick an image.');

    setPosts((prev) => [{ id: String(Date.now()), caption: caption.trim(), imageUri, location: locationLabel, likes: 0 }, ...prev]);
    setCaption('');
    setImageUri(null);
    setLocationLabel(null);
    await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
  };

  const sharePost = async (text: string) => {
    await Share.share({ message: text || 'Check out my latest post!' });
  };

  return (
    <ScrollView contentContainerStyle={styles.container}>
      {!isOnline && <Text style={styles.offlineBanner}>You are offline — publishing disabled</Text>}

      <Text style={styles.heading}>Create Post</Text>
      <TextInput
        value={caption}
        onChangeText={setCaption}
        placeholder="What's on your mind?"
        multiline
        style={styles.input}
      />

      {imageUri && <Image source={{ uri: imageUri }} style={styles.preview} />}
      {locationLabel && <Text style={styles.locTag}>📍 {locationLabel}</Text>}

      <View style={styles.actions}>
        <Pressable onPress={() => pickImage(false)} style={styles.chip}><Text>Gallery</Text></Pressable>
        <Pressable onPress={() => pickImage(true)} style={styles.chip}><Text>Camera</Text></Pressable>
        <Pressable onPress={attachLocation} style={styles.chip}><Text>Tag GPS</Text></Pressable>
      </View>

      <Pressable onPress={publishPost} style={styles.postBtn}>
        <Text style={{ color: '#fff', fontWeight: '700' }}>Publish Post</Text>
      </Pressable>

      {posts.map((p) => (
        <View key={p.id} style={styles.card}>
          {p.imageUri && <Image source={{ uri: p.imageUri }} style={styles.postImg} />}
          <Text style={styles.caption}>{p.caption}</Text>
          {p.location && <Text style={styles.meta}>📍 {p.location}</Text>}
          <Pressable onPress={() => sharePost(`${p.caption} (${p.location || 'Mobile'})`)} style={{ marginTop: 8 }}>
            <Text style={{ color: '#2563eb', fontWeight: '600' }}>Share Post ↗</Text>
          </Pressable>
        </View>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16, gap: 12, backgroundColor: '#f8fafc' },
  offlineBanner: { backgroundColor: '#fee2e2', color: '#b91c1c', padding: 10, borderRadius: 8, textAlign: 'center', fontWeight: '600' },
  heading: { fontSize: 22, fontWeight: '700', color: '#0f172a' },
  input: { backgroundColor: '#fff', borderWidth: 1, borderColor: '#cbd5e1', borderRadius: 10, padding: 12, minHeight: 80, textAlignVertical: 'top' },
  preview: { width: '100%', height: 180, borderRadius: 10 },
  locTag: { color: '#0369a1', fontWeight: '600' },
  actions: { flexDirection: 'row', gap: 8 },
  chip: { backgroundColor: '#e2e8f0', paddingHorizontal: 12, paddingVertical: 8, borderRadius: 8 },
  postBtn: { backgroundColor: '#2563eb', padding: 14, borderRadius: 10, alignItems: 'center' },
  card: { backgroundColor: '#fff', padding: 14, borderRadius: 12, gap: 6 },
  postImg: { width: '100%', height: 200, borderRadius: 8 },
  caption: { fontSize: 15, color: '#0f172a' },
  meta: { fontSize: 12, color: '#64748b' },
});
```

---

## 3. Exam Takeaways

- Always verify permission status (`perm.granted`) before launching camera/gallery/GPS APIs.
- Use `Share.share({ message })` for cross-platform text sharing; use `expo-sharing` for local file URIs.
- Reactive `useNetworkState()` updates UI banners automatically whenever connectivity changes.
