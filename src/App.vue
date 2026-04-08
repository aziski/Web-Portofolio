<template>
  <!-- Navbar -->
  <div class="py-3 px-10">
    <div class="text-white flex gap-2 items-center">
      <img class="w-10 h-full" src="./components/icons/logo code.png" alt="Not found image">
      <p class="text-green-600 text-[8px] md:text-[20px] lg:text-xl">Azis Rizki Saefudin</p>
      <p class="text-green-600 text-[8px] md:text-[20px] lg:text-xl">|</p>
      <p class="text-[8px] md:text-[20px] lg:text-xl">Fullstack Web Developer</p>
    </div>
  </div>

  <!-- Content 1 -->
   <div class="py-3 px-10 gap-15 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2">
    <p class="text-white text-xl md:text-4xl lg:text-5xl">Hi, I'M <b class="text-green-600">AZIS RIZKI SAEFUDIN</b>. A PASSIONATEDEVELOPER CRAFTING ROBUST & SCALABLE DIGITALSOLUTIONS.</p>
    <img class="w-full max-w-md mx-auto" src="./components/icons/gambar.png" alt="Not found image">
   </div>

   <!-- Content 2 (Skills) -->
    <p class="text-white text-xl text-center mt-10 mb-7">CORE SKILLS</p>
    <div class="px-10 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-20">
      <div class="py-3 px-5 rounded-xl shadow-[0_0_10px,0_0_30px] shadow-green-500">
        <img class="w-15 h-10 md:w-25 md:h-20 lg:w-35 lg:h-30 mx-auto" src="./components/icons/logo_vue_js-.png" alt="Not found image">
        <p class="text-white text-center font-bold text-xl mt-4 px-3">Vue js</p>
        <p class="text-gray-400 text-center">Reactive & Performant UI</p>
      </div>
      <div class="py-3 px-5 rounded-xl shadow-[0_0_10px,0_0_30px] shadow-white">
        <img class="w-15 h-10 md:w-25 md:h-20 lg:w-35 lg:h-30 mx-auto rounded-xl" src="./components/icons/logo express.jpg" alt="Not found image">
        <p class="text-white text-center font-bold text-xl mt-4 ox-3">Express js</p>
        <p class="text-gray-400 text-center px-3">Scalable APIs & Backend</p>
      </div>
      <div class="py-3 px-5 rounded-xl shadow-[0_0_10px,0_0_30px] shadow-green-500">
        <img class="w-15 h-10 md:w-25 md:h-20 lg:w-35 lg:h-30 mx-auto" src="./components/icons/logo mongoDB.png" alt="Not found image">
        <p class="text-white text-center font-bold text-xl mt-4 px-3">MongoDB</p>
        <p class="text-gray-400 text-center">Flexibls NoSQL Database</p>
      </div>
      <div class="py-3 px-5 rounded-xl shadow-[0_0_10px,0_0_30px] shadow-blue-300">
        <img class="w-15 h-10 md:w-25 md:h-20 lg:w-35 lg:h-30 mx-auto" src="./components/icons/logo tailwind.png" alt="Not found image">
        <p class="text-white text-center font-bold text-xl mt-4 px-3">Tailwind CSS</p>
        <p class="text-gray-400 text-center">Utility First Styling</p>
      </div>
    </div>
</template>