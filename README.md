# DevKit

https://devkit-self.vercel.app/

A browser-based toolbox for everyday developer tasks. Inputs stay in your browser; DevKit does not send tool data to a backend.

## Tools

- JSON format, validate, and minify
- Base64 encode and decode (UTF-8)
- UUID v4 generator
- JWT payload decoder (does not verify signatures)
- Regular expression tester
- URL encode and decode
- SHA-256 hashing
- Unix timestamp converter
- Color format converter (HEX, RGB, HSL)
- Text case converter
- Lorem Ipsum generator

## Development

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Production

```bash
npm run build
npm start
```

## Stack

Next.js, React, TypeScript, Tailwind CSS, and Lucide.

## Privacy

Tool operations run locally in the browser. SHA-256 uses the Web Crypto API. No analytics or external API is configured.

## License

No license has been added yet.
