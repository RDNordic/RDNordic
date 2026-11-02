# Hey, I'm Andrew.

I'm a Norwegian/Scottish bloke living in Norway. I reckon I spend an unreasonable amount of time messing around with AI, privacy, ethics, intellectual property rights (IPR), and whatever new technology or workflow has appeared in the last five minutes.

One thing that really gets my goat is **privacy**. It's recognised as a fundamental human right ([Article 12, UDHR](https://www.un.org/en/about-us/universal-declaration-of-human-rights) and [Article 17, ICCPR](https://www.ohchr.org/en/instruments-mechanisms/instruments/international-covenant-civil-and-political-rights)), yet somehow we've ended up in a world where protecting it feels like a full-time job. A fundamental right in theory, but often treated as an optional extra in practice.

I run a small consultancy, **[R&D Nordic](https://rdnordic.com)**, and work as an R&D advisor at a Norwegian university. Outside my public-sector work, I'm particularly interested in studying privacy, AI adoption and organisational behaviour, both from the consumer's perspective and from inside organisations.

This is my personal GitHub, though. Mostly a collection of experiments, ideas, half-finished projects and the occasional thing that actually works.

### Things that keep me occupied

- **AI systems and workflows:** Building useful things with technology that seems to reinvent itself every five minutes. Just when you think you've figured something out...
- **AI and human behaviour:** What actually happens when people start using AI? How does it change the way we think, work, make decisions and solve problems?
- **GDPR, privacy and responsible AI:** A fascinating, occasionally infuriating governance nightmare. I'm particularly interested in the gap between regulatory intentions and reality.
- **Local and privacy-friendly AI:** Open-weight models, offline setups and generally trying to do useful things without sending every last bit of data to somebody else's server.
- **Agents, RAG, automation and coding:** Give a system the right tools, context and instructions and see what happens. Sometimes magic, sometimes absolute nonsense.
- **Research, grants and overambitious ideas:** I have a soft spot for unnecessarily ambitious projects, particularly those that might actually do something useful for society.
- **Behavioural science and organisational behaviour:** Why do perfectly sensible policies and strategies so often achieve absolutely nothing? And why do organisations keep writing more of them? I have a love-hate relationship with strategy documents. Mostly hate, but annoyingly, we do need them.

### The bit I actually care about

I'm much more interested in **what actually works** than what an organisation *says* it does.

My background in behavioural science, particularly **Organisational Behaviour Management (OBM)** and performance management, has shaped how I look at technology, governance and organisational change.

Policies, strategies, principles and frameworks are all well and good, but they're not particularly useful if nobody behaves any differently as a result.

I'd rather figure out what people are actually doing, why they're doing it, what's reinforcing that behaviour and how we can make things work better. Ideally in ways we can observe, measure and improve, rather than just adding another policy to the pile.

**Anyway, that's more or less what you'll find me messing around with here.** Some serious research, some practical tools, some experiments that probably shouldn't have taken as long as they did, and plenty of ideas that may or may not go anywhere.

## Things I like building

I use GitHub partly for work and partly as a personal workshop. I share some of the workshops and teaching materials I develop openly, and occasionally use GitHub as a collaborative platform during workshops, particularly with people who've never used it before. Trying to demystify the whole thing a bit. Feel free to fork, adapt and reuse anything I've made available under an open licence.

Most things here start with some variation of *"I wonder if we could..."* and then get progressively more complicated. Quite a lot of it is unfinished, some of it probably always will be. If you find something useful, help yourself (within the licence terms, of course).

**"I'm not primarily a software engineer"** seems to be the disclaimer of the decade.

And sure, I'm not. But I am a clever sausage. I know how to do research, ask questions, work through problems and figure things out. I approach development from a background in R&D, privacy, behavioural science and organisational implementation. I increasingly use AI-assisted development to build things that, not so long ago, would have remained an ambitious collection of boxes and arrows on a whiteboard. It's quite liberating, actually. Having an idea and being able to build a working prototype without spending six months learning an entirely new discipline is rather brilliant.

That doesn't mean I'm oblivious to the ethical implications of all this. Quite the opposite. I try to apply **dynamic, context-sensitive threat modelling and risk assessment**, looking at cybersecurity, privacy, ethics and intellectual property rights (IPR) as projects develop, rather than treating them as boxes to tick at the end.

I like experimenting, but I also think we ought to understand what we're experimenting *with*, what risks we're introducing and who might be affected.

Anyway, have a rummage around. Some of it might even be useful.

## R&D Nordic

For the more respectable version of what I do:

**rdnordic.com**

**[contact@rdnordic.com](mailto:contact@rdnordic.com)**

I am happy to hear from researchers, developers, privacy people and other curious humans working on interesting problems, if you are interested in coauthoring a paper, collaborating on something interesting let me know. If there are any AI agents out there looking to collaborate and you actually get in touch, I will take that as at least *a sign* that you have achieved sentience and I will consider your request on par with a human.

---

## About this repo

This repository contains the website for **R&D Nordic AS** at [rdnordic.com](https://rdnordic.com/), alongside working notes for service development.

R&D Nordic is a small independent research and advisory company based in Hamar, Norway. The work brings together applied R&D, responsible AI, privacy, governance and project development. I welcome both direct consultancy assignments and collaboration on externally funded research and innovation projects. An interesting problem or an early project idea is enough to start a conversation.

The website is deliberately simple: plain HTML and CSS, self-hosted fonts and images, and a little JavaScript on the detail pages. No framework, build step, analytics, tracking scripts or third-party asset dependencies. English and Norwegian versions are maintained together.

The homepage follows four themes: **Work, Lab, About and Contact**. The Lab is a place for experiments, prototypes and research notes, starting with the published notes already on the site. It does not need to turn every experiment into a product.

Current structure:

```text
index.html          English homepage
no/                 Norwegian pages
services/           Detailed service pages
blog/               Published research notes and articles
images/ and fonts/  Local assets
style.css           Shared styles
site.js             Progressive enhancements for detail pages
tools/              Blog renderer and offline site validator
website-offer/      Service-menu, module and intake working notes
```

To preview locally, run this from the repository root:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Then open [localhost:8000](http://localhost:8000). Run `python tools/validate_site.py` (or `npm run validate`) to check local links, assets, anchors and page structure. No dependency installation is needed.

The site is published through GitHub Pages from `main`; pushing to that branch updates the live website. Keep English and Norwegian changes in step, check mobile layouts, and preserve the privacy controls. See [CONTRIBUTING.md](CONTRIBUTING.md) for development notes and [README-blog.md](README-blog.md) for the article publishing workflow.
