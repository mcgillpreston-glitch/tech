# Auto Log

A phone-friendly log for the household's vehicles. Sister app to Home Stock, Garage Stock and Tech Stock, opened from [Home Base](../hub/).

Live: https://mcgillpreston-glitch.github.io/tech/auto/

- **Vehicles**: year, make, model, trim, nickname, plate, color, engine and VIN. Type the VIN and **Look up** fills in the year, make and model (NHTSA's free VIN decoder), or take a photo of the door-jamb sticker, registration or insurance card and the VIN is read off it. The check digit is verified so a mistyped character gets caught.
- **Miles**: an odometer on every vehicle. Update it by hand, or it moves on by itself whenever a record carries a reading. With a few readings the app works out the miles driven a month.
- **Vehicle health**: Good, Keep an eye on it, or Needs attention, with the reasons listed: service that's overdue or due soon, warning lights that are on, urgent pending work, tire tread at 4/32 or less, tires six years old or more, and any known issue you've noted.
- **Oil change**: when it was last done, and the next one as a mileage and a date (whichever comes first), shown like the sticker in the corner of the windshield.
- **Upcoming service**: a schedule per vehicle (oil, tire rotation, air and cabin filters, wipers, brake fluid, coolant, transmission fluid, spark plugs, battery, and anything you add, such as inspection, registration or a timing belt). Each has an interval in miles, months or both. The intervals are common starting points and can be edited to match the owner's manual.
- **Pending service needed**: work that needs doing but isn't done yet, with a priority and an estimated cost. Marking one done can log it straight into the records.
- **Project vehicles**: tick **Project vehicle** under a vehicle's name and its pending list becomes a job list. Each job has an estimated do-it-yourself time and cost, with totals for what's left and a tick box for when it's done. The free reader can build the list from the known-issues note, estimate any job that has no numbers, and estimate a single job as you add it. The estimates are rough and every number can be changed. A job can be logged as a service record, and it stays on the list, ticked off. Each job has a difficulty (easy, medium or difficult), set by hand or by the reader and otherwise guessed from the time. Above the list are a box to find a job by name, a Sort menu (name, time, cost, easiest or urgent first) and a Show menu (by difficulty, by time, by cost, or done). **What's next?** asks how big a job you're up for and picks one at that level: urgent first, then soon, then the quickest. Any upcoming service can be put on the list too (tap it, or use Edit schedule, then **Add to the project**): ticking that job opens the record form, so the service's next due date moves on.
- **Tires**: brand, size, date and miles when fitted, DOT date code, pressures, and tread depth at each wheel on a top-down diagram.
- **Records**: every service, repair and receipt with date, odometer, work done, shop, total, line items and invoice number. Filter by vehicle or kind of work, search, see totals, and download a spreadsheet (CSV).
- **Invoice photos**: add one or more photos to a record (camera, gallery or files, with a crop step). The free reader in the Cloudflare storage reads the date, odometer, shop, total, invoice number, line items and work done into the form, highlighted for you to check, picks the right vehicle by VIN when there are several, and offers anything the shop recommended as pending items.
- **Service tab**: what's overdue, due soon and pending across all vehicles.
- **Private sync** through the same Cloudflare storage as the other apps (`/data/auto`), with photos kept privately there. A device already unlocked for one of the other apps needs nothing more; a new one unlocks once with the household key, the invite link from Settings, or the setup link from Home Base.

Single file, no build step: `index.html`.
