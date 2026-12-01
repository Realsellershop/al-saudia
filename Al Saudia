<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Al Saudia Travel & Umrah Services | Flights, Visa & Insurance</title>
  <meta name="description" content="Al Saudia Travel & Umrah Services led by CEO Sajjad Ali. Trusted Umrah packages, worldwide flights, visa services and travel insurance." />
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #f8fafc; color: #0f172a; }
    .navy-text { color: #161d56; }
    .navy-bg { background-color: #161d56; }
    .rose-glow { box-shadow: 0 12px 35px -8px rgba(225, 29, 72, 0.16); }
    .gold-gradient { background: linear-gradient(135deg, #d97706 0%, #f59e0b 100%); }
  </style>
</head>
<body class="antialiased selection:bg-rose-600 selection:text-white">

  <!-- Top Certification & Quick Contact Bar -->
  <div class="bg-[#161d56] text-white text-xs py-2.5 px-4 border-b border-white/10">
    <div class="max-w-7xl mx-auto flex flex-wrap justify-between items-center gap-2">
      <div class="flex items-center gap-2 font-semibold tracking-wide">
        <span class="bg-amber-500/20 text-amber-300 border border-amber-400/30 px-2 py-0.5 rounded text-[11px]">IATA • PIA • PSA • MOFA CERTIFIED</span>
        <span class="hidden sm:inline text-slate-300">| Trusted Umrah & Worldwide Travel Partner</span>
      </div>
      <div class="flex items-center gap-4">
        <a href="tel:+923000000000" class="hover:text-amber-300 transition flex items-center gap-1">📞 +92 300 0000000</a>
        <button onclick="openB2B()" class="bg-white/10 hover:bg-white/20 px-3 py-1 rounded-full font-semibold transition">B2B Agent Login</button>
      </div>
    </div>
  </div>

  <!-- Navbar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
      <a href="#" class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-xl navy-bg flex items-center justify-center text-amber-400 font-extrabold text-xl shadow-md">AS</div>
        <div>
          <div class="font-extrabold text-lg sm:text-xl tracking-tight navy-text leading-none">AL SAUDIA</div>
          <div class="text-[11px] font-bold tracking-widest text-rose-600 uppercase mt-0.5">Travel & Umrah Services</div>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700">
        <a href="#flights" class="hover:text-rose-600 transition">Flights</a>
        <a href="#umrah" class="hover:text-rose-600 transition">Umrah Packages</a>
        <a href="#visas" class="hover:text-rose-600 transition">Visa & Insurance</a>
        <a href="#founder" class="hover:text-rose-600 transition">CEO Profile</a>
      </nav>

      <div class="flex items-center gap-2.5">
        <a href="https://wa.me/923000000000?text=Assalam-o-Alaikum%20Al%20Saudia%20Travel,%20mujhe%20booking%20ki%20maloomat%20chahiye." target="_blank"
           class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-full shadow-sm transition flex items-center gap-1.5">
          <span>WhatsApp</span>
        </a>
        <a href="#umrah" class="navy-bg hover:opacity-95 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-full shadow-sm transition">
          Book Now →
        </a>
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative overflow-hidden bg-gradient-to-b from-[#161d56] via-[#1e276b] to-slate-50 pt-14 pb-24 px-4">
    <div class="max-w-7xl mx-auto text-center text-white" data-aos="fade-up">
      <span class="inline-block bg-white/10 border border-white/20 text-amber-300 text-xs font-bold uppercase tracking-widest px-4 py-1.5 rounded-full mb-5">
        Your Sacred Journey Begins Here
      </span>
      <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight max-w-4xl mx-auto leading-tight">
        Where Dreams Take Flight with <span class="text-amber-400">Al Saudia Travel</span>
      </h1>
      <p class="mt-4 text-slate-200 max-w-2xl mx-auto text-sm sm:text-base leading-relaxed">
        VIP & Economy Umrah packages, worldwide flight tickets, international visas, and travel insurance backed by trusted excellence.
      </p>
    </div>

    <!-- Flight Search Box -->
    <div id="flights" class="max-w-5xl mx-auto mt-10 bg-white rounded-3xl p-5 sm:p-8 border border-slate-200/80 rose-glow" data-aos="fade-up" data-aos-delay="100">
      <div class="flex flex-wrap gap-2 mb-6">
        <button onclick="setTripType(this)" class="trip-btn px-4 py-2 rounded-full text-xs sm:text-sm font-bold border-2 border-rose-600 text-rose-600 bg-rose-50">One Way</button>
        <button onclick="setTripType(this)" class="trip-btn px-4 py-2 rounded-full text-xs sm:text-sm font-bold border border-slate-200 text-slate-600 hover:border-slate-300">Round Trip</button>
        <button onclick="setTripType(this)" class="trip-btn px-4 py-2 rounded-full text-xs sm:text-sm font-bold border border-slate-200 text-slate-600 hover:border-slate-300">Multi City</button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-end">
        <div class="md:col-span-3">
          <label class="block text-xs font-bold navy-text mb-1.5">From</label>
          <select id="fromCity" class="w-full rounded-xl border border-slate-200 px-3.5 py-3 text-sm font-semibold focus:outline-none focus:border-rose-600">
            <option value="ISB - Islamabad">ISB - Islamabad</option>
            <option value="PEW - Peshawar">PEW - Peshawar</option>
            <option value="LHE - Lahore">LHE - Lahore</option>
            <option value="KHI - Karachi">KHI - Karachi</option>
          </select>
        </div>

        <div class="md:col-span-1 flex justify-center">
          <button onclick="swapCities()" title="Swap Cities" class="w-10 h-10 rounded-full border border-slate-200 hover:bg-slate-100 flex items-center justify-center text-slate-600 font-bold transition">⇄</button>
        </div>

        <div class="md:col-span-3">
          <label class="block text-xs font-bold navy-text mb-1.5">To</label>
          <select id="toCity" class="w-full rounded-xl border border-slate-200 px-3.5 py-3 text-sm font-semibold focus:outline-none focus:border-rose-600">
            <option value="JED - Jeddah">JED - Jeddah</option>
            <option value="MED - Madinah">MED - Madinah</option>
            <option value="RUH - Riyadh">RUH - Riyadh</option>
            <option value="DXB - Dubai">DXB - Dubai</option>
          </select>
        </div>

        <div class="md:col-span-2">
          <label class="block text-xs font-bold navy-text mb-1.5">Depart Date</label>
          <input type="date" id="departDate" class="w-full rounded-xl border border-slate-200 px-3 py-2.5 text-sm font-semibold focus:outline-none focus:border-rose-600" />
        </div>

        <div class="md:col-span-3">
          <label class="block text-xs font-bold navy-text mb-1.5">Passengers</label>
          <select id="paxClass" class="w-full rounded-xl border border-slate-200 px-3.5 py-3 text-sm font-semibold focus:outline-none focus:border-rose-600">
            <option value="1 Traveller, Economy">1 Traveller, Economy</option>
            <option value="2 Travellers, Economy">2 Travellers, Economy</option>
            <option value="Family (4), Economy">Family (4), Economy</option>
            <option value="1 Traveller, Business">1 Traveller, Business</option>
          </select>
        </div>
      </div>

      <button onclick="searchFlights()" class="mt-6 w-full navy-bg hover:bg-[#1e276b] text-white font-bold py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2">
        <span>🔍 Search Live Fares & Lock Ticket</span>
      </button>
    </div>
  </section>

  <!-- Partner Airlines -->
  <section class="max-w-7xl mx-auto px-4 py-10" data-aos="fade-up">
    <div class="text-center mb-6">
      <span class="text-xs font-extrabold uppercase tracking-widest text-rose-600">Featured & Partner Airlines</span>
      <h2 class="text-2xl font-extrabold navy-text mt-1">Direct Airline Contracts</h2>
    </div>
    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-4 text-center">
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm hover:border-rose-300 transition">
        <div class="font-extrabold navy-text">Saudia</div>
        <div class="text-xs text-slate-500 mt-1">Jeddah • Riyadh</div>
      </div>
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm hover:border-rose-300 transition">
        <div class="font-extrabold navy-text">Riyadh Air</div>
        <div class="text-xs text-slate-500 mt-1">Riyadh • KSA</div>
      </div>
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm hover:border-rose-300 transition">
        <div class="font-extrabold navy-text">flynas</div>
        <div class="text-xs text-slate-500 mt-1">Low-cost • KSA</div>
      </div>
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm hover:border-rose-300 transition">
        <div class="font-extrabold navy-text">Emirates</div>
        <div class="text-xs text-slate-500 mt-1">Dubai • Worldwide</div>
      </div>
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm hover:border-rose-300 transition">
        <div class="font-extrabold navy-text">Air Arabia</div>
        <div class="text-xs text-slate-500 mt-1">Sharjah • UAE</div>
      </div>
      <div class="bg-white p-4 rounded-2xl border border-slate-200/80 shadow-sm hover:border-rose-300 transition">
        <div class="font-extrabold navy-text">PIA</div>
        <div class="text-xs text-slate-500 mt-1">Direct Pakistan-KSA</div>
      </div>
    </div>
  </section>

  <!-- Umrah Hotels & Custom Package Calculator -->
  <section id="umrah" class="max-w-7xl mx-auto px-4 py-12">
    <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 gap-4" data-aos="fade-up">
      <div>
        <span class="text-xs font-extrabold uppercase tracking-widest text-rose-600">Umrah & Hajj Hotels</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold navy-text mt-1">Makkah & Madinah Featured Stays</h2>
      </div>
      <span class="text-xs font-bold bg-rose-50 text-rose-600 border border-rose-200 px-3 py-1.5 rounded-full self-start">Walking Distance to Haram</span>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5 mb-12" data-aos="fade-up" data-aos-delay="100">
      <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
        <div class="text-amber-500 text-sm">★★★★★</div>
        <h3 class="font-extrabold navy-text text-lg mt-1">Swissôtel Makkah</h3>
        <p class="text-xs text-rose-600 font-semibold mt-1">📍 Haram • 150 m</p>
        <p class="text-xs text-slate-500 mt-2">Direct Haram view, buffet breakfast & 24/7 Haram shuttle.</p>
      </div>
      <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
        <div class="text-amber-500 text-sm">★★★★★</div>
        <h3 class="font-extrabold navy-text text-lg mt-1">Jabal Omar Hyatt</h3>
        <p class="text-xs text-rose-600 font-semibold mt-1">📍 Jabal Omar • 350 m</p>
        <p class="text-xs text-slate-500 mt-2">Luxury family suites near King Fahd Gate.</p>
      </div>
      <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
        <div class="text-amber-500 text-sm">★★★★★</div>
        <h3 class="font-extrabold navy-text text-lg mt-1">Anwar Al Madinah</h3>
        <p class="text-xs text-rose-600 font-semibold mt-1">📍 Masjid Nabawi • 150 m</p>
        <p class="text-xs text-slate-500 mt-2">Steps away from Ladies & Gents prayer gates.</p>
      </div>
      <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
        <div class="text-amber-500 text-sm">★★★★</div>
        <h3 class="font-extrabold navy-text text-lg mt-1">Madinah Central Hotel</h3>
        <p class="text-xs text-rose-600 font-semibold mt-1">📍 Central Area • 220 m</p>
        <p class="text-xs text-slate-500 mt-2">Best economy-plus comfort for families & groups.</p>
      </div>
    </div>

    <!-- Interactive Umrah Quotation Generator -->
    <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 rose-glow" data-aos="fade-up">
      <h3 class="text-xl sm:text-2xl font-extrabold navy-text">Instant Umrah Package Quotation</h3>
      <p class="text-sm text-slate-500 mt-1">Apni marzi ke din aur hotel category select karein aur direct WhatsApp par quotation paayein.</p>

      <div class="grid grid-cols-1 sm:grid-cols-4 gap-4 mt-6">
        <div>
          <label class="block text-xs font-bold navy-text mb-1">Duration</label>
          <select id="umrahDays" class="w-full rounded-xl border border-slate-200 px-3.5 py-3 text-sm font-semibold">
            <option value="14 Days">14 Days Package</option>
            <option value="21 Days">21 Days Package</option>
            <option value="28 Days">28 Days Package</option>
            <option value="7 Days VIP">7 Days Executive VIP</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold navy-text mb-1">Hotel Category</label>
          <select id="umrahHotel" class="w-full rounded-xl border border-slate-200 px-3.5 py-3 text-sm font-semibold">
            <option value="Economy (Shuttle)">Economy (Shuttle)</option>
            <option value="3-Star Walking">3-Star Walking Distance</option>
            <option value="4-Star Near Haram">4-Star Near Haram</option>
            <option value="5-Star Haram View">5-Star Haram View</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold navy-text mb-1">Transport</label>
          <select id="umrahTransport" class="w-full rounded-xl border border-slate-200 px-3.5 py-3 text-sm font-semibold">
            <option value="Luxury AC Bus">Luxury AC Bus</option>
            <option value="Private GMC / Camry">Private GMC / Camry</option>
          </select>
        </div>
        <div class="flex items-end">
          <button onclick="sendUmrahQuote()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-xl shadow transition">
            Get WhatsApp Quote
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- Visa & Travel Insurance -->
  <section id="visas" class="max-w-7xl mx-auto px-4 py-12" data-aos="fade-up">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <div class="bg-white p-7 rounded-3xl border border-slate-200 shadow-sm">
        <span class="text-xs font-extrabold uppercase tracking-widest text-rose-600">Fast Processing</span>
        <h3 class="text-2xl font-extrabold navy-text mt-1">Worldwide Visa Services</h3>
        <p class="text-sm text-slate-600 mt-2">Saudi Umrah Visa, UAE, Indonesia, Sri Lanka, Malaysia, UK & Schengen file preparation.</p>
        <a href="https://wa.me/923000000000?text=Assalam-o-Alaikum,%20mujhe%20Visa%20Rates%20chahiye." target="_blank"
           class="inline-block mt-5 navy-bg text-white text-sm font-bold px-5 py-2.5 rounded-xl hover:opacity-90 transition">
          Get Visa Rates →
        </a>
      </div>

      <div class="bg-white p-7 rounded-3xl border border-slate-200 shadow-sm">
        <span class="text-xs font-extrabold uppercase tracking-widest text-rose-600">Embassy Approved</span>
        <h3 class="text-2xl font-extrabold navy-text mt-1">Travel Insurance</h3>
        <p class="text-sm text-slate-600 mt-2">Instant COVID & medical coverage policies for Schengen, Saudi Arabia, UAE, and worldwide travel.</p>
        <a href="https://wa.me/923000000000?text=Assalam-o-Alaikum,%20mujhe%20Travel%20Insurance%20rates%20chahiye." target="_blank"
           class="inline-block mt-5 navy-bg text-white text-sm font-bold px-5 py-2.5 rounded-xl hover:opacity-90 transition">
          Get Insurance Rates →
        </a>
      </div>
    </div>
  </section>

  <!-- Why Choose Us -->
  <section class="max-w-7xl mx-auto px-4 py-10" data-aos="fade-up">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center">
      <div class="bg-white p-7 rounded-3xl border border-slate-200 rose-glow">
        <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mx-auto font-extrabold text-xl">%</div>
        <h4 class="font-extrabold navy-text text-lg mt-4">Best Rates</h4>
        <p class="text-sm text-slate-500 mt-1">Direct contracts with hotels and airlines</p>
      </div>
      <div class="bg-white p-7 rounded-3xl border border-slate-200 rose-glow">
        <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mx-auto font-extrabold text-xl">24/7</div>
        <h4 class="font-extrabold navy-text text-lg mt-4">24/7 Support</h4>
        <p class="text-sm text-slate-500 mt-1">Personalized assistance any time of day</p>
      </div>
      <div class="bg-white p-7 rounded-3xl border border-slate-200 rose-glow">
        <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mx-auto font-extrabold text-xl">★</div>
        <h4 class="font-extrabold navy-text text-lg mt-4">5,000+ Happy Clients</h4>
        <p class="text-sm text-slate-500 mt-1">Trusted by thousands of satisfied pilgrims</p>
      </div>
    </div>
  </section>

  <!-- About the Founder & CEO: Sajjad Ali -->
  <section id="founder" class="max-w-7xl mx-auto px-4 py-14" data-aos="fade-up">
    <div class="bg-white rounded-3xl p-6 sm:p-10 border border-slate-200 shadow-sm grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
      <div class="lg:col-span-4">
        <div class="relative rounded-2xl overflow-hidden bg-slate-100 border border-slate-200 aspect-[4/5]">
          <!-- Folder mein 'ceo.jpg' naam se apni photo rakhein -->
          <img id="ceoPhoto" src="ceo.jpg"
               onerror="this.src='https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=800&q=80'"
               alt="Sajjad Ali - Founder & CEO Al Saudia Travel"
               class="w-full h-full object-cover" />
          <span class="absolute bottom-3 left-3 bg-white/95 backdrop-blur px-3.5 py-1.5 rounded-full text-xs font-extrabold navy-text shadow">
            👑 Founder & CEO
          </span>
        </div>
      </div>

      <div class="lg:col-span-8">
        <span class="text-xs font-extrabold uppercase tracking-widest text-rose-600">About The Founder</span>
        <h2 class="text-3xl sm:text-4xl font-extrabold navy-text mt-1">Sajjad Ali</h2>
        <p class="text-sm font-bold text-amber-600 mt-1">Founder & Chief Executive Officer — Al Saudia Travel & Umrah Services</p>

        <p class="text-slate-600 text-sm sm:text-base leading-relaxed mt-5">
          Mr. <strong>Sajjad Ali</strong> is the visionary Founder and Chief Executive Officer of <strong>Al Saudia Travel & Umrah Services</strong> — a name built on trust, transparency, and excellence in Pakistan’s travel and aviation sector.
        </p>
        <p class="text-slate-600 text-sm sm:text-base leading-relaxed mt-3">
          Under his leadership, Al Saudia Travel has proudly served thousands of pilgrims and international travelers with honest pricing, prime Haram-view hotel arrangements, fast visa processing, and dedicated 24/7 customer support.
        </p>

        <div class="flex flex-wrap gap-3 mt-7">
          <a href="tel:+923000000000" class="navy-bg text-white text-sm font-bold px-5 py-3 rounded-xl hover:opacity-95 transition">📞 Call CEO Office</a>
          <a href="https://wa.me/923000000000" target="_blank" class="bg-emerald-600 text-white text-sm font-bold px-5 py-3 rounded-xl hover:bg-emerald-700 transition">💬 WhatsApp Chat</a>
          <button onclick="openB2B()" class="border border-slate-300 navy-text text-sm font-bold px-5 py-3 rounded-xl hover:bg-slate-50 transition">B2B Portal</button>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA Banner & Footer -->
  <footer class="navy-bg text-white pt-14 pb-8 px-4 mt-10">
    <div class="max-w-7xl mx-auto">
      <div class="bg-white/10 border border-white/15 rounded-3xl p-8 text-center mb-12">
        <h3 class="text-2xl sm:text-3xl font-extrabold">Ready to Begin Your Sacred Journey?</h3>
        <p class="text-slate-200 text-sm mt-2">Get a personalized Umrah or flight quote within 30 minutes.</p>
        <div class="flex justify-center gap-3 mt-6">
          <a href="https://wa.me/923000000000" target="_blank" class="bg-emerald-500 hover:bg-emerald-600 text-white font-bold px-6 py-3 rounded-full text-sm transition">WhatsApp Now</a>
          <a href="tel:+923000000000" class="bg-white navy-text font-bold px-6 py-3 rounded-full text-sm hover:bg-slate-100 transition">Call Now</a>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-white/15 text-sm">
        <div>
          <div class="font-extrabold text-xl text-amber-400">AL SAUDIA TRAVEL</div>
          <p class="text-slate-300 mt-2 leading-relaxed">Pakistan’s trusted travel partner for Umrah packages, worldwide flights, travel insurance, and visa services.</p>
        </div>
        <div>
          <div class="font-bold text-white mb-2">Services</div>
          <ul class="space-y-1.5 text-slate-300">
            <li><a href="#umrah" class="hover:text-amber-300">Umrah Packages</a></li>
            <li><a href="#flights" class="hover:text-amber-300">Worldwide Air Tickets</a></li>
            <li><a href="#visas" class="hover:text-amber-300">Visa Services</a></li>
            <li><a href="#visas" class="hover:text-amber-300">Travel Insurance</a></li>
          </ul>
        </div>
        <div>
          <div class="font-bold text-white mb-2">Contact Us</div>
          <p class="text-slate-300">CEO: Sajjad Ali</p>
          <p class="text-slate-300 mt-1">Phone / WhatsApp: +92 300 0000000</p>
          <p class="text-slate-300 mt-1">Email: ceo@alsaudia.com</p>
        </div>
      </div>

      <div class="pt-6 text-center text-xs text-slate-400">
        © 2026 Al Saudia Travel & Umrah Services. All Rights Reserved. | IATA • PIA • PSA • MOFA Certified
      </div>
    </div>
  </footer>

  <!-- B2B Login Modal -->
  <div id="b2bModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-7 relative">
      <button onclick="closeB2B()" class="absolute top-4 right-4 text-slate-400 hover:text-slate-700 font-bold text-xl">✕</button>
      <h3 class="text-xl font-extrabold navy-text">Al Saudia B2B Agent Portal</h3>
      <p class="text-xs text-slate-500 mt-1">Sub-agents apni ID aur Password se login karein.</p>
      <form onsubmit="event.preventDefault(); alert('B2B Agent verification ke liye CEO office (+92 300 0000000) se rabta karein.');" class="mt-5 space-y-4">
        <input type="text" required placeholder="Agent ID / Email" class="w-full rounded-xl border border-slate-200 px-4 py-3 text-sm" />
        <input type="password" required placeholder="Password" class="w-full rounded-xl border border-slate-200 px-4 py-3 text-sm" />
        <button type="submit" class="w-full navy-bg text-white font-bold py-3 rounded-xl">Login to Portal</button>
      </form>
    </div>
  </div>

  <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
  <script>
    AOS.init({ duration: 700, once: true });

    const WHATSAPP_NUMBER = "923000000000";

    function setTripType(btn) {
      document.querySelectorAll('.trip-btn').forEach(b => {
        b.className = "trip-btn px-4 py-2 rounded-full text-xs sm:text-sm font-bold border border-slate-200 text-slate-600 hover:border-slate-300";
      });
      btn.className = "trip-btn px-4 py-2 rounded-full text-xs sm:text-sm font-bold border-2 border-rose-600 text-rose-600 bg-rose-50";
    }

    function swapCities() {
      const from = document.getElementById('fromCity');
      const to = document.getElementById('toCity');
      const temp = from.innerHTML;
      from.innerHTML = to.innerHTML;
      to.innerHTML = temp;
    }

    function searchFlights() {
      const from = document.getElementById('fromCity').value;
      const to = document.getElementById('toCity').value;
      const date = document.getElementById('departDate').value || "Flexible Date";
      const pax = document.getElementById('paxClass').value;
      const msg = `Assalam-o-Alaikum Al Saudia Travel! Mujhe flight rate chahiye:\n• From: ${from}\n• To: ${to}\n• Date: ${date}\n• Passengers: ${pax}`;
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
    }

    function sendUmrahQuote() {
      const days = document.getElementById('umrahDays').value;
      const hotel = document.getElementById('umrahHotel').value;
      const trans = document.getElementById('umrahTransport').value;
      const msg = `Assalam-o-Alaikum Al Saudia Travel! Mujhe Umrah Package quotation chahiye:\n• Duration: ${days}\n• Hotel: ${hotel}\n• Transport: ${trans}`;
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
    }

    function openB2B() { document.getElementById('b2bModal').classList.remove('hidden'); }
    function closeB2B() { document.getElementById('b2bModal').classList.add('hidden'); }
  </script>
</body>
</html>
