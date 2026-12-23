<a href="https://play.google.com/store/apps/details?id=app.dhaw"><img src="images/cover.png" width="100%" alt="Dhaw app"></a>

<p align="center">
<a href="https://play.google.com/store/apps/details?id=app.dhaw"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Get_it_on_Google_Play-141b26?style=for-the-badge&logo=googleplay&logoColor=white"></a>
<a href="https://ezzdeenshamaly.github.io/#work"><img alt="All my apps" src="https://img.shields.io/badge/All_my_apps-0f766e?style=for-the-badge"></a>
<a href="https://wa.me/970597074703"><img alt="Contact me" src="https://img.shields.io/badge/Contact_me-132320?style=for-the-badge"></a>
</p>

Dhaw (ضو) answers one question for homes that run on solar power: will the battery last until morning? It reads the battery's management board over Bluetooth and works without internet or an account.

## Screens

<table>
<tr>
<td align="center" width="20%"><img src="images/screen-1.png" alt="Dhaw: Night"><br><sub>Night</sub></td>
<td align="center" width="20%"><img src="images/screen-2.png" alt="Dhaw: Sunny day"><br><sub>Sunny day</sub></td>
<td align="center" width="20%"><img src="images/screen-3.png" alt="Dhaw: History"><br><sub>History</sub></td>
<td align="center" width="20%"><img src="images/screen-4.png" alt="Dhaw: Alerts"><br><sub>Alerts</sub></td>
<td align="center" width="20%"><img src="images/screen-5.png" alt="Dhaw: Simulation"><br><sub>Simulation</sub></td>
</tr>
</table>

## What it does

- **How long is left:** a time range worked out from the home's own usage, hour by hour
- **Best time for heavy loads**, from the weather forecast or the battery's history
- **Full detail:** voltage, current, temperature, and every cell
- **Alerts** for low charge, heat, unbalanced cells and a lost connection
- **Simulated battery** to try the app without hardware

## How it is built

| Part | Details |
|---|---|
| **App** | Flutter, Riverpod, go_router, Freezed |
| **Bluetooth** | Bluetooth LE, built from the published protocols of JBD, Daly and JK boards |
| **Safety** | Read-only: it never sends the battery a command that changes a setting |
| **Storage** | Drift, all history stays on the phone |
| **Quality** | 250+ automated tests, GitHub Actions |

**My role:** My own product, made in Gaza. I did the idea, design, code and Google Play release.

This page presents the app. The source code is private, and I am happy to walk you through it on a call.

<div dir="rtl">

## بالعربي

ضو بيقرأ بطارية الطاقة الشمسية بالبلوتوث، وبيحكيلك إذا بتكفي للصبح وإيمتى أحسن وقت للغسالة. بدون إنترنت وبدون حساب.

</div>

---

Built by [Ezzdeen Shamaly](https://github.com/EzzdeenShamaly), Flutter developer. [Portfolio](https://ezzdeenshamaly.github.io) · [LinkedIn](https://www.linkedin.com/in/ezzdeen-shamaly) · [Email](mailto:ezzdeenshamali@gmail.com)
