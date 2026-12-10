# Toy Stock

A phone-friendly inventory for the household's toys and games: what you have, where it lives, who has it, and whether it needs batteries or internet to work. It grew out of [Tech Stock](../) and keeps its lookups, places, loans and sync.

Live: https://mcgillpreston-glitch.github.io/tech/toys/

- **Needs batteries / Needs internet** on every toy. Tick *Requires batteries* and pick the type and how many (AA, AAA, C, D, 9V, coin cells, or built-in rechargeable). Tick *Needs internet to work* and, if you like, say what for (an app on a phone, Wi-Fi to download content, an online account). Both show as tags on the toy's row, and the chips under the categories filter the list to *Needs batteries*, *Needs internet* or *Needs neither*: handy for packing for a trip or a day without Wi-Fi.
- **Battery stock**: keep AA, AAA and coin cells as supplies and each toy shows whether you have enough for a full swap. A toy short of batteries gets an *Only 2 AA left* tag, and low batteries go on the shopping list.
- **The same lookups as Tech Stock**, tuned for toys:
  - **Scan the barcode** on the box (camera, a photo, or typed). The listing and its picture come from UPCitemdb and Open Products Facts through your storage worker. Piece counts, ages and "requires 4 AA batteries" are read from the listing when it says so.
  - **Identify from photo**: snap the toy or its box. The AI names it, files it, and reads the ages, pieces, batteries and whether it needs an app or Wi-Fi.
  - **Type a name or set number** (LEGO 75257, Yoto Player): the product database for the listing and picture, plus what the AI knows about that toy.
  - **Scan QR or barcode from a photo**, crop, and camera or gallery for pictures.
  - Everything a lookup fills in arrives as a suggestion to keep, edit or ignore.
- **Toy aisles**: Building & Construction, Figures & Playsets, Dolls & Plush, Vehicles & Trains, Remote Control & Robots, Electronic & Learning, Games & Puzzles, Arts & Crafts, Pretend Play, Outdoor & Sports, Baby & Toddler, Music, Science & Discovery, Books, Batteries & Chargers, Refills & Spare Parts.
- **Also on each toy**: ages, piece count, who it belongs to, brand, model or set number, serial number, price, store, warranty and a manual link.
- **Put away / Outgrown**: mark toys that are boxed up for now (toy rotation) or outgrown. **Loans** with due dates, **Away from home**, **Broken** and **Can't find it** work as in the other apps.
- **Pick for me**: a random game, building toy, craft or outdoor toy that's home and working, with filters for *No batteries needed* and *Works without internet*. Tidy-up ideas suggest toys to bring back out, ones waiting on batteries or a fix, and loose ends in the list.
- **Places and rooms** with printable QR tags (`TY-LOC-…`, `TY-IT-…`), the floor plan, the shopping list and the insurance list (CSV) with ages, pieces, batteries and internet columns.
- **Private sync** through the same Cloudflare storage and household key as the other apps (`/data/toys`). A device that has already opened one of the other apps, or Home Base, doesn't ask for the key again.

## How it's built

`index.html` started as a copy of Tech Stock's `index.html` with the catalogue, wording, colours, picker and AI prompts changed for toys, and the batteries and internet fields added. The electronics-only parts (network tab, ports, consoles) are switched off rather than removed, which keeps the shared code close to Tech Stock's. Storage names are separate: `toystock.v1`, `toystock.cfg`, `toystock.sync`, IndexedDB `toystock`.
