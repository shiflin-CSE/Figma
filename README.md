# Ex09 Event Registration Web Application
## Date:13-12-2026
## name:Shiflin dhishani s
## ref no:26002292

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
'''python
<!-- HOME -->
<section class="screen on" id="home">
  <div class="top"><h2 style="color:var(--p)">🎉 FEST 2026</h2><button class="icon-btn" onclick="go('events')">☰</button></div>
  <div class="hero">
    <h1>Celebrate Your Talent!</h1>
    <p style="font-size:13px;opacity:.9">One Campus. Endless Talents. Unforgettable Memories.</p>
    <button class="btn pink" onclick="go('events')">Explore Events →</button>
  </div>
  <div class="row"><h2>Upcoming Events</h2><a onclick="go('events')">See All →</a></div>
  <div class="grid3" id="homeGrid"></div>
</section>

<!-- EVENTS -->
<section class="screen" id="events">
  <div class="top"><button class="icon-btn" onclick="go('home')">‹</button>Events<button class="icon-btn">🔍</button></div>
  <h1>Our Events</h1>
  <p class="sub" style="margin-bottom:14px">Choose your favourite event and be a part of the fest!</p>
  <div id="eventList"></div>
</section>

<!-- EVENT DETAILS -->
<section class="screen" id="details">
  <div class="top"><button class="icon-btn" onclick="go('events')">‹</button>Event Details<button class="icon-btn">⤴</button></div>
  <div class="thumb banner" id="dBanner"></div>
  <h2 id="dTitle"></h2><p class="sub" id="dTag"></p>
  <div class="chips"><div class="chip" id="dDate"></div><div class="chip">📍 Main Auditorium</div></div>
  <h2 style="font-size:15px">About the Event</h2>
  <p class="sub" id="dAbout" style="color:var(--ink);margin:4px 0 10px"></p>
  <h2 style="font-size:15px">Rules:</h2>
  <div class="rules"><p>Max 6 members per team</p><p>Time limit: 5 mins</p></div>
  <button class="btn" style="margin-top:16px" onclick="go('register')">Register Now →</button>
</section>

<!-- REGISTRATION -->
<section class="screen" id="register">
  <div class="top"><button class="icon-btn" onclick="go('details')">‹</button>Registration<span style="width:30px"></span></div>
  <div class="center"><div class="bigicon">📋</div><h2 style="color:var(--p)">Event Registration</h2><p class="sub" style="margin-bottom:14px">Fill in your details to register</p></div>
  <div class="field" data-f="name">👤<input id="name" placeholder="Full Name"></div>
  <div class="field" data-f="email">✉️<input id="email" type="email" placeholder="Email Address"></div>
  <div class="field" data-f="dept">🏛️<select id="dept"><option value="">Department</option><option>CSE</option><option>IT</option><option>ECE</option><option>EEE</option><option>MECH</option><option>CIVIL</option></select></div>
  <div class="field" data-f="phone">📞<input id="phone" type="tel" placeholder="Phone Number" maxlength="10"></div>
  <div class="field" data-f="year">📅<select id="year"><option value="">Year</option><option>1st Year</option><option>2nd Year</option><option>3rd Year</option><option>4th Year</option></select></div>
  <div class="field" data-f="event">⭐<select id="eventSel"></select></div>
  <label class="sub" style="display:flex;gap:8px;align-items:center;margin:4px 0 14px"><input type="checkbox" id="terms" checked> I agree to the terms &amp; conditions</label>
  <button class="btn" onclick="review()">Continue →</button>
</section>

<!-- REVIEW -->
<section class="screen" id="review">
  <div class="top"><button class="icon-btn" onclick="go('register')">‹</button>Review Details<span style="width:30px"></span></div>
  <div class="rev" id="revBox"></div>
  <p class="center" style="font-size:14px;margin:14px 0">Are you sure you want to confirm your registration?</p>
  <button class="btn" onclick="confirmReg()">Confirm Registration ✓</button>
  <button class="btn ghost" onclick="go('register')">Edit Details</button>
</section>

<!-- SUCCESS -->
<section class="screen center" id="success">
  <div class="bigicon" style="font-size:90px;margin-top:30px">🏆</div>
  <h1 style="font-size:28px">Registration Successful!</h1>
  <p class="sub" style="margin-top:6px">You are now registered for <span id="sEvent"></span>.</p>
  <div class="idbox">Registration ID<b id="sId"></b></div>
  <button class="btn" onclick="go('home')">Go to Home →</button>
</section>

<!-- CONTACT -->
<section class="screen center" id="contact">
  <div class="top"><button class="icon-btn" onclick="go('home')">‹</button>Contact Us<span style="width:30px"></span></div>
  <div class="bigicon">📧</div>
  <h2>Get in Touch</h2><p class="sub" style="margin-bottom:14px">We're here to help!</p>
  <div class="contact">📞 +91 98765 43210</div>
  <div class="contact">✉️ fest@saveetha.edu.in</div>
  <div class="contact">📍 Saveetha Engineering College, Chennai</div>
  <h2 style="font-size:15px;margin-top:14px">Follow Us</h2>
  <div class="social"><span>IG</span><span>YT</span><span>in</span><span>X</span></div>
  <details><summary>FAQs</summary><p style="margin-top:8px">Can I register for more than one event? Yes, register for each event separately.</p></details>
</section>

<!-- BOTTOM NAV -->
<nav id="nav">
  <button data-t="home" onclick="go('home')"><span>🏠</span>Home</button>
  <button data-t="events" onclick="go('events')"><span>📅</span>Events</button>
  <button data-t="tickets" onclick="tickets()"><span>🎟️</span>Tickets</button>
  <button data-t="contact" onclick="go('contact')"><span>👤</span>Profile</button>
</nav>
<div class="toast" id="toast"></div>

</div>
<script src="script.js"></script>
'''

## OUTPUT:
<img width="1600" height="896" alt="screenshot 2026-13-12-2026" src="https://github.com/user-attachments/assets/d2df85eb-c18a-4b05-80e3-65dda1963de0" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
