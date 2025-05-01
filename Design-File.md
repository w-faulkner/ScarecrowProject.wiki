## Summary
&nbsp;&nbsp;&nbsp;&nbsp; The objective of this project was to design and implement an automated scarecrow system intended to assist farmers in deterring birds and minimizing crop yield losses. The system integrates a passive infrared (PIR) motion sensor, mounted on the head of the scarecrow. The PIR sensor can detect thermal movement from birds or other heat-emitting objects within its field of view. Upon motion detection, the system initiates a sequence that activates the DC motors that drive the movement of the scarecrow’s arms and legs, while a set of LEDs embedded in the head light up to enhance the scare effect. To provide mobility and remote operation, the entire scarecrow assembly is mounted on a motorized, remote-controlled (RC) platform. This platform is driven by two DC hobby gear motors, which are connected to a wireless control interface. The RC car is capable of multidirectional movement (forward, backward, left, and right) controlled by a handheld transmitter. This mobility allows the operator to reposition the scarecrow across a field or garden, which increases its effective coverage area and adaptability to different farming environments. The video that includes all the features of our automated scarecrow can be found [here](https://vimeo.com/1079489157/0302ad2d24?ts=0&share=copy)

<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/ScarecrowProject/blob/main/Scarecrow%20Render.png"  
alt=" Scarecrow">  
<figcaption> <h6> Figure 1. The final model rendering of our scarecrow build. </figcaption>  
</figure>  
</p>  

## Design 
&nbsp;&nbsp;&nbsp;&nbsp; The automated scarecrow can be broken down into three parts: scarecrow design, the remote-controlled (RC) car, and wiring. All 3D-printable files and code are linked and can also be found in the files of this repository.
### Scarecrow
<h4> Materials

* [3D printed block](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/block.stl)
* [3D printed bottom plate](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/bottomplate.stl)
* [3D printed cover](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/cover.stl)
* [3D printed head](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/head.stl)
* [3D printed main body](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/mainboyd.stl)
* [3D printed neck](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/neck.stl)
* [3D printed pin](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/pin.stl)
* [3D printed pin cap](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/pincap.stl)
* [3D printed post](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/post.stl)
* [3D printed scotch](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/scotch.stl)
* [3D printed top plate](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/topplate.stl)
* [3D printed yoke](https://github.com/w-faulkner/ScarecrowProject/blob/main/Modeling%20Files/yoke.stl)
* 2 –  [1 ft bamboo square dowels](https://www.amazon.com/Lugailly-Square-Wood-Dowels-Woodworking/dp/B0CZJGM1Y3/ref=sr_1_7?crid=6Q6R7N0ZXDCW&dib=eyJ2IjoiMSJ9.0wVOJrwWKctfiGo2qieYP4jOYuxX371JYXTphPOzkBYsRC5ElHvMPvNnlmiA49Ut3oVaKr3_NMwQ4L1P-R7PKJ6Pnd-ViAZ0POnUe0EfEmw301Q-_fAWFo2NtND6wVY0ArZzITNMeGMAMQzvCKS632qD8WZ0NONYzVgbsF39aS9EzsWRTiykIEJGxICJi-k_YTy9JURfjjdbvRas0n8svyoXbRJwBTc6qvAUD1cBEGeLV5b48bDconAaTo0LXaiFDZ9hwwcdFiMTet3K2gOutc3BDuUDWIqNeRCfO4f9-5o.1nqRoZkFnmloywseF3o71huTal6zwOMd4WS61sonNEY&dib_tag=se&keywords=1%2Bft%2Bsquare%2Bdowels&qid=1746061329&sprefix=1%2Bft%2Bsquare%2Bdowel%2Caps%2C114&sr=8-7&th=1)
* 4 - [Eye hooks](https://www.amazon.com/FramePac-Small-Screw-Short-Screweyes/dp/B07R837Y69/ref=sr_1_1_sspa?crid=1HFFYZ5V5CJ8C&dib=eyJ2IjoiMSJ9.DbzBgtU1TKr2qQQESHZtxrVEkbUBduToJIQiVaESnZkKvsxLjP3S4AHGyptvgzWyRbUdksGJQUYCBpgwuRwtIgKTxNdO0ZQiAMNHj3KWGwwYNULZtN6ii_KT6DSw1jId4Oz7et61drFgR7S03SqHMdGOELoj0_2O7hr8mX0wF4wjV4IQlGc-f0jE3pP_2RhfjjfjS9qRvDm52cigKUOt3AoxpoRQCgT-ctb6ePAZgYY.Dl_ef4rgwGkSg3ZR7z09wrKOf6RwUWQiHR_8b7cbI5E&dib_tag=se&keywords=small%2Beye%2Bhooks&qid=1746061479&sprefix=small%2Beye%2Bhook%2Caps%2C140&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)
* 2 - [J-style hooks](https://www.amazon.com/IDEALSV-Antique-Ceiling-Vintage-Jewelry/dp/B089N325DP/ref=sr_1_12_sspa?crid=GVX3VS1Z2UH0&dib=eyJ2IjoiMSJ9.aOX7YjTVoakOizkzhpzVNukjrqFB1fzOluElIcF9fne1Z7g3VcyyCVvOGfeVOdCozAOOH1XGoIFrHZkBz5BpIvFisg83wypjwQ1qFGyS0Z4HRDRkaNHN7WOUpR6ziDtHii3G267DG0LMUVZsBu2z9Shi3C2d2o3bqtIAV2UTpP0qSP2AaPFQ6pE81NKfGGmTzsAkzWV-szLrGY4FFUXbNudj-VXzqfAMg6ieEMKTYMYtQfZR9ncLbpOeRrhITLezX_Kx4MBj0rL2_AXc9U__itbfAg-Zt3RlxD6sPIss3Ic.hH21lB6nfojSSmXh-EzLkJxdHyxVAAS4X036gtUjW18&dib_tag=se&keywords=mini%2Bj%2Bhooks&qid=1746061526&sprefix=minihooks%2Caps%2C98&sr=8-12-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9tdGY&th=1)
* [Velcro](https://www.amazon.com/Adhesive-Interlocking-Fastener-Adhesion-reclosable/dp/B09HTT768S/ref=sr_1_1_sspa?crid=302M2K7RBNHJP&dib=eyJ2IjoiMSJ9.ELg-p4m6dLNXV4DQt8GSLd8WPBQff2QXH0anmQGOh1ZCONCU_wV7tJl5--T1IIkuxyPLE8v3JmumtSRKtWlhzUNAPfJrN-XuINzttCvE73XftH8O2_OAcstznmX5jvtq7RUmocbnlii6r_Zh5axPVhgNhiGo-GLkw6XJFrRlo8IQGMXW5VprP0t-TmOIOGCoXjH2XHrlzEtCAT5ryZHkSjaRqtFv9Tds80KVzMWlsHk.xPwhDCrw5NlylNcv6jS7MnIEfB6J4Hh6FIJjtpRAPHY&dib_tag=se&keywords=3m%2Bvelcro%2Bstrips%2Bwith%2Badhesive&qid=1746061550&sprefix=3m%2Bvel%2Caps%2C143&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)
* 2 – [RGB LED](https://www.sparkfun.com/led-assorted-20-pack.html)
* [AMS312 Mini Pyroelectric PIR Human Sensor Module](https://www.amazon.com/dp/B07RT7MK7C?ref=ppx_yo2ov_dt_b_fed_asin_title)
* 2 – [N20 D.C. gear motor](https://www.amazon.com/HiLetgo-GA12-N20-Reduction-Deceleration-Multiple/dp/B0CHRWJFMD/ref=sr_1_1_sspa?crid=1UWUQYJH2Z44A&dib=eyJ2IjoiMSJ9.28lLgs4tN8_uzq37orPhGNrmqvpzNurPIL7GqTF3LXUk1kr0vyS2dZLTpcw4IEImtsXeztT4OeQGx72YsGbL_RfdrVeu6fY7fLCQNymgr1G6w91EgWPyTyAolZG69jDDaHggPqrepHuBBJVuDTeCshhubb9incal-ZPy897YSRq_KCPCCDYmD3kUtpr_QY_PLSVonsoOZWlwZEwdb12VkKt014k8HkPXGxQmVnkTwy6ItEfpqBgjTlK4mmYE8va_i2UrL8T1Fs7uaBlnuGyWKDFM3Ldgs1UV27RDNNAyGa0.yihXsrzs3lBFqq-tMH2DvShOYLEiXrUqBnnqz4P-axE&dib_tag=se&keywords=n20+gear+motor&qid=1746061690&sprefix=n20+ge%2Caps%2C153&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)
* [Super Glue](https://www.amazon.com/Gorilla-Super-Glue-gram-Clear/dp/B082XGL21J/ref=sr_1_3?crid=1BD6VD9U8UIX4&dib=eyJ2IjoiMSJ9.WmdSkHMJoPzPqAPS6nmZI_3r_VvqevFgQDxE58u4N2IqD5w3xSR_cQmGHTTDGmKXYu_b3nN0ZHEiPMhIchQvcFmzezHM1TXGQTg8k9V2TdGBmZA1JS5Ds171K7-bEHf3NEeXndYmPb1vWEkDugqwbgQMmJ6aJtM9EHKeNRws9MWMG7iQe_ahuNSMd-Ep2dLhMB8rqZsj7ln5Cszgm_zy9AugcJbYu8iKDQyM95BZEWA.jx3-7qVA4YoO61aTyLvg6IQ9oajF916cGaELYo-KOvU&dib_tag=se&keywords=super+glue&qid=1746061719&sprefix=super%2Caps%2C167&sr=8-3) 
