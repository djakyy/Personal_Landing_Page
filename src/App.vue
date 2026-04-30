<script setup>

  import navbar from './components/navbar.vue'
  import herosec from './components/herosec.vue'
  import tentangsec from './components/tentangsec.vue'
  import keahliancard from './components/keahliancard.vue'
  import proyekcard from './components/proyekcard.vue'
  import kontaksec from './components/kontaksec.vue'
  import footersec from './components/footersec.vue'

  const  keahlian = [
    {
      judul:'Frontend Development',
      deskripsi:'Membangun tampilan website yang responsif menggunakan HTML, CSS, JavaScript, dan Vue.js.',
    },
    {
      judul:'Backend Development',
      deskripsi:'Mengembangkan fitur backend sederhana menggunakan PHP, Laravel, MySQL, dan konsep CRUD.',
    },
    {
      judul:'Linux & Server',
      deskripsi:'Mengelola server Linux untuk deployment aplikasi dan eksperimen self-hosted service.',
    },
  ]

  const proyek = [
    {
      judul:'Laravel E-Commerce App',
      deskripsi:'Aplikasi e-commerce sederhana dengan fitur CRUD produk, manajemen database, dan halaman admin.',
      teknologi:'Laravel, MySQL, Vue.js',
    },
    {
      judul:'Home Server Project',
      deskripsi:'Server pribadi untuk penyimpanan berbasis cloud, deployment website, dan eksperimen layanan Linux.',
      teknologi:'Proxmox, Cloudflare.',
    },
    {
      judul:'Smart Hydroponic',
      deskripsi:'Sistem hidroponik berbasis IoT untuk membantu perawatan tanaman dan monitoring kondisi lingkungan.',
      teknologi:'MQTT, NodeRed, ESP8266.',
    },
  ]
</script>

<template>
  <navbar />
  <main>
    <herosec />
    <tentangsec />
    <section id="keahlian" class="section">
      <div class="container">
        <p class="section-label">Keahlian</p>
        <h2>Keahlian Saya</h2>
        <div class="grid">
          <keahliancard 
            v-for="a in keahlian"
            :key="a.judul"
            :judul="a.judul"
            :deskripsi="a.deskripsi"
          />
        </div>
      </div>
    </section>
    <section id="proyek" class="section section-dark">
      <div class="container">
        <p class="section-label">Proyek</p>
        <h2>Proyek yang pernah dikerjakan</h2>
        <div class="grid">
          <proyekcard 
            v-for="b in proyek"
            :key="b.judul"
            :judul="b.judul"
            :deskripsi="b.deskripsi"
            :teknologi="b.teknologi"
          />
        </div>
      </div>
    </section>
    <kontaksec />
  </main>
  <footersec />
</template>
