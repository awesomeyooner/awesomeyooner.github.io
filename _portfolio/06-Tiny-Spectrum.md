---
title: "Tiny Spectrum"
date_label: "July 2026"
github: "https://github.com/awesomeyooner/Tiny-Spectrum"
excerpt: "RGB LED Lamp<br/><img src='/images/portfolio/tiny-spectrum/ISO-on-rainbow.png' style='width: 500px; height: auto;'>"
collection: portfolio
---

A small LED lightbox inspired by BMO from Adventure Time! I made this because I love the way RGB looks, and I wanted to have my own little "mood light." I convert HSV to RGB using [this equation](https://en.wikipedia.org/wiki/HSL_and_HSV#HSV_to_RGB). 

![HSV-to-RGB](/images/portfolio/tiny-spectrum/HSV-to-RGB.png)

![ISO-on-rainbow](/images/portfolio/tiny-spectrum/ISO-on-rainbow.png)

## Parts

- [Tiny-Thinker STM32 Board](https://github.com/awesomeyooner/Tiny-Thinker)
- [DCDC Converter](https://www.amazon.com/dp/B085T73CSD?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1)
- [8x8 WS2812B Matrix](https://www.amazon.com/dp/B0F98W6MZ9?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [USB C PD Trigger](https://www.amazon.com/dp/B0DPHHX2ZT?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)
- [LCD1602 w/ I2C Module](https://www.amazon.com/GeeekPi-Character-Backlight-Raspberry-Electrical/dp/B07S7PJYM6/ref=sr_1_11?crid=29CJGER5GEQYT&dib=eyJ2IjoiMSJ9.u4q2yN8SMTylJpRYJGVrlCKSC8FNt0lQ-sz2WtdN0-b-nf2B6VTI-ldlPtCIaOaym8U9-Y4kLnHep7GYdEE0phsEdJ977HzyK9EY7MsBGChPaOFiTOcCafFv2zq8h22Fv-vlp4LKj64g0b8x0KW2wlaPkL5oD0nmQnRtBKBLvODQAo1AZZ-HXDmF8MOfPAdKlLY1Etmxkne6oLrz3u4xOdI1kYDSkClSUAgIzKUxjrIF-lJP-5-Sdnz9aHHs75dVLaF9YQWPQqVWxQhYQ-lUFrbY2CqHJM7moegb92W1sMo.IxJ1xlZmJe2PVJco5D-Ve0EnmBQHBX64K0TBXXAf0-g&dib_tag=se&keywords=lcd+1602&qid=1787639346&s=industrial&sprefix=lcd+160%2Cindustrial%2C189&sr=1-11)
- [Slide Potentiometer](https://www.amazon.com/sspa/click?ie=UTF8&spc=MTozMDAxNzA5NzQyMjM2ODg4OjE3ODc2MzkzODU6c3Bfc2VhcmNoX3RoZW1hdGljOjIwMDA3NDIwMDUwMTcxMTo6MTo6&url=%2FHiLetgo-Logarithmic-Potentiometer-Arduino-Electronic%2Fdp%2FB01CZVZ16O%2Fref%3Dsxin_19_pa_sp_search_thematic_sspa%3Fcontent-id%3Damzn1.sym.8eb671a2-a903-4c3a-b962-ebb867a4f8f8%253Aamzn1.sym.8eb671a2-a903-4c3a-b962-ebb867a4f8f8%26crid%3DNAO7ZRHWIB56%26cv_ct_cx%3Dslide%2Bpotentiometer%26keywords%3Dslide%2Bpotentiometer%26pd_rd_i%3DB01CZVZ16O%26pd_rd_r%3D77a897ce-1ed4-46b4-a41f-6c548fe75ec4%26pd_rd_w%3DE2hZH%26pd_rd_wg%3DOhNUA%26pf_rd_p%3D8eb671a2-a903-4c3a-b962-ebb867a4f8f8%26pf_rd_r%3DCNHK2G97X9ZR001VJ5X8%26qid%3D1787639385%26sbo%3DRZvfv%252F%252FHxDF%252BO5021pAnSA%253D%253D%26sprefix%3Dslide%2Bpotentiometer%2B%252Caps%252C187%26sr%3D1-2-6024b2a3-78e4-4fed-8fed-e1613be3bcce-spons%26aref%3D1O1GLj7TJc%26sp_csd%3Dd2lkZ2V0TmFtZT1zcF9zZWFyY2hfdGhlbWF0aWM%26psc%3D1&aref=1O1GLj7TJc)
- [Missile Rocker Switch](https://www.amazon.com/sspa/click?ie=UTF8&spc=MToxNDg1MTgxMjk1MTA0Mjk5OjE3ODc2Mzk0MDk6c3Bfc2VhcmNoX3RoZW1hdGljOjIwMDAxNzMzMjA1MDA2MTo6Mjo6&url=%2FNilight-90014E-Rocker-Toggle-Warranty%2Fdp%2FB07QKFD7Z7%2Fref%3Dsxin_18_pa_sp_search_thematic_sspa%3Fcontent-id%3Damzn1.sym.8eb671a2-a903-4c3a-b962-ebb867a4f8f8%253Aamzn1.sym.8eb671a2-a903-4c3a-b962-ebb867a4f8f8%26crid%3D27HRNDN4AO7L4%26cv_ct_cx%3Dmissile%2Brocker%2Bswitch%26keywords%3Dmissile%2Brocker%2Bswitch%26pd_rd_i%3DB07QKFD7Z7%26pd_rd_r%3Dc706c0ff-5d8b-40f7-8b16-0b39c45a5f8d%26pd_rd_w%3DHtYjU%26pd_rd_wg%3DO5X4Y%26pf_rd_p%3D8eb671a2-a903-4c3a-b962-ebb867a4f8f8%26pf_rd_r%3D2A46KS4S7ENM4V1Q3TK2%26qid%3D1787639409%26sbo%3DRZvfv%252F%252FHxDF%252BO5021pAnSA%253D%253D%26sprefix%3Dmissile%2Brocker%2Bswitc%252Caps%252C186%26sr%3D1-3-6024b2a3-78e4-4fed-8fed-e1613be3bcce-spons%26aref%3D9nz7iidU4a%26sp_csd%3Dd2lkZ2V0TmFtZT1zcF9zZWFyY2hfdGhlbWF0aWM%26psc%3D1&aref=9nz7iidU4a)
- [PS2 KY-023 Joystick Module](https://www.amazon.com/Teyleten-Robot-Dual-axis-Controller-Raspberry/dp/B0CPFDKWZF/ref=sr_1_2?crid=3UF11KDS3OV1P&dib=eyJ2IjoiMSJ9.7lIMH6yxfSaOcCdCzoE1yAnmZyE9x_VN4gBR1-MWNRt61Ol-GyyllAH7Hob6j2hh1TH0gq0mmGwSX3qb0TVOaYiChzVrdIjzRkQqP-E5s33-dG-8NkRXeCib9Enpt5NVkJrbrFP9_EoZVeqGyeMKVkm2FTBN5dI14-rvmBKwssHPSyxuAXDhQLudsB7lLx_xswAu1v5GJc1PuqfEStotMqk_sasLBwqLWZYTHIv_XTk.LT9Mos5FlNDUmlDAEyTstWg7w_YPgjQUxbk3LkArXtc&dib_tag=se&keywords=ps2+joystick+module&qid=1787639433&sprefix=ps2+joystick+modul%2Caps%2C190&sr=8-2)

## Wiring

![wiring-diagram](/images/portfolio/tiny-spectrum/wiring-diagram.png)

## Plans

As the this was a small project in the Summer, I don't have much time to fully implement a menu system, but one day I hope to have it.

- Battery Pack (magsafe magnets w/ PD portable charger)
- Full Menu with multiple modes other than White and Rainbow (like having a static color)
- Cleanup wiring and make a dedicated PCB

## More Pictures

![ISO-off-left](/images/portfolio/tiny-spectrum/ISO-off-left.png)

![ISO-on-white](/images/portfolio/tiny-spectrum/ISO-on-white.png)

![ISO-CAD-left](/images/portfolio/tiny-spectrum/ISO-CAD-left.png)

![ISO-CAD-inside](/images/portfolio/tiny-spectrum/ISO-CAD-inside.png)

![ISO-off-right](/images/portfolio/tiny-spectrum/ISO-off-right.png)

![Top-Down](/images/portfolio/tiny-spectrum/Top-Down.png)