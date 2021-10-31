# **Technical Design Document**

### **[Incremental Game Firebase sederhana]**

<a name="version"><a>
# **Content version history**

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| **05-10-2021** | 1.0 | Chaerudin | Initial Document |
| **26-10-2021** | 1.1 | Chaerudin | Penambahan fitur: local save dan cloud save untuk user progress dan google analytics. |

<a name="toc"><a>
# Table of Contents
- [Template Version history1](#version)
- [Content version history2](#version)
- [Table of Content](#toc)
- [1. Introduction](#intro)
- [2. Technical Overview](#to)
  + [2.1 Target System Requirements](#tsr)
  + [2.2Tools Used](#tu)
  + [2.3Engines &amp; Middleware](#em)
  + [2.4File Format](#fm)
  + [2.5Technical Code](#tc)
- [3. Technical Feature](#tf)
  + [3.1 Fitur Save/Load User Progress (Local) ](#sl)
  + [3.1 Fitur Save/Load User Progress (Cloud) ](#sc)
- [4. Technical Design](#td)
  + [4.1 Class Diagram](#cd)
  + [4.2 Activity Diagram](#acd)
- [5. Administrative Data](#ad)
  + [5.1 Other](#ot)
- [6. Reusable Codes](#rc)
  + [6.1 Game Manager Module](#gmm)
- [7. Other Notes](#on)

<a name="intro"><a>
# 1. **Introduction**

Incremental Game , yang dikenal sebagai game clicker, game mengklik (di PC) atau game ketuk (di game seluler), adalah video game yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. dan Pengimplementasian Cloud Save dan Analytics pada Unity menggunakan Firebase pada Incremental Game. Cloud Save merupakan fitur seperti Local Save namun menggunakan server untuk menyimpannya, Sedangkan Analytics merupakan fitur yang digunakan untuk me-record setiap data tentang behaviour player yang dapat digunakan sebagai fasilitas yang disediakan Firebase untuk menganalisa sesuatu berhubungan dengan game tersebut.

## 1.1 **Purpose &amp; Objective**

Incremental Game ditargetkan untuk para pemain casual, terutama penggemar game clicker yang dimana game ini dapat dapat dimainkan pada saat-saat para pemain sedang senggang ataupun santai.target pasar game ini yaitu para pemain di haruskan mengumpulkan koin agar pemain bias membuka achievement selajutnya dan mendapatkan koin tambahan dari membuka achivment tersebut. sedangkan untuk Cloud Save merupakan fitur seperti Local Save, namun penyimpanan progress user menggunakan server sebagai tempat penyimpanannya. Sedangkan Analytics merupakan fitur yang digunakan untuk me-record setiap data tentang behaviour player.

## 1.2 **Project Scope**

_Pada Game ini akan di implementasikan fitur-fitur berikut:_

- _Setiap klik mendapatkan koin untuk meng upgrade level dan juga bisa untuk membuka achievement_
- _Mengimplementasikan data analytics dari Firebase menggunakan menu cloud dan juga menu local._
- _Menambahkan tambahan koin ketika kita mengupgrade di setiap achievement yang berbeda._

<a name="to"><a>
# 2. **Technical Overview**
 <a name="tsr"><a>
  ##  2.1  **Target System Requirements** 

**Platform/OS** : Android

**RAM** : 512MB
<a name="tu"><a>
##  2.2 **Tools Used**

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | **jdk\_v1.8.0 and jre\_v1.8.0** |
| **Prog** | Unity | **Ver 2018.3.3f1** |
| **Service** | Firebase SDK | **Sdk\_8.3.0** |
<a name="em"><a>
##  2.3 **Engines &amp; Middleware**

<a name="fm"><a>
###  2.4 **File Format**

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Gambar yang di gunakan untuk game |
| **Code Scrip** | .cs | Game Script |
| **Sound** | .mp3/wav | Backsound in game |

<a name="tc"><a>
##   2.5 **Technical Code**
###     2.5.1 **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform:** | Android Mobile |
| **Programming language:** | C# |

<a name="tf"><a>
# 3. **Technical Feature**
<a name="sl"><a>
###  3.1 **Fitur Save/Load User Progress (Local)**
Menyimpan progress user selama bermain dan ditempatkan pada penyimpanan lokal
#### 3.1.1 **Implementation 1 – Setup User Progress Data dan User Data Manager**
Membuat script UserProgressData untuk membuat object yang berguna untuk menyimpan progress user, UserDataManager untuk mengatur script UserProgressData agar bisa disimpan ke local player dan dapat di-load.
#### 3.1.2 **Implementation 2 – Membuat Scene Loading dan Melakukan Save/Load Gold dan Resources Data Elemen ke Game**
membuat script LoadingController yang berfungsi untuk memanggil fungsi load pada UserDataManager dan memasukkan ke button untuk membuka scane Gameplay, mengubah fungsi total gold, menambahkan index dan mengubah variable level pada ResourceController.
#### 3.1.3 **Selected Implementation**
pembuatan fitue save/load pada user progress lokal bertujuan untuk player menyimpan progressnya di penyimpanan lokal.

<a name="sc"><a>
###  3.2 **Fitur Save/Load User Progress (Cloud)**
Fitur Cloud Save sama seperti Local Save, namun yang berbeda Cloud save untuk menyimpan progress user menggunakan server sebagai tempat penyimpanannya,tidak disimpan pada penyimpanan local, dan perlu sambungan internet.

#### 3.2.1 **Implementation 1 – Setup Firebase SDK dan SDK Analytics**
mengubah target build menjadi Android Membuat Firebase Account dan membuat project di Firebase, lalu mengimport Firebase SDK dan SDK Analytics ke Project Unity.

#### 3.2.2 **Implementation 2 – Setup Storage Dashboard dan Download Progress dari Cloud**
Melakukan persiapan setup storage pada firebase lalu menambahkan script UserDataManager uang berfungsi untuk load data dari cloud. selanjutnya menambahkan sebuah parameter true yang berguna untuk pemanggilan setiap save yang bersifat penting. dan Jika diplay dan sudah terkoneksi ke internet, maka sudah bisa untuk menyimpan dan me-load data dari cloud. jika sudah berhasil cloud di-upload, maka akan muncul pada Storage Firebase.

#### 3.2.3 **Selected Implementation**

pembuatan fitur save/load user progress pada cloud bertujuan agar player bisa menyimpan pada penyimpanan cloud yang menggunkan server Firebase untuk tempat penyimpanannya, sehingga player dibutuhkan koneksi internet untuk melakukan save/load dengan cloud. dan dapat melihat data player di analytics.
<a name="td"><a>
# 4. **Technical Design**
<a name="cd"><a>
## 4.1 **Class Diagram**
![Class Diagram](https://i.ibb.co/JHStzgV/Class-Diagram.png)
<a name="acd"><a>
## 4.2 **Activity Diagram**
![Activity Diagram](https://i.ibb.co/3R4ZLZQ/68747470733a2f2f692e6962622e636f2f7a5073574d684c2f6469616772616d6e696565612e706e67.png)
![Activity Diagram](https://i.ibb.co/KGb6KN5/136327321-db468c13-2860-4e43-83e1-c9f6e6ef7f14.png" alt="136327321-db468c13-2860-4e43-83e1-c9f6e6ef7f14)

<a name="ad"><a>
# 5. **Administrative Data**
<a name="sr"><a>
##  5.1 **Server**

<a name="ot"><a>
##  5.3 **Other**

| Item | Value | Note |
| --- | --- | --- |
|Firebase Account | chaerudin.dev@gmail.com | Akun gmail firebase |
| Username | Hoerzz | Username Firebase |
| Password | 1-9 | Password Firebase |

<a name="rc"><a>
# 6. **Reusable Codes**
<a name="gmm"><a>
###  6.1 **ResourceController Module**
###    6.1.1 **Description**
Modul ini ResourceController digunakan untuk mengatur sebuah level, cost dan untuk membuka level yang dimana bisa mengatur level yang akan dibuka untuk selanjutnya

Modul ini terdiri dari sebuah class bernama ResourceController.cs
###    6.1.2 **How to Use**
jika terdapat dimana kondisi membuka level selanjutnya maka kita akan mendapatkan bonus coin dari stelah membuka level selanjutnya.

<a name="on"><a>
# 7. **Other Notes**
Modul ini digunakan untuk panduan pada game Incremental

***
