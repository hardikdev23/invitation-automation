# Wedding Invitation Automation with n8n + WhatsApp
## Complete Guide: Automating Personalized Wedding Invitations via WhatsApp

---

## 🎯 Overview

Your friend manually wrote each guest's name on a wedding invitation card and sent it individually on WhatsApp. This guide shows you how to **fully automate** that process using **n8n** — a free, open-source workflow automation tool.

The automated system will:
1. Read a guest list (names + phone numbers) from Google Sheets or Excel
2. Dynamically write each guest's name onto the invitation card image
3. Send the personalized card to each guest via WhatsApp automatically

---

## 🧩 System Architecture

```
Google Sheets (Guest List)
        ↓
    n8n Workflow
        ↓
Image Text Overlay (API / Canvas)
        ↓
WhatsApp Message Sender
        ↓
Each Guest's Phone
```

---

## 📋 What You Need

### Required Tools

| Tool | Purpose | Cost |
|------|---------|------|
| **n8n** (self-hosted) | Workflow automation engine | **Free** |
| **Google Sheets** | Guest name + number list | **Free** |
| **Image Processing** | Add name text to card | Free or Paid (see below) |
| **WhatsApp Sender** | Send message to each guest | Free or Paid (see below) |

### Optional (for advanced use)
- A VPS/server (for hosting n8n 24/7) — ~₹300–₹800/month
- Domain name — ~₹700/year

---

## 📊 Step 1: Prepare Your Guest List (Google Sheets)

Create a Google Sheet with the following columns:

| Column A | Column B | Column C |
|----------|----------|----------|
| Name | Phone Number | Status |
| Ravi Sharma | 919876543210 | Pending |
| Priya Patel | 918765432109 | Pending |

**Important Notes:**
- Phone numbers must include country code (91 for India), no `+` symbol
- Format: `919876543210` (not `+91 9876 543210`)
- "Status" column can be used to track sent/pending

---

## 🖼️ Step 2: Personalized Image Generation (Name on Card)

This is the core technical part. You have **3 approaches**:

---

### Option A: Bannerbear API (Easiest — Recommended)

**What it does:** You upload your base invitation card as a template, define where the "name" text goes, and Bannerbear generates a new image for each guest.

**How it works in n8n:**
1. Add an **HTTP Request node** in n8n
2. Call the Bannerbear API with guest name as dynamic variable
3. Bannerbear returns a URL to the personalized image
4. Send that image URL to WhatsApp

**Pricing:**
- Free tier: **40 images/month** (enough for small weddings)
- Starter Plan: **$49/month** = ~₹4,100/month (1,000 images)
- Pay-as-you-go: ~$0.05 per image after free tier

**Setup:**
```
POST https://api.bannerbear.com/v2/images
{
  "template": "YOUR_TEMPLATE_ID",
  "modifications": [
    {
      "name": "guest_name",
      "text": "{{$json["Name"]}}"
    }
  ]
}
```

---

### Option B: Cloudinary (Most Flexible — Has Free Tier)

**What it does:** Cloudinary can overlay text on images via URL parameters — no separate API call needed.

**Example URL structure:**
```
https://res.cloudinary.com/YOUR_CLOUD/image/upload/
  l_text:Arial_60:Ravi%20Sharma,co_rgb:8B4513,g_north,y_200/
  your_invitation_card.jpg
```

Just change the name in the URL and you get a new personalized image!

**Pricing:**
- **Free tier: 25 credits/month** (roughly 25 transformations/day)
- For a wedding of 200 guests: **Free tier is sufficient**
- Paid plans start at **$89/month** if you exceed limits

**n8n Implementation:**
- Use a **Set node** to build the Cloudinary URL dynamically
- Replace the guest name in the URL using `{{$json["Name"]}}`
- No API calls needed — the URL itself IS the personalized image

---

### Option C: Python Script via n8n (100% Free, Advanced)

If you're comfortable with a bit of setup, you can run a Python script using the Pillow library to draw text on images.

**Requirements:** n8n self-hosted + Python installed on same server

**Sample Python snippet (called by n8n via Execute Command node):**
```python
from PIL import Image, ImageDraw, ImageFont

def add_name_to_card(name, output_path):
    img = Image.open("invitation_base.jpg")
    draw = ImageDraw.Draw(img)
    font = ImageFont.truetype("NotoSans.ttf", 80)
    draw.text((400, 300), f"Dear {name},", font=font, fill=(139, 69, 19))
    img.save(output_path)
```

**Cost: 100% Free**

---

## 📱 Step 3: Send via WhatsApp

You have **2 main options** for WhatsApp sending:

---

### Option A: WAHA (Self-Hosted, Free) — Best for Personal Use

**What it is:** WAHA (WhatsApp HTTP API) is a free, open-source tool that connects your personal WhatsApp number to a local API. You scan a QR code just like WhatsApp Web.

**Cost: Completely Free** (uses your existing WhatsApp number)

**How to set up:**
```bash
# Run using Docker
docker run -d --name waha -p 3000:3000 devlikeapro/waha
```

Then in n8n:
1. Install the community node: `@devlikeapro/n8n-nodes-waha`
2. Go to Settings → Community Nodes → Install
3. Add WAHA credentials (Host: `http://localhost:3000`, API Key: set in docker)
4. Use WAHA Send Message node

**Limitations:**
- Your phone must stay connected to internet
- Not for large-scale bulk sending (risk of WhatsApp ban for very large volumes)
- Best for personal use — a wedding guest list (50–500 people) is typically fine

---

### Option B: Meta WhatsApp Business Cloud API (Official, Per-Message Cost)

**What it is:** The official Meta API for WhatsApp Business. More reliable, no ban risk.

**Setup Steps:**
1. Create a Meta Developer account at developers.facebook.com
2. Create a WhatsApp Business App
3. Get a permanent phone number (or use a temporary test number)
4. Get your `Phone Number ID` and `Access Token`
5. Create a **Message Template** (image + caption) and get it approved by Meta

**Cost (India, per marketing template message):**
- ₹0.75 – ₹1.10 per message
- For 200 guests: ~₹150 – ₹220 total
- For 500 guests: ~₹375 – ₹550 total
- **First 1,000 marketing messages per month are FREE** via Meta's free tier

**n8n Implementation:**
```json
POST https://graph.facebook.com/v19.0/PHONE_NUMBER_ID/messages
{
  "messaging_product": "whatsapp",
  "to": "{{$json["Phone"]}}",
  "type": "image",
  "image": {
    "link": "{{personalized_image_url}}",
    "caption": "Dear {{$json["Name"]}}, You are cordially invited to our wedding! 🎊"
  }
}
```

---

## 🔄 Complete n8n Workflow — Step by Step

Here is the full workflow structure in n8n:

```
[Schedule / Manual Trigger]
         ↓
[Google Sheets - Get All Rows]
         ↓
[IF node: Status = "Pending"?]
    ↓ YES
[Set node: Build personalized image URL]
(Cloudinary URL with guest name embedded)
         ↓
[HTTP Request: Send WhatsApp Message]
(WAHA or Meta API)
         ↓
[Google Sheets: Update Status to "Sent"]
         ↓
[Wait 3 seconds]  ← Important to avoid spam detection
         ↓
[Loop back to next guest]
```

---

## 🛠️ Detailed n8n Node Configuration

### Node 1: Manual Trigger or Schedule
- Use **Manual Trigger** to run when you're ready
- Or use **Schedule** to run at a specific time

### Node 2: Google Sheets Node
- Operation: **Get All Rows**
- Sheet: Your guest list sheet
- Credentials: Google OAuth2

### Node 3: IF Node (Filter unset guests)
- Condition: `{{$json["Status"]}}` equals `Pending`

### Node 4: Set Node (Build Cloudinary URL)
```
Name: image_url
Value: https://res.cloudinary.com/YOUR_CLOUD/image/upload/l_text:Arial_60_bold:{{ encodeURIComponent($json["Name"]) }},co_rgb:8B0000,g_center,y_-50/v1/wedding_invite.jpg
```

### Node 5: HTTP Request (Send via WAHA)
- Method: POST
- URL: `http://localhost:3000/api/sendImage`
- Body (JSON):
```json
{
  "chatId": "{{$json["Phone"]}}@c.us",
  "file": {
    "url": "{{$json["image_url"]}}"
  },
  "caption": "Dear {{$json["Name"]}}, you are warmly invited to our wedding! 🌸💐"
}
```

### Node 6: Wait Node
- Wait **3–5 seconds** between messages (avoids WhatsApp spam flags)

### Node 7: Google Sheets (Update)
- Operation: **Update Row**
- Update Status column to "Sent"

---

## 💰 Cost Breakdown Summary

| Approach | Image Generation | WhatsApp Sending | Monthly Cost |
|----------|-----------------|-----------------|-------------|
| **Fully Free** | Python + Pillow | WAHA (self-hosted) | ₹0 |
| **Easiest** | Cloudinary free tier | WAHA (self-hosted) | ₹0 (up to ~25/day) |
| **Most Reliable** | Cloudinary free | Meta Cloud API | ₹0 (first 1,000 msgs) |
| **Premium** | Bannerbear $49/mo | Meta Cloud API | ~₹4,100+/month |

**For a typical wedding (200–500 guests, one-time):**
- Recommended: **Cloudinary free tier + Meta Cloud API** = ~₹150–₹550 total (or free if under 1,000 msgs)

---

## ✅ Prerequisites Checklist

Before starting, make sure you have:

- [ ] n8n installed (cloud or self-hosted via Docker)
- [ ] Google Sheets with guest list (Name + Phone columns)
- [ ] A base wedding invitation card image (JPG/PNG)
- [ ] Cloudinary account (free) OR Bannerbear account
- [ ] WhatsApp number for sending (personal via WAHA, or business via Meta)
- [ ] If using Meta API: WhatsApp Business Account + approved message template

---

## 🚀 Quick Start (Easiest Route — 100% Free)

1. **Install n8n locally:** `npx n8n` (requires Node.js)
2. **Run WAHA:** `docker run -d -p 3000:3000 devlikeapro/waha`
3. **Scan QR code** at `localhost:3000/dashboard`
4. **Create Google Sheet** with Name + Phone columns
5. **Upload invitation card** to Cloudinary (free account)
6. **Build n8n workflow** following the node steps above
7. **Test with 1 guest first**, then run for all

---

## ⚠️ Important Warnings

1. **WhatsApp Personal Number Risk:** Using WAHA with a personal WhatsApp number for bulk sends has a *small* risk of temporary restriction. For 200–500 guests sent slowly (3-5 sec delay), this risk is minimal.
2. **Meta Template Approval:** If using Meta Business API, your message template must be pre-approved (takes 24–48 hours).
3. **Image size:** Keep the personalized image under 5MB for WhatsApp delivery.
4. **Phone number format:** Always use international format without `+` (e.g., `919876543210`).
5. **Test first:** Always test with your own number before sending to all guests.

---

## 🛠️ Technology Strategy: Custom Tech vs. n8n

Choosing the right technology stack depends entirely on your stage of business. Below is a comparison to help you decide:

### Comparison Matrix

| Aspect | n8n (No-Code/Low-Code Workflow Engine) | Custom Technology (e.g., Next.js + Node.js + Canvas API) |
| :--- | :--- | :--- |
| **Time-to-Market** | **Days.** You can launch an MVP immediately using pre-built nodes. | **Weeks/Months.** Requires building user auth, front-end canvas, database, and queuing systems. |
| **Development Cost** | Very low. Self-hosting is free; n8n Cloud is cheap. | High. Requires software development skills or hiring a developer. |
| **Multi-Tenancy** | Hard to scale. Hard to build a login portal for hundreds of clients to upload their own lists. | Native support. Easy to build individual accounts, client dashboards, and custom permissions. |
| **User Experience (UX)** | Done-For-You (DFY) agency style. Customers send you files; you run workflows manually. | Self-service SaaS. Customers drag-and-drop invites, position text, preview, and click "Send". |
| **Running Cost at Scale** | Moderate to High. n8n requires high CPU/RAM to process thousands of nested loop webhooks. | Low. Optimized Node.js code can run millions of requests on a single basic VPS server. |
| **IP Ownership** | None. Dependent on n8n's FairCode license and updates. | 100% IP ownership. High business valuation if you decide to sell the product. |

### 🚀 Recommended Roadmap: The Phased Approach

We recommend a **three-phase rollout** to minimize risk and maximize time-to-value:

```mermaid
graph TD
    A["Phase 1: Validation (MVP) <br> Done-For-You Agency <br> Tech: n8n (Self-Hosted)"] -->|Get first 10 clients| B["Phase 2: Hybrid SaaS <br> Customer-facing Front-End <br> Tech: Next.js + n8n Webhooks"]
    B -->|Scale to 50+ clients| C["Phase 3: Custom Micro-SaaS <br> Full Self-Service <br> Tech: Next.js + Node.js + BullMQ"]
```

1. **Phase 1: Validation (First 10-15 customers)**
   * **Action**: Run a **Done-for-You (DFY) Service**. Customers send you their guest list (Excel/Sheets) and invitation card design. You host n8n, run the automation behind the scenes, and charge them a flat service fee.
   * **Why**: Validates market demand and uncovers client edge cases (e.g., text alignment issues, emoji failures, phone number formatting errors) without writing any UI/UX code.
2. **Phase 2: Hybrid SaaS (15-50 customers)**
   * **Action**: Build a simple customer-facing dashboard (e.g., using Next.js or Bubble). Let customers upload their guest lists and invitation templates.
   * **Why**: The front-end triggers an **n8n Webhook node** in the background, which does the heavy lifting of image generation and WhatsApp routing. This keeps development costs low while offering a self-service experience.
3. **Phase 3: Scale (50+ customers)**
   * **Action**: Transition to a fully custom-built Micro-SaaS. Write optimized Node.js or Python backend workers (using tools like `BullMQ` for rate-limited WhatsApp sending and `Canvas/Sharp` for image rendering).
   * **Why**: Lower hosting costs, pure white-labeled experience, and native subscription/quota billing.

---

## 📈 Go-To-Market (GTM) & Marketing Strategy

To sell this service beyond your personal connections, focus on high-impact distribution channels where wedding preparation decisions are made:

### 1. B2B Partnerships (The Highest Leverage Channel)
Instead of selling to one couple at a time, sell to partners who already have relationships with hundreds of couples:
* **Wedding Planners & Coordinators**: Offer them a **white-labeled option** or a **commission-based affiliate model (20-30%)**. They can package your service as a premium "Smart Digital RSVP & WhatsApp Invite Upgrade" for their couples.
* **Digital Invitation Designers**: Many independent artists sell digital wedding invite templates on Instagram and Etsy. Partner with them so they can upsell your sending and personalization automation along with their design.
* **Wedding Venues**: Leave physical pamphlets or QR code cards at venues. Venues are one of the very first touchpoints booked by a couple.

### 2. Social Media Marketing (Visual & Viral)
Wedding planning is highly visual and emotional. Showcase the exact pain point you are solving:
* **Short-Form Video (Instagram Reels / TikTok / YouTube Shorts)**:
  * *Hook*: "Writing names on 300 wedding cards manually vs. sending personalized invites in 1 click."
  * *Visual*: Show a side-by-side split screen showing a stressed bride/groom writing names by hand, versus your dashboard sending personalized images with custom text directly onto WhatsApp screens.
  * *Call to Action (CTA)*: Link to a quick landing page where they can try it with 3 sample names for free.
* **Pinterest**: Couples use Pinterest to create wedding boards. Pin beautiful templates showing names overlayed, titled: *"How to Personalize & Auto-Send WhatsApp Wedding Invites"*.

### 3. Online Marketplaces & Listings
List your service where active buyers are searching:
* **Etsy**: List a product/service named *"Personalized WhatsApp Wedding Invitation Auto-Sending Service"*. Provide clear tiers based on guest count.
* **Fiverr / Upwork**: Create gigs targeted at event planners: *"I will automate bulk personalized WhatsApp invites for weddings, corporate events, and parties"*.
* **Local Wedding Directories**: Register as a vendor on local directories (e.g., WedMeGood, WeddingWire, Zola, The Knot) under the "Invites & RSVP Tech" category.

---

## 💰 Monetization & Pricing Models

You can structure your pricing based on the service model:

| Model | Price Range (India / Global) | Description |
| :--- | :--- | :--- |
| **Done-For-You (DFY) Package** | **₹2,500 – ₹5,000** / **$39 – $79** per event | You do everything. They provide a spreadsheet and invitation file; you run the n8n workflows and confirm delivery. |
| **Self-Service SaaS** | **₹999 – ₹1,999** / **$19 – $39** (up to 500 guests) | The client uploads their spreadsheet and invitation template directly into your app dashboard and triggers the process. |
| **Premium Add-on (RSVP Tracker)** | **+₹1,500** / **+$20** | Send a follow-up WhatsApp message 1 week later with a quick reply button ("Attending", "Declined") and auto-update the spreadsheet. |

---

## 📚 Resources & Tools

- n8n official docs: https://docs.n8n.io
- WAHA docs: https://waha.devlike.pro
- Cloudinary text overlay docs: https://cloudinary.com/documentation/image_transformations
- Meta WhatsApp Cloud API: https://developers.facebook.com/docs/whatsapp/cloud-api
- n8n community templates: https://n8n.io/workflows

---

*Generated for: Wedding Invitation Automation using n8n*
*Last updated: May 2026*
