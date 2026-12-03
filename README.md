# Bill / GST Invoice Maker

Chhote dukaandaar ke liye simple bill / GST invoice maker. Poora app ek hi `index.html` mein hai — vanilla HTML, CSS aur JavaScript, koi build step nahi.

**Live:** https://mrashi354.github.io/bill-maker/

## Features

- Dukaan ka naam, GSTIN (optional), grahak ka naam aur phone
- Dynamic items: naam, qty, rate, GST 0 / 5 / 12 / 18 / 28%
- Live white-paper bill preview
- Subtotal, CGST, SGST aur bold Kul — ₹ en-IN format mein
- WhatsApp par bill bhejo, text copy karo, print ya Save as PDF
- Naya bill par naya 6-digit bill no.
- Dukaan ka naam aur GSTIN browser ke localStorage mein yaad rehte hain
- Mobile-first layout, dark mode support aur print CSS
- Saara data sirf browser mein — koi server ya tracking nahi

## Local run

```bash
npx serve .
```

Phir `http://localhost:3000` kholo.

## Note

- PDF print dialog ke “Save as PDF” se banti hai.
- Bill no. random 6-digit hai, globally unique nahi.
- localStorage browser/device specific hai; data sync nahi hota.
