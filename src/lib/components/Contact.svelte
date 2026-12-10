<section id="contact" class="py-20 bg-slate-50">
  <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold text-slate-800 inline-block border-b-4 border-blue-500 pb-2">Get In Touch</h2>
      <p class="text-slate-600 mt-4">Have a question or want to work together? Leave a message below.</p>
    </div>
    
    <div class="bg-white p-8 md:p-10 rounded-2xl shadow-sm border border-slate-100">
      <form class="space-y-6">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label for="name" class="block text-sm font-semibold text-slate-700 mb-2">Your Name</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none text-slate-400">
                <i class="fas fa-user"></i>
              </div>
              <input type="text" id="name" placeholder="John Doe" class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 focus:bg-white outline-none transition-all">
            </div>
          </div>
          <div>
            <label for="email" class="block text-sm font-semibold text-slate-700 mb-2">Your Email</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none text-slate-400">
                <i class="fas fa-envelope"></i>
              </div>
              <input type="email" id="email" placeholder="john@example.com" class="w-full pl-11 pr-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 focus:bg-white outline-none transition-all">
            </div>
          </div>
        </div>
        <div>
          <label for="message" class="block text-sm font-semibold text-slate-700 mb-2">Message</label>
          <textarea id="message" rows="5" placeholder="How can I help you?" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 focus:bg-white outline-none transition-all resize-none"></textarea>
        </div>
        <button type="button" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-4 px-6 rounded-xl transition-all shadow-md hover:shadow-lg flex items-center justify-center gap-2">
          <span>Send Message</span>
          <i class="fas fa-paper-plane"></i>
        </button>
      </form>
    </div>
  </div>
</section>