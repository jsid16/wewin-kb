# Adding a printer and fixing a printer that shows offline 

**Applies to:** WEWIN laptops | **Owner:** End User Computing | **Reviewed:** January 2026

## Adding a printer

WEWIN printers are named by site, floor and area, for example
**LON-03-KITCHEN** or **LON-02-FINANCE**.

1. Open **Printers and scanners** from the Start menu.
2. Click **Add a printer or scanner**, then **Add a printer by name**.
3. Type `\\print.wewin.com\` followed by the printer name.
4. Windows installs the driver by itself. This takes about a minute.

If you do not know the printer name, it is on a label on the front of the
printer. If the label has gone, print a configuration page from the printer's
own menu, which shows its network name.

## If a printer shows offline but other people can print to it

The printer is fine and your machine's copy of it has gone stale. This is the
most common printer ticket WEWIN receives.

1. Open **Printers and scanners**.
2. Click the printer, then **Remove**.
3. Add it again using the steps above.

That fixes it the large majority of the time. If it comes back within a day,
raise a ticket and say that removing and re-adding fixed it temporarily, which
points at a different cause.

## If nothing prints and the queue fills up

1. In **Printers and scanners**, open the printer and click **Open queue**.
2. Cancel every document in the list, including ones that say Deleting.
3. If documents will not cancel, restart the laptop. The print service can
   only be fully cleared by a restart.

## If printing is very slow

Printing a large PDF or a slide deck with photographs can take several
minutes. Before raising a ticket, test with a one page text document. If that
prints quickly, the printer is working and the file is the issue.

## Double sided printing is greyed out

Not every WEWIN printer has a duplex unit. If the option is missing, that
printer cannot print double sided. The nearest duplex capable printer is
usually the main one on each floor.
