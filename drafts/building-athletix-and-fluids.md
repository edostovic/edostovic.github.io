# What I Learned Building a Gym Website and a Fluid Simulator from Scratch

I'm teaching myself web development and graphics programming. Here's how that's going, and what I'd do differently next time.

---

I've been in a self-teaching phase — picking up Linux, some security fundamentals, and trying to get actually good at building things on the web. Two projects have consumed most of my nights recently:

1. **Athletix** — a full production-grade website for a local gym
2. **A Navier-Stokes fluid simulator** — starting from the math and working up

They're completely different projects, but they're teaching me complementary things. Let me walk through both.

---

## The Gym Site: Going from Zero to Production

Athletix is a local gym that wanted a new website — something that didn't feel like a chain, something that actually captured the community vibe they've built. I said I'd build it.

### The Setup

I built a full web app pipeline to handle this — not because the gym site needed a NASA launch system, but because I wanted to learn how a professional pipeline should work. The stack:

- **Next.js 15** with App Router
- **TypeScript** (strict mode, no `any` — painful at first, worth it)
- **Tailwind CSS v4** + **shadcn/ui**
- **Framer Motion** for animations
- **Supabase** for the backend
- **Resend** for emails/contact forms

The pipeline has 8 phases: Discovery → Design System → Copy → Assets → Build → Backend → QA → Deploy.

### What Worked

The brand discovery phase was genuinely useful. Before writing a line of code, we researched what makes gym websites convert: lead with culture (not equipment), put the free trial above the fold, show real pricing clearly. All obvious in hindsight, but the research forced me to think like a product person, not just a developer.

The design system approach (colors, spacing, typography, shadows — all in one JSON config) meant I could iterate on the look without touching 15 different CSS files. Once the tokens were set, the components just snapped into place.

### What I'd Do Differently

**The pipeline is overengineered for a single site.** The 8-phase workflow with council reviews and QA scripts is great for a team shipping multiple projects. For one gym site? I could have had a working MVP in a weekend. Instead, I spent that weekend building the pipeline.

I don't regret it — the pipeline exists *because* I want to ship more projects faster going forward. But if your goal is "ship one site," skip the scaffolding and start with `npx create-next-app`.

**Next time:** I'll validate the copy and design earlier. I wrote headlines and body copy mid-stream, but having all the copy locked in *before* building would have been cleaner. The "verify the words first, then build the container" approach.

---

## The Fluid Sim: When Curiosity Takes Over

The fluid simulator started differently. No client, no deadline — just "I wonder how this math works" and a weekend experiment.

### The Physics

Navier-Stokes equations describe how fluids move. They're notoriously hard to solve — the Clay Institute has a $1M prize for anyone who can crack certain aspects of them. But for real-time graphics, there's a trick.

Jos Stam (a researcher at Alias|Wavefront, later at Pixar) published "Stable Fluids" in 1999. His insight: instead of moving fluid forward in time (which is numerically unstable and explodes), **trace backward** to ask "where did this parcel come from?" It's unconditionally stable, which means it works for real-time simulation.

### Building Step by Step

I'm building it in discrete steps, each one an interactive HTML page:

1. **Advection** — Fluid "stuff" (particles, velocity) moves along the flow field. Implemented with a vortex + semi-Lagrangian backward tracing. ✅ Done
2. **Diffusion** — Viscosity, the smoothing force ⏳
3. **Pressure** — Making the fluid incompressible (the hard part)
4. **Full 2D solver** — All three terms together
5. **Obstacles** — Flow around objects
6. **Dye + buoyancy** — Smoke, fire effects

Each step adds exactly one concept on top of the last. The result: a real-time, interactive fluid sim you can open in a browser (no server, no build step, just an HTML file).

### The Surprising Thing

Code-wise, the fluid sim is **simpler than the gym site**. The physics is novel, but the implementation is ~300 lines. The gym site is thousands of lines across dozens of components, form handlers, API routes, and config files.

The fluid sim is also **way more fun to show people**. You drag your finger across the screen and the flow follows — it's immediately satisfying. The gym site took weeks and looks like... a gym website. Which is the point, but the payoff curve is different.

### What I Learned

- **Jos Stam's backward trace trick** is the kind of elegant solution that makes you love programming. A very hard problem solved with one clever idea.
- **Interactive demos are an underrated portfolio piece.** A working fluid sim in the browser says more about your abilities than a polished landing page ever will.
- **Math-first programming** forces you to think differently. You can't hack your way through Navier-Stokes. You have to understand it.

---

## The Bigger Picture

These two projects taught me something about how to learn this stuff:

**Production apps teach you discipline.** TypeScript strict mode, error boundaries, responsive design, form validation, deployment pipelines — none of it is glamorous, but all of it matters when real people are using your thing.

**Creative/algorithmic projects teach you insight.** The fluid sim doesn't need to be maintained. It doesn't have users. But it made me a better programmer in a way that 10 more CRUD apps never would.

The optimal path (for me) seems to be: **alternate between them.** Build something useful, then build something interesting. The useful thing pays the bills (or in this case, is a portfolio piece that could). The interesting thing keeps you excited about the craft.

---

## What's Next

For **Athletix**: The site is built and passes QA. It needs real photos of the gym and members (currently placeholders), actual class schedules wired up, and deployment. Then it's a real product.

For the **fluid sim**: Steps 2-6. By the end, I want a full interactive smoke/fire simulator running in the browser with zero dependencies. And maybe a blog post explaining each step properly.

For **me**: Starting this blog. Article one, done. 🎉

---

*Built with curiosity in a home lab. If this was interesting, I'm writing more — next one will be the deep dive on the Navier-Stokes backward trace trick, with working code.*
