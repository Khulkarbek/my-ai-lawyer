# My AI Lawyer

**AI contract review for Uzbekistan — in Telegram.**
Try it: [t.me/myailawyerbot](https://t.me/myailawyerbot) · Founder: [LinkedIn](https://www.linkedin.com/in/khulkarbek-abdullaev)

Small businesses and individuals in Uzbekistan sign contracts every day without a lawyer, because a review is slow
and expensive. My AI Lawyer reads a contract in minutes and explains, in plain language, what is risky and how to fix it.

> The source code is private. This repository describes the product and how it works.

## What it does

| Feature | Details |
|---|---|
| Contract review | PDF, Word, scanned PDFs and phone photos; Uzbek, Russian and English |
| Risk report | Word report with a risk score, each risk rated high / medium / low, the clause quoted and a ready-to-use fix |
| Side-aware analysis | The user picks their side (buyer, seller, tenant…) and risks are judged from that side |
| Legal-basis check | Every cited article is verified against 12 codes and laws on [lex.uz](https://lex.uz), with links to the exact article |
| Protocol of disagreements | One tap turns the proposed fixes into a ready document for the counterparty |
| Requisites check | Format checks for tax ID (STIR), bank account, MFO and signatory |
| Contract templates | Six common contract templates |
| PDF converter | Converts Word, Excel, PowerPoint and images to PDF inside the bot's Mini App |

## How it works

1. **Text extraction:** poppler for digital PDFs, Tesseract OCR for scans and photos, LibreOffice for office formats.
2. **Privacy:** names, passport and tax IDs, bank accounts, phones and e-mails are masked before any AI call and
   restored only in the final report.
3. **Analysis:** an LLM pass produces structured JSON (risks, fixes, formal checks, glossary); long contracts are
   summarised part by part first.
4. **Verification:** a second "senior lawyer" pass removes false or overstated risks; cited articles are matched
   against the official text of the law.
5. **Report:** a formatted Word document plus a short summary in the chat.

## Tech

Python 3.11 · aiogram · Groq API (open-weight LLMs) · Tesseract OCR · poppler · LibreOffice · python-docx ·
PostgreSQL (Neon) · Docker · Render

## Reliability and privacy

- Personal data is masked before it reaches the AI provider; the provider runs with zero data retention.
- Contract texts are not stored; only anonymous statistics (risk category and level).
- Queue for heavy jobs, automatic fallback database, admin alerts and weekly backups.

## Disclaimer

My AI Lawyer gives an automated first review. It is not legal advice and does not replace a lawyer.

## Author

**Xulkarbek Abdullayev** — lawyer and founder · [GitHub](https://github.com/Khulkarbek) · [LinkedIn](https://www.linkedin.com/in/khulkarbek-abdullaev)
