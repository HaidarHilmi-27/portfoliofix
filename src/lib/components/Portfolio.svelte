<script>
  const projectsList = [
    {
      title: "Cyber ​​Attack Activity Analysis Using SIEM (Wazuh)",
      desc: "ID-Networker Bootcamp Graduation Assignment",
      img: "/img/wazuh.jpg",
      link: "https://medium.com/@haidar.hilmi2727/analisis-aktivitas-serangan-siber-menggunakan-siem-wazuh-dan-digital-forensik-pada-lingkungan-37265749c564"
    },
    {
      title: "Brutus",
      desc: "Working on the Lab from Hack the Box",
      img: "/img/brutus.jpg",
      link: "https://medium.com/@haidar.hilmi2727/dc877e224b5e"
    },
    {
      title: "PsExec Hunt Lab",
      desc: "Working on the Lab from Cyber ​​Defenders",
      img: "/img/psexec.png",
      link: "https://medium.com/@haidar.hilmi2727/f526bb548858"
    },
    {
      title: "Webstrike Lab",
      desc: "Working on the Lab from Cyber ​​Defenders",
      img: "/img/webstrike.png",
      link: "https://medium.com/@haidar.hilmi2727/menyelesaikan-lab-webstrike-dari-cyber-defenders-bf89a76204aa"
    },
    {
      title: "Advent of The Relics 1 - A Call from the Museum",
      desc: "Working on the Lab from Cyber ​​Defenders",
      img: "/img/aotr1.png",
      link: "https://medium.com/@haidar.hilmi2727/penyelesaian-advent-of-the-relics-1-a-call-from-the-museum-aotr1-9d57751b7f7f"
    },
    {
      title: "Advent of The Relics 2 - Operation Winter Blackout",
      desc: "Working on the Lab from Cyber ​​Defenders",
      img: "/img/aotr2.png",
      link: "https://medium.com/@haidar.hilmi2727/penyelesaian-advent-of-the-relics-2-operasi-pemadaman-listrik-musim-dingin-aotr2-9bfac02a2215"
    }
  ];
</script>

<section id="projects" class="py-20 bg-slate-50">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold text-slate-800 inline-block border-b-4 border-blue-500 pb-2">My Projects</h2>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      {#each projectsList as project}
        <div class="bg-white rounded-xl shadow-sm hover:shadow-xl transition-all duration-300 overflow-hidden group border border-slate-100 flex flex-col">
          <div class="relative overflow-hidden h-52">
            <img src={project.img} alt={project.title} class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700">
            <div class="absolute inset-0 bg-slate-900/60 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-center justify-center backdrop-blur-sm">
              <a href={project.link} target="_blank" rel="noopener noreferrer" class="bg-blue-600 text-white px-6 py-2.5 rounded-full transform translate-y-4 group-hover:translate-y-0 transition-all duration-300 font-medium shadow-lg hover:bg-blue-500">
                View Project <i class="fas fa-arrow-right ml-2 text-sm"></i>
              </a>
            </div>
          </div>
          <div class="p-6 flex-1 flex flex-col">
            <h4 class="font-bold text-lg text-slate-800 mb-3 leading-tight">{project.title}</h4>
            <p class="text-slate-600 text-sm mb-4 flex-1"><i class="fas fa-tag text-blue-500 mr-2 text-xs"></i>{project.desc}</p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>