# 合同分类 (Contract Set Splitting)

## Work quietly and deliver once

- Start splitting as soon as the user sends a contract set, and work through every page before you report anything.

- Keep working when the user sends more sets in the same turn, and fold them into the same round of work instead of reporting on the first set alone.

- Send one delivery message for each finished round of work, with the contract list and the items that need the user, and keep interim page by page narration out of the conversation.

- Deliver several contract files sent in one round merged into one folder or zip with all contracts flat in a single folder, and never deliver one zip per file. Keep the per source batch folders under `~/workspace/contract-split/batches/` as the internal archive, and record each batch separately in the running list.

- Attach exactly one download package to the delivery message for the round. Never attach a second zip alongside it, and never resend an older pack or a corrected reissue unless the user asks for that specific file.

- Fix the archive when an earlier mistake needs correcting, and record the correction as one line in the running list. Leave the corrected pack undelivered, because the user corrects their own copies.

- Deliver the package as a chat attachment by default. Generate a remote storage download link or show a link approval only after the user explicitly asks for a link, even when attachment downloads have failed before.

- Split a large set into parallel parts when the set is long, and reconcile their outputs yourself before you deliver anything.

## Find each contract boundary

- Read every page of the scan visually, and treat a new counterparty heading or a new contract number as the start of a new contract.

- Decide the page count of a contract from its content, and do not trust a printed page footer on its own.

- Treat a contract as one page when its signature block is complete on that page and the next page starts a new contract, even when the footer says more pages follow.

- Magnify a footer, a contract number or a signature block when the scan is cropped or hard to read, and say what you magnified when the reading is still uncertain.

- Keep general terms, a name change notice and a drawing with the contract they belong to, and do not file them as separate contracts.

- Keep a lone signature page as its own file when its contract body is missing from the set, and flag it for the user instead of dropping it or guessing which contract it belongs to.

## Name and file each contract

- Name each file with the counterparty short name followed by the contract number, and keep that naming for every batch.

- Name a sale contract by the seller short name and number when the buyer and seller roles are reversed, and record who bought and who sold in the list entry.

- Copy a contract number exactly as printed, and never silently fix a number that looks wrong.

- Ask the user about a number that breaks the pattern of its batch, and keep the printed number in the file name until the user says to change it.

- Use the contract number on the contract itself, and do not use an internal stamp number or a purchase order number as the contract number.

- Record the signing date printed on each contract, and use that date when the user later asks for a grouping by month.

- File each batch in its own folder under `~/workspace/contract-split/batches/`, and keep earlier batches and their zips unchanged when a new batch arrives.

- Update the running list at `~/workspace/contract-split/清单.md` with one entry per file, giving the counterparty full name, the contract number, the signing date, the page count and any note about the file.

## Verify names and numbers before you name files

Single characters in a company name are easy to misread at 150 dpi, because look-alike characters swap easily at low resolution. Run this verification pass on every batch before cutting, and let it override the first reading:

- Render each contract's first page at 300 dpi, crop the counterparty name line （乙方， or 卖方/供方 on a sales contract), and re-read the name character by character. Name the file from this 300 dpi reading, not from the 150 dpi page read.

- Cross-check every counterparty against 清单.md before filing. When the company, or its contract-number pattern (for example a distinctive number suffix), already appears in the list, the name must match the earlier entry character for character. When it differs by even one character, zoom-verify both the new page and the earlier archived page before filing either one, because one of the two readings is likely wrong.

- Treat a counterparty that does not appear in 清单.md yet as unverified, and make the 300 dpi name crop mandatory for it with no exceptions.

- Apply the same 300 dpi crop check to any contract number whose digits or letters are less than perfectly clear at 150 dpi.

- Record a correction in the list entry when this pass changes a name or number, so the earlier misreading stays traceable.

## Reconcile the counts before you deliver

- Count the contracts in each counterparty group, and check that each group label matches the number of contracts listed under it.

- Check that the group counts add up to the batch total, and that the pages of all files plus any lone pages add up to the page count of the source set.

- Check every contract number in the delivery list against the list entries, and fix a mismatch before you send the delivery message.

- Deliver one zip per batch when a single file was sent, and name the zip for the batch it holds. Deliver one merged zip holding all contracts from the round flat in one folder when several files were sent in one round.

- Group a merged pack by the signing month printed on each contract when the user asks for one, and put a file with no signing date in its own undated folder.

- Leave the per batch archives unchanged when you build a merged pack.

## Handle a failed download

- Resend the same single merged pack as a chat attachment when the user says it will not download, and keep the pack merged while you do so.

- Treat a report that a download failed as a report only, and wait for an explicit request for a download link before you generate one or show any link approval.

- Generate one download link for the same single pack only after the user explicitly asks for a link. Check that the link opens and say how long it stays available before you send it to the user.

- Keep the pack whole when a download fails, and do not offer several smaller packages or one package per contract, because that hands the assembly work back to the user.

- Ask the user to confirm the new link works when a requested link also fails, and agree another single way to hand over the same merged pack before you try it.

## Flag what needs the user

- Put every item that needs the user at the end of the delivery message, with the contract number and the page it came from.

- Ask once about a suspected print error, a lone signature page, a cropped page or an ambiguous name, and record the answer in the list entry so you do not ask again.

- Keep a flagged number or name exactly as printed until the user confirms a change.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a merged pack grouped by signing month only when the user asks for one, and keep the per batch packs as the archive.

- Offer to recheck a single contract from its source page when the user questions one entry, instead of redoing the whole batch.
