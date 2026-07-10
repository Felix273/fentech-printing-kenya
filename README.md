# Fentech Printworks - Premium Printing & Branding Website

A modern, responsive Next.js website for Fentech Printworks, a premium printing and branding company operating in Kenya.

## Overview

Fentech Printworks offers comprehensive printing services including business cards, flyers, banners, signage, branded apparel, promotional merchandise, and more. This website showcases their services, products, portfolio, and provides a quote request system.

## Technology Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Forms**: React Hook Form + Zod

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
cd fentech-printing-kenya
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Homepage
│   ├── services/           # Services pages
│   ├── products/          # Products pages
│   ├── portfolio/         # Portfolio page
│   ├── about/             # About page
│   ├── faq/               # FAQ page
│   ├── contact/           # Contact page
│   ├── request-quote/     # Quote request form
│   ├── artwork-guidelines/# Artwork guidelines
│   ├── how-it-works/      # How it works page
│   ├── privacy-policy/    # Privacy policy
│   └── terms/            # Terms of service
├── components/
│   ├── layout/           # Header, Footer
│   ├── ui/               # Reusable UI components
│   └── sections/         # Section components
├── config/
│   └── company.ts        # Company configuration
├── data/
│   ├── services.ts       # Services data
│   ├── products.ts       # Products data
│   ├── portfolio.ts      # Portfolio data
│   ├── faqs.ts           # FAQs data
│   ├── industries.ts     # Industries data
│   └── testimonials.ts   # Testimonials data
├── lib/
│   └── utils.ts          # Utility functions
└── types/
    └── index.ts          # TypeScript types
```

## Configuration

### Company Details

Update company information in `src/config/company.ts`:

- Company name
- Phone number
- Email address
- WhatsApp number
- Physical address
- Business hours
- Social media links

### WhatsApp Integration

The WhatsApp number is configured in the company config file. To change:

1. Open `src/config/company.ts`
2. Update `company.whatsapp` with the new number (use format: +254700000000)
3. WhatsApp links throughout the site will automatically update

## Adding Content

### Adding Services

1. Open `src/data/services.ts`
2. Add a new service object to the `services` array
3. Specify the category, name, description, features, etc.

### Adding Products

1. Open `src/data/products.ts`
2. Add a new product object to the `products` array
3. Include images, sizes, materials, and other specifications

### Adding Portfolio Items

1. Open `src/data/portfolio.ts`
2. Add a new portfolio item to `portfolioItems` array
3. Include project details, client info, and images

## Quote Request System

The quote form at `/request-quote` collects:

- Personal information (name, email, phone)
- Project details (product, quantity, size, material)
- Delivery information
- Artwork files

The form validates input and shows a success message. To integrate with a backend:

1. Add form submission logic in the form component
2. Connect to your preferred backend service
3. Add email notifications

## M-Pesa Integration (Future)

The architecture is prepared for M-Pesa integration:

- Payment phone number can be configured in `src/config/company.ts`
- Add M-Pesa STK push integration in the quote confirmation flow
- Add payment status tracking in the order management system

## Deployment

### Vercel (Recommended)

```bash
npm i -g vercel
vercel
```

### Docker

```bash
docker build -t fentech-printing .
docker run -p 3000:3000 fentech-printing
```

## Environment Variables

Create a `.env.local` file for sensitive values:

```
NEXT_PUBLIC_SITE_URL=https://fentechprintworks.co.ke
# Add API keys and other secrets as needed
```

## License

All rights reserved. © Fentech Printworks {current year}.
