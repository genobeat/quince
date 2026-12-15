# Los XV de Jacqueline

An interactive quinceañera invitation for **Jacqueline Marie Gonzales**:
Saturday 29 May 2027, Mass at St. Joseph Catholic Church and reception at
Rancho Centenario, Bakersfield.

It uses the same envelope-and-seal design and features as Ashley's site in the
repository root, restyled for a cowgirl theme. The page is white with
baby-blue envelope paper and a silver wax seal. Ornaments are a cowgirl boot
holding wildflowers, lariat-rope dividers with a silver star, and western
lettering for the section titles. Spanish / English with a language toggle.

This folder is a self-contained website. Nothing in it depends on the files
outside it, and Ashley's site is unaffected.

## Files

| Path | What it is |
| --- | --- |
| `src/page.html` | **The source of truth.** Edit this file. |
| `index.html` | Generated from `src/page.html`; this is what visitors load. |
| `scripts/build.sh` | Rebuilds `index.html`. Run it after every edit. |
| `photos/` | `photo.jpg`, `photo2.jpg`, `photo3.jpg` (portraits, 4:5). |
| `audio/` | `song.mp3`, the background song. |

```bash
./scripts/build.sh
```

## Changing details

Everything lives in the `CONFIG` object near the top of the `<script>` block in
`src/page.html`: names, times, venues, dress code, RSVP phone, itinerary,
photos, music. Spanish and English wording sits side by side in the `T`
table just below it.

Switches particular to this page:

- `court: null` hides the court of honor. Give it `{ damas: [...],
  chambelanes: [...] }` to show it.
- `hashtag: ""` hides the hashtag; the footer signs off "Con cariño,
  Jacqueline" instead.
- `adultsOnly: false`. Set `true` to show an "adults only" notice on the RSVP.
- `itineraryNote` marks the schedule as tentative. Set it to `null` once the
  times are final. An itinerary entry with no `time` reads as "through the
  evening".
- `email: ""` leaves email out of the RSVP options; guests choose WhatsApp,
  a text message, or copy the message.

## Still to fill in

- **Photos.** Add three portraits to `photos/`. Until then each slot shows a
  "your photo here" frame. Set an entry in `CONFIG.photos` to `null` to remove
  a slot.
- **Song.** Add `audio/song.mp3`. The player stays hidden until the file exists.
- **Schedule.** Times are tentative, apart from the Mass, the 4 pm start and
  midnight farewell.
- **Court of honor**, if there is one.

## How RSVP works

On a normal web host the page can't store replies, so it composes the guest's
answer into one message and lets them send it by WhatsApp or text to the RSVP
number, or copy it. The number is also shown as a tap-to-call link. The
wishes wall stays hidden until there are messages; copy the nice ones into
`CONFIG.wishes` to show them.

## Hosting on your own domain

The site lives at **jacquelinexv.com**. The domain is registered at
Namecheap, its DNS runs on Cloudflare, and a free Cloudflare Worker serves
this folder straight from GitHub.

1. **Add the domain to Cloudflare.** In a free Cloudflare account choose
   *Add a domain*, enter `jacquelinexv.com`, pick the Free plan, and skip any
   records it offers to import. Cloudflare shows two nameservers.
2. **Point Namecheap at Cloudflare.** Namecheap → *Domain List* → *Manage*
   next to `jacquelinexv.com` → *Nameservers* → *Custom DNS*. Paste the two
   Cloudflare nameservers and save (the green check). Cloudflare emails you
   when the domain is active, usually within an hour.
3. **Create the site.** Cloudflare → *Workers & Pages* → *Create* → connect the
   `quince` repository on GitHub. Cloudflare sets it up as a Worker with
   static files. In its *Settings → Build*:
   - **Production branch:** the branch that has this `jacqueline/` folder
   - **Root directory:** `jacqueline` (with `/` it publishes Ashley's site
     from the repository root instead)
   - **Build command:** none
   - **Deploy command:** `npx wrangler deploy`

   It goes live first at a free `*.workers.dev` address.
4. **Attach the domain.** In the Worker: *Settings → Domains & Routes → Add →
   Custom domain*, choose `jacquelinexv.com`, leave *Subdomain* empty, enable
   for *Production*, and add it. Do it again with `www` as the subdomain.
   Cloudflare adds the DNS records and the HTTPS certificate itself.

From then on every push to that branch republishes the site on its own.
Only the `jacqueline/` folder is served, so Ashley's files stay off this
domain.
