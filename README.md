<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="Aziz Abdurahimov. I find gaps and build what should already exist."></picture>

I come from consulting: six years of management and development bank projects, for private companies and international financial institutions. Separately from that, I worked on compliance, AML and corporate governance. I have an MBA in finance and I'm pursuing a master's in applied finance.

I also have a bad habit of noticing gaps and just building something that probably should have existed already. Someone says "why is there no tool for this?", I go and check, and if there really isn't one, I make it. Some of it is for my own pleasure, some is for other people, and some of it turns into a business.

## Built

<a href="https://github.com/abdurahhiimov/chat-marker-en"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/chat-marker-dark.svg"><img src="assets/chat-marker-light.svg" width="31.8%" alt="Chat Marker. Open source."></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/kinpet-dark.svg"><img src="assets/kinpet-light.svg" width="31.8%" alt="KinPet. Private."></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/scribo-dark.svg"><img src="assets/scribo-light.svg" width="31.8%" alt="Scribo. Private."></picture>

**[Chat Marker](https://github.com/abdurahhiimov/chat-marker-en)** (open source, MIT). A highlighter for any web page. What you mark gets filed by topic into a library on your own disk, and you can ask Claude about it. No server, no account.

**KinPet** (private). Estimates a dog's biological age from phone photos and video, and reads emotion from the bark. Team of four, the idea and part of the functions are mine. Top 3 in the entrepreneurship track at the Caltech Longevity Hackathon, 2026.

**Scribo** (private). An AI for engineering. You may get stuck at the same place over and over again: the assignment is there, but you can't picture the part or see where to start. Send it as text or a photo, and Scribo draws a worked example with views, sections and dimensions, which you can open in CAD, take apart and check your own drawing against. We also make step-by-step learning material on how to build a correct drawing, so you can learn to do it yourself. It covers part drawings, 3D solid models, architectural drawings, electrical schematics and descriptive geometry, all to a national drafting standard, the same role ASME Y14.5 plays in the US and ISO in Europe. I designed and built the engine from scratch and I'm its lead engineer. A partner team runs the server and brings in the users.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/scribo-sheets-dark.svg"><img src="assets/scribo-sheets-light.svg" width="100%" alt="Drawings made by Scribo: a two-story house floor plan, a stepped shaft, a threaded fitting, two 3D models and a motor starter schematic."></picture>

<details>
<summary>How Scribo works</summary>

**From probabilistic to deterministic.** The design goal was to keep generation to a minimum. A language model is probabilistic: ask it twice and you can get two different answers, which doesn't work for an engineering drawing. So the model has one job, to turn the assignment into a structured spec. The spec is validated, and from that point everything is deterministic Python: geometry, dimensions, section views and quality checks. The same spec always produces the same drawing.

**Files and guides.** You get the actual CAD files: CDW and M3D for the native drawing and 3D model, plus STEP and DXF if you work in other software. We build the model through an MCP bridge and the CAD program's own API, so the whole feature tree is there, and you can open it and see what was done first and what came after. We also added a step-by-step guide so you can learn how to do the drawing from zero.

</details>

## Building now

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/coach-dark.svg"><img src="assets/coach-light.svg" width="31.8%" alt="Coach and health agent"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/estate-dark.svg"><img src="assets/estate-light.svg" width="31.8%" alt="Estate platform"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/social-dark.svg"><img src="assets/social-light.svg" width="31.8%" alt="Social app"></picture>

**Coach and health agent.** One coach that sees the whole picture. It estimates calories and macros from a photo of your plate, keeps your training log, shows exercise technique, and tracks progress toward your goal. You can add lab results and connect Oura, Whoop, Apple Watch or whatever you wear, through MCP bridges we build ourselves. Then it looks at how you sleep, eat and move, and tells you what to work on next.

**Estate platform.** Selling everything in a house involves three sides: the family that needs it done, the company that runs the sale, and the buyers, from neighbors to auction people to someone hunting for one odd lamp. The platform sits in the middle and makes it simple for all three.

**Social app.** A Telegram mini app that puts strangers at one dinner table. Dating apps turned into a market of faces, so this one matches people by personality, interests, views, and taste in various subjects like music, movies, passions, hobbies, etc. You come for dinner and maybe leave with a friend, a business partner, or a relationship.

--- 

Most of my code is private. If you want to see how something works, [message me on LinkedIn](https://www.linkedin.com/in/azizabdurah) and I'll walk you through it.
