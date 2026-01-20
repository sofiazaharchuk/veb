<script lang="ts">
  const currentYear = new Date().getFullYear();
  
  interface FooterLink {
    label: string;
    href: string;
  }
  
  const mainLinks: FooterLink[] = [
    { label: 'Фаховий Коледж', href: '/college' },
    { label: 'Діяльність', href: '/activity' },
    { label: 'Студентство', href: '/students' }
  ];
  
  const additionalLinks: FooterLink[] = [
    { label: 'Прес Центр', href: '/press' },
    { label: 'Вступнику', href: '/admission' }
  ];
</script>

<footer class="bg-burgundy-900 text-white py-12">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex flex-col md:flex-row md:justify-between md:items-start gap-12 md:gap-32">
      <!-- Логотип -->
      <div class="flex items-start gap-3 max-w-xs md:max-w-sm">
        <img
          src="/img/logos1.png"
          alt="Логотип Фахового Коледжу Технологій, Бізнесу та Права"
          class="w-24 h-24 md:w-20 md:h-20 object-contain shrink-0 -mt-1 md:-mt-3"
          width="96"
          height="96"
          loading="lazy"
        />
        <div class="text-[10px] leading-[1.3] uppercase opacity-90 pt-2 md:pt-0">
          <p class="font-semibold">
            Фаховий коледж технологій,<br />
            бізнесу та права
          </p>
          <p class="mt-1 opacity-80">
            Волинського національного<br />
            університету імені Лесі Українки
          </p>
        </div>
      </div>
      
      <!-- Основні посилання -->
      <div class="flex flex-col gap-4 md:gap-3">
        {#each mainLinks as link}
          <a
            href={link.href}
            class="text-white md:text-gray-100 hover:text-burgundy-200 text-2xl md:text-base md:font-medium transition"
          >
            {link.label}
          </a>
        {/each}
      </div>
      
      <!-- Додаткові посилання -->
      <div class="flex flex-col gap-4 md:gap-3">
        {#each additionalLinks as link}
          <a
            href={link.href}
            class="text-white md:text-gray-100 hover:text-burgundy-200 text-2xl md:text-base md:font-medium transition"
          >
            {link.label}
          </a>
        {/each}
      </div>
      
      <!-- Контакти -->
      <div class="pt-8 md:pt-0 border-t md:border-none border-burgundy-800">
        <h3 class="font-bold text-2xl md:text-base md:text-gray-100 mb-6 md:mb-3">
          Контакти
        </h3>
        <div class="space-y-1 text-lg md:text-sm md:text-gray-200">
          <p>м. Луцьк,</p>
          <p>проспект Волі, 51</p>
          <a
            href="mailto:pctbl.vnu@gmail.com"
            class="block hover:text-burgundy-200 transition mt-6 md:mt-4"
          >
            pctbl.vnu@gmail.com
          </a>
        </div>
      </div>
    </div>
  </div>
</footer>

<style>
  :global(.bg-burgundy-900) {
    background-color: #3D0309;
  }
  
  :global(.text-burgundy-200) {
    color: #ece7e7;
  }
  
  :global(.border-burgundy-800) {
    border-color: #3D0309;
  }
  
  :global(.text-gray-100) {
    color: #f3f4f6;
  }
  
  :global(.text-gray-200) {
    color: #e5e7eb;
  }
</style>