# Fiftytwo Digital Staff Club Fund

A lightweight, server-free fund tracker for the five club members: SMM, NMM, ASC, AIJ, and MRR. All values are in Bangladeshi Taka (BDT).

## GitHub Pages hosting

GitHub Pages may host `index.html` and `styles.css`, but it is not the database. The live `club-fund-data.json` and `backups/` folder must remain in the separately selected OneDrive-synced data folder.

The included `.gitignore` intentionally prevents the live JSON file and backups from being committed. Do not force-add them to Git.

Recommended repository contents:

```text
index.html
styles.css
README.md
.gitignore
.nojekyll
```

After the repository is created and these files are pushed:

1. Open the repository's **Settings > Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the default branch and `/(root)`, then save.
4. Open the published HTTPS address in Chrome or Edge.
5. Select **Connect shared folder** and choose the OneDrive folder that contains the live `club-fund-data.json` file.

Important limitations:

- A GitHub Pages website is normally public. The app's lightweight login does not make the hosted HTML private.
- Hosting does not turn GitHub into shared storage and does not remove the need to connect the OneDrive data folder.
- Direct folder access depends on browser support for `showDirectoryPicker()` and requires the user to grant read/write permission.
- Never place real financial data, password hashes, backups, or exported reports in the repository.

## Recommended OneDrive setup

1. Copy the entire `Fiftytwo-Staff-Club` folder into a shared OneDrive folder.
2. Share that OneDrive folder with the five members and grant edit access.
3. Each member should choose **Add shortcut to My files** or sync the shared folder to their Windows computer.
4. Open `index.html` in the latest Microsoft Edge or Google Chrome. The complete application logic is contained in this HTML file, so no `.js` file is required or uploaded.
5. Click **Connect shared folder** and choose the same `Fiftytwo-Staff-Club` folder.
6. If asked, allow the browser to read and write the folder.
7. On first use, create the initial Admin account. On later devices, sign in with an account already created by an Admin.

The app uses `club-fund-data.json` as the shared data file. It creates a `backups` folder automatically when the first existing version is replaced.

> Important: OneDrive must finish syncing before another device starts editing. Browser file access and OneDrive synchronization cannot provide database-style locking. The app reduces conflict risk by reloading and merging the latest records before every save, but OneDrive may still create a conflict copy if two computers save at almost exactly the same time.

## Login and member roles

- Passwords are stored as salted SHA-256 hashes in the shared JSON, never as plain text.
- **Admin** users can add, edit, deactivate and reactivate members, assign roles, reset passwords and change the opening fund.
- **Normal Users** can record and manage their own transactions, view reports and change their own password.
- Deactivation is used instead of permanent deletion so historical transactions retain the original member initials.
- The final active Admin cannot be deactivated or changed to Normal User.
- This is lightweight access control, not a secure server boundary. Anyone with direct edit access to the HTML or JSON can bypass it or change account data.

## Daily use

- Sign in with your own account before entering or editing data. The app records the signed-in user in the audit fields automatically.
- Set the opening fund under **Data & setup**.
- Opening-fund saves use a settings revision and apply the submitted value after reloading the latest shared file, so time-zone or computer-clock differences cannot restore an older zero value.
- Create an event, then select the transaction type that describes how money moved.
- **Fund Contribution:** new money added permanently to the central club fund. It increases the accumulated fund and does not require an event.
- Every contribution must use one source: **Staff Club Bank A/C**, **Previous Staff Club Committee**, **Company Bank A/C**, or **Staff Club Member**. When Staff Club Member is selected, the contributing member is also required.
- **Cash IN — Club advance:** money issued from the central club fund to a member for an event.
- **Cash OUT — Expense from advance:** an event expense paid from that club advance.
- **Personal Expense:** an event expense paid using the member's own money. This creates a claim owed by the club.
- **Reimbursement:** money paid from the central fund to settle all or part of a member's personal claim.
- **Cash Return:** unused club advance returned by the member to the central fund.
- The app prevents advance spending/returns above the available advance and reimbursements above the outstanding personal claim.
- Use filters on the Transactions page. The report export respects those transaction filters.

### Balance definitions

- **Accumulated fund:** opening fund plus all Fund Contribution transactions.
- **Overall fund balance:** accumulated fund minus all event expenses, including expenses paid personally. Personal expenses are included because they are liabilities of the club even before reimbursement.
- **Central fund available:** accumulated fund minus club advances and reimbursements, plus returned advances.
- **Advance held:** club advance minus advance-funded expenses and returned cash.
- **Personal claim due:** personal expenses minus reimbursements.
- **Net settlement:** personal claim due minus advance held. A positive result means the club owes the member; a negative result means the member must return money or submit more advance-funded expenses.
- **Event position:** advance held minus personal claim due for that event.

## Backup and recovery

Before replacing an existing shared JSON file, the app saves its previous contents as:

`backups/club-fund-data.backup-YYYY-MM-DDTHH-MM-SS.json`

To restore a backup:

1. Open **Data & setup**.
2. Choose **Import data JSON**.
3. Select the required backup file.
4. Confirm the import. Records are merged using their latest edit timestamps and the result is saved as a new revision.

Keep OneDrive version history enabled as an additional recovery layer.

## Mobile and browser fallback

The interface is responsive and can be viewed on mobile. Direct shared-folder writing depends on the browser File System Access API, which is primarily supported by desktop Chromium browsers. OneDrive mobile apps and mobile Safari may not allow a local HTML file to write back into its folder.

On an unsupported browser, use **Download data JSON** and **Import data JSON** under **Data & setup**. For reliable shared editing, use Edge or Chrome on a OneDrive-synced Windows computer.

## Export

- **Export CSV** creates a UTF-8 transaction report that opens in Excel.
- **Export Excel** creates an Excel-compatible `.xls` workbook with Transactions and Member Summary worksheets.

No software installation, separate JavaScript file, backend server, or database is required.
