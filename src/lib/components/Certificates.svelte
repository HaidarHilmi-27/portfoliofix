<script>
  const certificatesList = [
    {
      title: "Cybersecurity Career Entry Certification",
      issuer: "Hack and Fix - 2026",
      img: "/img/CCSC.png",
      link: "https://drive.google.com/file/d/1tnX2IsYzRkNDtHHr0WG1HF2z2DpV39Bk/view?usp=sharing"
    },
    {
      title: "Blueteam Cyberdefense IDN 2026",
      issuer: "ID-Networking - 2026",
      img: "img/image.png",
      link: "https://drive.google.com/file/d/1ekzA-2X9rUFYFQF6FoZKf4r0mlgo4W1W/view?usp=sharing"
    },
    {
      title: "Fundamental of Associate Network Administrator",
      issuer: "Digitalent - 2026",
      img: "img/fundamental-network.png",
      link: "https://drive.google.com/file/d/1PQmDfr7zptkhO6F6votF-j2TdLewFfkF/view?usp=sharing"
    },
    {
      title: "Intermediate Associate Network Administrator",
      issuer: "Digitalent - 2026",
      img: "img/intermediate.png",
      link: "https://drive.google.com/file/d/1PQmDfr7zptkhO6F6votF-j2TdLewFfkF/view?usp=sharing"
    }
  ];
</script>



<section id="certificates" class="py-20 bg-white">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold text-slate-800 inline-block border-b-4 border-blue-500 pb-2">My Certificates</h2>
      <p class="text-slate-600 mt-4">Here are some certifications I have earned during my learning journey.</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      {#each certificatesList as cert}
        <div class="bg-white rounded-xl shadow-sm border border-slate-100 overflow-hidden hover:shadow-lg transition-all duration-300 group">
          <div class="overflow-hidden">
            <img src={cert.img} alt={cert.title} class="w-full h-48 object-cover border-b border-slate-100 group-hover:scale-105 transition-transform duration-500">
          </div>
          <div class="p-6">
            <h5 class="font-bold text-lg text-slate-800 mb-2 leading-tight">{cert.title}</h5>
            <p class="text-sm text-slate-500 mb-5 flex items-center"><i class="fas fa-award text-blue-500 mr-2"></i> Issued by {cert.issuer}</p>
            <a href={cert.link} target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full bg-slate-50 hover:bg-blue-50 text-blue-600 border border-slate-200 hover:border-blue-200 font-medium py-2 px-4 rounded-lg transition-colors text-sm">
              View Credential <i class="fas fa-external-link-alt ml-2 text-xs"></i>
            </a>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>