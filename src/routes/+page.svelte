<script>
  import Header from '$lib/components/Header.svelte';
  import Hero from '$lib/components/Hero.svelte';
  import About from '$lib/components/About.svelte';
  import Education from '$lib/components/Education.svelte'; // Jika kamu pisah
  import Skills from '$lib/components/Skills.svelte';       // Jika kamu pisah
  import Portfolio from '$lib/components/Portfolio.svelte'; // Menggantikan Projects.svelte
  import Certificates from '$lib/components/Certificates.svelte'; // Jika kamu pisah
  import Contact from '$lib/components/Contact.svelte';
  import Footer from '$lib/components/Footer.svelte';
</script>

<svelte:head>
  <title>Ananda Haidar Hilmi | IT Student Portfolio</title>
  <style>
    html { scroll-behavior: smooth; }
  </style>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</svelte:head>

<Header />

<main>
  <Hero />
  <About />
  <Education />
  <Skills />
  <Portfolio />
  <Certificates />
</main>

<Footer />