<div align="center">

<img src="assets/banner.jpg" alt="OnlyCards" width="100%">

# 🃏 OnlyCards

**A full-stack marketplace for buying and selling collectible cards, available as an Android app and a web application, backed by a secure Spring Boot service.**

<p>
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img alt="Grade 30/30" src="https://img.shields.io/badge/Grade-30%2F30-FFB000?style=for-the-badge">
</p>

</div>

## 📖 Overview

**OnlyCards** is a complete marketplace where users can buy and sell different kinds of products (cards, expansion
packs and more). The platform lets users browse the available products, inspect their details and buy them directly.
Every registered user is both a **buyer and a seller** at the same time, with no need to switch profiles.

## 👤 User Roles

| Role | Capabilities |
|---|---|
| **Admin** | A full administration panel: add, edit and remove products, monitor and update orders, manage user data and resolve issues |
| **Registered user** | Automatically both buyer and seller: can purchase products listed by others and, at the same time, sell their own on the marketplace |

## ✨ Key Features

- 📝 **Public and private wishlists**: create wishlists of desired products, keep them private or make them public,
  share them through a link (even with non-registered users) with a single person or a group
- 🛒 **Cart and checkout**: add products to the cart and complete the purchase through a secure checkout
- 📦 **Order management**: buyers track the status of their purchases, sellers review their sales, and the admin has
  full access to every order for any verification or intervention

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| Android app | Kotlin, Jetpack Compose |
| Web client | Angular, TypeScript |
| Backend | Spring Boot (Java), authentication and data management |
| Database | Containerised with Docker Compose |

The **Android app** is written in Kotlin with Jetpack Compose for a modern, reactive interface. The **web client** is
built with Angular and adapts to different devices. The **backend** is a Spring Boot service that handles authentication
and data management, for a smooth and secure experience across both clients.

## 🎬 Demo

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://www.youtube.com/watch?v=eSI8P3kFCMo" target="_blank">
        <img src="https://img.youtube.com/vi/eSI8P3kFCMo/hqdefault.jpg" width="100%" alt="Web app demo"/>
      </a>
      <sub><b>Web application demo</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://youtu.be/umu2lZ5qsTo" target="_blank">
        <img src="https://img.youtube.com/vi/umu2lZ5qsTo/hqdefault.jpg" width="100%" alt="Android app demo"/>
      </a>
      <sub><b>Android application demo</b></sub>
    </td>
  </tr>
</table>

## 💾 Database

<p align="center">
  <img src="ModelloER.png" width="85%" alt="Entity-Relationship model"/>
</p>

The database runs in a Docker container. To build it, place the files from the `Database` folder into a directory,
open a terminal there and run:

```bash
docker compose up --build -d
```

The database will be populated and ready to use.

## 👥 Team

Developed for the **Enterprise Applications** course at the Department of Mathematics and Computer Science (DeMaCS),
University of Calabria, and graded **30/30**.

- Matteo Canino
- Pierfrancesco Napoli ([@Pierf22](https://github.com/Pierf22))
- Alessio Sturniolo
- Francesco Morrone
