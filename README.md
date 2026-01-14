# Content Module App

A standalone Next.js application containing the Content Management Module with Sidebar navigation.

## Features

- **Content Pages**: Manage static pages
- **Blogs**: Complete blog management system
  - All Blogs
  - Categories
  - Comments
  - Blog Tags
- **Locations**: Location management
  - Countries
  - States
  - Cities
- **Testimonials**: Customer testimonials management
- **FAQ**: Frequently Asked Questions management

## Tech Stack

- Next.js 14 (App Router)
- React 18
- TypeScript
- Tailwind CSS
- shadcn/ui components
- Lucide React icons

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

The app will automatically redirect to `/content/pages`.

## Project Structure

```
content-module-app/
├── app/
│   ├── content/          # All content module pages
│   │   ├── pages/
│   │   ├── blogs/
│   │   ├── locations/
│   │   ├── testimonials/
│   │   ├── faq/
│   │   ├── layout.tsx    # Content layout with Header & Sidebar
│   │   └── loading.tsx
│   ├── globals.css
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Home page (redirects to /content/pages)
├── components/
│   ├── layout/           # Header & Sidebar components
│   └── ui/               # shadcn/ui components
├── lib/
│   └── utils.ts          # Utility functions
└── public/
    └── assets/           # Images and static assets
```

## Build

```bash
npm run build
npm start
```

## License

This project is part of the Smarthr Admin Template.

