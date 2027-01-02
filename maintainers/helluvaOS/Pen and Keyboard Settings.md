---
tags:
  - helluvaos/product
  - aosp/input
---

# Pen and Keyboard Settings

Does your device have its own pen or keyboard? Write one small service, and Settings shows a page for it. You do not write the page: helluvaSettings has it, and shows only what your service reports.

The service and Settings talk through helluvaAccessory, an AIDL interface in `frameworks/libs/helluvaAccessory`. It is in the manifest.

## Before you start

- **Input works first:** Android must already get the strokes and keys. This interface is only for settings and state. See [[Bring Up Input and Touch]].
- **You can control the hardware:** Your driver, HAL or app can read the battery and set the backlight, the gestures or the vibration. helluvaAccessory does not do this part.
- **It is the pen or keyboard of your device:** A USB or Bluetooth keyboard from a shop needs no service. Android has pages for it.

## Who does what

| Part | Owner |
| --- | --- |
| Kernel driver, `.idc`, `.kl`, HAL, SELinux policy | Your device tree |
| The app that talks to the pen or keyboard | Your device tree |
| The service that reports the state and stores the settings | Your app |
| `helluva-accessory`, the interface | `frameworks/libs/helluvaAccessory` |
| The page, its texts and pictures, and the permission | helluvaSettings |

The page is open only for a short time, and Settings disconnects from the service when it closes. So do not apply settings in the service. Store them, and let the part that talks to the hardware read them. That part must also apply them after a restart and after each connection.

## Add the service

1. Link the library into your app. The app must be in the system image, or Settings ignores the service.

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

2. Declare the service inside `<application>`. Keep the permission: without it, any app can change the settings. helluvaSettings defines it, so do not define it again.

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

3. For a pen, use the action `com.helluva.accessory.PEN`. Have only one service for each action, because Settings uses the first one it finds.
4. Give the app the permissions that it needs. The example below writes `Settings.Secure`, so its manifest needs `android.permission.WRITE_SECURE_SETTINGS`, and the allowlist needs the same line.

   ```xml privapp-permissions-com.acme.keyboard.xml
   <permissions>
       <privapp-permissions package="com.acme.keyboard">
           <permission name="android.permission.WRITE_SECURE_SETTINGS" />
       </privapp-permissions>
   </permissions>
   ```

5. Add the app to `PRODUCT_PACKAGES`.

## Example for a keyboard

This service has a backlight with levels from 0 to 100. Replace the two marked parts with your hardware.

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

Report only what the hardware can do. An empty value hides its row.

| Your service reports | Settings shows |
| --- | --- |
| `AccessoryState.name` is null | A general name |
| `batteryLevel` is `LEVEL_UNKNOWN` | No battery |
| `firmwareVersion` is null | No firmware row |
| `getBacklight()` returns null | No backlight |
| `automaticSupported` is false | No switch for the automatic backlight |
| `PenSettings.gestures` is empty | A text that no pen is there, and no gestures |
| `supportedActions` of a gesture is empty | The gesture, but the user cannot change it |
| `maxSqueezeLevel` or `maxVibrationLevel` is 0 | No slider for it |
| `maxMenuItems` is 0 | No shortcut menu |
| `appKeysSupported` is false | No list of apps that get keys |

The keyboard page also links to the Android pages for the layout and, if there is a touchpad, for the touchpad. Your service does nothing for them.

## Rules for the service

- **Report at once:** Send the state to each new listener right after `registerListener`. Call `onStateChanged` after each change of the state, and `onSettingsChanged` after each change of a setting.
- **Refuse bad values:** Throw `IllegalArgumentException` for a value that the hardware does not support. Settings then keeps the old value.
- **Keep the settings:** They must stay when the pen or keyboard is not connected.
- **Keyboard:** All users share the settings.
- **Pen:** Each user has their own settings, but Settings always connects to the service of the system user. Take the user from the call, before you clear the identity:

```java
int user = UserHandle.getCallingUserId();
long identity = Binder.clearCallingIdentity();
try {
    // Read or write the settings of this user.
} finally {
    Binder.restoreCallingIdentity(identity);
}
```

- **Pen actions:** Your app does the action, for example Back or Screenshot. Settings only stores the choice through your service.
- **The way to the page:** Your app can open the pen page with the action `com.helluva.accessory.action.PEN_SETTINGS`.

## Check it

1. Ask Android for the service. Use the action of your accessory. You should see one service, and it is yours.

   ```sh
   adb shell cmd package query-services --brief --user 0 -a com.helluva.accessory.KEYBOARD
   ```

2. Open **Settings > Connected devices**. The entry is there. Settings looks for the service when it starts, so it can take a moment after the first boot.
3. Disconnect and connect the accessory while the page is open. The state changes by itself.
4. Change each setting, close Settings, and restart the device. The hardware must still do what you selected.
5. For a pen, add a second user. Their settings must not change the settings of the first user.

| What you see | Look at |
| --- | --- |
| No entry in Settings | The action name, `PRODUCT_PACKAGES`, and that the app is in the system image |
| The page closes at once | The service did not start, or the connection was refused. Read `adb logcat -s AccessoryFragment` and look for SELinux denials. |
| A change jumps back | Your service threw an exception. The same log has it. |
| The setting is stored, but the hardware ignores it | The part that talks to the hardware does not read it |

## If something is missing

The interface has no device names, texts or pictures, and nothing that Android controls already, for example the touchpad. If your hardware has a gesture or an action that is not in the list, ask us before you add it. Settings needs a label for each new value, and the page crashes without it.

> [!warning]
> The interface is not stable. Always build your app and Settings from the same source tree, and do not ship your app as a prebuilt.
