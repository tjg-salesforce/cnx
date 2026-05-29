# Badger Equipment — Marketing Cloud Next Demo Script

> **Purpose:** "Art of the possible" demo — quick, to the point, highlights Marketing Cloud Next differentiators. Builds on existing Badger demo but is more comprehensive and fully built out.

---

## Personas

| Name   | Role                               | Notes                                      |
| ------ | ---------------------------------- | ------------------------------------------ |
| Lauren | Badger Marketing Manager           | Oversees multiple divisions incl. Equipment |
| Bob    | Existing Badger customer (Chicago) | Update profile picture before demo          |

---

## Background / Setup Narrative

Badger's product team recently developed an exciting new product: the **OBD2 Diagnostics Sensor**. This is a great cross-selling opportunity — it can drive additional product sales to existing customers, and it's also a big deal for Badger's **service division**, with real potential to generate incremental service appointments.

The product team has done their part. Now it's Lauren's job — as the marketer — to take what they've built and translate it into a marketing campaign that drives awareness and demand for this new product.

Here's the challenge: **all Lauren has been given is a spec sheet** from the product team. It describes what the product is and what it does. She now has to turn that into something meaningful and compelling for her customers.

---

## Scene 1 — Lauren: AI-Powered Campaign Creation

### Step 0 — Set the Scene with the Spec Sheet

**Talk Track:**
Badger's product team just launched a new product — the OBD2 Diagnostics Sensor. It's a great cross-sell opportunity for existing customers and a big driver of incremental service appointments.

The product team has done their part. Now it falls to Lauren, the marketer, to turn a product spec sheet into a full marketing campaign that drives awareness and demand.

Here's the challenge: all she's been handed is a single file. That's where we start.

**Click Path:**
1. Open the [spec sheet file](https://amcr0la.lightning.force.com/lightning/r/ContentDocument/069KX000004tpGIYAY/view) *(favorite this record for easy access later)*

**Value Prop:**
Sets the real-world stakes: marketer starts with nothing but a spec sheet and needs to move fast.

---

### Step 1 — Upload the Spec Sheet & Prompt the Agent

**Talk Track:**
Lauren opens Salesforce and uploads the product spec sheet directly into the platform. She doesn't need to write copy or build anything manually — she just tells the agent what she wants.

Her prompt covers three things: the campaign goal, the target audience, and the division she's running this for. That's it. She hits submit and lets the agent go to work.

**Prompt to use:**
- **Campaign goal:** Drive awareness and demand for the new OBD2 Diagnostics Sensor
- **Ideal audience:**
  - Customers who have spent at least **$5,000 in the last year**, OR
  - Customers who have **recently completed a service appointment**, OR
  - Customers who have purchased **agricultural or heavy machinery products**
- **Division:** Badger Equipment

**Click Path:**
1. Open the Agentforce side panel
2. Paste your prompt (see above)
3. Submit

**Value Prop:**
A marketer with zero copy-writing time can kick off a full campaign from a single file and a plain-language prompt.

---

### Step 2a — Review the Segment

**Talk Track:**
Fast-forward past the agent processing — let's jump into the campaign record it created.

First thing Lauren does is check the segment. Any data we've ingested into the platform can be used for rich audience building, and here the AI used natural language to build this segment directly from what Lauren described in her prompt.

Customers who spent $5K+ in the last two years, or purchased from agricultural or heavy machinery categories, or recently had a service experience. That's exactly what she asked for. She validates it and moves on.

**Click Path:**
1. Open the [campaign record](https://amcr0la.lightning.force.com/lightning/r/Campaign/701KX0000008xg8YAA/view) *(favorite for easy access)*
2. Click into the Segment
3. Review criteria, confirm match
4. Return to the [campaign record](https://amcr0la.lightning.force.com/lightning/r/Campaign/701KX0000008xg8YAA/view) *(using your favorites dropdown)*

**Value Prop:**
No query builder. No SQL. Lauren described her audience in plain language and the platform built it — using any data in the system.

---

### Step 2b — Review the Emails

**Talk Track:**
Now Lauren reviews the emails. Remember — when she started, all she had was a spec sheet. The agent translated that file into three on-brand marketing emails.

She didn't write a single word of copy. She reviews the content, makes any tweaks she needs, and approves.

From one file and one prompt: a segmented audience and three ready-to-send emails.

**Click Path:**
1. Scroll to Emails section → click the **chevron (›)** on the email row → click **Edit**
2. Review subject line, body, and CTA
3. Click **back button** (top left) → click **Leave** to return

**Value Prop:**
Spec sheet → 3 on-brand emails in minutes. No copywriter, no briefing doc, no back-and-forth with the product team.

---

## Scene 2 — Bob: Two-Way SMS Engagement

### Context

Bob is an existing Badger customer based in Chicago. He's also a member of the segment Lauren just defined — he fits the profile of someone who would be a great fit for the new OBD2 sensor.

---

### Step 1 — Bob Receives the Email

**Talk Track:**
Now let's shift to Bob — an existing Badger customer in Chicago. He's a member of the segment Lauren just defined. He gets the email, reads through it, and notices a prompt to text a number for more info on Badger products. He's on the go, so he decides to give it a try.

**Click Path:**
1. Switch to Bob persona / inbox view
2. Show the product launch email in Bob's inbox
3. Highlight the SMS CTA / number in the email

**Value Prop:**
The email Lauren built reaches exactly the right customer — Bob is in the segment because he fits all the criteria.

---

### Step 2 — Bob Starts the SMS Conversation

**Talk Track:**
Bob texts the number. A moment later the agent responds with a menu of options — product info, troubleshooting, warranty, booking a meeting, upcoming events.

This is where it gets interesting. This conversation can go in a lot of different directions depending on what the customer — or your audience — cares about most.

**Click Path:**
1. Open SMS window
2. Bob texts the number from the email
3. Agent responds with menu of options

**Value Prop:**
Two-way SMS — customers can initiate a real conversation on their own terms, from any device, without downloading an app.

---

### Step 3 — Bob Explores the Conversation

> **Note for demo flexibility:** You can take this agent conversation in many directions depending on your audience. Talking to a service-focused team? Ask about service. Talking to a product team? Go deeper on product info. Adjust the flow to match the room.

**Talk Track:**
Bob's interested in the OBD2 sensor, but he's very hands-on — he wants to try it before he talks to sales. So he asks about upcoming events in Chicago.

- "Does Badger have any upcoming events in Chicago?" → Agent returns a list. There's one in May, but Bob can't make it.
- "Do you have anything in August?" → Agent surfaces an August Chicago event.
- "Will the OBD2 Diagnostics product be featured?" → Agent confirms it will.

**Click Path:**
1. Type: *"Does Badger have any upcoming events in Chicago?"*
2. Wait for agent response
3. Type: *"Do you have anything in August?"*
4. Wait for agent response
5. Type: *"Will the OBD2 Diagnostics product be featured?"*
6. Wait for confirmation

**Value Prop:**
The agent responds dynamically to whatever the customer asks — pulling from event data, product data, and marketing context in real time. No scripted bot, no keyword matching.

---

### Step 4 — Bob Registers

**Talk Track:**
Bob's sold. He wants to register.

"I would like to register."

The agent sends him a personalized registration link. He clicks through to the event landing page, fills out his information, and registers.

**Click Path:**
1. Type: *"I would like to register."*
2. Agent sends registration link
3. Click link → event landing page
4. Fill out registration form
5. Submit → show confirmation

**Value Prop:**
From an email to a registration in a single SMS thread — no app, no login, no friction. The customer went from awareness to action in minutes.

---

### Step 5 — Back in Salesforce: Close the Loop

**Talk Track:**
Now flip back to Salesforce. Everything Bob just did is captured — his SMS conversation, his registration, all of it tied back to the campaign record.

Marketing has full visibility from first touch to registered attendee. Nothing falls through the cracks.

**Click Path:**
1. Navigate to Campaign record (August event)
2. Open Campaign Members — show Bob's registration
3. Show campaign analytics view *(in progress)*

**Value Prop:**
Every customer interaction — email open, SMS conversation, event registration — is captured and attributed in Salesforce. Complete funnel visibility in one place.

---

## Key Differentiators to Reinforce

| # | Differentiator | What to Show |
|---|---------------|-------------|
| 1 | **AI campaign generation from a file** | Spec sheet → segment + 3 emails from a single prompt |
| 2 | **Natural language audience segmentation** | No query builder — Lauren described the audience and the platform built it |
| 3 | **Two-way conversational SMS** | Dynamic, personalized, agent-driven nurture at scale |
| 4 | **End-to-end data capture in Salesforce** | SMS conversation → event registration → Campaign Member record |

---

## Demo Notes / To-Dos

- [ ] Update Bob's profile picture
- [ ] Build out campaign analytics view for the August event
- [ ] Confirm which demo data is visible in Campaign Members before presenting
- [ ] Decide on AE talking points — the SE angle is clear, but the commercial framing for AEs needs a bit more thought
