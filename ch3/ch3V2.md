# บทที่ 3 การนำทางระหว่างหน้าจอด้วย React Navigation

## บทนำ

แอปพลิเคชันจริงประกอบด้วยหลายหน้าจอ เช่น หน้าเข้าสู่ระบบ หน้าสมัครสมาชิก และหน้ากู้คืนรหัสผ่าน ผู้ใช้ต้องเปลี่ยนจากหน้าหนึ่งไปอีกหน้าหนึ่งและย้อนกลับได้อย่างเป็นธรรมชาติ React Native ไม่มีระบบนำทางในตัว จึงนิยมใช้ไลบรารี React Navigation ซึ่งเตรียมตัวนำทาง (Navigator) หลายรูปแบบ พร้อมเมธอดสำหรับควบคุมการเปลี่ยนหน้าจอ (React Navigation, n.d.-a)

บทนี้เริ่มจากออกแบบหน้าจอเข้าสู่ระบบ แยกสไตล์ออกเป็นไฟล์กลาง จากนั้นติดตั้ง React Navigation ตั้งค่าฝั่ง Android กำหนดชนิดของหน้าจอด้วย TypeScript และเชื่อมสามหน้าจอเข้าด้วยกันด้วย Native Stack Navigator

## วัตถุประสงค์การเรียนรู้

1. อธิบายแนวคิดการนำทางแบบสแต็กและเลือกชนิดของ Navigator ให้เหมาะกับงานได้
2. ออกแบบหน้าจอฟอร์มด้วย TextInput และ TouchableOpacity และแยกสไตล์เป็นไฟล์ที่ใช้ร่วมกันได้
3. ติดตั้งและตั้งค่า React Navigation ในโปรเจกต์ React Native CLI ได้
4. กำหนดชนิดของรายการหน้าจอด้วย TypeScript เพื่อป้องกันการเรียกชื่อหน้าจอผิดได้
5. ใช้เมธอด navigate และ goBack เปลี่ยนหน้าจอได้

## 3.1 แนวคิดการนำทางแบบสแต็ก

การนำทางแบบสแต็ก (Stack Navigation) ทำงานเหมือนการวางการ์ดซ้อนกัน เมื่อเปิดหน้าใหม่ หน้านั้นจะถูกวางไว้ด้านบนสุด (Push) และเมื่อกดย้อนกลับ หน้าบนสุดจะถูกนำออก (Pop) เพื่อกลับไปยังหน้าก่อนหน้า ปุ่มย้อนกลับของ Android จะทำงานกับสแต็กนี้โดยอัตโนมัติ

![ภาพที่ 3.1 การทำงานของ Stack Navigator เมื่อเรียก navigate และ goBack](images/fig3-1.png)

**ภาพที่ 3.1** การทำงานของ Stack Navigator เมื่อเรียก navigate และ goBack

ภาพที่ 3.1 แสดงสถานะของสแต็ก เริ่มต้นมีเพียง LoginScreen เมื่อเรียก navigate('SignupScreen') หน้าสมัครสมาชิกจะซ้อนขึ้นด้านบน และเมื่อเรียก goBack() หน้าสมัครสมาชิกจะถูกนำออกเหลือเพียง LoginScreen

**ตารางที่ 3.1** ชนิดของ Navigator ที่ใช้บ่อยใน React Navigation

| Navigator (แพ็กเกจ) | ลักษณะและการใช้งาน |
|---|---|
| Native Stack<br>(@react-navigation/native-stack) | ใช้คอมโพเนนต์เนทีฟของระบบ ทำงานเร็ว เหมาะกับงานทั่วไป (ใช้ในเอกสารนี้) |
| Stack<br>(@react-navigation/stack) | เขียนด้วย JavaScript ปรับแต่งแอนิเมชันได้มาก ต้องติดตั้ง react-native-gesture-handler เพิ่ม |
| Bottom Tabs<br>(@react-navigation/bottom-tabs) | แถบแท็บด้านล่างสำหรับสลับหน้าหลัก (ใช้ในบทที่ 4) |
| Drawer<br>(@react-navigation/drawer) | เมนูเลื่อนจากขอบจอ เหมาะกับแอปที่มีเมนูจำนวนมาก |

ตารางที่ 3.1 เปรียบเทียบ Navigator หลัก เอกสารนี้เลือกใช้ Native Stack เพราะทีมผู้พัฒนา React Navigation แนะนำสำหรับงานทั่วไป มีประสิทธิภาพสูง และไม่ต้องติดตั้งไลบรารีจัดการท่าทางเพิ่ม (React Navigation, n.d.-b)

## 3.2 สร้างโปรเจกต์ testreact02

โปรเจกต์ testreact02 จะใช้ต่อเนื่องไปจนถึงบทที่ 8 ให้สร้างโปรเจกต์ใหม่ด้วยขั้นตอนเดียวกับหัวข้อ 2.4 จากนั้นเปิด Emulator และรันแอปเพื่อตรวจสอบว่าโปรเจกต์ทำงานได้ก่อนเริ่มเขียนโค้ด

**โค้ดตัวอย่างที่ 3.1 สร้างโปรเจกต์ testreact02 (Command Prompt)**

```bat
npx @react-native-community/cli@latest init testreact02
cd testreact02
npm start
:: เปิด Terminal ใหม่
npm run android
```

## 3.3 ออกแบบหน้าจอเข้าสู่ระบบ

หน้าจอเข้าสู่ระบบ สมัครสมาชิก และลืมรหัสผ่านมีรูปแบบคล้ายกัน จึงควรแยกสไตล์ไว้ในไฟล์เดียวแล้วนำเข้าไปใช้ร่วมกัน ให้สร้างโฟลเดอร์ screens ในโปรเจกต์ แล้วสร้างไฟล์ AuthStyles.ts

**โค้ดตัวอย่างที่ 3.2 สไตล์ที่ใช้ร่วมกันของกลุ่มหน้าจอยืนยันตัวตน (screens/AuthStyles.ts)**

```ts
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
  },
  input: {
    width: '100%',
    padding: 15,
    borderWidth: 1,
    borderColor: '#ccc',
    borderRadius: 8,
    marginBottom: 15,
    backgroundColor: '#fff',
  },
  button: {
    backgroundColor: '#007BFF',
    padding: 15,
    borderRadius: 8,
    alignItems: 'center',
    width: '100%',
    marginBottom: 15,
  },
  buttonText: {
    color: '#fff',
    fontWeight: 'bold',
    fontSize: 16,
  },
  link: {
    color: '#007BFF',
    marginTop: 10,
    textAlign: 'center',
  },
});

export default styles;
```

จากโค้ดตัวอย่างที่ 3.2 สไตล์ container จัดเนื้อหาให้อยู่กึ่งกลางจอ input กำหนดกรอบของช่องกรอกข้อมูลให้กว้างเต็มแนวนอนด้วย width: '100%' button และ buttonText กำหนดปุ่มสีน้ำเงิน และ link ใช้กับข้อความลิงก์ คำสั่ง export default styles ทำให้ไฟล์อื่นนำเข้าได้ด้วย import styles from './AuthStyles'

ถัดมาให้สร้างไฟล์ LoginScreen.tsx ในโฟลเดอร์ screens เวอร์ชันแรกนี้แสดงเฉพาะหน้าตาของฟอร์ม ยังไม่มีการเปลี่ยนหน้า

**โค้ดตัวอย่างที่ 3.3 หน้าจอเข้าสู่ระบบเวอร์ชันแรก (screens/LoginScreen.tsx)**

```tsx
import React from 'react';
import { View, Text, TextInput, TouchableOpacity } from 'react-native';
import styles from './AuthStyles';

const LoginScreen = () => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Login</Text>
      <TextInput
        style={styles.input}
        placeholder="Email"
        keyboardType="email-address"
        autoCapitalize="none"
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        secureTextEntry
      />
      <TouchableOpacity style={styles.button}>
        <Text style={styles.buttonText}>Login</Text>
      </TouchableOpacity>
      <TouchableOpacity>
        <Text style={styles.link}>Forgot Password?</Text>
      </TouchableOpacity>
      <TouchableOpacity>
        <Text style={styles.link}>Don't have an account? Sign up</Text>
      </TouchableOpacity>
    </View>
  );
};

export default LoginScreen;
```

จากโค้ดตัวอย่างที่ 3.3 คอมโพเนนต์ TextInput ใช้รับข้อความ โดยกำหนดคุณสมบัติตามตารางที่ 3.2 ส่วน TouchableOpacity เป็นพื้นที่ที่กดได้และจะจางลงเล็กน้อยเมื่อถูกกด ข้อความ Don't have an account? เขียนไว้ใน JSX ได้โดยตรงเพราะอยู่ระหว่างแท็ก Text

**ตารางที่ 3.2** คุณสมบัติของ TextInput ที่ใช้ในหน้าจอฟอร์ม

| คุณสมบัติ | ความหมาย |
|---|---|
| placeholder | ข้อความจาง ๆ แนะนำสิ่งที่ต้องกรอก |
| keyboardType | ชนิดแป้นพิมพ์ เช่น email-address, phone-pad, number-pad |
| secureTextEntry | ซ่อนข้อความที่พิมพ์ ใช้กับรหัสผ่าน |
| autoCapitalize | การขึ้นต้นด้วยตัวพิมพ์ใหญ่ อีเมลควรกำหนดเป็น none |
| value และ onChangeText | ผูกค่ากับ State เพื่อรับข้อมูลที่ผู้ใช้พิมพ์ (บทที่ 4) |

จากนั้นแก้ไขไฟล์ App.tsx ให้แสดงหน้าจอ LoginScreen ภายใน SafeAreaView ซึ่งช่วยไม่ให้เนื้อหาถูกบังด้วยแถบสถานะหรือรอยบากของหน้าจอ

**โค้ดตัวอย่างที่ 3.4 แสดงหน้าจอเข้าสู่ระบบ (App.tsx)**

```tsx
import React from 'react';
import {
  SafeAreaProvider,
  SafeAreaView,
} from 'react-native-safe-area-context';
import LoginScreen from './screens/LoginScreen';

const App = () => {
  return (
    <SafeAreaProvider>
      <SafeAreaView style={{ flex: 1 }}>
        <LoginScreen />
      </SafeAreaView>
    </SafeAreaProvider>
  );
};

export default App;
```

จากโค้ดตัวอย่างที่ 3.4 นำเข้า SafeAreaProvider และ SafeAreaView จากแพ็กเกจ react-native-safe-area-context ซึ่งติดตั้งมาพร้อมเทมเพลตแล้ว ไม่ควรใช้ SafeAreaView จากแพ็กเกจ react-native เพราะถูกประกาศเลิกใช้ (Deprecated) ใน React Native รุ่นใหม่

## 3.4 ติดตั้งและตั้งค่า React Navigation

ปิด Metro Bundler ก่อน แล้วติดตั้งแพ็กเกจหลักของ React Navigation, Native Stack Navigator และไลบรารีที่จำเป็น เนื่องจากแพ็กเกจเหล่านี้มีโค้ดเนทีฟ จึงต้องคอมไพล์แอปใหม่ด้วย npm run android ทุกครั้งหลังติดตั้ง

**โค้ดตัวอย่างที่ 3.5 ติดตั้ง React Navigation (Command Prompt ในโฟลเดอร์โปรเจกต์)**

```bat
npm install @react-navigation/native @react-navigation/native-stack
npm install react-native-screens react-native-safe-area-context
```

React Navigation กำหนดให้ตั้งค่าฝั่ง Android เพิ่มเพื่อป้องกันแอปปิดตัวเมื่อระบบสร้าง Activity ใหม่ (React Navigation, n.d.-a) ให้เปิดไฟล์ android/app/src/main/java/com/testreact02/MainActivity.kt แล้วเพิ่มคำสั่ง import สองบรรทัดและฟังก์ชัน onCreate ดังโค้ดตัวอย่างที่ 3.6

**โค้ดตัวอย่างที่ 3.6 ตั้งค่า react-native-screens (android/app/src/main/java/com/testreact02/MainActivity.kt)**

```kotlin
package com.testreact02

import android.os.Bundle
import com.facebook.react.ReactActivity
import com.facebook.react.ReactActivityDelegate
import com.facebook.react.defaults.DefaultNewArchitectureEntryPoint.fabricEnabled
import com.facebook.react.defaults.DefaultReactActivityDelegate
import com.swmansion.rnscreens.fragment.restoration.RNScreensFragmentFactory

class MainActivity : ReactActivity() {

  override fun getMainComponentName(): String = "testreact02"

  override fun createReactActivityDelegate(): ReactActivityDelegate =
      DefaultReactActivityDelegate(this, mainComponentName, fabricEnabled)

  // เพิ่มสำหรับ react-native-screens
  override fun onCreate(savedInstanceState: Bundle?) {
    supportFragmentManager.fragmentFactory = RNScreensFragmentFactory()
    super.onCreate(savedInstanceState)
  }
}
```

จากโค้ดตัวอย่างที่ 3.6 ฟังก์ชัน onCreate กำหนด RNScreensFragmentFactory ก่อนเรียก super.onCreate เพื่อให้ react-native-screens จัดการการคืนสถานะของหน้าจอได้ถูกต้อง ชื่อแพ็กเกจในบรรทัดแรกและค่าที่ getMainComponentName คืนกลับต้องตรงกับโปรเจกต์ของผู้เรียน (หากตั้งชื่อโปรเจกต์ต่างไปให้ใช้ชื่อเดิมในไฟล์)

นอกจากนี้ให้เปิดไฟล์ android/app/src/main/AndroidManifest.xml แล้วเพิ่มแอตทริบิวต์ android:enableOnBackInvokedCallback="false" ในแท็ก \<application\> เพื่อปิด Predictive Back ซึ่ง React Navigation ยังไม่รองรับ

**โค้ดตัวอย่างที่ 3.7 ปิด Predictive Back (android/app/src/main/AndroidManifest.xml)**

```xml
<application
  android:name=".MainApplication"
  android:enableOnBackInvokedCallback="false"
  ... >
```

## 3.5 กำหนดชนิดของหน้าจอด้วย TypeScript

การระบุชื่อหน้าจอเป็นข้อความ เช่น navigation.navigate('SignupScreen') มีความเสี่ยงพิมพ์ผิด TypeScript ช่วยตรวจสอบได้หากประกาศรายการหน้าจอไว้ล่วงหน้า (React Navigation, n.d.-c) ให้สร้างไฟล์ types.ts ไว้ที่โฟลเดอร์หลักของโปรเจกต์ (ระดับเดียวกับ App.tsx)

**โค้ดตัวอย่างที่ 3.8 ประกาศรายการหน้าจอและชนิดของ Props (types.ts)**

```ts
import type {
  NativeStackScreenProps,
} from '@react-navigation/native-stack';

// รายชื่อหน้าจอใน Stack และพารามิเตอร์ที่แต่ละหน้ารับ (undefined = ไม่รับ)
export type AuthStackParamList = {
  LoginScreen: undefined;
  SignupScreen: undefined;
  ForgotPasswordScreen: undefined;
};

// ชนิดของ props (navigation, route) สำหรับแต่ละหน้าจอ
export type AuthScreenProps<T extends keyof AuthStackParamList> =
  NativeStackScreenProps<AuthStackParamList, T>;
```

จากโค้ดตัวอย่างที่ 3.8 ชนิด AuthStackParamList ระบุชื่อหน้าจอทั้งสามและพารามิเตอร์ที่แต่ละหน้ารับ ค่า undefined หมายถึงไม่รับพารามิเตอร์ ส่วน AuthScreenProps เป็นชนิดแบบ Generic ที่รับชื่อหน้าจอ แล้วคืนชนิดของ props ที่มี navigation และ route ให้ตรงกับหน้าจอนั้น หากเรียก navigate ด้วยชื่อที่ไม่มีในรายการ Visual Studio Code จะขีดเส้นใต้สีแดงทันที

## 3.6 สร้างหน้าจอสมัครสมาชิกและลืมรหัสผ่าน

สร้างไฟล์ SignupScreen.tsx และ ForgotPasswordScreen.tsx ในโฟลเดอร์ screens แล้วพิมพ์โค้ดตามโค้ดตัวอย่างที่ 3.9 และ 3.10

**โค้ดตัวอย่างที่ 3.9 หน้าจอสมัครสมาชิก (screens/SignupScreen.tsx)**

```tsx
import React from 'react';
import { View, Text, TextInput, TouchableOpacity } from 'react-native';
import styles from './AuthStyles';
import type { AuthScreenProps } from '../types';

const SignupScreen = ({ navigation }: AuthScreenProps<'SignupScreen'>) => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Sign Up</Text>
      <TextInput style={styles.input} placeholder="Name" />
      <TextInput
        style={styles.input}
        placeholder="Email"
        keyboardType="email-address"
        autoCapitalize="none"
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        secureTextEntry
      />
      <TextInput
        style={styles.input}
        placeholder="Confirm Password"
        secureTextEntry
      />
      <TouchableOpacity style={styles.button}>
        <Text style={styles.buttonText}>Sign Up</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={() => navigation.popTo('LoginScreen')}>
        <Text style={styles.link}>Already have an account? Login</Text>
      </TouchableOpacity>
    </View>
  );
};

export default SignupScreen;
```

**โค้ดตัวอย่างที่ 3.10 หน้าจอลืมรหัสผ่าน (screens/ForgotPasswordScreen.tsx)**

```tsx
import React from 'react';
import { View, Text, TextInput, TouchableOpacity } from 'react-native';
import styles from './AuthStyles';
import type { AuthScreenProps } from '../types';

const ForgotPasswordScreen = ({
  navigation,
}: AuthScreenProps<'ForgotPasswordScreen'>) => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Forgot Password</Text>
      <TextInput
        style={styles.input}
        placeholder="Email"
        keyboardType="email-address"
        autoCapitalize="none"
      />
      <TouchableOpacity style={styles.button}>
        <Text style={styles.buttonText}>Reset Password</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={() => navigation.goBack()}>
        <Text style={styles.link}>Back to Login</Text>
      </TouchableOpacity>
    </View>
  );
};

export default ForgotPasswordScreen;
```

จากโค้ดตัวอย่างที่ 3.9 และ 3.10 แต่ละหน้าจอรับ navigation ผ่าน Props ด้วยชนิด AuthScreenProps ของตัวเอง หน้าสมัครสมาชิกเรียก navigation.popTo('LoginScreen') เพื่อย้อนกลับไปหน้าเข้าสู่ระบบที่มีอยู่แล้วในสแต็ก ข้อควรระวังคือตั้งแต่ React Navigation รุ่น 7 เมธอด navigate จะไม่ย้อนกลับไปหน้าเดิมอีกต่อไป แต่จะสร้างหน้าใหม่ซ้อนด้านบน หากใช้ navigate ในกรณีนี้สแต็กจะยาวขึ้นเรื่อย ๆ (React Navigation, n.d.-d) ส่วนหน้าลืมรหัสผ่านใช้ navigation.goBack() ซึ่งเหมาะกับกรณีที่ต้องการกลับไปหน้าก่อนหน้าเสมอ

ถัดมาแก้ไข LoginScreen.tsx ให้รับ navigation และกำหนด onPress ให้ลิงก์ทั้งสองตามโค้ดตัวอย่างที่ 3.11

**โค้ดตัวอย่างที่ 3.11 หน้าจอเข้าสู่ระบบที่เปลี่ยนหน้าได้ (screens/LoginScreen.tsx)**

```tsx
import React from 'react';
import { View, Text, TextInput, TouchableOpacity } from 'react-native';
import styles from './AuthStyles';
import type { AuthScreenProps } from '../types';

const LoginScreen = ({ navigation }: AuthScreenProps<'LoginScreen'>) => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Login</Text>
      <TextInput
        style={styles.input}
        placeholder="Email"
        keyboardType="email-address"
        autoCapitalize="none"
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        secureTextEntry
      />
      <TouchableOpacity style={styles.button}>
        <Text style={styles.buttonText}>Login</Text>
      </TouchableOpacity>
      <TouchableOpacity
        onPress={() => navigation.navigate('ForgotPasswordScreen')}>
        <Text style={styles.link}>Forgot Password?</Text>
      </TouchableOpacity>
      <TouchableOpacity onPress={() => navigation.navigate('SignupScreen')}>
        <Text style={styles.link}>Don't have an account? Sign up</Text>
      </TouchableOpacity>
    </View>
  );
};

export default LoginScreen;
```

![ภาพที่ 3.2 หน้าจอทั้งสามและเส้นทางการนำทาง](images/fig3-2.png)

**ภาพที่ 3.2** หน้าจอทั้งสามและเส้นทางการนำทาง

ภาพที่ 3.2 แสดงหน้าจอทั้งสามบน Emulator ลิงก์ Forgot Password? พาไปหน้าลืมรหัสผ่าน และลิงก์ Sign up พาไปหน้าสมัครสมาชิก

## 3.7 กำหนด Stack Navigator ในไฟล์ App.tsx

ขั้นตอนสุดท้ายคือสร้าง Navigator และลงทะเบียนหน้าจอทั้งหมดในไฟล์ App.tsx ตามโค้ดตัวอย่างที่ 3.12

**โค้ดตัวอย่างที่ 3.12 ลงทะเบียนหน้าจอใน Native Stack Navigator (App.tsx)**

```tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import LoginScreen from './screens/LoginScreen';
import SignupScreen from './screens/SignupScreen';
import ForgotPasswordScreen from './screens/ForgotPasswordScreen';
import type { AuthStackParamList } from './types';

const Stack = createNativeStackNavigator<AuthStackParamList>();

const App = () => {
  return (
    <SafeAreaProvider>
      <NavigationContainer>
        <Stack.Navigator
          initialRouteName="LoginScreen"
          screenOptions={{ headerShown: false }}>
          <Stack.Screen name="LoginScreen" component={LoginScreen} />
          <Stack.Screen name="SignupScreen" component={SignupScreen} />
          <Stack.Screen
            name="ForgotPasswordScreen"
            component={ForgotPasswordScreen}
          />
        </Stack.Navigator>
      </NavigationContainer>
    </SafeAreaProvider>
  );
};

export default App;
```

จากโค้ดตัวอย่างที่ 3.12 สามารถอธิบายส่วนสำคัญได้ดังนี้

- createNativeStackNavigator\<AuthStackParamList\>() สร้างอ็อบเจกต์ Stack ที่รู้จักรายการหน้าจอจากชนิดที่ประกาศไว้
- NavigationContainer คอมโพเนนต์ที่ต้องครอบ Navigator ทั้งหมดเพียงครั้งเดียว ทำหน้าที่เก็บสถานะการนำทางของทั้งแอป
- initialRouteName กำหนดหน้าแรกที่แสดงเมื่อเปิดแอป
- screenOptions={{ headerShown: false }} ซ่อนแถบหัวเรื่องของทุกหน้าในสแต็กนี้ เพราะแต่ละหน้ามีหัวข้อของตนเองแล้ว
- Stack.Screen ลงทะเบียนหน้าจอ โดย name ต้องตรงกับชื่อใน AuthStackParamList และ component คือคอมโพเนนต์ที่แสดง

**ตารางที่ 3.3** เมธอดของอ็อบเจกต์ navigation ที่ใช้บ่อย

| เมธอด | การทำงาน |
|---|---|
| navigate('ชื่อหน้า', params) | ไปยังหน้าที่ระบุ ถ้าเป็นหน้าปัจจุบันอยู่แล้วจะไม่ทำอะไร นอกนั้นจะซ้อนหน้าใหม่ด้านบน |
| push('ชื่อหน้า', params) | เพิ่มหน้าใหม่ซ้อนด้านบนเสมอ แม้เป็นหน้าเดิม |
| goBack() | ย้อนกลับไปหน้าก่อนหน้า |
| popTo('ชื่อหน้า') | ย้อนกลับไปยังหน้าที่ระบุซึ่งมีอยู่แล้วในสแต็ก |
| replace('ชื่อหน้า') | แทนที่หน้าปัจจุบัน ผู้ใช้ย้อนกลับมาหน้าเดิมไม่ได้ |
| popToTop() | ย้อนกลับไปหน้าแรกสุดของสแต็ก |

ตารางที่ 3.3 สรุปเมธอดสำหรับควบคุมการนำทาง ผู้เรียนควรเลือก navigate สำหรับการไปหน้าใหม่ ใช้ goBack หรือ popTo เมื่อต้องการย้อนกลับ และใช้ replace เมื่อไม่ต้องการให้ผู้ใช้ย้อนกลับ เช่น หลังจากเข้าสู่ระบบสำเร็จ

## สรุปท้ายบท

React Navigation เป็นไลบรารีมาตรฐานสำหรับการนำทางใน React Native การนำทางแบบสแต็กทำงานแบบซ้อนการ์ด เรียก navigate เพื่อไปหน้าใหม่และ goBack เพื่อย้อนกลับ การติดตั้งต้องเพิ่มแพ็กเกจ @react-navigation/native, @react-navigation/native-stack, react-native-screens และ react-native-safe-area-context พร้อมตั้งค่า MainActivity.kt และคอมไพล์แอปใหม่

การแยกสไตล์เป็นไฟล์กลางช่วยลดโค้ดซ้ำ และการประกาศ ParamList ด้วย TypeScript ช่วยตรวจจับการเรียกชื่อหน้าจอผิดตั้งแต่ขณะเขียนโค้ด ทั้งหมดนี้เป็นพื้นฐานของระบบเข้าสู่ระบบที่จะพัฒนาต่อในบทถัดไป

## คำถามทบทวนท้ายบท

1. อธิบายการทำงานของ Stack Navigator เมื่อผู้ใช้เปิดหน้าใหม่และกดปุ่มย้อนกลับ
2. Native Stack Navigator กับ Stack Navigator แตกต่างกันอย่างไร
3. เหตุใดหลังติดตั้งแพ็กเกจ react-native-screens จึงต้องรันคำสั่ง npm run android ใหม่ แทนการรอ Fast Refresh
4. ชนิด AuthStackParamList มีประโยชน์อย่างไร หากต้องการเพิ่มหน้าจอ TermsScreen ต้องแก้ไขไฟล์ใดบ้าง
5. เมธอด navigate, popTo และ replace ต่างกันอย่างไร จงยกตัวอย่างสถานการณ์ที่ควรใช้แต่ละเมธอด
6. หากเรียก navigation.navigate('Signup') แต่ลงทะเบียนหน้าจอไว้ด้วยชื่อ SignupScreen จะเกิดผลอย่างไรทั้งขณะเขียนโค้ดและขณะรันแอป

## เอกสารอ้างอิง

Meta Platforms. (n.d.). *TextInput*. React Native. สืบค้นจาก https://reactnative.dev/docs/textinput

React Navigation. (n.d.-a). *Getting started*. สืบค้นจาก https://reactnavigation.org/docs/getting-started

React Navigation. (n.d.-b). *Native Stack Navigator*. สืบค้นจาก https://reactnavigation.org/docs/native-stack-navigator

React Navigation. (n.d.-c). *Type checking with TypeScript*. สืบค้นจาก https://reactnavigation.org/docs/typescript

React Navigation. (n.d.-d). *Upgrading from 6.x*. สืบค้นจาก https://reactnavigation.org/docs/upgrading-from-6.x

Software Mansion. (n.d.). *react-native-screens*. GitHub. สืบค้นจาก https://github.com/software-mansion/react-native-screens
