<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="SmartCSE screenshots">

# SmartCSE

**Attendance, results, routines, classrooms and notices for a CSE department**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white" alt="Cloudinary">
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion">

<a href="https://smart-cse-seven.vercel.app"><b>Live site</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/smart-cse-backend"><b>smart-cse-backend</b></a>

</div>

---

## Screenshots

<img src="docs/images/screen-1.webp" width="100%" alt="What students and teachers get">

<sub>What students and teachers get</sub>

## Features

- Student area: attendance, courses, grades, schedule, notices and resources
- Teacher area: attendance, results, class assignment and student overview
- Admin area: users, courses, classrooms, routines, results and approvals

## Tech stack

Next.js, TypeScript, Tailwind CSS, Radix UI, EmailJS

## Run locally

```bash
git clone https://github.com/imamhossenbu/smart-cse.git
cd smart-cse
npm install
```

Create a `.env.local` file with your own values:

```env
NEXTAUTH_SECRET=
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_SERVICE_ID=
NEXT_PUBLIC_TEMPLATE_ID=
NEXT_PUBLIC_PUBLIC_KEY=
```

Then start it:

```bash
npm run dev
```

## Related repositories

- [smart-cse-backend](https://github.com/imamhossenbu/smart-cse-backend): API for SmartCSE academic management: attendance, results, routines, classrooms and notices. Express and MongoDB.
