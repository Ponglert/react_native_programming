# บทที่ 2 การติดตั้งเครื่องมือและพื้นฐานของ React Native

## บทนำ

แอปพลิเคชันบนมือถือในปัจจุบันต้องรองรับทั้งระบบปฏิบัติการ Android และ iOS การเขียนแยกสองภาษาทำให้ใช้เวลาและต้นทุนสูง React Native เป็นเฟรมเวิร์กที่ช่วยให้นักพัฒนาเขียนโค้ดด้วย JavaScript หรือ TypeScript เพียงชุดเดียว แล้วได้แอปที่แสดงผลด้วยส่วนติดต่อผู้ใช้แบบเนทีฟ (Native UI) ของแต่ละระบบ (Meta Platforms, n.d.-a)

บทนี้อธิบายแนวคิดคอมโพเนนต์ (Component) ของ React ความแตกต่างระหว่าง React กับ React Native การติดตั้งเครื่องมือพัฒนาบนระบบปฏิบัติการ Windows การสร้างและรันแอปแรกบน Android Emulator และปิดท้ายด้วยการสร้างคอมโพเนนต์ที่นำกลับมาใช้ซ้ำได้

## วัตถุประสงค์การเรียนรู้

1. อธิบายแนวคิดคอมโพเนนต์ของ React และหลักการทำงานของ React Native ได้
2. ติดตั้งและตั้งค่าเครื่องมือพัฒนา ได้แก่ Node.js, JDK, Android Studio และ Visual Studio Code ได้ถูกต้อง
3. สร้างโปรเจกต์ React Native และรันแอปบน Android Emulator ได้
4. อธิบายโครงสร้างไฟล์และโฟลเดอร์ของโปรเจกต์ React Native ได้
5. เขียนคอมโพเนนต์พื้นฐานด้วย View, Text และ StyleSheet และส่งข้อมูลผ่าน Props ได้

## 2.1 React และแนวคิดคอมโพเนนต์

React เป็นไลบรารี JavaScript สำหรับสร้างส่วนติดต่อผู้ใช้ (User Interface) แนวคิดหลักคือการแบ่งหน้าจอที่ซับซ้อนออกเป็นชิ้นส่วนย่อยที่เรียกว่า คอมโพเนนต์ (Component) แต่ละชิ้นมีหน้าที่ชัดเจน ทำงานได้อิสระ และนำกลับมาใช้ซ้ำได้ เมื่อนำคอมโพเนนต์มาประกอบกันจะได้หน้าจอที่สมบูรณ์ (Meta Open Source, n.d.)

![ภาพที่ 2.1 การแบ่งหน้าจอออกเป็นคอมโพเนนต์และโครงสร้างแบบต้นไม้ (Component Tree)](images/fig2-01.png)

**ภาพที่ 2.1** การแบ่งหน้าจอออกเป็นคอมโพเนนต์และโครงสร้างแบบต้นไม้ (Component Tree)

จากภาพที่ 2.1 หน้าจอด้านซ้ายแบ่งออกเป็นคอมโพเนนต์ Header, ProfileCard, ListItem และ TabBar ด้านขวาแสดงความสัมพันธ์แบบต้นไม้ที่มีคอมโพเนนต์ App เป็นราก คอมโพเนนต์ ListItem ถูกเรียกใช้สองครั้งโดยไม่ต้องเขียนโค้ดซ้ำ ซึ่งเป็นข้อดีสำคัญของการพัฒนาแบบคอมโพเนนต์

คอมโพเนนต์ของ React เขียนในรูปฟังก์ชันที่คืนค่าเป็น JSX (JavaScript XML) ซึ่งเป็นไวยากรณ์ที่ผสมแท็กคล้าย HTML เข้ากับ JavaScript คอมโพเนนต์รับข้อมูลจากภายนอกผ่าน Props และเก็บข้อมูลที่เปลี่ยนแปลงได้ภายในตัวเองด้วย State ซึ่งจะศึกษาโดยละเอียดในบทที่ 4

## 2.2 React Native คืออะไร

React Native เป็นเฟรมเวิร์กแบบข้ามแพลตฟอร์ม (Cross-Platform Framework) ที่บริษัท Meta (เดิมชื่อ Facebook) พัฒนาขึ้น ใช้หลักการเดียวกับ React แต่แทนที่จะแสดงผลเป็นแท็ก HTML บนเว็บเบราว์เซอร์ React Native จะแปลงคอมโพเนนต์เป็นวิวเนทีฟ (Native View) ของ Android และ iOS ทำให้แอปมีรูปลักษณ์และความเร็วใกล้เคียงแอปที่เขียนด้วย Kotlin หรือ Swift (Meta Platforms, n.d.-a)

![ภาพที่ 2.2 หลักการทำงานของ React Native](images/fig2-02.png)

**ภาพที่ 2.2** หลักการทำงานของ React Native

ภาพที่ 2.2 แสดงการทำงานสามชั้น ชั้นบนคือโค้ด React ที่นักพัฒนาเขียน ชั้นกลางคือ React Native ซึ่งรันโค้ดด้วยเอนจิน Hermes และใช้สถาปัตยกรรมใหม่ (New Architecture) ที่ประกอบด้วย JSI, Fabric Renderer และ TurboModules ทำหน้าที่สื่อสารกับระบบปฏิบัติการโดยตรง ชั้นล่างคือคอมโพเนนต์เนทีฟจริงของแต่ละแพลตฟอร์ม เช่น \<Text\> จะกลายเป็น TextView บน Android และ UILabel บน iOS

**ตารางที่ 2.1** เปรียบเทียบแท็กของ React บนเว็บกับคอมโพเนนต์ของ React Native

| **React (เว็บ)** | **React Native**                    | **หน้าที่**                             |
|-----------------|-------------------------------------|--------------------------------------|
| \<div\>         | \<View\>                            | กล่องสำหรับจัดวางคอมโพเนนต์อื่น            |
| \<p\>, \<span\> | \<Text\>                            | แสดงข้อความ (ข้อความทุกชนิดต้องอยู่ใน Text) |
| \<input\>       | \<TextInput\>                       | ช่องรับข้อความจากผู้ใช้                    |
| \<img\>         | \<Image\>                           | แสดงรูปภาพ                            |
| \<button\>      | \<Pressable\>, \<TouchableOpacity\> | ปุ่มหรือพื้นที่ที่กดได้                        |
| \<ul\> + map()  | \<FlatList\>                        | แสดงรายการข้อมูลจำนวนมากแบบเลื่อนได้      |
| CSS             | StyleSheet                          | กำหนดสไตล์ด้วยอ็อบเจกต์ JavaScript       |

ตารางที่ 2.1 เปรียบเทียบสิ่งที่ผู้เรียนคุ้นเคยจากการเขียนเว็บกับคอมโพเนนต์ที่ใช้ใน React Native ข้อควรจำคือ React Native ไม่มีแท็ก HTML และไม่ใช้ไฟล์ CSS แต่ใช้คอมโพเนนต์หลักที่เตรียมไว้ และกำหนดสไตล์ด้วยอ็อบเจกต์ที่มีชื่อคุณสมบัติแบบ camelCase เช่น backgroundColor แทน background-color

## 2.3 การติดตั้งเครื่องมือพัฒนา

การพัฒนาแอป Android ด้วย React Native CLI บน Windows ต้องใช้เครื่องมือหลายตัวทำงานร่วมกัน ตารางที่ 2.2 สรุปเครื่องมือและรุ่นที่แนะนำ ณ เวลาที่จัดทำเอกสาร (React Native 0.88)

**ตารางที่ 2.2** เครื่องมือที่ต้องติดตั้งและหน้าที่

| **เครื่องมือ**          | **รุ่นที่แนะนำ**     | **หน้าที่**                          |
|----------------------|------------------|-----------------------------------|
| Node.js และ npm      | 22.13 ขึ้นไป (LTS) | รัน Metro Bundler และติดตั้งแพ็กเกจ    |
| JDK                  | 17               | คอมไพล์ส่วน Android ด้วย Gradle      |
| Android Studio       | รุ่นล่าสุด           | ติดตั้ง Android SDK และสร้าง Emulator |
| Android SDK Platform | 35 หรือ 36        | ชุดพัฒนาสำหรับ Android 15/16         |
| Visual Studio Code   | รุ่นล่าสุด           | เขียนและแก้ไขโค้ด                    |
| Git                  | รุ่นล่าสุด           | จัดการเวอร์ชันของซอร์สโค้ด             |

### 2.3.1 ติดตั้ง Node.js

ดาวน์โหลดตัวติดตั้งรุ่น LTS จากเว็บไซต์ <https://nodejs.org> แล้วติดตั้งตามค่าเริ่มต้น เมื่อติดตั้งเสร็จให้เปิด Command Prompt เพื่อตรวจสอบรุ่นด้วยคำสั่ง node -v และ npm -v

![ภาพที่ 2.3 หน้าดาวน์โหลด Node.js](images/fig2-03.jpg)

**ภาพที่ 2.3** หน้าดาวน์โหลด Node.js

ภาพที่ 2.3 แสดงหน้าดาวน์โหลด Node.js ให้เลือกระบบปฏิบัติการ Windows และสถาปัตยกรรม x64 แล้วกดปุ่มดาวน์โหลดตัวติดตั้ง (Prebuilt Installer)

### 2.3.2 ติดตั้ง JDK 17 ด้วย Chocolatey

Chocolatey เป็นตัวจัดการแพ็กเกจของ Windows ติดตั้งได้ตามขั้นตอนที่ <https://chocolatey.org/install> จากนั้นเปิด Command Prompt แบบ Run as administrator แล้วติดตั้ง JDK 17 ตามที่เอกสารของ React Native แนะนำ (Meta Platforms, n.d.-b)

**โค้ดตัวอย่างที่ 2.1 ติดตั้ง JDK 17 และตรวจสอบรุ่น (Command Prompt แบบ Administrator)**

```bat
choco install -y microsoft-openjdk17
java -version
```

จากโค้ดตัวอย่างที่ 2.1 บรรทัดแรกติดตั้ง Microsoft Build of OpenJDK 17 บรรทัดที่สองตรวจสอบว่าระบบเรียกใช้ Java รุ่น 17 ได้ ไม่ควรใช้ JDK รุ่นที่สูงกว่านี้ เพราะอาจทำให้ Gradle คอมไพล์ไม่ผ่าน

![ภาพที่ 2.4 หน้าเอกสาร Set Up Your Environment ของ React Native](images/fig2-04.jpg)

**ภาพที่ 2.4** หน้าเอกสาร Set Up Your Environment ของ React Native

ภาพที่ 2.4 แสดงหน้าเอกสารการตั้งค่าสภาพแวดล้อม ให้เลือก Development OS เป็น Windows และ Target OS เป็น Android เพื่อดูขั้นตอนที่ตรงกับเครื่องของผู้เรียน

### 2.3.3 ติดตั้ง Android Studio และ Android SDK

ดาวน์โหลด Android Studio จาก <https://developer.android.com/studio> ระหว่างติดตั้งให้เลือกติดตั้ง Android SDK, Android SDK Platform และ Android Virtual Device เมื่อเปิดโปรแกรมครั้งแรกให้เข้าเมนู More Actions \> SDK Manager แล้วตรวจสอบรายการต่อไปนี้

- SDK Platforms เลือก Android 15 (API 35) หรือ Android 16 (API 36) และเปิด Show Package Details เพื่อเลือก Google Play x86_64 System Image (จำเป็นสำหรับการทดสอบการแจ้งเตือนในบทที่ 7)
- SDK Tools เลือก Android SDK Build-Tools, Android SDK Command-line Tools และ Android Emulator

![ภาพที่ 2.5 หน้าดาวน์โหลด Android Studio](images/fig2-05.jpg)

**ภาพที่ 2.5** หน้าดาวน์โหลด Android Studio

![ภาพที่ 2.6 การเลือก SDK Platform ใน SDK Manager](images/fig2-06.jpg)

**ภาพที่ 2.6** การเลือก SDK Platform ใน SDK Manager

ภาพที่ 2.5 และภาพที่ 2.6 แสดงหน้าดาวน์โหลดโปรแกรมและหน้าต่าง SDK Manager ตามลำดับ ช่อง Android SDK Location ด้านบนของ SDK Manager คือตำแหน่งที่ติดตั้ง SDK ซึ่งต้องนำไปตั้งค่าตัวแปรสภาพแวดล้อมในขั้นตอนถัดไป

จากนั้นเปิด Control Panel \> System \> Advanced system settings \> Environment Variables แล้วสร้างตัวแปรผู้ใช้ชื่อ ANDROID_HOME ให้มีค่าเป็นตำแหน่งของ SDK เช่น %LOCALAPPDATA%\Android\Sdk และเพิ่ม %ANDROID_HOME%\platform-tools กับ %ANDROID_HOME%\emulator ลงในตัวแปร Path

![ภาพที่ 2.7 การตั้งค่าตัวแปรสภาพแวดล้อมของ Android SDK](images/fig2-07.jpg)

**ภาพที่ 2.7** การตั้งค่าตัวแปรสภาพแวดล้อมของ Android SDK

ภาพที่ 2.7 แสดงหน้าต่าง Environment Variables เมื่อตั้งค่าเสร็จให้ปิดและเปิด Command Prompt ใหม่ แล้วพิมพ์ adb --version หากแสดงรุ่นของ Android Debug Bridge แสดงว่าตั้งค่าถูกต้อง

### 2.3.4 ติดตั้ง Visual Studio Code และส่วนขยาย

ดาวน์โหลด Visual Studio Code จาก <https://code.visualstudio.com> แล้วติดตั้งส่วนขยาย (Extension) ที่ช่วยในการพัฒนา ได้แก่ React Native Tools สำหรับดีบักและเรียกคำสั่งของ React Native และ Expo Tools (ไม่บังคับ) สำหรับผู้ที่ใช้ Expo ในงานอื่น

![ภาพที่ 2.8 หน้าดาวน์โหลด Visual Studio Code](images/fig2-08.jpg)

**ภาพที่ 2.8** หน้าดาวน์โหลด Visual Studio Code

![ภาพที่ 2.9 การติดตั้งส่วนขยาย React Native Tools](images/fig2-09.jpg)

**ภาพที่ 2.9** การติดตั้งส่วนขยาย React Native Tools

ภาพที่ 2.9 แสดงการค้นหาและติดตั้งส่วนขยายจากแถบ Extensions (Ctrl+Shift+X) ทางด้านซ้ายของ Visual Studio Code

### 2.3.5 ติดตั้ง Git

ดาวน์โหลด Git จาก <https://git-scm.com/downloads> และติดตั้งตามค่าเริ่มต้น Git ใช้จัดเก็บประวัติการแก้ไขโค้ดและจำเป็นต่อการทำงานเป็นทีม

## 2.4 สร้างและรันแอปพลิเคชันแรก

React Native รุ่นปัจจุบันสร้างโปรเจกต์ผ่าน Community CLI ด้วยคำสั่ง npx โดยไม่ต้องติดตั้งเครื่องมือแบบ global ไว้ในเครื่อง (Meta Platforms, n.d.-d) ทำตามขั้นตอนต่อไปนี้

1. สร้างโฟลเดอร์สำหรับเก็บโปรเจกต์ เช่น D:\React แล้วเปิด Command Prompt และใช้คำสั่ง cd เข้าไปยังโฟลเดอร์นั้น
2. หากเคยติดตั้ง react-native-cli แบบ global ไว้ ให้ถอนการติดตั้งก่อน แล้วสร้างโปรเจกต์ใหม่ชื่อ testreact01 ตามโค้ดตัวอย่างที่ 2.2
3. เปิด Android Studio เลือก More Actions \> Virtual Device Manager แล้วสร้างอุปกรณ์เสมือน เช่น Pixel 9 ที่ใช้ System Image แบบ Google Play API 35 หรือ 36 จากนั้นกดรันและรอจนหน้าจอโหลดเสร็จ
4. เปิดโฟลเดอร์โปรเจกต์ใน Visual Studio Code เลือกเมนู Terminal \> New Terminal และเปลี่ยนชนิดเทอร์มินัลเป็น Command Prompt
5. เทอร์มินัลที่หนึ่งรัน npm start เพื่อเปิด Metro Bundler แล้วเปิดเทอร์มินัลที่สองรัน npm run android เพื่อคอมไพล์และติดตั้งแอปลง Emulator

**โค้ดตัวอย่างที่ 2.2 สร้างโปรเจกต์และรันแอป (Command Prompt)**

```bat
npm uninstall -g react-native-cli @react-native-community/cli
npx @react-native-community/cli@latest init testreact01
cd testreact01

:: Terminal 1
npm start

:: Terminal 2
npm run android
```

จากโค้ดตัวอย่างที่ 2.2 คำสั่ง init จะดาวน์โหลดเทมเพลตรุ่นล่าสุด สร้างโฟลเดอร์ testreact01 และติดตั้งแพ็กเกจทั้งหมดให้อัตโนมัติ การรันครั้งแรกจะใช้เวลานานเพราะ Gradle ต้องดาวน์โหลดไลบรารีของ Android ส่วนบรรทัดที่ขึ้นต้นด้วย :: เป็นหมายเหตุของ Command Prompt

![ภาพที่ 2.10 การเปิด Terminal แบบ Command Prompt ใน Visual Studio Code](images/fig2-10.jpg)

**ภาพที่ 2.10** การเปิด Terminal แบบ Command Prompt ใน Visual Studio Code

![ภาพที่ 2.11 เครื่องมือและขั้นตอนการรันแอปในระหว่างพัฒนา](images/fig2-11.png)

**ภาพที่ 2.11** เครื่องมือและขั้นตอนการรันแอปในระหว่างพัฒนา

ภาพที่ 2.11 สรุปการทำงานของเครื่องมือ คำสั่ง npm run android ใช้ Gradle ร่วมกับ JDK และ Android SDK คอมไพล์แอปแบบ Debug แล้วติดตั้งลง Emulator ส่วน Metro Bundler ที่เปิดด้วย npm start ทำหน้าที่รวมโค้ด JavaScript ส่งให้แอป เมื่อบันทึกไฟล์ แอปจะอัปเดตทันทีด้วยคุณสมบัติ Fast Refresh โดยไม่ต้องคอมไพล์ใหม่

**ตารางที่ 2.3** ปัญหาที่พบบ่อยเมื่อรันแอปครั้งแรกและวิธีแก้ไข

| **อาการ**                            | **วิธีแก้ไข**                                                                                             |
|--------------------------------------|--------------------------------------------------------------------------------------------------------|
| SDK location not found               | ตรวจสอบตัวแปร ANDROID_HOME แล้วเปิดเทอร์มินัลใหม่                                                             |
| No connected devices                 | เปิด Emulator ก่อน และตรวจสอบด้วยคำสั่ง adb devices                                                         |
| Build ค้างหรือล้มเหลวหลังติดตั้งแพ็กเกจใหม่   | cd android แล้วรัน gradlew clean จากนั้นกลับมารัน npm run android ใหม่ หากยังไม่หาย ให้ลบโฟลเดอร์ android\\gradle |
| Port 8081 already in use             | ปิดหน้าต่าง Metro เดิม หรือรัน npm start -- --reset-cache                                                    |
| Unsupported class file major version | เครื่องใช้ JDK รุ่นสูงเกินไป ให้ใช้ JDK 17                                                                      |

ตารางที่ 2.3 รวบรวมข้อผิดพลาดที่ผู้เรียนพบบ่อย ข้อความแสดงข้อผิดพลาดของ Gradle มักยาวมาก ให้อ่านบรรทัดที่ขึ้นต้นด้วย What went wrong ซึ่งบอกสาเหตุหลัก

## 2.5 โครงสร้างโปรเจกต์ React Native

![ภาพที่ 2.12 โครงสร้างไฟล์และโฟลเดอร์ของโปรเจกต์](images/fig2-12.png)

**ภาพที่ 2.12** โครงสร้างไฟล์และโฟลเดอร์ของโปรเจกต์

ภาพที่ 2.12 แสดงไฟล์สำคัญของโปรเจกต์ ไฟล์ index.js เป็นจุดเริ่มต้นที่ลงทะเบียนคอมโพเนนต์ App กับระบบ ไฟล์ App.tsx เป็นคอมโพเนนต์หลักที่ผู้เรียนจะแก้ไขบ่อยที่สุด นามสกุล .tsx หมายถึงไฟล์ TypeScript ที่มี JSX ส่วนโฟลเดอร์ android เก็บโปรเจกต์ Android ที่จะแก้ไขในบทที่ 3, 7 และ 8 และ package.json เก็บรายชื่อแพ็กเกจที่ติดตั้งด้วย npm

## 2.6 แก้ไขแอปพลิเคชันแรก

เปิดไฟล์ App.tsx ลบโค้ดเดิมทั้งหมด แล้วพิมพ์โค้ดตามโค้ดตัวอย่างที่ 2.3 เมื่อบันทึกไฟล์ หน้าจอบน Emulator จะเปลี่ยนเป็นข้อความทักทายทันที

**โค้ดตัวอย่างที่ 2.3 แอปแรก (App.tsx)**

```tsx
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>สวัสดี Ponglert Sangkaphet</Text>
      <Text>แอปพลิเคชันแรกด้วย React Native</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 8,
  },
});
```

จากโค้ดตัวอย่างที่ 2.3 สามารถอธิบายการทำงานได้ดังนี้

- **บรรทัด import** นำเข้า React และคอมโพเนนต์หลัก StyleSheet, Text, View จากแพ็กเกจ react-native
- **export default function App()** ประกาศคอมโพเนนต์แบบฟังก์ชันชื่อ App และส่งออกให้ index.js เรียกใช้ ค่าที่ return คือ JSX ที่อธิบายหน้าจอ
- **\<View style={styles.container}\>** กล่องหลักที่จัดเนื้อหาไว้กึ่งกลางหน้าจอ ส่วน \<Text\> สองตัวแสดงข้อความ
- **StyleSheet.create()** สร้างชุดสไตล์ flex: 1 ทำให้ View ขยายเต็มหน้าจอ alignItems และ justifyContent จัดเนื้อหาให้อยู่กึ่งกลางแนวนอนและแนวตั้ง

**ตารางที่ 2.4** คุณสมบัติ Flexbox ที่ใช้บ่อยใน React Native

| **คุณสมบัติ**      | **ความหมาย**                                           |
|-----------------|--------------------------------------------------------|
| flex: 1         | ขยายเต็มพื้นที่ที่เหลือของกล่องแม่                               |
| flexDirection   | ทิศทางการจัดเรียง column (ค่าเริ่มต้น แนวตั้ง) หรือ row (แนวนอน) |
| justifyContent  | จัดตำแหน่งตามแกนหลัก เช่น center, space-between            |
| alignItems      | จัดตำแหน่งตามแกนรอง เช่น center, stretch                  |
| padding, margin | ระยะห่างภายในและภายนอกกล่อง หน่วยเป็น dp (ไม่ต้องใส่ px)      |

ตารางที่ 2.4 สรุปคุณสมบัติ Flexbox ซึ่งเป็นระบบจัดวางหลักของ React Native ข้อแตกต่างจากเว็บคือค่าเริ่มต้นของ flexDirection เป็น column ไม่ใช่ row (Meta Platforms, n.d.-c)

## 2.7 ตัวอย่างประยุกต์: คอมโพเนนต์ ProfileCard ที่นำกลับมาใช้ซ้ำ

ตัวอย่างนี้สร้างคอมโพเนนต์การ์ดแสดงชื่อและตำแหน่งของสมาชิกในทีม แล้วเรียกใช้ซ้ำสามครั้งด้วยข้อมูลต่างกัน ให้สร้างโฟลเดอร์ components ในโปรเจกต์ แล้วสร้างไฟล์ ProfileCard.tsx

**โค้ดตัวอย่างที่ 2.4 คอมโพเนนต์การ์ดที่รับข้อมูลผ่าน Props (components/ProfileCard.tsx)**

```tsx
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';

// กำหนดชนิดของ props ที่คอมโพเนนต์นี้รับ
type ProfileCardProps = {
  name: string;
  role: string;
  color?: string; // เครื่องหมาย ? = ไม่บังคับส่ง
};

const ProfileCard = ({
  name,
  role,
  color = '#2563EB',
}: ProfileCardProps) => {
  return (
    <View style={[styles.card, { borderLeftColor: color }]}>
      <Text style={styles.name}>{name}</Text>
      <Text style={styles.role}>{role}</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  card: {
    width: '90%',
    padding: 16,
    marginVertical: 8,
    backgroundColor: '#fff',
    borderRadius: 12,
    borderLeftWidth: 6,
    elevation: 3, // เงาบน Android
  },
  name: { fontSize: 20, fontWeight: 'bold' },
  role: { fontSize: 16, color: '#555', marginTop: 4 },
});

export default ProfileCard;
```

จากโค้ดตัวอย่างที่ 2.4 ส่วน type ProfileCardProps กำหนดชนิดของ Props ด้วย TypeScript ได้แก่ name และ role เป็นข้อความที่ต้องส่ง ส่วน color มีเครื่องหมาย ? หมายถึงไม่บังคับ และกำหนดค่าเริ่มต้นเป็นสีน้ำเงินในวงเล็บของพารามิเตอร์ สไตล์ของการ์ดเขียนเป็นอาร์เรย์ \[styles.card, { borderLeftColor: color }\] เพื่อรวมสไตล์คงที่กับสีที่รับเข้ามา

**โค้ดตัวอย่างที่ 2.5 เรียกใช้คอมโพเนนต์ ProfileCard ซ้ำ (App.tsx)**

```tsx
import React from 'react';
import { ScrollView, StyleSheet, Text } from 'react-native';
import ProfileCard from './components/ProfileCard';

export default function App() {
  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.header}>ทีมพัฒนาแอป</Text>
      <ProfileCard name="Ponglert S." role="Mobile Developer" />
      <ProfileCard name="Somsri J." role="UI Designer" color="#EA580C" />
      <ProfileCard
        name="Somchai K."
        role="Backend Developer"
        color="#16A34A"
      />
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    alignItems: 'center',
    paddingVertical: 40,
    backgroundColor: '#f5f5f5',
  },
  header: { fontSize: 26, fontWeight: 'bold', marginBottom: 12 },
});
```

จากโค้ดตัวอย่างที่ 2.5 คอมโพเนนต์ ScrollView ทำให้เลื่อนหน้าจอได้เมื่อเนื้อหายาวเกินจอ และส่ง Props ให้ ProfileCard แต่ละตัวในรูปแบบเดียวกับแอตทริบิวต์ของ HTML หากต้องการเพิ่มสมาชิกคนใหม่ ผู้เรียนเพียงเพิ่ม \<ProfileCard /\> อีกหนึ่งบรรทัด

## สรุปท้ายบท

React Native ใช้แนวคิดคอมโพเนนต์ของ React ในการสร้างแอปที่แสดงผลด้วยวิวเนทีฟของ Android และ iOS จากโค้ดชุดเดียว การพัฒนาบน Windows ต้องติดตั้ง Node.js, JDK 17, Android Studio พร้อม Android SDK และตั้งค่าตัวแปร ANDROID_HOME โปรเจกต์ใหม่สร้างด้วยคำสั่ง npx @react-native-community/cli@latest init และรันด้วย npm start คู่กับ npm run android โดย Metro Bundler ช่วยให้เห็นผลการแก้ไขทันทีผ่าน Fast Refresh

หน้าจอสร้างจากคอมโพเนนต์หลัก เช่น View และ Text จัดวางด้วย Flexbox ผ่าน StyleSheet และแยกส่วนที่ใช้ซ้ำออกเป็นคอมโพเนนต์ที่รับข้อมูลผ่าน Props ซึ่งทำให้โค้ดอ่านง่ายและบำรุงรักษาได้สะดวก

## คำถามทบทวนท้ายบท

1. คอมโพเนนต์ (Component) คืออะไร และการแบ่งหน้าจอเป็นคอมโพเนนต์มีข้อดีอย่างไร
2. อธิบายความแตกต่างระหว่าง React สำหรับเว็บกับ React Native พร้อมยกตัวอย่างคอมโพเนนต์ที่ใช้แทนแท็ก HTML อย่างน้อย 3 คู่
3. คำสั่ง npm start และ npm run android ทำหน้าที่ต่างกันอย่างไร
4. หากรันแอปแล้วพบข้อความ SDK location not found ผู้เรียนควรตรวจสอบสิ่งใด
5. จงแก้ไขคอมโพเนนต์ ProfileCard ให้รับ Props ชื่อ email เพิ่ม และแสดงอีเมลใต้ตำแหน่งงาน
6. จากโค้ดต่อไปนี้ ข้อความจะแสดงตำแหน่งใดของหน้าจอ เพราะเหตุใด

```tsx
container: { flex: 1, flexDirection: 'row', justifyContent: 'flex-end', alignItems: 'center' }
```

## เอกสารอ้างอิง

Meta Open Source. (n.d.). *Your first component*. React. สืบค้นจาก <https://react.dev/learn/your-first-component>

Meta Platforms. (n.d.-a). *Introduction*. React Native. สืบค้นจาก <https://reactnative.dev/docs/getting-started>

Meta Platforms. (n.d.-b). *Set up your environment*. React Native. สืบค้นจาก <https://reactnative.dev/docs/set-up-your-environment>

Meta Platforms. (n.d.-c). *Layout with Flexbox*. React Native. สืบค้นจาก <https://reactnative.dev/docs/flexbox>

Meta Platforms. (n.d.-d). *Get started without a framework*. React Native. สืบค้นจาก <https://reactnative.dev/docs/getting-started-without-a-framework>

Microsoft. (n.d.). *Visual Studio Code documentation*. สืบค้นจาก <https://code.visualstudio.com/docs>
