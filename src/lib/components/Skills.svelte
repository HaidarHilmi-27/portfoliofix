<script>
  const skillsList = [
    { name: "HTML/CSS", percent: 90, icon: "fab fa-html5", color: "text-orange-500" },
    { name: "SQL", percent: 75, icon: "fas fa-database", color: "text-blue-500" },
    { name: "Cyber Security", percent: 75, icon: "fas fa-user-shield", color: "text-gray-700" },
    { name: "React", percent: 75, icon: "fab fa-react", color: "text-cyan-400" },
    { name: "JavaScript", percent: 65, icon: "fab fa-js", color: "text-yellow-400" },
    { name: "Git", percent: 65, icon: "fas fa-code-branch", color: "text-red-500" },
    { name: "Java", percent: 50, icon: "fab fa-java", color: "text-red-600" },
    { name: "Python", percent: 35, icon: "fab fa-python", color: "text-blue-400" },
  ];
</script>

<section id="skills" class="py-20 bg-white">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold text-slate-800 inline-block border-b-4 border-blue-500 pb-2">Technical Skills</h2>
    </div>

    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
      {#each skillsList as skill}
        <div class="bg-slate-50 p-6 rounded-xl shadow-sm hover:shadow-lg transition-all duration-300 border border-slate-100 text-center group hover:-translate-y-2">
          <div class="w-16 h-16 mx-auto bg-white rounded-full flex items-center justify-center shadow-sm mb-4">
            <i class="{skill.icon} {skill.color} text-3xl group-hover:scale-110 transition-transform duration-300"></i>
          </div>
          <h4 class="font-bold text-slate-800 mb-3">{skill.name}</h4>
          <div class="w-full bg-slate-200 rounded-full h-2.5 mb-2 overflow-hidden">
            <div class="bg-blue-600 h-2.5 rounded-full transition-all duration-1000 ease-out" style="width: {skill.percent}%"></div>
          </div>
          <span class="text-xs font-bold text-slate-500 bg-white px-2 py-1 rounded-md border border-slate-200">{skill.percent}%</span>
        </div>
      {/each}
    </div>
  </div>
</section>