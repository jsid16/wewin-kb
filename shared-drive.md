# Shared drive problems 

**Applies to:** WEWIN laptops | **Owner:** End User Computing | **Reviewed:** January 2026

This article covers drives that do not appear and drives that disappear. If
you need access to a folder you have never had access to before, that is an
access request and not a fault. Raise it through the service portal, because
it needs approval from the folder's owner and nothing in this article will
grant it.

## If the S drive disappears every time you restart

The mapping is not set to reconnect. This is the most common shared drive
ticket.

1. Open **File Explorer**.
2. Right click **This PC** and choose **Map network drive**.
3. Drive letter: **S**
4. Folder: `\\files.wewin.com\shared`
5. **Tick "Reconnect at sign-in".** This is the box that was missed.
6. Click **Finish**.

## If the drive is there but a folder inside it says access denied

You do not have permission to that folder. This is not a fault, even if you
had access last week.

Permissions are reviewed every six months and access that has not been used
for 90 days is removed automatically. If you used to have access and no longer
do, it was most likely reclaimed during a review.

Request it again through the service portal. Say which folder and why you need
it. The folder owner approves it, usually within a day.

## If the drive is slow when you are off site

Shared drives are slow over the VPN, especially with large files. This is
expected. For files you work on regularly away from the office, use SharePoint
instead, which is built for it.

## If you deleted a file by mistake

Do not panic and do not create a replacement file with the same name, which
makes recovery harder.

1. Right click the folder the file was in.
2. Choose **Properties**, then **Previous Versions**.
3. Pick a version from before the deletion and open it.
4. Copy the file back out.

Snapshots are kept for 30 days. Beyond that, raise a ticket the same day you
notice, because the backup window is shorter than people expect.

## If you need access to a new folder

Service portal, not this article. It needs the owner's approval.
