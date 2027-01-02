---
tags:
  - helluvaos/product
  - aosp/input
---

# Pen and Keyboard Settings

Does your device have its own pen or keyboard? Write one small service and it gets its own page in Settings. The page itself is already in helluvaSettings, and it only shows what your service reports.

The two talk through helluvaAccessory, an AIDL interface. It's in the manifest, so after a sync you have it in `frameworks/libs/helluvaAccessory`.

## Before you start

- **Input works first:** Android must already get the strokes and keys. This interface only handles settings and state. If input doesn't work yet, go to [[Bring Up Input and Touch]].
- **You can control the hardware:** Your driver, HAL or app can already read the battery and set things like the backlight, gestures or vibration. helluvaAccessory doesn't do that for you.
- **It belongs to your device:** Any other USB or Bluetooth keyboard works without this. Android has its own pages for those.

## Who does what

| Part | Owner |
| --- | --- |
| Kernel driver, `.idc`, `.kl`, HAL, SELinux policy | Your device tree |
| The app that talks to the pen or keyboard | Your device tree |
| The service that reports the state and stores the settings | Your app |
| `helluva-accessory`, the interface | `frameworks/libs/helluvaAccessory` |
| The page, its texts and pictures, and the permission | helluvaSettings |

Settings disconnects from your service as soon as the page closes, so don't make the service apply the settings. Let it store them, and let the part that talks to the hardware read them. That part also has to apply them again after a restart and each time the accessory connects.

## Add the service

1. Link the library into your app. The app must be part of the system image, because Settings ignores services from any other app.

   ```text Android.bp
   android_app {
       name: "AcmeKeyboard",
       srcs: ["src/**/*.java"],
       static_libs: ["helluva-accessory"],
       certificate: "platform",
       platform_apis: true,
       privileged: true,
       system_ext_specific: true,
       required: ["privapp-permissions-com.acme.keyboard.xml"],
   }

   prebuilt_etc {
       name: "privapp-permissions-com.acme.keyboard.xml",
       src: "privapp-permissions-com.acme.keyboard.xml",
       sub_dir: "permissions",
       system_ext_specific: true,
   }
   ```

2. Declare the service inside `<application>`. Keep the permission, or any app can change the settings. helluvaSettings already defines it, so don't define it again.

   ```xml AndroidManifest.xml
   <service
       android:name=".KeyboardSettingsService"
       android:exported="true"
       android:permission="com.helluva.accessory.permission.CONTROL_ACCESSORY">
       <intent-filter>
           <action android:name="com.helluva.accessory.KEYBOARD" />
       </intent-filter>
   </service>
   ```

3. For a pen, use the action `com.helluva.accessory.PEN`. Add only one service per action, because Settings takes the first one it finds.
4. Give the app the permissions it needs. The example below writes to `Settings.Secure`, so it needs `android.permission.WRITE_SECURE_SETTINGS` in its manifest and in the allowlist:

   ```xml privapp-permissions-com.acme.keyboard.xml
   <permissions>
       <privapp-permissions package="com.acme.keyboard">
           <permission name="android.permission.WRITE_SECURE_SETTINGS" />
       </privapp-permissions>
   </permissions>
   ```

5. Add the app to `PRODUCT_PACKAGES`.

## Example for a keyboard

This one has a backlight with levels from 0 to 100. Fill in the two parts marked "Your hardware".

```java KeyboardSettingsService.java
package com.acme.keyboard;

import android.app.Service;
import android.content.Intent;
import android.os.Handler;
import android.os.IBinder;
import android.os.Looper;
import android.os.RemoteCallbackList;
import android.os.RemoteException;
import android.provider.Settings;
import com.helluva.accessory.AccessoryState;
import com.helluva.accessory.BacklightState;
import com.helluva.accessory.IAccessoryListener;
import com.helluva.accessory.IKeyboardSettings;

public final class KeyboardSettingsService extends Service {
    private static final int MAX_LEVEL = 100;
    private static final String LEVEL = "acme_keyboard_backlight";

    // One thread sends all reports, so they arrive in the correct order.
    private final Handler handler = new Handler(Looper.getMainLooper());
    private final RemoteCallbackList<IAccessoryListener> listeners = new RemoteCallbackList<>();

    @Override public IBinder onBind(Intent intent) { return binder; }

    @Override public void onDestroy() {
        listeners.kill();
        super.onDestroy();
    }

    // Your hardware: fill in what the keyboard reports.
    private AccessoryState readState() {
        AccessoryState state = new AccessoryState();
        state.connected = true;
        return state;
    }

    // Your hardware: call this after the keyboard connects, disconnects or changes.
    void onKeyboardChanged() { handler.post(this::report); }

    private void report() {
        AccessoryState state = readState();
        int count = listeners.beginBroadcast();
        for (int i = 0; i < count; i++) {
            try {
                listeners.getBroadcastItem(i).onStateChanged(state);
                listeners.getBroadcastItem(i).onSettingsChanged();
            } catch (RemoteException gone) {
                // RemoteCallbackList removes the listener.
            }
        }
        listeners.finishBroadcast();
    }

    private final IKeyboardSettings.Stub binder = new IKeyboardSettings.Stub() {
        @Override public void registerListener(IAccessoryListener listener) {
            listeners.register(listener);
            handler.post(KeyboardSettingsService.this::report);
        }

        @Override public void unregisterListener(IAccessoryListener listener) {
            listeners.unregister(listener);
        }

        @Override public BacklightState getBacklight() {
            BacklightState state = new BacklightState();
            state.maxLevel = MAX_LEVEL;
            state.level = Settings.Secure.getInt(
                    getContentResolver(), LEVEL, BacklightState.LEVEL_UNKNOWN);
            return state;
        }

        @Override public void setBacklightLevel(int level) {
            if (level < 0 || level > MAX_LEVEL) throw new IllegalArgumentException("level");
            if (!Settings.Secure.putInt(getContentResolver(), LEVEL, level)) {
                throw new IllegalStateException("The setting was not stored");
            }
            handler.post(KeyboardSettingsService.this::report);
        }

        @Override public void setAutomaticBacklight(boolean enabled) {
            // automaticSupported is false, so Settings does not show the switch.
            throw new IllegalArgumentException("Not supported");
        }
    };
}
```

## What the page shows

Only report what the hardware can do. Settings hides the rest.

| Your service reports | Settings shows |
| --- | --- |
| `AccessoryState.name` is null | A general name |
| `batteryLevel` is `LEVEL_UNKNOWN` | No battery |
| `firmwareVersion` is null | No firmware row |
| `getBacklight()` returns null | No backlight |
| `automaticSupported` is false | No switch for the automatic backlight |
| `PenSettings.gestures` is empty | A note to pair a pen, and no gestures |
| `supportedActions` of a gesture is empty | The gesture, but the user can't change it |
| `maxSqueezeLevel` or `maxVibrationLevel` is 0 | No slider for it |
| `maxMenuItems` is 0 | No shortcut menu |
| `appKeysSupported` is false | No list of apps that get keys |

The keyboard page also links to Android's own pages for the layout and the touchpad, if there is one. You don't have to do anything for those.

## Rules for the service

- **Report at once:** Send the state as soon as a listener registers. After that, call `onStateChanged` when the state changes and `onSettingsChanged` when a setting does.
- **Refuse bad values:** If the hardware doesn't support a value, throw `IllegalArgumentException`. Settings then keeps the old one.
- **Keep the settings:** They must survive when the pen or keyboard disconnects.
- **Keyboard:** All users of the device share the settings.
- **Pen:** Each user has their own settings, but Settings always connects to the service of the system user. Find out which user is calling before you clear the identity:

```java
int user = UserHandle.getCallingUserId();
long identity = Binder.clearCallingIdentity();
try {
    // Read or write the settings of this user.
} finally {
    Binder.restoreCallingIdentity(identity);
}
```

- **Pen actions:** Settings only tells your service what the user picked. Going back or taking the screenshot is up to your app.
- **Opening the page:** Your app can open the pen page with the action `com.helluva.accessory.action.PEN_SETTINGS`.

## Check it

1. Ask Android for the service, with the action of your accessory. You should see exactly one, and it should be yours.

   ```sh
   adb shell cmd package query-services --brief --user 0 -a com.helluva.accessory.KEYBOARD
   ```

2. Open **Settings > Connected devices** and look for the entry. Settings looks for the service when it starts, so give it a moment after the first boot.
3. Keep the page open, then disconnect and reconnect the accessory. The page should follow by itself.
4. Change each setting, close Settings and restart the device. The hardware must still do what you picked.
5. For a pen, add a second user and change their settings. The first user's settings must stay the same.

| What you see | Look at |
| --- | --- |
| No entry in Settings | The action name, `PRODUCT_PACKAGES`, and that the app is in the system image |
| The page closes at once | The service didn't start, or the connection was refused. Read `adb logcat -s AccessoryFragment` and look for SELinux denials. |
| A change jumps back | Your service threw an exception. It's in the same log. |
| The setting is saved, but the hardware ignores it | The part that talks to the hardware doesn't read it |

## If something is missing

Does your hardware have a gesture or an action that isn't in the list? Ask us before you add it. Settings needs a label for each new value, and the page crashes without one.

We keep device names, texts and pictures out of the interface, and anything that Android already controls, such as the touchpad.

> [!warning]
> The interface isn't stable. Always build your app and Settings from the same source tree, and don't ship your app as a prebuilt.
