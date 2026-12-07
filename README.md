# Anime Streaming Website Template (HTML, CSS, JavaScript)

A free, responsive **anime streaming website template** built with HTML, CSS, JavaScript and Bootstrap: a dark-theme UI with a hero slider, trending grids, anime details, a video watch page, a blog and login/sign-up pages.

**Live demo:** https://anime-streaming.fluxwright.co

[![Anime streaming website template home page with hero slider](https://anime-streaming.fluxwright.co/img/og-image.jpg)](https://anime-streaming.fluxwright.co)

This is a front-end template and portfolio showcase for developers and students who want an anime or video-streaming site UI to learn from or build on. It is **not** a streaming service. It hosts no anime catalogue, and the titles, posters and the single short sample clip are placeholder content from the original template. Abdullah Malik at [Fluxwright](https://www.fluxwright.co) deployed it, based on the free [Anime template by Colorlib](https://colorlib.com/wp/template/anime/).

## Features

- **Home page**: Owl Carousel hero slider, trending / popular / recently added / live grids with episode and view badges, and a top-views sidebar filtered with MixItUp
- **Categories**: filterable grid of anime cards
- **Anime details**: poster, synopsis, info table, rating stars and reviews
- **Anime watching**: Plyr HTML5 video player with an episode list and comments
- **Blog** and **blog post** layouts
- **Login** and **sign-up** forms with social buttons
- Responsive dark theme with a SlickNav mobile menu

| Page | Live URL |
|---|---|
| Home + FAQ | https://anime-streaming.fluxwright.co/ |
| Categories | https://anime-streaming.fluxwright.co/categories |
| Anime details | https://anime-streaming.fluxwright.co/anime-details |
| Anime watching (video player) | https://anime-streaming.fluxwright.co/anime-watching |
| Blog | https://anime-streaming.fluxwright.co/blog |
| Blog details | https://anime-streaming.fluxwright.co/blog-details |
| Login / Sign up | https://anime-streaming.fluxwright.co/login · https://anime-streaming.fluxwright.co/signup |

## How it works

Every page is a static HTML file that shares `css/style.css` (compiled from `sass/`) and `js/main.js`. `main.js` sets the card background images from `data-setbg`, starts the Owl Carousel hero slider, the MixItUp sidebar filter, the SlickNav mobile menu and the Plyr video player. The site has no back end or database. To turn it into a real app, add an API for titles and episodes and a licensed video source.

## Tech stack

- HTML5, CSS3, Sass
- Bootstrap 4, jQuery 3
- Owl Carousel 2, Plyr, MixItUp, SlickNav, jQuery Nice Select
- Font Awesome + Elegant Icons, Oswald and Mulish fonts
- Hosting: Cloudflare Workers static assets (`wrangler.jsonc`)

## Getting started

```bash
git clone https://github.com/MalikAbdullahhh/Anime-Streaming-Website.git
cd Anime-Streaming-Website
# open index.html in a browser, or serve the folder:
npx serve .
```

Deploy to Cloudflare Workers with `npx wrangler deploy` (config is on the `cloudflare-revamp` branch).

## FAQ

**What is this anime streaming website template?**
It is a free, responsive anime streaming website template built with HTML, CSS, JavaScript and Bootstrap 4. It recreates the front end of an anime streaming site and is a UI demo, not a real streaming service.

**Does this site stream or host anime episodes?**
No. The titles, posters and the single short clip on the watch page are sample placeholder content from the original template. There is no catalogue and no back end.

**Which pages are included in the template?**
Nine pages: home, categories, anime details, anime watching, blog, blog details, login, sign-up and the template notice page.

**What is the anime website built with?**
HTML5, CSS3/Sass, Bootstrap 4, jQuery, Owl Carousel, Plyr, MixItUp, SlickNav and Nice Select.

**Can I use this anime website template for my own project?**
Yes, for learning or as a starting point. The original design is Colorlib's free Anime template (CC BY 3.0), so keep the Colorlib credit link in the footer and replace the sample artwork and video with content you have the rights to use.

**How do I run the anime streaming template locally?**
Open `index.html` in a browser or serve the folder with any static server. No build step is needed.

## Credits and licence

Thank you for using our template! For more awesome templates please visit https://colorlib.com/wp/templates/

The original "Anime" template is by [Colorlib](https://colorlib.com) and licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Copyright information for the template can't be altered/removed unless you purchase a license. More information about the license is available here: https://colorlib.com/wp/licence/

---

Built by [Abdullah Malik](https://abdullahmalik.work) · [Fluxwright](https://www.fluxwright.co)
