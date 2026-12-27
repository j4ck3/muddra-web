# muddra.com

Website for Hjälmarens Sjötjänst AB: services, past jobs and a contact form for job inquiries.

Built with TypeScript, [Astro](https://astro.build) and Tailwind CSS. There is no database. The services are listed in `src/data/services.ts`, with their images in `public/Assets/Imgs/Services`. The contact form is sent by email over SMTP.

## Development

```sh
cp .env.example .env   # SMTP settings, only needed to send the contact form
npm install
npm run dev            # http://localhost:4321
npm run build          # type-check and build
```

## Deployment

Pushing to `main` builds the image on GitHub Actions and updates muddra.com. See [deploy/README.md](deploy/README.md) for how it works and how to roll back.

The container listens on port 8080 and needs the variables in `.env.example`.
