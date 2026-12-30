# Cuoral for React Native

Add Cuoral's live chat and ticket support to your React Native app.

> Using Expo's managed workflow? Use [`cuoral-react-native-expo`](https://www.npmjs.com/package/cuoral-react-native-expo) instead.

- [Quick start](#quick-start)
- [Tell Cuoral who the customer is](#tell-cuoral-who-the-customer-is)
- [Show signed-in customers their tickets](#show-signed-in-customers-their-tickets)
- [Show the chat inside a screen](#show-the-chat-inside-a-screen)
- [Reference](#reference)
- [Troubleshooting](#troubleshooting)

## Quick start

You need your **public key**. In the Cuoral dashboard, open **Configurations → Widget Integration** and copy it.

**1. Install the package** and its WebView dependency (version 13.15 or later):

```bash
npm install cuoral-react-native react-native-webview
# or: yarn add cuoral-react-native react-native-webview
```

On iOS, also install the native part:

```bash
cd ios && pod install && cd ..
```

**2. Add the chat button** to your app:

```tsx
import { CuoralLauncher } from 'cuoral-react-native';

export default function App() {
  return (
    <>
      {/* Your app */}
      <CuoralLauncher publicKey="your-public-key" />
    </>
  );
}
```

**3. Run your app.** A chat button appears in the bottom-right corner. Tap it to open the chat.

## Tell Cuoral who the customer is

If the customer is signed in to your app, pass their details. The chat then skips asking for them, and your agents see who they're talking to.

```tsx
<CuoralLauncher
  publicKey="your-public-key"
  email={user.email}
  firstName={user.firstName}
  lastName={user.lastName}
/>
```

Pass the email and both names. If you also pass a signed-in user token (next section), the email and one name are enough.

## Show signed-in customers their tickets

Anyone can type an email into a chat, so Cuoral only shows a customer their **tickets** and their **past chats from other devices** when your server proves they're signed in. Your server does this by signing a short token.

### What your customers see

| | With a valid token | Without a token (or an expired one) |
| --- | --- | --- |
| Chat | ✅ | ✅ |
| Tickets tab | ✅ See and create their tickets | Hidden |
| Past chats | Chats made while signed in, from any device, plus chats from this device | Only chats from this device |
| Your agents see | **Verified** | **Email not verified** |

### 1. Create your identity secret

In the Cuoral dashboard, open **Developer → Identity verification** and create your secret. Keep it on your server only: never put it in your app.

> **Timing matters.** Until you create the secret, past chats still load by email alone, as they always have. Creating it switches to the rules above straight away, so release your app update first, then create the secret.

### 2. Sign a token on your server

The token holds the customer's email and an expiry time. One hour is a good default. It's a standard JWT signed with HS256, so any JWT library works. In Node.js:

```js
const jwt = require('jsonwebtoken');

const userToken = jwt.sign({ email: user.email }, process.env.CUORAL_IDENTITY_SECRET, {
  algorithm: 'HS256',
  expiresIn: '1h',
});
```

### 3. Pass the token to the app

Send the token to your app and pass it with the **same email**:

```tsx
<CuoralLauncher
  publicKey="your-public-key"
  email={user.email}
  firstName={user.firstName}
  userToken={userToken}
/>
```

### 4. Keep the token fresh

A token stops working when it expires. The chat keeps working, but the Tickets tab disappears until it gets a new one. Apps often stay open for hours, so get a fresh token from your server before the old one expires. When `userToken` changes, the chat reloads with the new one.

```tsx
import { useEffect, useState } from 'react';
import { CuoralLauncher } from 'cuoral-react-native';

function SupportButton({ user }) {
  const [userToken, setUserToken] = useState();

  useEffect(() => {
    // Your own call to your server, which signs the token
    const refresh = () => getCuoralTokenFromYourServer().then(setUserToken);
    refresh();
    const timer = setInterval(refresh, 50 * 60 * 1000); // for a 1-hour token
    return () => clearInterval(timer);
  }, []);

  return (
    <CuoralLauncher
      publicKey="your-public-key"
      email={user.email}
      firstName={user.firstName}
      userToken={userToken}
    />
  );
}
```

### When the customer signs out

Stop passing `userToken` and their details. The chat goes back to showing only this device's chats, with no Tickets tab.

## Show the chat inside a screen

To show the chat as part of a screen instead of behind a floating button, use `CuoralWidget`. It takes the same customer details and token:

```tsx
import { CuoralWidget } from 'cuoral-react-native';

function SupportScreen({ user, userToken }) {
  return (
    <CuoralWidget
      publicKey="your-public-key"
      email={user.email}
      firstName={user.firstName}
      userToken={userToken}
    />
  );
}
```

## Reference

**`CuoralLauncher`**: a floating chat button that opens the chat.

| Prop | Default | What it does |
| --- | --- | --- |
| `publicKey` | **Required** | Your public key. |
| `email`, `firstName`, `lastName` | none | The customer's details. |
| `userToken` | none | A signed-in user token from your server. |
| `backgroundColor` | `'#2196F3'` | The button's color (any CSS color). |
| `icon` | 💬 | What the button shows (any React element). |
| `isVisible` | `true` | Set to `false` to hide the button. |
| `position` | `'bottomRight'` | `'bottomRight'`, `'bottomLeft'`, `'topRight'` or `'topLeft'`. |

**`CuoralWidget`**: the chat itself, to place in a screen.

| Prop | Default | What it does |
| --- | --- | --- |
| `publicKey` | **Required** | Your public key. |
| `email`, `firstName`, `lastName` | none | The customer's details. |
| `userToken` | none | A signed-in user token from your server. |
| `showWidget` | `true` | Set to `false` to hide the chat. |

## Troubleshooting

**The chat shows "publicKey must not be empty."** Pass your public key from **Configurations → Widget Integration**.

**The Tickets tab doesn't show for a signed-in customer**
- Check that you've created your identity secret in **Developer → Identity verification**.
- Check that the token's email matches the `email` you pass, apart from upper and lower case.
- Check that the token hasn't expired. See [Keep the token fresh](#4-keep-the-token-fresh).
- Check that the token was signed with your current secret. Rotating the secret makes older tokens stop working.
- Check that you pass the customer's email and at least one name.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow.

## License

MIT
