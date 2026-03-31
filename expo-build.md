---
description: Build a minimal, clean, scalable Expo React Native app based on `product.md`.
---

## Objective
Build a minimal, clean, scalable Expo React Native app based on `product.md`.

---

## Step 1: Initialize Project

```bash
npx create-expo-app expo-minimal-app
cd expo-minimal-app
```

### Configure for JavaScript (NOT TypeScript)

- If TypeScript is present:
```bash
rm tsconfig.json
```

- Ensure all files use `.js` extension

---

## Step 2: Install Dependencies

```bash
npx expo install expo-router react-native-safe-area-context react-native-screens
```

---

## Step 3: Enable Expo Router

### Update `package.json`

```json
{
  "main": "expo-router/entry"
}
```

---

## Step 4: Create Folder Structure

```bash
mkdir app
mkdir -p src/components
mkdir -p src/screens
mkdir -p src/constants
mkdir -p src/utils
```

---

## Step 5: Setup Routing

### Create Home Route

```bash
touch app/index.js
```

---

## Step 6: Setup Theme

### File:
`src/constants/theme.js`

### Include:
- colors
- spacing
- fontSizes

---

## Step 7: Create Reusable Button Component

### File:
`src/components/Button.js`

### Requirements:
- Use TouchableOpacity
- Use StyleSheet only
- No inline styles
- Props:
  - title
  - onPress
- Clean and reusable

---

## Step 8: Build Home Screen

### File:
`app/index.js`

### UI Requirements:
- Centered layout
- Title: `Welcome 👋`
- Subtitle: `Expo App is running`
- Use Button component

---

## Step 9: Add Button Behavior

On button press:

```js
Alert.alert("App is working 🚀");
```

---

## Step 10: Styling Rules

- Use `StyleSheet.create`
- No inline styles
- Use values from `theme.js`
- Maintain consistent spacing

---

## Step 11: Code Rules (STRICT)

- Functional components only
- Arrow functions only
- Destructure props
- No hardcoded values
- Keep files small and focused
- Avoid unnecessary state
- Keep components pure
- Use React.memo only if needed

---

## Step 12: Run the App

```bash
npx expo start
```

### Test on device:
- Open Expo Go
- Scan QR code
- Verify:
  - UI loads
  - Button works
  - Alert shows

---

## Step 13: Validation Checklist

- App runs on Expo Go
- Clean folder structure
- Reusable Button works
- No inline styles
- Theme is centralized
- Code is scalable and readable

---

## Output Expectation

Agent must generate:

1. Folder structure
2. All required files
3. Working Expo app
4. Clean, production-ready base

---

## Execution Command

```bash
/build product.md
```