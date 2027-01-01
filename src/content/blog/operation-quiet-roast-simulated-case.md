---
title: "Operation Quiet Roast: A Simulated Missing-Person Case, Worked Passive-Only"
description: "A fictional missing-person case worked start to finish with passive OSINT only — metadata, dorks, Facebook keyword searches, a Wayback friend-list diff, and an event photo album — and the boundaries that mattered more than the tools."
pubDate: 2026-12-31
tags: ["OSINT", "Mock Case", "Passive OSINT", "Missing Persons", "Tradecraft"]
---

> **Preface: this is a simulated case.** Mara Ellison is not a real person. Her family, her brother, the baristas, the coffee shop, and every post, photo, and timestamp below were invented for training. I worked the case with my AI assistant playing the role of case support — feeding me simulated results while I made the analyst calls. The tradecraft is real. The people are not. One real business surfaced during the exercise because its name matched the fictional username; I have deliberately not named it here, because connecting a real family business to a fictional missing-person case is exactly the kind of trace-back this blog avoids.

## The brief

Family reports an adult female, late 20s, no contact for nine days. Last known photo: standing in front of a brick coffee shop, paper cup in hand, partial sign behind her. One known username: `@quiet.roast.mara`.

Later, the full simulated law-enforcement packet filled in the rest: Mara Ellison, 27, Denver. Barista, between jobs. Solo road trip, checking in with family by text every day or two — then silence. Her last text was that photo, captioned *"found my people lol."* Phone now goes to voicemail.

One rule I set before touching anything: **passive OSINT only.** No messages, no friend requests, no follows, no calls to businesses, no contact with family. In a real tasked case, family contact belongs to law enforcement, not the analyst. Our job is to work public sources and hand LE a clean product.

## First moves: the photo and the photographer

The first thing I noticed in the photo is that **someone took it for her.** She is posed, cup in hand, in front of the shop. That means a second person was physically with her at last-known contact — and identifying that person matters more than identifying the building.

So: metadata first. In the simulation, the original file's EXIF showed an iPhone, a timestamp matching the day she sent it, and no GPS. That confirms *when*, not *where*. A screenshot would have been nearly worthless; the original file is gold. And a reverse image check found no indexed copies — the photo was never posted publicly. Private circulation, phone to phone. That narrows the world to people she actually communicated with.

## The username: dorks, not enumeration

My first instinct was to run the username through Sherlock. Then I stopped and asked the boundary question: Sherlock doesn't engage the subject, but it does actively query hundreds of platforms and leaves logs on their infrastructure. Some teams call that passive; others call it active reconnaissance. Since I had set a passive-only rule, I switched to Google dorks:

- `"quiet.roast.mara"` — exact, dead
- Separator variants: `"quietroastmara"`, `"quiet_roast_mara"`, `"quietroast.mara"` — dead
- Platform-scoped: `site:pinterest.com "quiet roast" mara` — no results
- Concept search: `"quiet roast" mara coffee` — noise, plus one real coffee counter in Utah whose name matched the handle

A dead exact match is not a dead lead, but it is information: the handle is unindexed, private, or platform-locked. The handle itself still told a story — "quiet roast" plus "mara" suggested a first name and a coffee connection, which matched the photo. Two independent clues pointing the same direction is corroboration.

## The trap: matching the shop

That Utah coffee counter was tempting. A real place, matching the handle, one search away. I killed it myself, and it was the best call I made all night:

*What would it matter? We match the coffee shop, but we still do not know who took the photo.*

Matching a building confirms where. It does not identify who was with her. And when we did test it, the architecture failed anyway: public imagery showed an adobe-style building with completely different signage. Mara's photo showed brick. Name-match candidates die on architecture — that is the geolocation loop working as intended. Document the elimination and move on.

## Facebook: keyword searches, not scrolling

In a real case, law enforcement gives you what they already have — including her full name. With that, I searched Facebook for Mara Ellison. Several profiles came back; one fit: Denver, right age range, profile photo with a coffee cup against a brick wall.

"Fits" is not "is." To validate her passively, I opened the profile and used its internal search, typing **coffee** just to test the waters:

- Two years ago: first day pulling shots at a Denver roastery
- Eight months ago: quitting, "figuring out what's next"
- **Twelve days ago:** "Road trip coffee tour starts now. Denver → wherever the good beans are."

Name, city, occupation, between jobs, road-trip timing — five independent matches. That is enough to work her public footprint as the subject's. Note what I did not do: no friend request, no message, no follow. Anything that notifies her account or her friends is active, and active was off the table.

## Family tree and the brother

Next I Googled her family tree — public records, obituaries, people-search indexes. Simulated result: parents in Colorado Springs, an older brother in Denver, a maternal aunt in Flagstaff, Arizona.

Then I searched her Facebook photos for **brother**. Tagged photos confirmed him, and his public comment on her road-trip post gave up the route: *"Flagstaff auntie's couch > your hatchback. Call me when you get there."*

Denver to Flagstaff. A destination, a family anchor, and a corridor. A road-tripper in trouble often heads toward family — and now we knew which family, and where.

## The Wayback friend-list diff

Here is the move I am most proud of: **did she recently add any friends?**

The Wayback Machine archives public profile and friends-list pages. Diffing a snapshot from before the trip against one from during it can surface new connections — possibly the photographer, possibly people she met en route. Fully passive: you are reading an archive, not touching her account.

Simulated snapshots: 412 friends thirty days out, 418 ten days out. Three added names visible — a Denver coworker, a man listing Flagstaff, and a woman with a coffee-shop profile photo.

Caveat, stated plainly in my notes: a twenty-day addition window is not proof she met anyone on the trip. New friend does not equal new acquaintance. But a Flagstaff man, added in the window, when Flagstaff was her destination? That earns a look.

## Caleb, and lining up the timestamps

The Flagstaff man's public profile — viewed only, never followed — showed a barista at a Flagstaff coffee shop, profile photo in front of a brick storefront, cup in hand. One mutual friend with Mara: her aunt. That gives him a legitimate path into her world that requires no roadside meeting at all.

Then I asked for the exact timestamp on Mara's photo and lined it up against his posts:

- **Dec 22, 10:14 AM** — Mara photographed outside a brick coffee shop, texts family *"found my people lol"*
- **Dec 23, morning** — Caleb posts two paper cups on a wooden counter: *"new regulars are my favorite kind"*

Image comparison stacked up: same brick tone and mortar, same awning edge, same cup-sleeve design. Assessment: Mara was very likely at Caleb's shop on Dec 22. What that does not prove: that he took her photo, that she stayed in Flagstaff, or that anything happened to her there. Person of interest — location corroborated, role unknown. The innocent explanations go in the note alongside the suspicion. Always.

## The event that changed the timeline

I asked whether the shop had held any special events around the time Mara was there. It had: a **latte art throwdown on the evening of Dec 22** — hours after her morning photo.

I checked the event comments first. Nothing from Mara. But the next day, a commenter asked: *"who was the girl from Denver?? she nearly took the semifinal."* Caleb replied: *"right?? told y'all new regulars are my favorite kind."*

Then the shop's photo album: a woman matching Mara competing, a group photo with Caleb and the unidentified woman from the new-friends list, and a final shot of Mara walking toward the door with that same woman at about 8:47 PM.

Last-known-alive window: **the evening of Dec 22, ~8:47 PM.** She was alive, social, and surrounded by witnesses. The silence starts after the throwdown, not after the morning text.

Identifying the woman from the friends list and her public profile gave us Simone, a barista at another Flagstaff café, mutual friends with both Caleb and Mara's aunt, posting normally ever since. Last-known companion and key witness — interview priority for LE. Not a suspect. People walk out of events together and go separate ways in parking lots every night.

## Documenting for LE, and wrapping

At each stage I documented the timeline the way I would hand it to law enforcement: sourced, confidence-rated, eliminations included, assessment separated from fact, next steps assigned to the people whose job they actually are — family interview, carrier and bank records, staff interviews, CCTV requests. Analysts do not do those things. Analysts make them possible.

Final product passed along, case wrapped.

## My grade: A−

I asked for a grade and got 92. The deductions were fair: reaching for Sherlock before checking my own passive boundary, running the family tree without naming the question it was supposed to answer, and never working the throwdown attendee list. Every search should answer a named question. That one stung because it is true.

What I did right: sequencing, killing the pretty lead, respecting the LE boundary, and refusing to overclaim Caleb or Simone.

## Lessons

1. **The photographer is a person lead; the building is a place lead.** People first.
2. **Passive is a spectrum.** Dorks and archives at one end, enumeration in the gray zone, contact at the far end. Know where your tasking draws the line before you start.
3. **Name matches are traps.** Test candidates against architecture and evidence, document the elimination, move on.
4. **Keyword-search profiles instead of scrolling.** Coffee, brother, Flagstaff — each word answered a question.
5. **Wayback diffs find new connections** that no search engine will show you.
6. **Event comments and albums are timelines.** Witnesses narrate in public if you read carefully.
7. **Document as you go.** A timeline for LE is a product. A pile of screenshots is not.
8. **State the innocent explanation next to the suspicion.** Every time. That is what separates OSINT work from internet sleuthing.

Mara is fictional. The discipline is not. Nobody owes you, nobody owns you — earn everything, including the conclusion.
