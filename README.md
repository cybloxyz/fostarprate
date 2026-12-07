# FOSTARPRATE 
fostarprate is a little white fox animatronic, it height about ~28cm, it only has an eye because it is clearly a pirate
that is why the name is fostarprate (fox-star-pirate) simple name!
this talkable animatronic is talkative and has cutey voice, make it looks cute and scary at the same time.
this animatronic contain 8 servos, 4 for eye mechanism, 2 for neck mechanism, 1 for ear mechanism and 1 for mouth mechanism.
all the servos controlled with pca9685 and esp32s3. here is the ![fostarprate demo video](https://www.youtube.com/shorts/IOmuoXP0hcc)
<img width="3056" height="3056" alt="1000264840" src="https://github.com/user-attachments/assets/cb7f3930-c34c-4d30-8b4b-45537ea10fa1" />

## animatronic overview
this animatronics uses following components:
1. esp32s3 n16r8 cam ov3660
2. inmp441
3. max98357a
4. speaker
5. pca9685
6. servo
7. 3d printed parts
for the 3d printed parts, the total is 865g with PLA filament and all the design is by my self except the eye mechanism that i modify from will cogley's coglet.
all the cad is designed in onshape, here is the onshape link ![fostarprate cad](https://cad.onshape.com/documents/4d7cfca02d609c9a2988d2b7/w/b87ab4130fb82e563bee7dc2/e/72bde37b9ac7d77a18207892)
<img width="4080" height="2296" alt="1000264830" src="https://github.com/user-attachments/assets/b92e0e8e-3e57-4c87-a834-e2f2cee8fdda" />


## features
this is the first launch of fostarprate so here is the demo features:
1. talks with AI in online mode
2. moving ears, mouth, eyes and neck
3. play song
4. take a picture

the AI is powered by xiaozhi AI, is an open-source AI voice assistant and chatbot firmware/platform that connects large language models to physical hardware, especially ESP32 microcontrollers.

## bill of material
|No |Kategori              |Nama_Komponen                                       |Varian_Spesifikasi                          |Supplier_Toko             |No_Pesanan    |Qty|Satuan     |Kurs_USD_IDR|Harga_Satuan_USD|Subtotal_Produk_USD|Alokasi_Ongkir_Netto_USD|Alokasi_Voucher_USD|Alokasi_Biaya_Lain_USD|Total_Biaya_Netto_USD|Harga_Satuan_Netto_USD|
|---|----------------------|----------------------------------------------------|--------------------------------------------|--------------------------|--------------|---|-----------|------------|----------------|-------------------|------------------------|-------------------|----------------------|---------------------|----------------------|
|1  |Jasa Cetak 3D         |Jasa Cetak 3D print PLA FDM BIG SIZE                |putih, highdetail 0.1mm (Pre-Order)         |Wasd Printing             |-             |578|gram / unit|18380       |0.0337          |19.5               |3.09                    |-0.97              |0.16                  |21.78                |0.0377                |
|2  |Jasa Cetak 3D         |Jasa Cetak 3D print PLA FDM BIG SIZE                |putih, low detail 0.3mm (Pre-Order)         |Wasd Printing             |-             |274|gram / unit|18380       |0.0212          |5.81               |0.92                    |-0.29              |0.05                  |6.49                 |0.0237                |
|3  |Jasa Cetak 3D         |Jasa Cetak 3D Printing Multi Color                  |2warna (Pre-Order)                          |Wasd Printing             |-             |13 |gram / unit|18380       |0.0321          |0.42               |0.07                    |-0.02              |0.0                   |0.47                 |0.0359                |
|4  |Audio & Speaker       |Module Komponen Audio accessories (Speaker Mini)    |6834                                        |Yodatech                  |2610180FJ9P9TQ|2  |pcs        |18380       |0.7889          |1.58               |0.05                    |-0.03              |0.02                  |1.62                 |0.8097                |
|5  |Audio & Amplifier     |MAX98357 I2S Digital Audio Amplifier Module         |SMD                                         |LUCKYSUN AUTOMATIC PARTS  |-             |2  |pcs        |18380       |2.5571          |5.11               |0.0                     |0.0                |0.07                  |5.19                 |2.593                 |
|6  |Sensor & Audio        |INMP441 Microphone Sensor Module                    |I2S Omnidirectional                         |LUCKYSUN AUTOMATIC PARTS  |-             |2  |pcs        |18380       |1.9042          |3.81               |0.0                     |0.0                |0.05                  |3.86                 |1.9309                |
|7  |Audio & Speaker       |MAX98357 I2S Digital Audio Amplifier - Speaker Kecil|Speaker Kecil 3w                            |LUCKYSUN AUTOMATIC PARTS  |-             |2  |pcs        |18380       |1.3602          |2.72               |0.0                     |0.0                |0.04                  |2.76                 |1.3792                |
|8  |Storage & Modul       |Mini Micro SD Card Reader Module                    |SPI Interface                               |FORTUNAJOGJA              |-             |2  |pcs        |18380       |0.3808          |0.76               |0.0                     |-0.02              |0.06                  |0.81                 |0.4052                |
|9  |Storage & Memory      |SanDisk Memory Card MicroSD                         |Sandisk 64GB                                |BARDI Smart Home          |261126ATXK0T7B|1  |pcs        |18380       |18.988          |18.99              |0.0                     |-1.9               |0.22                  |17.31                |17.3069               |
|10 |Audio & Amplifier     |MAX98357 I2S 3W Class D Amplifier DAC Decoder       |Standard / Purple PCB                       |ALFA ELECTRONICS          |-             |2  |pcs        |18380       |2.1708          |4.34               |0.0                     |-0.09              |0.05                  |4.3                  |2.1524                |
|11 |Sensor & Audio        |INMP441 MEMS Omnidirectional Microphone Module      |I2S Interface                               |ALFA ELECTRONICS          |-             |2  |pcs        |18380       |1.79            |3.58               |0.0                     |-0.07              |0.04                  |3.55                 |1.7749                |
|12 |Aktuator & Motor      |TowerPro Micro Servo Motor SG90                     |SG-90 9G 180 Derajat                        |Toko Elektronik (Order #7)|-             |10 |pcs        |18380       |0.8379          |8.38               |0.0                     |-0.23              |0.0                   |8.15                 |0.8149                |
|13 |Mikrokontroler        |ESP32-S3 DevKitC-1 N16R8 Type-C                     |Tanpa Port Eksternal                        |Toko Elektronik (Order #7)|-             |1  |pcs        |18380       |7.2851          |7.29               |0.0                     |-0.2               |0.0                   |7.08                 |7.0849                |
|14 |Tools & Soldering     |Solder Wick Desoldering Wire                        |1.5mm (1.5M)                                |Toko Elektronik (Order #7)|-             |1  |roll       |18380       |0.8161          |0.82               |0.0                     |-0.02              |0.0                   |0.79                 |0.7937                |
|15 |Kabel & Konektor      |Kabel Serabut AWG 24 High Quality                   |PUTIH                                       |Toko Elektronik (Order #7)|-             |2  |meter      |18380       |0.1632          |0.33               |0.0                     |-0.01              |0.0                   |0.32                 |0.1588                |
|16 |Kabel & Konektor      |Kabel Serabut AWG 26 High Quality                   |Hitam                                       |Toko Elektronik (Order #7)|-             |3  |meter      |18380       |0.1088          |0.33               |0.0                     |-0.01              |0.0                   |0.32                 |0.1058                |
|17 |PCB & Prototyping     |PCB Dot Matrix Lubang                               |5 x 7 cm                                    |Toko Elektronik (Order #7)|-             |3  |pcs        |18380       |0.0816          |0.24               |0.0                     |-0.01              |0.0                   |0.24                 |0.0794                |
|18 |PCB & Prototyping     |PCB Prototipe Double Sided                          |4 x 6 cm                                    |SeProject Makerstore      |2611016734RPEV|3  |pcs        |18380       |0.2612          |0.78               |0.0                     |-0.54              |0.1                   |0.34                 |0.1143                |
|19 |Mikrokontroler        |KYWARE ESP32-S3 WROOM N16R8 CAM                     |With Camera                                 |Kyware Store              |261104EEDMBJ49|1  |pcs        |18380       |9.222           |9.22               |0.0                     |-0.05              |0.0                   |9.17                 |9.1693                |
|20 |Sensor & IMU          |KYWARE MPU6050 GY521 3 Axis Accelerometer Gyroscope |GY-521                                      |Kyware Store              |261104EEDMBJ49|1  |pcs        |18380       |1.7138          |1.71               |0.0                     |-0.01              |0.0                   |1.7                  |1.704                 |
|21 |Kabel & Konektor      |KYWARE Kabel Jumper Pelangi 40P Ribbon Cable        |1 meter x 10pin                             |Kyware Store              |261104EEDMBJ49|1  |pcs        |18380       |0.4897          |0.49               |0.0                     |-0.0               |0.0                   |0.49                 |0.4869                |
|22 |Display & Visual      |TFT LCD 1.28 Inch RGB Round Display                 |1.28" Round RGB                             |SeProject Makerstore      |-             |2  |pcs        |18380       |3.5092          |7.02               |0.0                     |-0.35              |0.09                  |6.76                 |3.3796                |
|23 |Mikrokontroler & Board|ESP32-C3 Super Mini Expansion Board                 |Expansion Board                             |SeProject Makerstore      |-             |1  |pcs        |18380       |2.1491          |2.15               |0.0                     |-0.11              |0.03                  |2.07                 |2.0697                |
|24 |Kabel & Konektor      |1 Set Mini JST 2.0 + Kabel Micro PH 2.0             |2 Pin, Pitch 2mm, Panjang 10cm (Male-Female)|MongCicit                 |261121UES6QD99|5  |set        |18380       |0.136           |0.68               |0.0                     |0.0                |0.11                  |0.79                 |0.1578                |
|25 |Aktuator & Motor      |PWM Servo Driver 16 Channel I2C Interface (PCA9685) |16-Channel 12-bit PWM                       |3DP Workshop              |2611220GKUFKW7|1  |pcs        |18380       |3.1447          |3.14               |0.0                     |0.0                |0.11                  |3.25                 |3.2535                |

## AI 
this animatronics contain AI helps to debugging the firmware and the animatronic itself talks by AI agent.
