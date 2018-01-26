The scripts below are all bundled with MTurk Suite. These help smooth and fix the user experience on the Worker platform along with adding some additional helpful features.

---

1. [Auto Accept Checker](#auto-accept-checker)
2. [Block List On MTurk](#block-list-on-mturk)
3. [Confirm Return HIT](#confirm-return-hit)
4. [HIT Exporter](#hit-exporter)
5. [HIT Tracker](#hit-tracker)
6. [HIT Details Enhancer](#hit-details-enhancer)
7. [Pagination Last Page](#pagination-last-page)
8. [Queue Info Enhancer](#queue-info-enhancer)
9. [Rate Limit Reloader](#rate-limit-reloader)
10. [Remember Filter](#remember-filter)
11. [Requester Reviews](#requester-reviews)
12. [Workspace Expander](#workspace-expander)

# Auto Accept Checker
Keeps the auto accept next hit checkbox always checked.
- Can be enabled/disabled in the options

![Auto Accept Next Checked](https://i.imgur.com/XWHCPBR.png)

---

# Block List On MTurk
Uses the HIT Finder Include list to hide HITs on the MTurk Worker site.
- Can be enabled/disabled in the options

![Block List On MTurk](https://i.gyazo.com/eedd439acb923fc830fcc51c95f3bd07.gif) 

---

# Confirm Return HIT
Prevent accidental returns by adding a prompt when returning a HIT from your queue or HIT page.
- Can be enabled/disabled in the options

![Return HIT Warning](https://i.imgur.com/lXZQWBO.png)

 ---

# HIT Exporter
Allows you to export HITs as formatted text with short (soon), plain, bbcode, markdown styling and direct export to TurkerHub.com or MTurkCrowd.com if logged into those forums.
- Can be enabled/disabled in the options
- Appears on search pages and the queue
- Popup with all export options if all is selected in the options
- Directly exports HIT to the format of choice when a specific on is selected in the options

![Export Buttons](https://i.gyazo.com/2ef9ea3d5cbf37f11be87b914ae71314.png)
![Export Popup](https://i.gyazo.com/9faf86c2d46d16fbb787173687052f14.png)
 
**Formats**
- Short: A single line export with shortened URLs
- Plain: No special formatting
- BBCode: Uses BBCode formatting, useful for bulletin board forums
- Markdown: Uses markdown formatting, useful for sharing on discourse forums and reddit
- Turker Hub: Directly export to TurkerHub.com if logged in to the forum
- MTurk Crowd: Direct export to MTurkCrowd.com if logged in to the forum

---

# HIT Details Enhancer
Changes the HIT Details link text to the requester name, changes the requester name inside the popup to a link that searches for their HITs and adds the remaining HIT count to the details bar.
- Can be enabled/disabled in the options

![HIT Details Bar](https://i.imgur.com/Ce3xGX1.png)

---

# Pagination Last Page
Adds a link to the last page for all pagination.
- Can be enabled/disabled in the options

![Pagination Last Page](https://i.gyazo.com/dabbe01a45581f9b38843cf24afd611a.png)

---

# Queue Info Enhancer
Shows you how many HITs you have in your queue along with how much they are worth.
- Can be enabled/disabled in the options

![Queue Title Text](https://i.gyazo.com/454b0fb82772de6da1076b5e4f79fc56.png)

---

# Rate Limit Reloader
Automatically reloads the page if you exceeded the allowable page request rate.
- Can be enabled/disabled in the options

---

# Remember Filter
Remembers what filter you chose so you don't have to reset it each time you want to search for HITs.
- Can be enabled/disabled in the options

---
 
# Requester Reviews
Displays requester reviews next to requester names so workers can easily see their ratings.
- Can be enabled/disabled in the options
- Can show ratings from TurkerView, Turkopticon and Turkopticon 2
- Can choose to use all three sites, any combination of the two or one by itself
- Appears on search pages, status detail pages and the queue
- Color scale based on the requester review average pay rating
     - **`Success (green)`** — ~$10.00 + per hour `average rating` `> (greater than)` `3.75/5.00` 
     - **`Warning (yellow)`** — ~$6.00 - $9.99 per hour `average rating` `> (greater than)` `2.00/5.00` 
     - **`Danger (red)`** — ~$0.00 - $5.99 per hour`average rating` `< (less than)` `2.00/5.00` 

![Color Scale](https://i.gyazo.com/cebcbdf7ef4732491af5ffaf93120fed.png)
![Color Scale](https://i.gyazo.com/bcba1e5de572917b40c7323a294daa62.png)

---

# Workspace Expander
Expands accepted HITs to fill the browser viewport, scrolls to the HIT and focuses it.
- Can be enabled/disabled in the options