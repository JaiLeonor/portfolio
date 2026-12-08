# whimsicalcoda

The website for whimsicalcoda, the web studio of a full-stack web developer in
the Philippines. It shows sample work, lists prices and takes
quote requests from small businesses that need a website.

> Status: the public site (homepage, three case studies, quote page) is built
> and being tested. Its code will be added to this repository once testing is
> done. The site is not live yet.

## Sample work

The three sites below are concept sites: made-up businesses with sample
content, designed and built to show what a client's site could look like. None
of them is a real client.

| Concept | What it shows | Live copy | Code |
|---|---|---|---|
| Kapé Tala | A café site with opening hours, a weekly menu and order-ahead | [kape-tala.vercel.app](https://kape-tala.vercel.app) | [JaiLeonor/kape-tala](https://github.com/JaiLeonor/kape-tala) |
| Bantay Vet | A vet clinic site with appointment booking and an emergency line | [bantay-vet.vercel.app](https://bantay-vet.vercel.app) | [JaiLeonor/bantay-vet](https://github.com/JaiLeonor/bantay-vet) |
| Bahay & Co. | A real estate site with searchable listings | [bahay-co.vercel.app](https://bahay-co.vercel.app) | [JaiLeonor/bahay-co](https://github.com/JaiLeonor/bahay-co) |

## How it's built

- React and Vite, in JavaScript.
- The quote form opens an email for now. An Express API with MongoDB comes
  next, so quote requests are saved and sent to me.
- It will be hosted on Cloudflare Pages.
- I use AI coding tools, mainly Claude, to write code faster. `CLAUDE.md` is
  the project guide those sessions read.

## Plan

1. **Public site:** home, work, pricing, about and a "Get a quote" form.
2. **Concept sites:** each with its own repository and a case study page here.
3. **Private admin:** a login only I can use, for tracking leads, projects and
   payments.
