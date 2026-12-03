<script lang="ts">
  import Seo from "#lib/components/Seo.svelte";
  import EventCard from "#lib/components/EventCard.svelte";
  import CommunityHeader from "#lib/components/CommunityHeader.svelte";
  import SortNav from "#lib/components/SortNav.svelte";
  import AboutPanel from "#lib/components/AboutPanel.svelte";
  import RulesCard from "#lib/components/RulesCard.svelte";
  import { fly } from "svelte/transition";
  import type { PageProps } from "./$types";
  import { cubicOut } from "svelte/easing";
  import { onMount } from "svelte";

  let mounted = $state(false);
  onMount(() => {
    mounted = true;
  });
  let { data }: PageProps = $props();

  let credit: HTMLElement | undefined = $state();
  let pastCredit = $state(false);
  function onScroll() {
    if (!credit) return;
    pastCredit = credit.getBoundingClientRect().bottom < window.innerHeight / 2;
  }

  // const OPTIONS = [
  //   { value: "date", label: "Newest" },
  //   { value: "oldest", label: "Oldest" },
  //   { value: "rating", label: "Top rated" },
  //   { value: "comments", label: "Most comments" },
  // ] as const;

  const MENU = [
    { value: "date", label: "Newest" },
    { value: "rating", label: "Top Rated" },
    { value: "comments", label: "Top Memories" },
  ];

  function href(sort: string) {
    const p = new URLSearchParams();
    if (data.query) p.set("q", data.query);
    if (sort !== "date") p.set("sort", sort);
    const qs = p.toString();
    return qs ? `/?${qs}` : "/";
  }
</script>

<svelte:window onscroll={onScroll} />

<Seo
  title="Reef Berlin"
  description="Reef Berlin Guestbook."
  path="/"
  noindex={!!data.query}
  jsonLd={{
    "@context": "https://schema.org",
    "@type": "WebSite",
    name: "Reef Berlin Guestbook",
  }}
/>

<CommunityHeader
  bannerUrl={data.site.bannerUrl}
  bannerX={data.site.bannerX}
  bannerY={data.site.bannerY}
/>

<div
  class="flex flex-col gap-3 min-[1000px]:grid min-[1000px]:grid-cols-[11rem_minmax(0,1fr)_19rem] min-[1000px]:items-start min-[1000px]:gap-6"
>
  <div class="order-1 min-[1000px]:col-start-1 min-[1000px]:row-start-1">
    <SortNav items={MENU} active={data.sort} {href} />
  </div>

  <!-- Contents on mobile so About sits above the feed and rules below it. -->
  <aside
    class="contents min-[1000px]:sticky min-[1000px]:top-18 min-[1000px]:col-start-3 min-[1000px]:row-start-1 min-[1000px]:flex min-[1000px]:max-h-[calc(100vh-5.5rem)] min-[1000px]:flex-col min-[1000px]:gap-3 min-[1000px]:overflow-y-auto min-[1000px]:h-full"
  >
    <div class="order-2">
      <AboutPanel site={data.site} stats={data.stats} />
    </div>
    <div class="order-3"><RulesCard rules={data.site.rules} /></div>
    <p
      bind:this={credit}
      class="order-4 text-xxs min-[1000px]:text-xs opacity-50 px-4 py-0 transition-opacity duration-300 min-[1000px]:bottom-0 min-[1000px]:absolute {pastCredit
        ? 'max-[999px]:opacity-0'
        : ''}"
    >
      made with care by <a
        href="https://edil.dev"
        class="text-accent hover:underline"
      >
        edil.dev
      </a>
    </p>
  </aside>

  <div
    class="order-4 min-w-0 min-[1000px]:col-start-2 min-[1000px]:row-start-1"
  >
    {#if data.query}
      <h2 class="mb-4 text-sm text-muted">
        {data.events.length} result{data.events.length === 1 ? "" : "s"} for
        <span class="text-ink">“{data.query}”</span>
        · <a href="/" class="text-link hover:underline">clear</a>
      </h2>
    {/if}

    <div class="flex flex-col gap-3">
      {#each data.events as event, index (event.id)}
        {#if mounted}
          <div
            in:fly={{
              y: -20,
              duration: 150,
              delay: 100 * index,
              easing: cubicOut,
            }}
          >
            <EventCard {event} commentCount={event.commentCount} linked />
          </div>
        {/if}
      {:else}
        <p class="card p-6 text-center text-muted">No events found.</p>
      {/each}
    </div>
  </div>
</div>
