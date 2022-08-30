# Contribution Guide <!-- omit in toc -->

# Table of Contents <!-- omit in toc -->

- [Prerequired](#prerequired)
- [Getting Started](#getting-started)
  - [Web](#web)
  - [API](#api)
  - [Scraper](#scraper)
  - [Computation](#computation)
  - [Admin](#admin)
- [Generate new Application](#generate-new-application)
- [Git Commit Guideline](#git-commit-guideline)
- [Project Structure](#project-structure)
  - [App](#app)
  - [Libs](#libs)
  - [Tools](#tools)
- [To-be Dependency Graph (WIP)](#to-be-dependency-graph-wip)

# Prerequired

- [Git](https://git-scm.com/)
- [Node.js v16](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [Docker](https://www.docker.com/)

# Getting Started

สำหรับผู็ที่ต้องการ contribute สามารถเริ่มได้จากการ clone repository ก่อน

```bash
git clone https://github.com/thinc-org/cugetreg.git
```

จากนั้นทำการ Install dependencies ด้วย PNPM

```bash
pnpm install
```

## สำหรับ MacOS 
ถ้าใครเจอ error เกี่ยวกับ `canvas` หรือ `gyp` ให้ run command ต่อไปนี้

```bash
brew install pkg-config cairo pango libpng jpeg giflib librsvg
```

# How to run

ใน Project นี้เราได้ใช้ [Nx](https://nx.dev/) เป็นเครื่องมือหลักในการจัดการ application หลาย ๆ อย่าง ทั้ง Frontend, Backend และอื่น ๆ

ในแต่ละ `apps` ให้ทำการสร้าง `.env.local` ก่อน โดยดูสิ่งที่ต้องใส่ได้จาก `.env.template`

ถ้าต้องการ run ทุก Application ใน Workspace สามารถทำได้โดยคำสั่ง

```bash
nx run-many --target=serve --parallel
```

โดย Web Application จะรันบน [localhost:4200](http://localhost:4200) และ Backend Application จะรันบน [localhost:3333](http://localhost:3333)

และถ้าต้องการ Build Docker image สามารถทำได้ด้วยคำสั่ง

```bash
nx run-many --target=docker-build --parallel
```

นอกจากนี้ [Nx](https://nx.dev/) ยังมี command อื่น ๆ ให้เลือกใช้อีกมาก สามารถศึกษาเพิ่มเติมได้จาก [Nx Commands](https://nx.dev/getting-started/intro)

## Web

> Service สำหรับ serve หน้าเว็บหลักให้ผู้ใช้ทั่วไป

สำหรับ Frontend Web Developer, app หลักจะอยู่ใน `apps/cugetreg-web` สามารถเริ่ม run Application ด้วย

```bash
nx run cugetreg-web:serve
```

โดย Application จะรันบน [localhost:4200](http://localhost:4200)

สามรถรัน Test ด้วยคำสั่ง

```bash
nx run cugetreg-web:test
```

และ Build Docker image โดยคำสั่ง

```bash
nx run cugetreg-web:docker-build
```

## API

> Service สำหรับ provide API ทั้ง course, review และ user

ก่อนอื่นตั้งค่า `.env.local` ก่อน

สำหรับ Backend Developer, app หลักจะอยู่ใน `apps/cugetreg-api` สามารถเริ่ม run Application ด้วย

```bash
nx run cugetreg-api:serve
```

โดย Application จะรันบน [localhost:3333](http://localhost:3333)

สามรถรัน Test ด้วยคำสั่ง

```bash
nx run cugetreg-api:test
```

และ Build Docker image โดยคำสั่ง

```bash
nx run cugetreg-api:docker-build
```

## Scraper

> Service สำหรับดึงข้อมูลจาก Reg Chula ด้วยวิธีการ scrape

เร็ว ๆ นี้

## Computation

> Service สำหรับการคำนวณระบบ Recommendation

เร็ว ๆ นี้

## Admin

> Service ที่ใช้สำหรับผู้ดูแลระบบเบื้องหลัง

เร็ว ๆ นี้

# Generate new Application

เราสามารถใช้ [Office Nx Package](https://nx.dev/packages) ในการ Generate Application ได้

- NestJS: https://nx.dev/packages/nest
- NextJS https://nx.dev/packages/next
- AngularJS: https://nx.dev/packages/angular

# Git Commit Guideline

เร็ว ๆ นี้

# Project Structure

จะอธิบาย structure ของ project โดยสังเขป

```tree
workspace
├── apps
│   ├── cugetreg-api
│   ├── cugetreg-web
│   ├── cu-scraper
│   ├── cugetreg-computation
│   └── cugetreg-admin-web
├── libs
│   ├── react-mui-ui
│   ├── utils
│   └── schema
└── tools
```

## App

จะเป็นที่ที่เอาไว้รวม source code ส่วนที่เป็น application ทั้งหมดของ CU Get Reg ได้แก่

1. `cugetreg-web` เป็น service ที่ใช้สำหรับ serve หน้าเว็บให้ผู้ใช้ทั่วไป
2. `cugetreg-api` เป็น service ที่ใช้สำหรับ provide API ทั้ง course, review และ user
3. `cu-scraper` เป็น service ที่ใช้สำหรับดึงข้อมูลจาก Reg Chula ด้วยวิธีการ scrape
4. `cugetreg-computation` เป็น service ที่ใช้สำหรับ การคำนวณระบบ Recommendation
5. `cugetreg-admin-web` เป็น service ที่ใช้สำหรับผู้ดูแลระบบเบื้องหลัง

## Libs

> Library ควรเป็นที่ที่มี Test Coverage 80% ขึ้นไป

จะเป็น source code ของส่วนที่เป็น library ที่สามารถแชร์ระหว่าง Application ได้

1. `react-mui-ui` เป็น library ที่ใช้สำหรับการจัดการ UI ของ CU Get Reg Web ซึ่งใช้ [Material UI v5](https://mui.com/) เป็นหลัก
2. `utils` เป็น library ที่ใช้สำหรับเก็บรวมรวบ utils ทั้งหมดที่ใช้ร่วมกัน
3. `schema` เป็น library สำหรับเก็บ type / schema / model / interface ที่สามารถแชร์ระหว่าง Application ได้

> ทั้งนี้ในส่วนของ UI เหตุผลที่ต้องแยกออกเป็น library เพื่อทำ shared ui ระหว่าง application และยังสามารถ clone ui library ใหม่ที่ใช้ ui library อื่นเป็นหลักแทนได้เช่น Tailwind

## Tools

จะเป็นส่วนที่เอาไป define Workspace custom CLI สำหรับทำอะไรบางอย่าง

# To-be Dependency Graph (WIP)

ใน Monorepo CU Get Reg นี้ สิ่งที่คาดหวังให้เป็นจะมีภาพประมาณนี้ (สามารแก้ไขทีหลังได้)

```mermaid
flowchart TD
    schema --> cugetreg-web
    schema --> cugetreg-api
    schema --> cugetreg-scraper
    schema --> cugetreg-admin-web
    utils --> cugetreg-web
    utils --> cugetreg-api
    utils --> cugetreg-scraper
    utils --> cugetreg-admin-web
    material-ui --> react-mui-ui
    react-mui-ui --> cugetreg-web
    react-mui-ui --> cugetreg-admin-web
    cugetreg-computation
```

> cugetreg-computation เขียนด้วยภาษา Python จิงไม่สามารถแชร์อะไรได้

> react-mui-ui จะ import จาก material ui อีกที ซึ่งทำหน้าที่เป็น UI Adaptor หากในอนาคตไม่อยากใช้ material ui แล้ว แทนที่จะไปไล่แก้ทั้ง Applications ให้มาแก้ที่ react-mui-ui แทน
