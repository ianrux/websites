# Jay The Artistry site

| File | What it is |
|---|---|
| `index.html` | The site |
| `studio.html` | Jay's dashboard: collabs, about me, big photo, signature looks and logos, on a phone or computer |
| `data/collabs.js` | The one list that both pages read |
| `data/brands.js` | Which brands show near the top, and their logos |
| `data/site.js` | The about me, big photo, signature looks and contact line |
| `images/` | Her photos, one folder per collab, plus `looks` and the big photo at the top |

Double-click `index.html` to see the site on your computer before it is online.

## Put it online (once, about 15 minutes)

1. Create a free account at github.com, then a new **public** repository, for example `jaytheartistry`.
2. Add everything in this folder. The simplest way with this many photos is the GitHub Desktop app: clone the repository, copy these files into its folder, commit, push. GitHub's web page takes 100 files at a time, so there you would add the `images` folder in five or six goes.
3. Open **Settings > Pages**. Under Branch choose `main` and save. The address appears on that page after a minute or two. A domain you own can be added on the same page.

Everything in a public repository can be seen by anyone, so keep contracts, rates and home addresses out of it.

## Connect the studio (once per device)

1. Open `your-address/studio.html` and choose **Connect**.
2. Follow the link there to GitHub. The name, the one permission it needs (Contents: Read and write) and a one-year expiry are filled in already.
3. Under Repository access choose **Only select repositories** and pick this one. Press **Generate token** and copy it.
4. Back in the studio, paste the token. The repository name fills itself in if the site is on a github.io address; otherwise type `username/repository`.

Put the expiry date in a calendar. When it passes, do these steps again. Nothing on the site changes or disappears.
The token is like a password for this one repository. Don't text it, commit it or put it in a file here.
If a phone is lost, delete the token on GitHub and it stops working everywhere.
On an iPhone, Share > Add to Home Screen makes the studio open like an app.

## Add the missing photos

38 collabs have photos. To find the other 80, open the studio and choose **Missing a photo**. Add photos to one collab at a time, or use **Match photos** to pick many at once and place each from a dropdown.
Photos are resized to 1400 px and location data is removed.

## Stats page

The Standouts has its own page. Its address is the site address with `#stats` on the end, so it can be sent on its own. The collab and brand counts update by themselves. Her follower numbers are typed in: open the **About me** tab in the studio, change them under **My numbers** and publish. The date changes to today by itself, and an empty box is hidden on the site.

## Flavors

The site opens in Strawberry jam (`jam`). Visitors can pick other colors from the little eyeshadow palette in the menu bar, and the site remembers their pick. To change what new visitors see first, open `index.html` and edit the second line: `data-theme` can be `jam`, `lemonade`, `choco` or `cookies`.
Someone whose device asks for higher contrast starts on cookies and cream.

## Add hover clips

Open a collab in the studio and choose **Add a hover clip**: an MP4 of about 3 seconds, under 4 MB. It plays without sound when someone hovers over the card, and it is also the first thing shown when the card is opened, which is how phones see it. A collab with no clip flips through its photos on hover.

## Add brand logos

In the studio open the **Brand logos** tab. Name each file after its brand (`morphe.png`, `kiehls.png`) and add them all at once, or add one at a time. PNG files with a clear background look best. Tick the brands that should show in the moving rows near the top. A brand without a logo shows its name.
Take logos from each brand's press page or ask your contact there, and check whether they have rules for using it.

## Keep it secure

- The studio page is locked until a working token is entered. Without one nobody can save, because GitHub refuses the change.
- Turn on two-factor sign-in for the GitHub account (Settings > Password and authentication). Whoever controls that account controls the site.
- Only tick **Stay connected** on her own phone or computer with a screen lock. Elsewhere, untick it and press **Disconnect** when done.
- If a token may have leaked or a device is lost, delete the token on GitHub under Settings > Developer settings > Personal access tokens. It stops working at once.
- The repository is public, including old versions. Never upload contracts, rates, addresses or private photos, because deleting them later does not remove them from the history.

## Change the about me, big photo or email

Open the **About me** tab in the studio. The preview shows a computer and a phone as you type. For a new big photo, pick a close-up with her face toward the left, then use the two sliders to place it.

## Change the signature looks

Open the **Signature looks** tab. Add, edit, delete, or use the arrows to change the order. Only the full look photo is needed; close-ups, brands and shades are optional. If there are no looks, the section hides itself.

## Day to day

**Add a collab**, fill in brand, product, type, date and link, add any number of photos, **Publish**. It is live in about a minute.
Type a new collab type, such as "Paid campaign", and it becomes a filter on the site by itself.
Every publish is a saved version on GitHub, so nothing is ever lost. **Undo last change** in the studio puts the site back to how it was before the last publish. Older versions are in the repository's commit history.

## Send a recruiter exactly what they need

Filter the list on the site, then copy the address from the browser. The link opens with the same filters on, for example
`your-address/?type=Event&year=2026#collabs`.

## The Standouts

Each collab can also have one short line in her own words. It shows in quotes in the pop-up, and she edits it in the studio under "Your words".

This section builds itself from `data/collabs.js`: the seven brands with the most collabs, their totals and one to three photos each, depending on the screen. The headline above it ("85 brands. 27 came back.") counts itself too: "came back" means more than one collab. The big photo on the Stats page is `images/stats.jpg`.

## Which photo is for what

| Folder | Used for |
|---|---|
| `images/<brand>-<date>/` | One folder per collab. `1.jpg` is the card photo, the rest show on hover, in the pop-up, and beside the Standout Seven |
| `images/looks/` | Signature looks |
| `images/brands/` | Logos |
| `images/icons/` | Social icons |

The studio makes these folders and names for her, and shrinks each photo to 1400 pixels before saving. A collab with four photos takes about a third of a megabyte.
