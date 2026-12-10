<script>
  const educationList = [
    {
      degree: "Bachelor of Informatics Engineering",
      school: "Nurul Fikri College of Technology",
      year: "2024 - Present",
      desc: "Focusing on programming, particularly web development, and specializing in Cyber Security."
    },
    {
      degree: "High School Diploma",
      school: "SMKS DAIROBBY",
      year: "2022 - 2024",
      desc: "Department of Computer Engineering and Networking with a focus on Networking and Computer Science."
    }
  ];
</script>

<section id="education" class="py-20 bg-slate-50">
  <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold text-slate-800 inline-block border-b-4 border-blue-500 pb-2">Education</h2>
    </div>

    <div class="space-y-8 relative before:absolute before:inset-0 before:ml-5 before:-translate-x-px md:before:mx-auto md:before:translate-x-0 before:h-full before:w-0.5 before:bg-gradient-to-b before:from-slate-200 before:via-slate-300 before:to-slate-200">
      {#each educationList as edu}
        <div class="relative flex items-center justify-between md:justify-normal md:odd:flex-row-reverse group is-active">
          <div class="flex items-center justify-center w-10 h-10 rounded-full border-4 border-white bg-blue-500 text-white shadow-md shrink-0 md:order-1 md:group-odd:-translate-x-1/2 md:group-even:translate-x-1/2 z-10 transition-transform group-hover:scale-110">
            <i class="fas fa-graduation-cap"></i>
          </div>
          <div class="w-[calc(100%-4rem)] md:w-[calc(50%-2.5rem)] bg-white p-6 rounded-xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
            <div class="flex flex-col mb-3">
              <h3 class="font-bold text-xl text-slate-800 mb-1">{edu.degree}</h3>
              <span class="text-blue-600 font-medium">{edu.school}</span>
              <span class="inline-block px-3 py-1 bg-slate-100 text-slate-600 text-xs font-semibold rounded-full w-max mt-2"><i class="far fa-calendar-alt mr-1"></i> {edu.year}</span>
            </div>
            <p class="text-slate-600 leading-relaxed text-sm">{edu.desc}</p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>