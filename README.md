# Is pCloud Safe? What Its Encryption Covers, What Researchers Found, and Whether a Lifetime License Pays Off (Full Plan and Price Comparison)

pCloud is safe for photo libraries, video archives, and computer backups. It is not private in the way most people mean when they type this question: unless you pay extra for the Crypto Folder, pCloud holds the encryption keys and can open your files. The Crypto Folder has a flaw that ETH Zurich researchers published in 2024 and that pCloud has still not publicly said it fixed.

Below: what each plan costs today, which tier fits which job, what the research actually demonstrated, and the limits that only surface in pCloud's terms and help pages.

> **Quick picks**
> - **Testing the service:** the free plan, 2 GB growing to 10 GB after setup tasks, is enough to check sync and upload speed on your own connection.
> - **Most people:** Premium Plus, 2 TB, at $99.99 a year, or $499 once if you expect to stay past five years.
> - **Smaller libraries:** Premium, 500 GB, at $49.99 a year or $219 once.
> - **Files you would not want read:** add pCloud Encryption at $49.99 a year or $150 once, and keep the Crypto Pass somewhere offline.
> - **Teams of three or more:** Business at $7.99 per user per month on annual billing, with encryption included.

👉 [Compare pCloud's current plans and prices](https://partner.pcloud.com/r/159847)

## Every pCloud plan, side by side

| Plan | Storage and what changes | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | 2 GB, up to 10 GB via setup tasks and friend invites | $0 | — | [Start free](https://partner.pcloud.com/r/159847) |
| Premium | 500 GB | $4.99/mo · $49.99/yr · $219 once | Monthly, annual, lifetime | [Choose 500 GB](https://partner.pcloud.com/r/159847) |
| Premium Plus | 2 TB | $9.99/mo · $99.99/yr · $499 once | Monthly, annual, lifetime | [Choose 2 TB](https://partner.pcloud.com/r/159847) |
| Ultra | 10 TB | $29.99/mo · $299.99/yr · $1,499 once | Monthly, annual, lifetime | [Choose 10 TB](https://partner.pcloud.com/r/159847) |
| Business | 1 TB per user, minimum 3 users, includes pCloud Encryption, access controls, 180 days of file history | $9.99 per user/mo · $7.99 per user/mo on annual billing | Per user | [Choose Business](https://partner.pcloud.com/r/159847) |
| Business Pro | 2 TB per user, priority support | $19.98 per user/mo · $15.98 per user/mo on annual billing | Per user | [Choose Business Pro](https://partner.pcloud.com/r/159847) |

Prices are US dollars taken from pCloud's pricing page and exclude tax. The three lifetime tiers are displayed as discounts from list prices of $279, $709, and $2,799. pCloud Encryption, the add-on that unlocks the Crypto Folder, runs $4.99 a month, $49.99 a year, or $150 once, and comes included with Business plans.

Family plans cover up to five users and are priced by storage tier. During 2026 promotions a Family 2 TB license was listed at $449 against $499 for the single-user 2 TB lifetime license, which works out to roughly $90 per person paid once. Worth a look before you buy a solo license for a household.

## What pCloud's standard encryption protects, and what it doesn't

Every file outside the Crypto Folder is encrypted with 256-bit AES and travels over TLS. pCloud keeps at least five copies across three or more server locations, so a failed disk in one datacenter doesn't take your files with it. Two-factor authentication is available, the company is registered in Baar, Switzerland, and states full GDPR compliance. You choose a data region at signup, Dallas in the US or Luxembourg in the EU; switching later costs $19.99 once.

Those keys belong to pCloud. Staff can technically open what you store, which is what makes previews, search, and account recovery work. That arrangement is ordinary for mainstream storage, and it is why a tax return, a signed contract, or a passport scan doesn't belong in your standard folders.

How the service rates elsewhere: safetyscorer scores pCloud 68 out of 100, with security at 60, privacy at 66, and regulatory record at 86. That puts it just above MEGA at 67 and well below Proton Drive at 88. No regulatory fines or orders turned up, and no public bug bounty program either. 01net rates it 9.5/10 overall but names encryption as the weak point.

## The Crypto Folder is the only part pCloud cannot read

Files placed in the Crypto Folder are encrypted on your device before upload, using a 4096-bit RSA private key plus 256-bit AES keys for each file and folder. The servers never receive those keys, so pCloud has nothing to hand over and nothing to decrypt.

The Crypto Folder has its own passphrase, separate from your account password. pCloud cannot reset it. Forget it and those files are locked permanently, with no support ticket that fixes it. Write it down on paper or store it in a password manager before you upload anything you care about.

At $49.99 a year or $150 once for lifetime, the add-on is priced for a specific job: a set of documents that must stay private. If that set is most of what you own, paying extra on top of storage to get encryption the service should arguably include is a poor deal, and a provider that encrypts everything by default fits better.

👉 [Add pCloud Encryption to a 2 TB plan](https://partner.pcloud.com/r/159847)

## What the ETH Zurich researchers found

Jonas Hofmann and Kien Tuong Truong of ETH Zurich examined five encrypted storage services for a paper at ACM CCS 2024. Four had serious flaws, and pCloud was one of them. The attack model is a server that has been compromised or turned malicious, not a stranger guessing your password.

According to the researchers, pCloud did not authenticate the keys it sends to the app. A compromised server could therefore substitute a folder key of its own choosing and read the names of files you uploaded afterwards. It could also swap file names, move files between folders, discard part of a file, and plant files that look like your own uploads.

pCloud was notified in April 2024 and had not replied by 10 October 2024 despite repeated attempts to contact it. None of the reviews published since has found a public statement from pCloud announcing a fix.

Two limits on how far that finding reaches. No attack of this kind has been reported against a real user. And the exposure described is mostly metadata plus integrity, not bulk reading of file contents. The practical reading for anyone signing up now: treat the Crypto Folder as protection against outsiders, including your ISP, a hosting provider, or someone who gets hold of your login, rather than as protection against pCloud's own infrastructure being compromised.

## The February 2026 incident, in the parts that are confirmed

In early February 2026, some pCloud users found folders and files in their own accounts that belonged to other customers. File names, folder names, and modification dates were visible. pCloud told affected users the scope was limited.

No public statement or customer notice from the company could be located, and reporting based on customers' correspondence said file contents, credentials, and other personal data were not accessible. Until pCloud publishes its own account of what happened, treat it as a metadata exposure of unclear size rather than a confirmed content breach.

## What a lifetime license actually costs

| Tier | Lifetime price now | Annual price | Years to break even | Years at list price |
| --- | --- | --- | --- | --- |
| 500 GB | $219 | $49.99 | 4.4 | 5.6 |
| 2 TB | $499 | $99.99 | 5.0 | 7.1 |
| 10 TB | $1,499 | $299.99 | 5.0 | 9.3 |

The break-even math changes a lot depending on whether you catch a promotion. At the current discounted prices, all three tiers pay for themselves in about four and a half to five years. At the list prices shown crossed out on the pricing page, the 10 TB license takes more than nine years to beat annual billing, which is a long bet on any company.

pCloud runs sales regularly, and reviewers logged discounts during Easter, May, back-to-school, and Black Friday promotions in 2026, with encryption sometimes thrown in free on lifetime deals. If you are not in a hurry, waiting costs nothing.

Three terms matter more than the discount:

- **"Lifetime" means 99 years or the account holder's life, whichever is shorter.** It is not transferable indefinitely.
- **If pCloud stops operating, accounts close and no refund is issued.** A lifetime license lasts exactly as long as the company does.
- **Refunds run 14 days, on lifetime licenses too, but cancellation later refunds nothing for unused time,** and pCloud's terms allow it to refuse refunds on promotional purchases.

👉 [Lock in the 2 TB lifetime license for $499](https://partner.pcloud.com/r/159847)

## Limits that don't show up until you read the fine print

- **Shared link traffic is capped monthly.** Downloads and streams by other people count against 50 GB on the free plan, 1 TB on Premium, 4 TB on Premium Plus, and 20 TB on Ultra. Your own uploads don't touch this allowance, but a video you share with a large group does. Extra traffic can be purchased.
- **There is no maximum file size.** Large disk images and video projects upload in one piece.
- **Deleted files and old versions survive 15 days on free accounts and 30 days on paid ones.** The Extended File History add-on stretches that to 365 days; Business plans include 180 days. pCloud offers no secure erase, so deleted files are not overwritten on demand.
- **Free accounts are deleted after 12 months without a login, files included.** New users also have to verify their email within 30 days. Paid and lifetime accounts are exempt.
- **The pCloud Save browser extension does not work on accounts with two-factor authentication enabled.** Turning on the stronger login setting costs you that feature.
- **pCloud Transfer sends up to 5 GB without an account, and links last seven days.** Add password protection and each encrypted file is limited to 200 MB.
- **Share links are public by default.** Passwords and expiry dates are paid-plan features, so send anything sensitive from a paid account.
- **Google Photos imports cap at 2,000 images per batch, repeatable every 28 days;** Facebook backups run every 7 days.

## What reviewers measured on speed

Gizmodo tested the desktop app on Windows 11 in Europe with a 187.95 Mbps down, 19.69 Mbps up connection and an account in the Dallas region. A 2 GB upload averaged about 18.9 Mbps, or 96% of the available upload bandwidth; a 500 MB archive downloaded in 24 seconds and a 2.16 GB file in 1 minute 45 seconds.

01net's November tests recorded a 2 GB upload at 15:14 and a download at 1:45, using about 87% of its download bandwidth, with the same speeds on free and paid accounts. pCloud says it does not throttle any plan. Both outlets found pCloud's combined transfer time on their test files the lowest they recorded, and 01net measured the 2 GB file 13 seconds faster than Google Drive.

WebDAV support means players like Kodi can stream straight from the account, which matters if you keep a music or video library there.

## Who should not buy pCloud

If most of your files are confidential by default, pCloud asks you to manage a second password, pay separately for protection, and accept a documented design flaw with no announced fix. A provider that encrypts every file on every plan is the simpler choice; Proton Drive scored 88 on the same third-party assessment, and Internxt encrypts everything by default at no extra charge.

If you need deep real-time collaboration on office documents, pCloud's built-in editors cover documents, spreadsheets, presentations, PDFs, text, and markdown, which handles light work. Teams that live inside a full office suite will find the fit awkward.

If you want a cheap place for 2 TB of photos, family videos, and backups that you check occasionally, pCloud is a reasonable buy, and the free plan lets you confirm the speed before paying anything.

## Before you pay

Two things worth getting right at signup, because both are annoying or expensive to change later.

**Pick your data region deliberately.** Luxembourg if you want EU law to govern the stored files; pCloud's own privacy policy warns that US law may offer less protection. Changing regions afterwards costs $19.99.

**Write the Crypto Pass down before your first upload.** If you buy encryption, pCloud cannot recover that passphrase, and no amount of support email will unlock the folder.

Then use the 14-day refund window properly: upload a few gigabytes from your own connection, share a link, and restore a deleted file. If the speed or the interface doesn't suit you, the refund is straightforward inside those two weeks and gone after them.

👉 [Pick a pCloud plan at today's price](https://partner.pcloud.com/r/159847)
