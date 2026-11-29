<template>
  <section
    class="flex min-h-svh flex-col justify-between
           bg-black px-6 py-10 text-white sm:px-12"
  >
    <div>
      <div class="flex flex-wrap items-start justify-between gap-4">
        <h1 class="text-5xl font-medium tracking-tight sm:text-7xl lg:text-8xl">
          03.climate threads
        </h1>

        <RouterLink
          :to="{ path: '/', hash: '#projects' }"
          class="text-sm font-medium underline-offset-4 hover:underline"
        >
          Graphic Design
        </RouterLink>
      </div>

      <p class="mt-4 text-sm font-medium sm:text-base">
        Project Overview: Interactive infographic exploring temperature
        and precipitation changes in the Mediterranean.
      </p>
    </div>

    <div
      class="mt-6 grid grid-cols-1 justify-items-center gap-8
             lg:grid-cols-3 lg:items-start lg:gap-6"
    >
      <figure class="min-w-0 w-full max-w-sm lg:w-auto lg:max-w-full lg:justify-self-start">
        <img
          src="/images/climate-threads-sketch.png"
          alt="Climate threads: schizzo dell’infografica interattiva"
          class="block h-auto w-full
                 lg:h-[54svh] lg:w-auto lg:max-w-full lg:object-contain"
        />
        <figcaption class="mt-4 text-center text-sm font-medium sm:text-base">
          1
        </figcaption>
      </figure>

      <figure class="min-w-0 w-full max-w-sm lg:w-auto lg:max-w-full">
        <img
          src="/images/climate-threads-cover.png"
          alt="Climate threads: infografica a colori"
          class="block h-auto w-full
                 lg:h-[54svh] lg:w-auto lg:max-w-full lg:object-contain"
        />
        <figcaption class="mt-4 text-center text-sm font-medium sm:text-base">
          2
        </figcaption>
      </figure>

      <figure class="min-w-0 w-full max-w-64 lg:w-auto lg:max-w-full lg:justify-self-end">
        <img
          src="/images/climate-mockup.png"
          alt="Climate threads: installazione presentata su smartphone"
          class="block h-auto w-full
                 lg:h-[54svh] lg:w-auto lg:max-w-full lg:object-contain"
        />
        <figcaption class="mt-4 text-center text-sm font-medium sm:text-base">
          3
        </figcaption>
      </figure>
    </div>
  </section>
</template>