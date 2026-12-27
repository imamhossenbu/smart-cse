# SmartCSE

SmartCSE: academic management for a CSE department, covering attendance, results, routines, classrooms and notices. Built with Next.js.

**Live:** https://smart-cse-seven.vercel.app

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
