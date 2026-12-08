# 合同分类 Contract Set Splitting

A Muse skill for splitting a scanned set of procurement contracts into one file per contract, named by counterparty and contract number, with a running manifest.

把一份扫描的采购合同集 PDF，拆成一份合同一个文件，按"乙方简称+合同编号"命名归档，并维护一份持续更新的清单。

## What it does / 做什么

- Reads every page of a scanned contract-set PDF (image-only scans, no extractable text) and finds each contract's boundary: counterparty （乙方/卖方/供方）, contract number, signing date, page span.
- Splits the set into individual contract PDFs, named `乙方简称+合同编号.pdf`.
- Keeps sealed appendices (general terms, name-change notices, drawings) attached to their contract; keeps a lone signature page as its own file and flags it.
- Verifies every counterparty name with a 300 dpi zoomed crop, character by character, and cross-checks it against the manifest — single-character misreads of look-alike characters in company names are the known failure mode this pass exists to catch.
- Reconciles counts before delivery: group counts sum to the batch total, output pages sum to source pages, every contract number in the delivery list matches the manifest.
- Delivers one merged download package per round (never one zip per file), as a chat attachment by default; a download link is generated only when the user asks.
- Maintains a running manifest （清单.md) with one entry per file: counterparty full name, contract number, signing date, page count, notes.

## Install / 安装

Copy this folder into your Muse custom skills directory:

```bash
cp -r contract-set-splitting ~/workspace/custom-skills/contract_set_splitting
```

Then send Muse a contract-set PDF and say "干活" (or similar) — it will split, name, archive, and deliver one merged package with the contract list.

把本文件夹拷到 `~/workspace/custom-skills/contract_set_splitting`，然后把合同集 PDF 发给 Muse 说一声"干活"即可。

## Workflow notes / 工作流要点

- Source PDFs are scanned images: page count via `pdfinfo`, render pages with `pdftoppm -png -r 150`, read every page visually, split with pypdf, verify each output with `pdfinfo`, zip and check with `unzip -t`.
- Do not trust the printed footer alone: a contract is one page when its signature block is complete on that page and the next page starts a new contract, even if the footer says more pages follow. A genuine extra page is a signature continuation or a sealed appendix.
- Copy contract numbers exactly as printed; never silently fix a suspicious number — flag it and keep the printed number until the user confirms.
- For sales / supplier-format contracts, name by the seller/supplier short name plus that party's own contract/order number; never use the buyer's PO number as the contract number.
- Archive layout: batches under `~/workspace/contract-split/batches/<batch>/`, manifest at `~/workspace/contract-split/清单.md`, one zip per delivery round.

## License

MIT
